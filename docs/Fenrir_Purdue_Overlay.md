# Fenrir Lab — Purdue Model Overlay
_Date: 2026-12-18. Authoritative zone↔Purdue-level mapping. The overlay goes on the Network Diagram deck +
living map at the deck-polish pass; this doc is the reference it draws from._

## 1. General — the Purdue model
The Purdue Enterprise Reference Architecture (ISA-95, and the segmentation basis for ISA/IEC 62443)
divides an industrial system into levels, from the business network down to the physical process:
- **L5/L4 — Enterprise / Business:** corporate IT, email, business systems.
- **L3.5 — DMZ (IDMZ):** the controlled boundary between IT and OT; no direct L4↔L3 traffic.
- **L3 — Operations / Site:** supervisory control, historians, engineering workstations.
- **L2 — Supervisory:** HMIs, SCADA, local supervisory control.
- **L1 — Control:** PLCs / controllers executing the logic.
- **L0 — Field / Process:** sensors and actuators — the physical process itself.
The model is the OT lingua franca; segmenting by level (with controlled **conduits** between zones) is the
core defense-in-depth pattern 62443 formalizes.

## 2. Fenrir zones mapped to Purdue
| Purdue level | Fenrir zone | Representative hosts / elements |
|---|---|---|
| **L4 / L5 — Enterprise** | **ENT** | Enterprise workstation + business/enterprise services, web proxy |
| **L3.5 — DMZ** | **DMZ** | `srv` (web/mail); the IT↔OT boundary enforced at the firewall |
| **L3 / L2 — Operations & Supervisory** | **CMD** (VLAN 55) | Pump master (fleet HMI / C2), frac master; the SIEM + AI stack (`srv2`) sit security-adjacent at this layer |
| **L1 / L0 — Control & Field** | **FLEET** (VLAN 11) | The pump PLCs and the blender — the field nodes running the Modbus/CAN control logic and the simulated process |

## 3. Conduits (the controlled boundaries between zones)
- **OPNsense firewall** — the primary conduit enforcer between ENT, DMZ, CMD, and FLEET (zone rules).
- **OT-R1 ACLs + OT-SW1** — the in-fabric segmentation at the OT edge (CMD↔FLEET lateral control).
- **WireGuard pumplink tunnel** — the encrypted conduit out to the field nodes.
- **OOB monitoring plane** — a one-way SNMP/ICMP management path into the zones (read-only), kept separate
  from the operational conduits.

## 4. Tie-in
- Reference **NIST SP 800-82r3** and **ISA/IEC 62443** (zones & conduits, security levels) alongside this
  overlay on the architecture slides.
- Pairs with the control-framework mapping item (formal 62443 / 800-82r3 gap assessment).
- Deck action (polish pass, Rule 9): add the L0–L5 labels to the Network Diagram and the living map.
