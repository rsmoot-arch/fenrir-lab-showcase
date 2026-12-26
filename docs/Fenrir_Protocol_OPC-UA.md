# Fenrir — OPC-UA Protocol & Secure-Supervisory Design

**Clean-room.** Independent, generic model of how a modern frac site layers OPC-UA over a Modbus/CAN control stack. No vendor register maps, tag files, or configuration. Exists only to drive a self-contained ICS training lab.

**Status legend:** 🟢 built / confirmed  ·  🔴 to build (this project)  ·  🟡 later / possible  ·  🔵 optional

---

## 1. Why this exists — in one paragraph

Today every supervisory command in Fenrir rides **plaintext, unauthenticated Modbus**: anyone who can reach a device's `:502` can write a dangerous setpoint, and the blender code says so outright — *"an attacker's MANUAL write sticks… that is the whole unauthenticated-Modbus lesson."* OPC-UA is the modern OT protocol that fixes exactly this: it carries the same process data **with identity (certificates), authorization (who may write what), and native encryption**. This project moves the command surface onto authenticated OPC-UA and **closes the OT-facing Modbus**, so the only way to command a PLC is through a signed, encrypted, identified session. It demonstrates a real network-engineering skill (a new service, information model, and segmentation) and a real security outcome (the dangerous surface is closed and monitored) at the same time.

See `Fenrir_Protocol_CAN.md` for the layer below this one.

---

## 2. The stack, after this project

```
   OPERATOR / SCADA  (Frac Master, Pump Master — datavan tier)
        |  OPC-UA  ·  opc.tcp :4840  ·  SignAndEncrypt  ·  CA certs  ·  user auth
        v
   ┌─────────────────────────── OT-facing OPC-UA servers ───────────────────────────┐
   |  5× Pump PLC        Blender BRAIN        chem   boost1   boost2   hydration     |
   |  (plc.py)           (frac_device brain)  ── 4 backside skids, each own server ──|
   └────────┬───────────────────┬──────────────────────────────────────────────────┘
            |                    |  (brain is also an OPC-UA *client* across to the skids)
   CAN/J1939|            internal Modbus bus (unchanged, NOT OT-reachable)
            v                    v
   ECU / sensors        suction & discharge VFDs  (the blender's own internal VFDs)
```

**Rule of the design:** OPC-UA is the only thing that faces the OT network. Everything below a PLC — the pump's CAN bus, the blender's internal VFD Modbus bus — stays exactly as it is, because it is the device layer and it is not reachable from the plant network.

---

## 3. Per-device design

### 3.1 Pump PLC (`pumps/plc.py`) — 🔴
Today: CAN down to the ECU, **Modbus/TCP :502 up** to the fleet controller. The Modbus is *only* northbound (the device layer is CAN), so it is replaced wholesale.

- **After:** CAN down (unchanged) · **OPC-UA server up**. The `:502` Modbus server is removed.
- **Backstop unchanged (🟢):** the independent hardwired over-pressure trip lives in `ecu.py` (fixed 9500 psi, latched, local-reset only — not any network register). It bounds a dangerous rate **even on a valid OPC-UA session**. That is the defense-in-depth layer, and it already exists.

**OPC-UA information model** (from `pump_map.py`):

| Node (writable — commands) | Type / units | Source register |
|---|---|---|
| `RunCmd` | bool | HR_RUN_CMD |
| `RateSP` | float · bbl/min | HR_RATE_SP |
| `PressLimit` | int · psi | HR_PRESS_LIMIT |
| `GearCmd` | int · 0=auto | HR_GEAR_CMD |
| `EStop` | bool · latched | HR_ESTOP |

| Node (read-only — telemetry) | from IR |
|---|---|
| `PumpState, EngineRPM, PumpRPM, Gear, ActualRate, SuctionPress, DischargePress, EngineOilPress, CoolantTemp, HydOilTemp, FaultFlags, KickoutRelay, EqHeartbeat, UnitId, FwVersion` | IR_* |

The Modbus `HR_MASTER_HEARTBEAT` / `IR_EQ_HEARTBEAT` watchdog is replaced by the OPC-UA **session + subscription keep-alive** (a dead client → session drop → PLC fails safe to COMMS_LOSS, same as today).

