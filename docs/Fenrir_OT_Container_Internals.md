# Fenrir Lab — OT / Container Internals

_Companion to `Fenrir_Full_System_Writeup.md` and `Fenrir_Per_VM_Wiring.md`. This is the deepest layer: the containers that run the frac equipment, their Modbus register maps, the CAN/control logic, the WireGuard tunnels, and the Docker networks. Written for Mimir's corpus. Values are from the container sources (`plc.py`, `frac_device.py`) and `docker ps` on the pumps and blender hosts (2026-12-17)._

_Vendor-neutral by clean-room rule. Note: some source **comments and paths still contain legacy proprietary terms** (e.g. "CCC" in `plc.py` comments; a `crio-9046-lab` directory on blender; the `FracLab_CCC_Incorporation_Blueprint.md` doc) — these are flagged for the sanitize sweep (see ToDo) and are deliberately not propagated here. In this doc the Modbus master is "the master / pump-master" and controllers are "PLCs."_

---

## 1. The idea (and the lesson)

**In general:** the bottom of an OT network is the field equipment — PLCs and VFDs — speaking an industrial protocol with **no authentication**. Modbus/TCP is a plain request/response bank of registers; anyone who can reach port `502` can read or write them. The realism and the risk both live there.

**In Fenrir:** the pumps and blender hosts run the equipment as Docker containers, each a Modbus/TCP server on its own tunnel IP, port `502` — so the fleet looks like independent PLCs/VFDs on the OT wire. The built-in lesson (from the blender code): the controller decides AUTO vs MANUAL by whether it **overwrites a device's command register each tick** — so an attacker's MANUAL write *sticks* on a device the controller isn't actively driving, but an AUTO write is fought back next cycle. That is the unauthenticated-Modbus lesson made concrete.

## 2. Pumps host (`10.1.1.10`, FLEET) — 5 pump PLCs

**Containers** (image `frac-pump:phase1.5`, entry `/app/pump_entry.sh`), each published on its WireGuard tunnel IP:

| Container | Tunnel IP:port | Modbus unit |
|---|---|---|
| frac-pump-50 | `10.1.50.50:502` | 50 |
| frac-pump-51 | `10.1.50.51:502` | 51 |
| frac-pump-52 | `10.1.50.52:502` | 52 |
| frac-pump-53 | `10.1.50.53:502` | 53 |
| frac-pump-54 | `10.1.50.54:502` | 54 |

Docker bridge `br-5b5ffd0168ec` = `172.18.0.1/16` (5 veths = the 5 pumps). `docker0` is down/unused.

### 2a. What `plc.py` is
The pump PLC — the one process that bridges both worlds: **ECU/sensors (CAN, J1939) ↔ plc.py ↔ the master (Modbus/TCP)**. Up: reads the ECU's sensor PGNs off CAN and maps them into Modbus **input** registers the master polls. Down: reads the master's **holding**-register setpoints and commands the ECU over CAN to achieve them. Protection lives in the PLC, not the ECU: equipment heartbeat, master-heartbeat watchdog (fail-safe to COMMS_LOSS), closed-loop pressure protection, and the pump state machine.

### 2b. Holding registers (setpoints the master writes) — offsets from the backbone/source
| Reg | Name | Meaning |
|---|---|---|
| 0 | `HR_MASTER_HEARTBEAT` | master liveness; watchdog trips COMMS_LOSS if it stops changing |
| 1 | `HR_RUN_CMD` | run / stop |
| 2 | `HR_RATE_SP` | rate setpoint (bpm, scaled) |
| 3 | `HR_PRESS_LIMIT` | treating-pressure limit; **default 9500** |
| 4 | `HR_GEAR_CMD` | gear command (0 = auto-select) |
| 5 | `HR_ESTOP` | emergency stop |

