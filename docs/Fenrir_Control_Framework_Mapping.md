# Fenrir Lab — Control-Framework Mapping
_Date: 2026-12-19 · updated 2026-12-20. Maps the lab's architecture and controls to the OT standards a reviewer expects: ISA/IEC 62443, NIST SP 800-82r3, and NIST CSF 2.0. Includes an honest gap assessment. Internal governance doc._

## 1. Purpose
This is the formal home for "which standard says this, and where it is met." It is the OT lingua franca — naming the frameworks and showing the evidence is how the lab proves it was built to a recognized bar, not by feel.

In general terms: **IEC 62443** frames an OT network as zones and conduits with a target security level per zone; **NIST SP 800-82r3** is the OT security guide that tailors the general NIST controls for control systems; **NIST CSF 2.0** is the function-level frame (Govern, Identify, Protect, Detect, Respond, Recover). This doc maps Fenrir to all three.

## 2. ISA/IEC 62443 — zones, conduits, security levels
In this system, each network zone is a 62443 zone (a trust boundary), and each firewall between them is a conduit. OPNsense is the conduit for ENT/DMZ/OT; OT-R1 is the conduit between CMD and FLEET.

| 62443 zone (Fenrir) | Trust role | Conduit in / out | Target SL |
|---|---|---|---|
| ENT (enterprise) | Lowest-trust internal; attacker start | OPNsense | SL 1 |
| DMZ | Guarded broker (proxy, mail, logs, SIEM) | OPNsense; no inbound to internal | SL 2 |
| CMD (VLAN 55) | Supervisory — SCADA, fleet controller | OPNsense (north) + OT-R1 (CMD↔FLEET) | SL 2–3 |
| FLEET (VLAN 11) | Field — PLCs, process | OT-R1; Modbus only inside WireGuard | SL 2–3 |
| OOB management | Out-of-band admin + monitoring | Separate host-only plane, off CML | SL 2 |

**Conduit controls met:** default-deny between every zone; CMD↔FLEET blocked by OT-R1 ACLs (`CMD-IN`, `FLEET-IN`) with the only control path being Modbus inside the encrypted tunnel; the management plane kept off the data path so a VLAN mistake can't sever it.

The seven 62443 Foundational Requirements, briefly: identification & authentication (per-person logins, SSH keys), use control (group-based rights, scoped SSH), system integrity (hardening baseline, file-integrity via Wazuh), data confidentiality (WireGuard on the fleet wire), restricted data flow (zones + conduits), timely response to events (SIEM + IDS + IR plan), resource availability (DR + rate-limit/synproxy).

## 3. NIST SP 800-82r3 — OT overlay
800-82r3 tailors the NIST SP 800-53 control families for OT. The families most load-bearing here, and where Fenrir meets them:

| Family | Fenrir evidence |
|---|---|
| Access Control (AC) | OOB-only SSH; group rights; ENT→OT backstop; `Fenrir_Access_Control_Identity.md` |
| Audit & Accountability (AU) | Central logs on srv; Wazuh correlation; per-name command logging; `Fenrir_Logging_Monitoring_Policy.md` |
| Config Management (CM) | Ansible baseline + Git source of truth; `Fenrir_Change_Management.md`, `Fenrir_Hardening_Baseline.md` |
| Contingency Planning (CP) | Off-host DR backups, restore tested; `Fenrir_Backup_Recovery_Plan.md`, `Fenrir_Contingency_SPOF.md` |
| Incident Response (IR) | `Fenrir_IR_Plan.md` with per-scenario playbooks |
| Risk Assessment (RA) | `Fenrir_Threat_Model.md`, `Fenrir_Vulnerability_Management.md` |
| System & Comms Protection (SC) | Segmentation, default-deny, WireGuard, CBOM; `Fenrir_CBOM.md`, `Fenrir_Key_Management.md` |
| System & Info Integrity (SI) | Suricata IDS, OT Modbus write-monitor, Wazuh FIM |