### 3.2 Blender brain (`blender/frac_device.py`, role `brain`) — 🔴
Today: serves its local units (sensors 10, blender-master 40, tub-inlet 31, augers 14/15, agitator 3) over **Modbus :502 to the datavan**, polls the internal VFDs over Modbus, and (now) commands the backside skids over Modbus.

- **After:** **OPC-UA server up** to the datavan (supervisory commands + the sensor/telemetry block). **OPC-UA client across** to the 4 backside skids. **Internal Modbus bus kept** to suction/discharge (its own VFDs) — not OT-reachable, unchanged.

**OPC-UA model (brain, OT-facing):**

| Writable (supervisory) | units |
|---|---|
| `SlurryRateSP, SuctionPsiSP, TubLevelSP, PpaSP, PropEnable, <device>.Enable/.Mode` | bpm / psi / % / ppa |

| Read-only (sensor block, unit 10) |
|---|
| `SuctionPsi, DischargePsi, Density, DischFlow, SuctionFlow, TubLevel, CleanRate, SlurryRate, PpaActual, SandRate, CleanTotal, DischTotal, pH, SuctionTemp, DA1Rate, DA2Rate` |

### 3.3 Backside skids — chem, boost1, boost2, hydration — 🔴 (Option B)
Each is **already its own container** (`frac-fleet` image, role per unit) and models a real **standalone own-cRIO skid**, so each gets its **own OPC-UA server + its own CA cert + its own identity** — faithful to the real plant and the stronger showcase.

| Skid | Writable | Read-only |
|---|---|---|
| chem | `Run, Conc[1..6] (gpt)` | `Rate[1..6] (gpm), Total[1..6] (gal)` |
| boost1 / boost2 | `Enable/Run` | `SpeedFB, Status` |
| hydration | `Enable, Mode, SP (bbl/min)` | `SpeedFB, Status` |

The brain reads each skid's feedback as an **OPC-UA client** (replacing its Modbus poll). Each skid's OT-facing Modbus `:502` is closed — this is what shuts the `command.py` *"cut hydration → blender starves"* and *"stop boost"* OT-reachable attacks.

### 3.4 Internal VFD bus (suction, discharge) — 🟢 unchanged
The blender's own VFDs sit behind the brain on the **internal bus** and are already not OT-reachable. They stay Modbus; the brain remains their master. Correct device-layer isolation — leave it.

---

## 4. Security design — the point of the whole thing

| Control | Setting |
|---|---|
| Security policy | `Basic256Sha256` |
| Message mode | **SignAndEncrypt** (no anonymous, no None) |
| Server identity | X.509 app cert per server, issued by the **internal CA** (ties into the existing FreeIPA/PKI work) |
| Client identity | X.509 app cert per client (fleet controller, SCADA, brain-as-client) |
| User auth | username/token mapped to FreeIPA users; server authorizes **per node** |
| Authorization | reads open to SCADA; **writes gated by role** (reuse the existing `viewer / operator / supervisor / engineer` perms from `hmi.py`) |

**Cert count:** 5 pump PLCs + brain + 4 skids = **10 server certs**, plus client certs for the fleet controller, SCADA, and the brain's client side. All from the internal CA — volume, not new capability.

**Defense-in-depth that survives a stolen session:** even a fully authenticated client cannot push a pump past the **hardwired 9500-psi trip** (`ecu.py`) or the blender's interlocks. Auth stops the outsider; the independent trip stops everyone.

---

## 5. Networking changes

| Change | Detail |
|---|---|
| New service | `opc.tcp` **:4840** on every OT-facing PLC/skid |
| New ACLs (🔴) | datavan (Frac Master .10 / Pump Master .20) → pump PLCs & brain `:4840`; brain → backside skids `:4840` |
| Closed (🔴) | OT-facing Modbus **:502** on pumps, brain, and the 4 skids — removed at the app **and** dropped at the firewall/OT-R1 ACL (belt-and-suspenders) |
| Unchanged (🟢) | internal blender VFD Modbus bus; pump CAN bus; the WireGuard tunnel the OT traffic already rides inside |

---

## 6. Detection & threat-informed defense — 🔴

