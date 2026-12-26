# OT Protocols — CAN bus & J1939 (real-world + in Fenrir)

_Corpus/background doc for Mimir and Huginn. House style: how the protocol works in the real world, then how it's used in Fenrir, then why it matters for detection. The goal is depth — so triage reasoning rests on how the protocol actually behaves, not just lab specifics. Companion to `Fenrir_Protocol_Modbus.md`, `Fenrir_Protocol_OPCUA.md`, and `Fenrir_OT_Container_Internals.md` (the register/PGN ground truth)._

---

## 1. What CAN is (real world)

**CAN (Controller Area Network)** is a robust multi-master serial bus from **Bosch, mid-1980s** (CAN 2.0 published 1991, standardized as **ISO 11898**). It was built for vehicles and engines — exactly the world a frac pump's diesel power end lives in — and prizes reliability and determinism over throughput.

**Physical layer.** A single **differential twisted pair, CAN-H / CAN-L**, terminated 120 Ω at each end. Bits are **dominant (logic 0)** or **recessive (logic 1)**: if any node drives dominant, the bus is dominant. Common rates are **250 kbps** (the J1939 default) and **500 kbps**; higher rate trades off maximum bus length.

**Message-based, not address-based.** CAN frames carry an **identifier**, not a source/destination address. Every node hears every frame and decides by ID filter whether it cares. The bus is **broadcast by nature** — there is no point-to-point.

**Arbitration — the clever part.** Several nodes may begin transmitting at once. Arbitration is **bitwise and non-destructive**: each node monitors the bus as it sends, and a node that transmits a recessive bit but reads back dominant has lost arbitration and backs off — **without any data being corrupted or any retransmission needed**. The frame with the **numerically lowest identifier wins** and continues uninterrupted. So on CAN, **lower ID = higher priority.**

**Frame format.** Start-of-frame, an **11-bit (CAN 2.0A)** or **29-bit (2.0B "extended")** identifier, control/DLC, **0–8 data bytes**, CRC, ACK slot, end-of-frame. Error handling is built in: error frames, transmit/receive error counters, and a node that keeps faulting demotes itself error-active → error-passive → **bus-off**.

**The security reality — there is none built in.** Like Modbus, CAN has **no authentication, no authorization, and no encryption**. Any node on the bus can transmit any identifier, and every listening node will act on it; a node is trivially impersonated by sending its IDs; and flooding the bus with a dominant low-ID frame **jams it (DoS)** by always winning arbitration. This is the foundation of vehicle/ECU hacking. As with Modbus, security is done **around** CAN (physical access control, segmentation gateways, bus monitoring), never **in** it.

### J1939 — the heavy-equipment layer on top

**SAE J1939** is the higher-layer protocol riding on CAN for heavy-duty diesel equipment — trucks, gensets, and the **frac pump power end**. It uses the **29-bit extended identifier** at **250 kbps** (J1939-11) or 500 kbps (J1939-14).

- The 29-bit ID encodes **priority + PGN (Parameter Group Number) + source address**. **PDU1** is destination-specific, **PDU2** is broadcast.
- Each PGN's payload is a defined set of **SPNs (Suspect Parameter Numbers)** — the individual signals, each with fixed scaling and engineering units. A **Transport Protocol (TP)** handles messages longer than 8 bytes.
- **Source address is just a byte** — the ECM is typically address **0**, a transmission TCM address **3** — and nothing authenticates it.
- Standard PGNs that matter here: **`EEC1`** (Electronic Engine Controller 1 — engine speed, SPN 190), **`ET1`** (Engine Temperature 1 — coolant temp, SPN 110), **`EFLP1`** (Engine Fluid Level/Pressure 1 — engine oil pressure, SPN 100). On the transmission side: **`ETC1`** (output-shaft speed, SPN 191), **`ETC2`** (selected/current gear, SPN 524/523), and a transmission-oil-temp parameter (SPN 177).

## 2. CAN / J1939 in Fenrir

The pump is modeled in **two layers** — and `plc.py` is the bridge between them:

> **ECU / sensors (CAN, J1939)  ↔  `plc.py` (the PLC)  ↔  pump-master (Modbus/TCP)**

- **Up:** the PLC reads the ECU's sensor **PGNs off CAN** and maps them into the Modbus **input** registers the master polls (`IR_ENGINE_RPM`, `IR_ENGINE_COOLANT_T`, `IR_ENGINE_OIL_PRESS`, etc.).
- **Down:** the PLC turns the master's **holding**-register setpoints into **CAN command frames** to the ECU each tick.

**PGNs consumed today:** `EEC1` (engine rpm), `ET1` (coolant temp), `EFLP1` (oil psi), plus a **lab-defined `PUMPDATA`** group (rate_bpm, discharge_psi, suction_psi) that stands in for the pump-end instrumentation. Each tick the PLC emits a **`pumpcmd`** frame (run, rate cmd, gear, estop) to the ECU.

**Fail-safe behavior.** A **`can_timeout` of 1.5 s** governs the ECU link: if J1939 frames stop arriving, the PLC raises a **`SENSOR_LOSS`** fault and fails safe — mirroring how a real controller reacts to loss of the engine bus.

**Where protection lives.** In the **PLC, not the ECU** — closed-loop pressure protection, the master-heartbeat watchdog, and the pump state machine all run in `plc.py`. The ECU model just reports telemetry and actuates commands. (Full register/state detail: `Fenrir_OT_Container_Internals.md` §2.)

**Planned — the TCM node (ToDo).** A **transmission control module as a second J1939 node** joins the ECM, broadcasting **gear / output-shaft-speed / trans-oil-temp** PGNs (`ETC1`/`ETC2` + trans-oil-temp) so the modeled bus mirrors a real **ECM + TCM → PLC** J1939 segment. Today gear is commanded via Modbus `HR_GEAR_CMD`; the TCM node adds the J1939 **reporting** side. Tracked as its own reviewable change.

**Scope note.** CAN/J1939 here is a **logical model inside the pump container** — software PGNs and frames exchanged between the ECU model and `plc.py` — not a physical CAN bus on copper. That's consistent with the containerized FLEET, and it's the honest framing to use in the showcase.

## 3. Why it matters for detection

- **It sits below the monitored wire.** CAN/J1939 is internal to the pump node, *beneath* the Modbus/TCP northbound. The passive **OT Modbus IDS** (`ids.py`, FC06/FC16 writes to `:502`, Wazuh rules 100601/100602) therefore **does not see CAN traffic at all**. The network-detectable surface today is the Modbus layer.
- **The lesson it teaches.** A compromise at the **ECU/CAN layer** — spoofing `EEC1`/`ET1`/`EFLP1` values, or injecting `pumpcmd`-style frames — would be **invisible to network Modbus monitoring**. It surfaces only as **implausible telemetry** or state the PLC can't reconcile, which is exactly why the PLC's **plausibility and watchdog logic** (`can_timeout` → SENSOR_LOSS, sensor-range checks) is the detection of last resort at that layer.
- **Real-world parallel.** Vehicle and heavy-equipment attacks — frame injection, PGN spoofing, bus DoS by dominant low-ID flooding — have **no network-IDS analog** unless the CAN bus itself is tapped (the J1939 equivalent of a Modbus tap). A future **passive CAN/J1939 monitor** (bus tap → anomaly on PGN rate / source address / value range) would be the matching detection. _(Forward idea — not built.)_
- **Triage-relevant facts.** J1939 carries **no authentication**, and its **source address is a spoofable byte**, so a value arriving in `EEC1`/`ET1`/`EFLP1` proves nothing about its origin. Loss of ECU frames (`SENSOR_LOSS`) can be a genuine fault **or** a bus DoS — the two look alike at the PLC. Same OT rule as everywhere else: **verify, notify a human, never auto-act.**

---

_Protocol set for the corpus: Modbus (fieldbus northbound), OPC-UA (modern/northbound, secured), CAN/J1939 (the ECU layer beneath the PLC). Together they let Mimir/Huginn reason about the full stack from engine bus to SCADA._
