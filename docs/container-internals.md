# Inside a pump: a container that behaves like a PLC

Each of the five simulated frac pumps is a container built to behave like a real cRIO-based
controller. It isn't a static "return a fake pressure value" stub — it's a small control system
with the same shape as the real thing: field I/O in, control logic in the middle, a fieldbus out.

*Clean-room model. Register addresses and PGNs below are the simulation's own design, not vendor
data.*

## The three layers

```
 ┌─ pump container (×5) ──────────────────────────────┐
 │  FIELD BUS · vcan0 (virtual CAN)                    │
 │    ecu.py — simulates the engine + sensors,         │
 │    broadcasting real J1939 messages (PGNs)          │
 │                   ▲ CAN                              │
 │  CONTROLLER · crio.py  (the PLC brain)              │
 │    reads the CAN bus every cycle                    │
 │    runs the control logic — closed-loop pressure    │
 │      protection + the equipment heartbeat           │
 │    maps values to Modbus; writes commands to CAN    │
 │                   ▼ Modbus                           │
 │  MODBUS/TCP · what the SCADA sees (port 502)        │
 └────────────────────────────────────────────────────┘
          ▲ polled by Pump Master (fleet controller)
```

## Inside: J1939 on the CAN bus
`ecu.py` publishes engine and sensor data as J1939 messages on a virtual CAN interface (`vcan0`):

| PGN | Message | Carries |
|---|---|---|
| 61444 | EEC1 | engine rpm |
| 65262 | ET1 | coolant temperature |
| 65263 | EFL/P1 | oil pressure |
| 65280* | pump data | discharge / suction psi, gear, kickout |
| 61184* | command | rate, run/stop, e-stop (controller → ECU) |

\* proprietary PGNs — modeled, not real vendor data.

## Outside: the Modbus/TCP register map
`crio.py` exposes the state the SCADA reads and the setpoints it writes:

| Register | Tag | R/W |
|---|---|---|
| 40001 | rpm | R |
| 40002 | discharge_psi | R |
| 40003 | suction_psi | R |
| 40004 | coolant | R |
| 40005 | oil_psi | R |
| 40006 | gear | R |
| 40007 | status / kickout | R |
| 40008 | heartbeat | R |
| 40020 | rate_setpoint | W |
| 40021 | run_stop | W |
| 40022 | psi_limit | W |
| 40023 | e_stop | W |

## Why model it this deep
The security-relevant behavior of an OT device lives in exactly these details: it speaks a field
bus internally and an industrial protocol externally, and it enforces safety **locally** — a
pressure kickout and a heartbeat — so that if the link to the supervisor drops, it fails safe
instead of running blind. You can't meaningfully attack or defend Modbus, or reason about what an
on-path attacker could change, without a target that actually behaves this way.