### 2c. Input registers (telemetry the PLC publishes) — names in publish order
`IR_UNIT_ID`, `IR_EQUIP_TYPE` (=PUMP), `IR_FW_VERSION`, `IR_EQ_HEARTBEAT`, `IR_PUMP_STATE`, `IR_ENGINE_RPM`, `IR_PUMP_RPM`, `IR_CURRENT_GEAR`, `IR_ACTUAL_RATE`, `IR_SUCTION_PRESS`, `IR_DISCHARGE_PRESS`, `IR_ENGINE_OIL_PRESS`, `IR_ENGINE_COOLANT_T`, `IR_HYD_OIL_TEMP`, `IR_FAULT_FLAGS`. _(Exact register offsets live in `pump_map.py` — not captured here; `(verify)` if a numeric map is needed.)_

### 2d. State machine & faults
- **States:** IDLE, RUNNING, PRESS_LIMITED, COMMS_LOSS, TRIPPED.
- **Fault flags:** ESTOP, COMMS_LOSS, OVERPRESSURE, OVERTEMP, SENSOR_LOSS.
- **Protection logic:** closed-loop on **measured** discharge pressure — when discharge > `HR_PRESS_LIMIT`, servo the rate cap down (−0.3/tick); recover when it drops ≥150 psi below the limit; state goes PRESS_LIMITED when the cap bites. An **OVERPRESSURE fault** sets at discharge > limit + 50; **OVERTEMP** at coolant > 230 °F; **SENSOR_LOSS** when CAN frames stop.
- **Watchdogs:** `comms_timeout` 2.0 s (no master heartbeat → COMMS_LOSS, rate → 0); `can_timeout` 1.5 s (no ECU frames → SENSOR_LOSS). Defaults: port `502`, tick `0.2 s`, `max_rate` 20.0, unit-id 50.
- **CAN/J1939 PGNs consumed:** `EEC1` (engine rpm), `ET1` (coolant temp), `EFLP1` (oil psi), `PUMPDATA` (rate_bpm, discharge_psi, suction_psi). PLC sends a `pumpcmd` frame (run, rate cmd, gear, estop) to the ECU each tick.
- **Security-relevant:** because protection keys off `HR_PRESS_LIMIT`, an unauthenticated write that **raises** that limit raises both the servo cap and the fault threshold — the dangerous "raise-the-limit" direction tracked in the pressure-model rework (ToDo). Detection: the OT Modbus IDS on this host flags writes to reg 3 (rule 100601).

## 3. Blender host (`10.1.1.11`, FLEET) — blender skid

**Containers** (image `frac-fleet:latest`), one Modbus/TCP server per role on port `502`, plus the HMI:

| Container | Tunnel IP:port | Modbus unit | Role |
|---|---|---|---|
| blender (brain) | `10.1.51.20:502` | serves 10,3,14,15,31,40 | controller / process model / AUTO loops |
| boost1 | `10.1.51.23:502` | 7 | boost/charge pump VFD |
| boost2 | `10.1.51.24:502` | 8 | boost/charge pump VFD |
| chem | `10.1.51.25:502` | 20 | liquid-additive chem skid |
| hydration | `10.1.51.26:502` | 50 | gel hydration supply unit |
| hmi | `10.1.51.30:8080` | — | web HMI |
| suction | inner `172.30.0.x` only (no published port) | 1 | suction VFD |
| discharge | inner `172.30.0.x` only (no published port) | 2 | discharge VFD |

Docker bridges: `br-42495dff771a` = `172.30.0.1/24` (the **inner** suction/discharge network, hidden behind the brain) and `br-b1f5e0cb5329` = `172.31.0.1/24`. `docker0` down/unused. **Suction and discharge have no tunnel IP** — they're reachable only on the inner network, so external OT tools can't touch them directly; the brain arms and drives them.

### 3a. Architecture (`frac_device.py`, one binary, role-selected)
- **brain** owns the process model (tub level, flows, density, sand/proppant), runs every AUTO loop, polls each device over Modbus, and writes speed/position commands back in AUTO. It serves brain-local units: sensors (10), agitator (3), DA augers (14/15), tub-inlet valve (31), blender master (40).
- **dumb devices** (suction/discharge/boost/hydration VFDs, chem skid) are register banks that ramp feedback toward command and report status.
- **AUTO vs MANUAL:** the brain overwrites a device's command register each tick in AUTO; a MANUAL write to a device the brain isn't driving sticks — the core attack lesson.

