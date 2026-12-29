# Fenrir Lab — Threat Model / Attack Trees
_Date: 2026-12-20. Internal governance doc. Connects what is defended to what is detected; the full rule→ATT&CK cross-map lives in `Fenrir_Detection_Catalog.md`._

## 1. General
A threat model names the assets worth protecting, the boundaries an attacker must cross, who the attackers are, and the paths they'd take — then checks each path against a detection. Fenrir uses **STRIDE** for the property lens (Spoofing, Tampering, Repudiation, Info-disclosure, DoS, Elevation), **MITRE ATT&CK** (enterprise) for the IT techniques, and **MITRE ATT&CK for ICS** for the OT techniques.

## 2. Assets, boundaries & the central insight
- **Crown-jewel asset:** OT process integrity/availability — unauthorized change to pump/blender setpoints or logic (the overpressure case), and keeping the process safely controllable. Then confidentiality of topology/clean-room data.
- **Enterprise assets:** the credentials, documentation, source-of-truth (the `fenrir-lab` repo, Ansible, the SIEM pipeline) and the people on the ENT side — because these are the **keys to everything downstream**.
- **Trust boundaries (conduits):** ENT↔DMZ↔CMD↔FLEET at OPNsense + the OT-edge ACLs; the WireGuard pumplink to the field; the OOB management plane.
- **Actors:** external attacker (reaching in via ENT/DMZ), malicious/compromised insider on CMD, and a rogue device on the field segment.