800-82r3 (Sep 2023) is the current final. **r4** is a public draft (ipd, Sep 21 2026; comments to Nov 30 2026) that reorganizes around CSF 2.0 and the NIST RMF and, notably, **adds zero-trust architecture guidance drawn at Purdue Level 3 and above** (L1/L2 controllers and operator panels often can't participate), with expanded emphasis on **asset discovery, continuous network monitoring/detection, and protecting system-management traffic**. Fenrir already embodies these — the OOB management plane (protected management traffic), Netdisco/LibreNMS (asset discovery), Wazuh + the Modbus IDS (continuous detection), and **FreeIPA identity scoped to ENT/DMZ with OT excluded**, which is precisely r4's “zero trust at L3+, not the controllers” line. Tracked for finalization; no mapping change is needed until it lands, but the architecture already aligns.

## 4. NIST CSF 2.0 — function alignment
| Function | Fenrir evidence |
|---|---|
| **Govern** | This program set — SSP, data classification, policies, sanitize/clean-room gate |
| **Identify** | Asset inventory, IP map, per-VM wiring, threat model |
| **Protect** | Segmentation, default-deny, hardening, OOB SSH, crypto (CBOM/keys), least privilege |
| **Detect** | Suricata IDS, OT Modbus monitor, Wazuh rules (incl. custom 100501/100504/100601) |
| **Respond** | IR plan + Heimdall/Huginn advise-only; firewall-block / account-lock playbooks |
| **Recover** | DR backups + restore runbook; Ansible re-provision |

## 4a. AI governance frameworks — the agentic-AI layer
The AI stack (advise-only, read-only to OT, behind the safe-word HITL gate) is mapped to the AI-specific frameworks a reviewer now expects. The formal home is `Fenrir_AI_Risk_Assessment.md`; the model/SDK/key value chain is `Fenrir_AIBOM.md`.

| Framework | Role | Fenrir evidence |
|---|---|---|
| **NIST AI RMF (AI 100-1)** | Govern / Map / Measure / Manage for AI systems | AI risk register (AI-1–AI-6); agents scoped advise-only; third-party risk (Govern 6 / Map 4 / Manage 3) via the AI-BOM + `Fenrir_External_Dependencies.md` |
| **NIST GenAI Profile (AI 600-1)** | the 12 GenAI risk categories + ~400 actions | applicable risks (confabulation, data leakage, prompt injection, information integrity) tracked in the AI Risk Assessment; non-applicable ones marked N/A with rationale |
| **ISO/IEC 42001:2023 (AIMS)** | AI management system — §6.1.2 AI risk assessment, §6.1.4 AI impact assessment, Annex A controls | the AI Risk Assessment satisfies §6.1.2 / §6.1.4; the agent-use policy + HITL gate align to Annex A objectives |
| **OWASP Agentic Top 10 (ASI) + MITRE ATLAS** | agentic-AI threat taxonomy | agentic attack paths mapped in `Fenrir_Threat_Model.md` §4a (ASI01 / ASI02 / ASI05, multi-agent, value chain) |

## 5. Gap assessment (honest)
- **✓ Detection catalog:** Wazuh rules map to MITRE ATT&CK for ICS (T0836, T0831, T1562.001 in use); the formal rule→technique catalog now exists (`Fenrir_Detection_Catalog.md`).
- **✓ Risk register:** now a standing register with ratings (`Fenrir_Risk_Register.md`), beyond the threat-model capture.
- **✓ AI governance:** the agentic-AI layer is mapped to NIST AI RMF, the GenAI Profile, OWASP Agentic (ASI) and ISO/IEC 42001 in `Fenrir_AI_Risk_Assessment.md`, with a model/SDK/key value chain in `Fenrir_AIBOM.md`.
- **Partial — asset rigor:** criticality ratings now added to `Fenrir_Asset_Inventory.md`; firmware versions + MACs remain open (live data, pending a VMs-up capture via Netdisco). _(In progress.)_
- **In progress — central identity:** FreeIPA (identity + Kerberos SSO + authoritative DNS + Dogtag CA) is now an active Phase-2 build, scoped to ENT/DMZ with OT excluded by design (`Fenrir_Identity_Services_Design.md`). Until it lands, rights are kept consistent by Ansible across hosts.
- **Simulation limits:** real SL verification (62443-4-2 component testing) isn't possible on simulated PLCs; the mapping is architectural, not certified.

## 6. Maintenance
Reviewed when the architecture changes or a control is added, and before the public release. The decks carry a short version of this (NIST 800-82r3 + IEC 62443 named on the architecture slides). Indexed by `Fenrir_System_Security_Plan.md`.
