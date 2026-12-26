# OT Protocols — Modbus (real-world + in Fenrir)

_Corpus/background doc for Mimir and Huginn. House style: how Modbus works in the real world, then how it's used in Fenrir, then why it matters for detection. The goal is depth — so triage reasoning rests on how the protocol actually behaves, not just lab specifics._

---

## 1. What Modbus is (real world)

Modbus is an industrial communication protocol from **1979 (Modicon)** — one of the oldest and still the most widely deployed in OT. It is deliberately simple: a **request/response** protocol between a **master** (client — a PLC, SCADA, or HMI that initiates) and one or more **slaves** (servers — field devices that only respond). A slave never speaks unless asked.

**The data model** is four tables of numbered addresses:
- **Coils** — single read/write bits (outputs), e.g. a relay on/off. Function codes FC01 (read), FC05 (write one), FC15 (write many).
- **Discrete inputs** — single read-only bits (e.g. a limit switch). FC02.
- **Input registers** — 16-bit read-only words (sensor readings). FC04.
- **Holding registers** — 16-bit read/write words (setpoints, commands). FC03 (read), **FC06 (write one)**, **FC16 (write many)**.

Registers are **16-bit, big-endian**; a 32-bit value spans two registers. Each slave has a **unit ID** (1–247).

**Two transports, same data model:**
- **Modbus RTU** — serial (RS-485/RS-232), compact binary frames with a CRC. The classic field wiring.
- **Modbus TCP** — the same PDU wrapped in an **MBAP header** (transaction / protocol / length / unit id) over **TCP port 502**. This is Modbus on an IP network.

**The security reality — there is none built in.** Modbus has **no authentication, no authorization, and no encryption**. Any host that can reach port 502 can read every register and write any holding register or coil. There is no concept of "who" is writing. This isn't a bug to patch — it's the 1979 design, and it's why Modbus security is done *around* the protocol (segmentation, read-only taps, monitoring), not *in* it.

## 2. Modbus in Fenrir

The frac equipment speaks **Modbus/TCP on port 502**, one server per unit:
- **Pumps host** — five pump PLCs (`plc.py`), units 50–54, at tunnel IPs `10.1.50.50`–`.54:502`. Holding registers carry the setpoints the master writes (`HR_RUN_CMD`, `HR_RATE_SP`, **`HR_PRESS_LIMIT`**, `HR_GEAR_CMD`, `HR_ESTOP`, `HR_MASTER_HEARTBEAT`); input registers carry telemetry (state, RPM, pressures, faults). Full map: `Fenrir_OT_Container_Internals.md`.
- **Blender host** — the brain plus VFD/skid units (`frac_device.py`), each a Modbus server (suction, discharge, boost, chem, hydration, blender master, sensors).
- **Pump Master** (`10.55.2.20`, CMD) is the **master** — it initiates the FC06/FC16 writes that command the fleet, reaching the field over WireGuard.

Because Modbus is unauthenticated, the lab's whole OT-attack lesson lives here: anyone who reaches a unit on :502 can write its setpoints, and the device can't tell a legitimate master from an attacker. The blender code makes the point explicit — the brain re-asserts its command each tick in AUTO, so an attacker's **MANUAL** write to a device the brain isn't driving *sticks*, while an AUTO write gets fought back next cycle.

## 3. Why it matters for detection (Huginn / the IDS)

Since Modbus can't be authenticated, it is **watched** instead. The passive **OT Modbus IDS** (`ids.py` on pumps) sniffs the wire and decodes the **write** function codes — **FC06 (write single)** and **FC16 (write multiple)** — to holding registers on :502. It doesn't block (OT detection is read-only); it raises Wazuh alerts:
- **Rule 100601** — a write to the safety-limit register (`HR_PRESS_LIMIT`, reg 3): "SAFETY-LIMIT WRITE" (MITRE T0836, *Modify Parameter*).
- **Rule 100602** — oscillation/contention on a setpoint register (`RATE_SP`, reg 2): "CONTESTED REGISTER" (T0831, *Manipulation of Control*) — two writers racing the same register.

For triage, the key facts a note should rest on: Modbus writes carry **no source identity** beyond the IP (and even that can be spoofed), so a source IP matching the Pump Master doesn't prove the Pump Master did it; the danger register is `HR_PRESS_LIMIT` because the pump's own pressure protection keys off it (raising the limit raises the trip threshold); and no control action is ever recommended from detection — verify and notify a human.

## 4. OPC-UA — and how it relates to Modbus

**What OPC-UA is (real world).** OPC-UA (Open Platform Communications **Unified Architecture**, IEC 62541) is the modern, vendor-neutral OT/IT communication standard — the successor to classic Windows-only OPC. Where Modbus is a flat list of numbered 16-bit registers with no context, OPC-UA exposes a **browsable, object-oriented address space**: every value is a named *node* carrying its data type, engineering units, timestamp, quality, and relationships to other nodes. It is platform-independent and runs as **`opc.tcp://` binary on TCP 4840** (or over HTTPS). It supports both request/response **and subscriptions** (the server pushes changes to the client), plus pub/sub.

**The security difference is the whole point.** Modbus (1979) has *no* authentication, authorization, or encryption. OPC-UA was designed security-first: **X.509 certificates**, user authentication, message **signing and encryption**, and named *SecurityPolicies*. In practice the most common real-world weakness is a server left on **`SecurityPolicy: None` + Anonymous** access — effectively Modbus-grade exposure on a protocol that didn't have to be. That misconfiguration is itself a high-value lab scenario.

**How the two interplay.** They live at different layers and usually coexist:
- **Modbus** is the low-level fieldbus — device ↔ PLC, raw numbers on the wire.
- **OPC-UA** is the **northbound / modern-device layer** — PLC/gateway ↔ SCADA, historian, MES, cloud. A gateway or PLC commonly **polls the underlying Modbus registers and republishes them as named, typed, secured OPC-UA nodes** (e.g. Modbus `IR 10` → `Blender.Telemetry.DT_201_PPA` with units "lb/gal" and quality). So OPC-UA often *wraps and contextualizes* Modbus: same physical value, but self-describing and (optionally) authenticated. Modern **electric/automated** frac equipment tends to expose OPC-UA directly, while legacy skids stay Modbus — so a real pad runs both.

**In Fenrir.** OPC-UA fits the **electric/automated side** (the blender + auxiliary equipment), alongside the existing Modbus. The vendor-neutral blender reference specs OPC-UA node IDs (`ns=2;s=Blender.Telemetry.*` / `.Control.*`) on `:4840` beside the Modbus map — the plan is to expose the blender's values both ways so the lab carries both protocols. *(Planned; see the blender vendor-neutral alignment item on the ToDo.)*

**Why it matters for detection.** OPC-UA traffic is on **:4840**, not :502, and looks nothing like Modbus on the wire. Triage-relevant signals: a session negotiated with **SecurityPolicy None** or **Anonymous** user token (should be certificate-authenticated), unexpected **Write** service calls to control nodes, and new/unknown client certificates. Unlike Modbus, OPC-UA *can* identify who connected — if security is actually turned on.
