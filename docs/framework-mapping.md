# Fenrir — Framework Mapping

How the Fenrir range maps to the frameworks OT security is actually assessed against: the
**Purdue model**, **IEC 62443** zones and conduits, and **MITRE ATT&CK** (both the ICS and
Enterprise matrices). This is the language OT reports are written in — the point of the lab is to
think in it.

---

## 1. Purdue model

| Purdue level | Fenrir element |
|---|---|
| **Level 0** — field I/O (sensors, actuators) | Simulated ECU/sensors and VFDs/valves inside the pump and blender containers |
| **Level 1** — basic control (PLCs/controllers) | The `crio.py` pump controllers and the blender controller — read the field bus, run the control + safety logic |
| **Level 2** — supervisory (SCADA/HMI) | `pump-master` (fleet control/FPCM, pump HMIs) and `frac-master` (SCADA + historian, blender screen) |
| **Level 3** — site operations | The historian role on `frac-master`; central OT logging |
| **Level 3.5** — the IDMZ | The `DMZ` zone: proxy, mail, time, SIEM — the only bridge between IT and OT |
| **Levels 4–5** — enterprise IT | The `ENT` zone: workstation, automation node, and the attacker |

The design enforces the Purdue principle that matters most: **traffic from IT reaches the control
room only by passing up through the DMZ and the firewall** — no direct Enterprise→Control path.

## 2. IEC 62443 — zones and conduits

**Zones** (grouped by security requirement):
- *Enterprise zone* (`ENT`) — standard IT.
- *DMZ zone* (`DMZ`) — brokered services; no protocol passes straight through IT↔OT.
- *Control zone* (`CMD`) — supervisory control; higher security requirement.
- *Plant/cell zone* (`PLANT`) — the equipment; highest safety sensitivity.

**Conduits** (the controlled paths between zones):
- Enterprise ↔ DMZ — through OPNsense, specific services only.
- DMZ ↔ Control — through OPNsense; the only IT-side reach into the control room.
- Control ↔ Plant — through the OT router with ACLs, over **WireGuard** (an
  encrypted/authenticated conduit — the thing that defeats an on-path attacker).
- Management conduit — out-of-band, isolated from the OT switches.

This is a direct implementation of 62443's *zones-and-conduits* model, including the principle
that a conduit should be **encrypted and authenticated** where the data matters — which the lab
then demonstrates by showing an on-path attack failing against the WireGuard link.

## 3. MITRE ATT&CK — drills mapped to technique IDs

Each attack/defense drill is mapped to both matrices (OT intrusions begin in IT and pivot down,
so both apply).

| Drill | Enterprise ATT&CK | ICS ATT&CK | Blue-side detection |
|---|---|---|---|
| **SQL injection** (web target) | T1190 Exploit Public-Facing Application; T1078 Valid Accounts (auth bypass → session) | T0819 Exploit Public-Facing Application | Web-access-log pipeline → Wazuh rule 31103 (after building the log source the SIEM was missing) |
| **Denial of service** (SYN flood) | T1498 Network DoS (T1498.001 Direct Network Flood); T1499 Endpoint DoS | T0814 Denial of Service | Firewall state-table / connection-rate (allowed-port flood → no block event; the finding is that deny-event-only detection is blind to it) |

**Planned drills and where they'll map:**
| Drill | ICS ATT&CK (planned) |
|---|---|
| ARP / adversary-in-the-middle on a plant link | T0830 Adversary-in-the-Middle |
| Modbus setpoint rewrite in flight | T0836 Modify Parameter; T0831 Manipulation of Control |
| Modbus flood against a pump | T0814 Denial of Service; T0806 Brute Force I/O |
| Phishing → foothold → pivot to OT | T0865 Spearphishing Attachment (initial access) → lateral movement |

## Why this matters
OT security is risk-management first. Mapping a home lab to Purdue, 62443, and ATT&CK is what
turns "I built a lab" into "I can reason about an industrial environment the way the standards
and the threat models do" — which is the actual job.