### 3b. Register blocks (offsets within each slave, `zero_mode`, HR base)
**VFD block** (suction/discharge/boost/hydration): `R_SPEED_CMD 0`, `R_SPEED_FB 1`, `R_RUN 2`, `R_STATUS 3`, `R_CURRENT 4`, `R_ENABLE 5`, `R_MODE 6` (1=AUTO), `R_SP 7`.
**Valve block** (tub inlet, unit 31): `V_POS_CMD 0`, `V_POS_FB 1`, `V_STATUS 2`, `V_ENABLE 3`, `V_MODE 4`, `V_SP 5`.
**Sensor block** (unit 10): `S_SUCT_PSI 0`, `S_DISC_PSI 1`, `S_DENSITY 2`, `S_DISC_FLOW 3`, `S_PPA_ACT 4`, `S_SUCT_FLOW 5`, `S_TUB_LEVEL 6`, `S_CLEAN_RATE 7`, `S_SLURRY_RATE 8`, `S_SAND_RATE 9`, `S_CLEAN_TOTAL 10`, `S_DISC_TOTAL 11`, `S_PH 12`, `S_SUCT_TEMP 13`, `S_DA1_RATE 14`, `S_DA2_RATE 15`, (16/17 = suction/discharge speed-fb mirror).
**Chem skid** (unit 20): `C_BASE_RATE 0`, `C_RUN 1`; per additive i=1..6 → `C_CONC = 10+(i−1)·3` (gpt×100), `C_RATE = 11+(i−1)·3` (gal/min×10), `C_TOTAL = 12+(i−1)·3` (gallons).
**Blender master** (unit 40): `B_PROP_ENABLE 2`, `B_PPA_SP 3`.

### 3c. Brain-local unit IDs & peers
Brain-local units: sensors **10**, agitator **3**, DA1 **14**, DA2 **15**, tub-inlet valve **31**, blender master **40**. Polled peers (env-addressable; deployed on the `10.1.51.x` tunnel side): suction (unit 1), discharge (unit 2), boost1 (unit 7), boost2 (unit 8), chem (unit 20), hydration (unit 50). On startup the brain **arms** the skid (env-driven: slurry bpm, tub %, PPA, suction psi, hydration bpm, boost count, chem gpt) by writing enable/mode/setpoints to its VFDs and the standalone skids — just like the real panel.

## 4. Tunnels & networks (recap, authoritative)

- **WireGuard** (UDP 51820): server `pumplink` = `10.99.0.1` on **OPNsense**. Peers: pumps `wg0 = 10.99.0.2`, serving `/32`s `10.1.50.50`–`.54`; blender `wg0 = 10.99.0.3`, serving `/32`s `10.1.51.20/.23/.24/.25/.26/.30`. The `10.1.50.x` / `10.1.51.x` addresses exist **only inside the tunnels** — they are not host IPs.
- **The master (pump-master, `10.55.2.20`, CMD)** has **no local `wg0`**; it reaches the field tunnel addresses by routing to the WireGuard server on OPNsense.
- **Docker bridges:** pumps `br-…=172.18.0.1/16`; blender `br-…=172.30.0.1/24` (inner suction/discharge) + `br-…=172.31.0.1/24`; `docker0` down on all.
- **Detection:** the passive OT Modbus IDS (`ids.py`, `ot-modbus-ids.service` on pumps) decodes FC06/FC16 writes to `:502` and fires Wazuh rules 100601 (safety-limit write, T0836) / 100602 (contested register, T0831). OT detection is read-only — never auto-block.

---

_Depth complete: backbone + per-VM wiring + OT/container internals now cover the lab end to end for Mimir. The legacy-term flags in the header are sanitize-sweep items, not corpus content._
