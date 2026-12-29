# Fenrir Lab — System Security Plan (SSP)
_Date: 2026-12-20. The umbrella document: it describes the system, its boundary, its categorization, and indexes every supporting program/policy. Internal governance doc._

## 1. Purpose & scope
This SSP is the single top-level reference for how the Fenrir lab is secured. It describes the system and its boundary, assigns a security categorization, names responsibilities, and indexes the supporting programs (classification, cryptography, access, logging, vulnerability, hardening, IR, risk, DR, threat model). It is the "program of record" a reviewer reads first.

## 2. System description & authorization boundary
Fenrir is a self-contained hydraulic-fracturing **OT cyber-range** built to practice and demonstrate OT/ICS and network security. The boundary is the lab environment and everything inside it:
- **Zones:** ENT (enterprise), DMZ, CMD (supervisory, VLAN 55), FLEET (field/OT, VLAN 11), plus an out-of-band (OOB) management plane.
- **Control path:** supervisory HMI/master → Modbus/TCP → field PLCs (pumps, blender) → simulated process (J1939/CAN internals on the pumps).
- **Security & ops stack:** OPNsense firewall; Wazuh SIEM (`siem`); LibreNMS/Netdisco monitoring (the OOB monitor); the AI stack on `srv2` (Mimir RAG, fenrir-mcp, Huginn triage) — advise-only, read-only to OT; Ansible config management; Git source of truth.
External dependencies (Anthropic API, Google Drive via a service account, GitHub, package registries, NTP) are documented separately and sit outside the boundary.

## 3. Security categorization (illustrative, FIPS-199 style)
Fenrir is a simulation, but it is categorized as if it were the real system it models, because that is the lesson. It spans two worlds with **opposite** priorities, so it is categorized in two parts — and the split is itself a core OT lesson: applying an enterprise CIA ranking to an OT system is a classic and dangerous mistake.

### 3.1 OT zones (CMD / FLEET) — availability-first
Per **NIST SP 800-82r3** and **ISA/IEC 62443**, OT inverts the enterprise CIA triad. The order of concern is **Availability → Integrity → Confidentiality**, because the overriding goals are safety and keeping the physical process under control.
- **Availability — High:** loss of the control or monitoring path can force an unsafe state or an uncontrolled shutdown. In a real frac operation, downtime is a safety and financial event, so availability is paramount.
- **Integrity — High:** an unauthorized change to a setpoint or control logic is the catastrophic hazard (the overpressure case). Availability and integrity are effectively co-critical in this system; where the two are ranked, availability leads, per OT doctrine.
- **Confidentiality — Low/Moderate:** operational telemetry matters least. Losing control of the physical process is far worse than disclosing it.

### 3.2 Enterprise zone (ENT) + DMZ — confidentiality-first
The enterprise side follows the classic IT ordering **Confidentiality → Integrity → Availability**.
- **Confidentiality — Moderate/High:** topology, control-logic documentation, credentials, and clean-room/employer material must not leak — and ENT is where that information and the people handling it live.
- **Integrity — Moderate:** tampering with enterprise hosts or tooling (Ansible, the repo, the SIEM pipeline) undermines trust in everything built on top of them.
- **Availability — Moderate:** an ENT or DMZ outage is disruptive but is not, by itself, a safety event.

### 3.3 Why the split matters
The two rankings are not academic. The most likely path to the OT process is **through ENT** — phishing or credential theft on the enterprise side, then lateral movement to the DMZ and down to OT. So the enterprise side's confidentiality and integrity are the first line of defense protecting OT **availability**, and the DMZ is the enforced chokepoint between them. (See `Fenrir_Threat_Model.md`.)

## 4. Roles & responsibilities
- **Owner/operator:** a single operator — performs all changes, holds all credentials.
- **AI agents (Loki/Heimdall/Mimir/Huginn):** advise-only, human-in-the-loop, never write to OT control.
- **Assistant:** an AI assistant supports design and review; never operates the live lab or handles key material.

## 5. Control baseline — index of supporting programs
| Area | Document |
|---|---|
| Data handling | `Fenrir_Data_Classification.md` |
| Cryptography | `Fenrir_CBOM.md` + `Fenrir_Key_Management.md` |
| Access & identity | `Fenrir_Access_Control_Identity.md` |
| Logging & monitoring | `Fenrir_Logging_Monitoring_Policy.md` |
| Vulnerability mgmt | `Fenrir_Vulnerability_Management.md` |
| Secure config | `Fenrir_Hardening_Baseline.md` |
| Clean-room / sanitize | `Fenrir_Cleanroom_Sanitize_Policy.md` + `Fenrir_Sanitize_Prep_Checklist.md` |
| Incident response | `Fenrir_IR_Plan.md` |
| Risk | `Fenrir_Risk_Register.md` + `Fenrir_Detection_Catalog.md` |
| Threat model | `Fenrir_Threat_Model.md` |
| AI governance | `Fenrir_AI_Risk_Assessment.md` + `Fenrir_AIBOM.md` |
| Resilience | `Fenrir_Backup_Recovery_Plan.md` + `Fenrir_Contingency_SPOF.md` |
| Release control | `Fenrir_Sanitize_Prep_Checklist.md` |
| Architecture ref | `Fenrir_Purdue_Overlay.md`, `Fenrir_IP_Map.md`, `Fenrir_Per_VM_Wiring.md` |

## 6. Control-framework alignment
Mapped against **NIST SP 800-82r3** and **ISA/IEC 62443** (zones & conduits, security levels), with **NIST CSF 2.0** as the function-level frame. The formal gap assessment lives in `Fenrir_Control_Framework_Mapping.md`. The AI layer is additionally governed under **NIST AI RMF (AI 100-1)**, the **NIST GenAI Profile (AI 600-1)**, **ISO/IEC 42001:2023 (AIMS — §6.1.2 / §6.1.4)** and the **OWASP Agentic Top 10** — the AI management-system alignment and the AI risk/impact assessment live in `Fenrir_AI_Risk_Assessment.md`, with the AI value chain in `Fenrir_AIBOM.md`.

## 7. Maintenance
Reviewed at each major lab change (per the lab-change gate) and before the public release. This SSP is updated whenever a supporting program is added or materially changed.