**The central insight (drives the whole model):** a *direct* attack on the OT process is **low-likelihood** — the field speaks Modbus on isolated WireGuard tunnels behind OPNsense and the OT-edge ACLs, with no direct internet path, and the real safeguard (the independent hardwired trip) is network-independent. The realistic kill chain is **indirect: compromise the enterprise first, then pivot.** Phish or exploit an ENT host → steal credentials → move laterally → reach the DMZ → use a DMZ foothold to reach CMD → issue Modbus writes to the field. **So most of the defensive weight belongs on the ENT side** (where the attack starts and where it's cheapest to stop), with the DMZ as the enforced chokepoint and OT detection + the hardwired trip as the last line. This mirrors the SSP's two-part categorization (ENT confidentiality-first; OT availability-first) — the ENT side protects OT availability.

## 3. Enterprise (ENT / DMZ) threats — the primary attack surface
The enterprise and DMZ hosts run **Linux** — Debian (srv2), Rocky/RHEL-family (srv, siem, pump-master), Fedora (ws) — plus the OPNsense (FreeBSD) edge. Threats to this layer, where an intrusion actually begins:

| # | Threat | Where | STRIDE / ATT&CK | Detection / control |
|---|---|---|---|---|
| E1 | **Web-app exploit** — SQLi / injection on the well-portal (`srv:8000`), the internet-facing-style service | DMZ srv | Tampering/Elevation · *Exploit Public-Facing App* (T1190) | Wazuh web rules (SQLi rule 31103-class) + OPNsense/Suricata; portal synproxy + rate-limit |
| E2 | **Phishing + credential theft** → reuse | ENT users → any host | Spoofing · *Phishing* (T1566), *Valid Accounts* (T1078) | Wazuh auth rules; **MFA (pending)** removes the payoff; mail relay restriction |
| E3 | **SSH brute-force / exposed service** | ENT/DMZ hosts | *Brute Force* (T1110) | Wazuh auth rules; key-only SSH; non-mgmt-SSH rule 100504; host firewalls scoped to mgmt sources |
| E4 | **Local privilege escalation** — PwnKit/pkexec, GTFOBins sudo misconfig, SUID | any Linux host | Elevation · *Privilege Escalation* (T1068/T1548) | Wazuh rules (+ auditd PwnKit detector, pending); SCA/CIS hardening; least-privilege sudo |
| E5 | **Lateral movement** — foothold → credential reuse → next host | ENT→ENT, ENT→DMZ | *Lateral Movement* (T1021) | Wazuh correlation + the **OPNsense lateral-movement backstop** (ENT cross-zone SSH deny, rule 100504) |
| E6 | **Supply-chain / unmanaged change** — tampered package, config drift, a planted change in the repo/Ansible | srv2 (control node), the repo | Tampering · *Supply Chain* (T1195) | Git as source of truth + `ansible-playbook --check` idempotence (drift = `changed≠0`); no-secrets-in-git; FIM on `/etc` (planned) |
| E7 | **SIEM / monitoring blind-spot** — stop analysisd, silence a log source, kill an agent | siem, any agent | DoS/Defense-evasion · *Impair Defenses* (T1562) | the agent-watch rules 100501/100502, the SIEM-health alarm (monitor-watches-monitor), backup-freshness alarm |
| E8 | **MITM on a segment** — ARP spoof to eavesdrop/redirect | any L2 segment | Spoofing/Info-disclosure | arpwatch + static ARP (both-ends, pending) |
| E9 | **Credential/secret exposure** — a key, token, or secret in a repo, doc, or history | repo, docs | Info-disclosure | no-secrets-in-git `.gitignore`; the clean-room/sanitize gate; deploy keys over PATs; key inventory |

**Linux-specific hardening posture (the controls behind the above):** key-only SSH scoped to mgmt sources, least-privilege sudo, SELinux/firewalld on the RHEL-family + Fedora hosts, nftables on Debian/OT, patch posture (automated security patching on ENT, manual/maintenance-window on OT), avahi/LLMNR disabled on ws, high-ports closed (Drill 8). These are tracked in `Fenrir_Hardening_Baseline.md` and the hardening/cleanup runbook.

## 4. OT attack trees (the downstream target — reachable mainly *after* an ENT/DMZ compromise)
| Goal | Path | STRIDE / ATT&CK-ICS | Detection |
|---|---|---|---|
| Unsafe OT state | raise/defeat `HR_PRESS_LIMIT` over Modbus to allow overpressure | Tampering / *Modify Parameter* (T0836) | Modbus IDS (RAISED, source-aware, rule 100601) + the **independent hardwired trip** (the real safeguard) |
| Covert production impact | lower `HR_PRESS_LIMIT` (production choke) | Tampering | Modbus IDS (LOWERED, lower severity) |
| Fight the operator for control | flood-write a setpoint against the master | Tampering / DoS (T0831) | IDS contested-register (two-writer, rule 100602) |
| Foothold → spread (the pivot) | web exploit (SQLi) → credential reuse → lateral movement → DMZ → CMD | Elevation / *Lateral Movement* | Wazuh rules + OPNsense backstop (this is the **E1→E5 chain** reaching OT) |
| Operator compromise | phishing + credential reuse | Spoofing | Wazuh auth rules; MFA (pending) removes the payoff |
| Local priv-esc | PwnKit/GTFOBins on a host | Elevation | Wazuh rules (+ auditd PwnKit detector, pending) |
| Eavesdrop/redirect | ARP MITM on a segment | Spoofing / Info-disclosure | arpwatch + static ARP |
| Field intrusion | rogue WireGuard peer joins the tunnel | Spoofing | unexpected-peer/handshake detection (roadmap) |

The blender adds an interlock-bypass and sensor-spoofing branch (see the blender attack-path reference); that detection arrives with the blender vendor-neutral alignment (back-burner).

## 4a. Agentic-AI attack paths (the AI stack)
The AI layer — Loki (red agent), Heimdall (blue agent), Huginn (triage), Mimir (RAG corpus) — runs on srv2, **advise-only and read-only to OT**, behind an out-of-band **safe-word human-in-the-loop gate**. Its threats are modeled against the **OWASP Agentic Security Initiative (ASI) Top 10** and **MITRE ATLAS**; the full assessment is `Fenrir_AI_Risk_Assessment.md`, and the model/SDK/key value chain is inventoried in `Fenrir_AIBOM.md`.

| # | Threat | OWASP-Agentic (ASI) / ATLAS | Detection / control |
|---|---|---|---|
| AI-A1 | **Prompt injection / goal hijack** — an agent acts on attacker-controlled log or corpus content | ASI01 (agent control hijack) · ATLAS prompt injection | safe-word HITL gate; agents read-only to OT; corpus from sanitized sources only; input provenance (roadmap) |
| AI-A2 | **Excessive agency / tool misuse** — an action beyond intended scope | ASI02 | advise-only; no OT-write tool wired; firewall-block / account-lock require human approval |
| AI-A3 | **Memory / corpus poisoning** — tainted retrieval steers output | ASI05 | Mimir corpus sourced only from sanitized material; RAG citations surface provenance |
| AI-A4 | **Inter-agent trust abuse** — one agent influences another (Loki↔Heimdall) | ASI (multi-agent) | agents isolated; no agent can unlock another; two-tier safe-word |
| AI-A5 | **Model / API value-chain compromise** — tampered dependency or key theft | ATLAS · AI-BOM | keys scoped + rotated (`~/.fenrir`); AI-BOM tracks model + version; local Ollama fallback |

This extends the enterprise supply-chain threats (E6/E9) to the AI value chain; the OT trees' rogue-agent branch is backstopped by the safe-word gate and the Modbus write-monitor (rule 100601).

## 5. Residual & next
- **The ENT side is where to invest** — it's the realistic entry point; the OT-direct paths are low-likelihood and already backstopped by the hardwired trip.
- The hardwired OT trip is the strongest OT control (network-independent) — proven on the pumps.
- The rule→ATT&CK cross-map (enterprise + ICS) lives in `Fenrir_Detection_Catalog.md`, so every tree leaf names a rule or an explicit gap. **MFA**, the **auditd PwnKit detector**, and **FIM on `/etc`** are the noted open ENT gaps.

## 6. Tie-in
Supports the SSP (and its two-part categorization); drives the detection catalog and the IR plan; scenarios come from the drill tracks (the attack/defense write-ups exercise the E1–E5 enterprise chain end to end).