- Log every OPC-UA server's **auth failures, cert rejects, and write events** to Wazuh (agent on each host). Rule fires on: an unauthorized client, a cert validation failure, a write to a command node by a non-authorized role.
- Because OT-facing `:502` is now **closed**, any connection attempt to `:502` on a pump/brain/skid address is itself an **indicator of compromise** — a clean, high-signal Wazuh rule.
- MITRE **ATT&CK for ICS** mapping: `T0855` Unauthorized Command Message · `T0836` Modify Parameter · `T0814` Denial of Service · `T0886` Remote Services · `T0830` Adversary-in-the-Middle (defeated by SignAndEncrypt).

---

## 7. The drill this unlocks (before/after)

1. **Legacy Modbus injection** — the old `command.py skid hydration 0` / setpoint write → now hits a **closed port** *and* trips the `:502` IOC rule. (Keep the old writeup as the "before.")
2. **OPC-UA command with no cert** → rejected at the handshake; logged.
3. **OPC-UA command with a valid session but wrong role** → authorization denied; logged.
4. **OPC-UA command with a valid operator session, dangerous value** → accepted by the protocol, then **bounded by the hardwired trip / interlock**. Shows the last-line physical defense.

Same attack, four outcomes — the demonstration that protocol security matters. Maps cleanly to ATT&CK for ICS.

---

## 8. Build plan — checkpoint-gated, Modbus kept as cold fallback

Same discipline as the VMware/CML migration: one slice at a time, validate, keep the old path until the new one proves out.

| Phase | Work | Gate |
|---|---|---|
| **0** 🔴 | Pre-flight: snapshot the affected VMs; confirm the internal CA can issue app certs; add `asyncua` to the pump + frac-fleet images; re-confirm headroom | snapshots taken; `asyncua` imports in a test container |
| **1** 🔴 | Pump PLC: add OPC-UA server **alongside** the existing Modbus (one pump first), expose the §3.1 nodes | an OPC client reads telemetry + writes a rate on pump 50 |
| **2** 🔴 | Fleet controller → OPC-UA **client** for read + command; Modbus still live as fallback | fleet holds rate over OPC across all 5 pumps |
| **3** 🔴 | Close pump Modbus (remove the `:502` server); firewall-drop `:502` to pump addresses | fleet runs OPC-only; `:502` refused + IOC fires |
| **4** 🔴 | Blender: brain OPC-UA server (up) + client (across); 4 backside skids each get a server; Modbus parallel | OPC client reads the brain sensor block; a skid answers OPC |
| **5** 🔴 | Frac Master blender screen → OPC-UA client | screen drives the blender over OPC with Modbus still up |
| **6** 🔴 | Close OT-facing blender Modbus (brain + 4 skids); keep internal VFD bus; firewall-drop `:502` | blender runs OPC-only; internal VFDs unaffected |
| **7** 🔴 | Enforce security: SignAndEncrypt + user auth + per-node authz; rotate all endpoints to CA certs | anonymous/None refused; role writes enforced |
| **8** 🔴 | Detection: Wazuh rules + ATT&CK mapping; run the §7 before/after drill; write it up | all four drill outcomes logged and alerting |

🟡 **Retire-or-ignore:** the legacy `daq_master.py` → RabbitMQ / `field_devices.py :5020` single-process path is superseded by the live `frac_device` fleet; whether to delete it or leave it parked is decided at Phase 4.

---

## 9. Slide & doc impact

- **Network Diagram deck (printed source of truth):** new protocol slide (the OPC-UA layer, the node model, secure-vs-plaintext, the closed Modbus); architecture slide update (OPC-UA servers on PLCs/skids, `:4840` flows, the internal bus); detection slide (OPC-UA monitoring + ATT&CK for ICS). *(Design-pass styling per the separate deck to-do.)*
- **Showcase:** feed the Protocols and Detection sections once the drill writeup exists.
- **This doc** is the plan of record; the OPC-UA server/client code commits back to `fenrir-lab` (`pumps/`, `blender/`) as it's built.

---

## 10. Decisions locked

- Hardened end-state: **only authenticated OPC-UA commands a PLC**; OT-facing Modbus closed.
- Library: **`asyncua`** (Python; matches the sims). `open62541`/C noted as the industrial-grade option later. 🔵
- Server lives **on each PLC/skid**. Backside skids = **independent OPC-UA servers** (Option B), each its own cert/identity.
- Security **from day one**: CA certs, SignAndEncrypt, FreeIPA-mapped user auth, per-node authorization.
- Pumps: OPC-up / CAN-down, Modbus removed. Blender: OPC on the brain + 4 skids; internal VFD Modbus bus unchanged.
