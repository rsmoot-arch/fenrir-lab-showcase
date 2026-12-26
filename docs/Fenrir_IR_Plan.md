# Fenrir Lab — Incident Response Plan
_Date: 2026-12-19. The playbook for handling a security incident in the lab — how one is detected, who does what, and the step-by-step response per scenario. Internal governance doc. Built from the drills already run._

## 1. Purpose & scope
This plan says what to do when something in Fenrir looks like an attack. It covers every zone (ENT, DMZ, CMD, FLEET, OOB) and every control surface. It is written for a one-operator lab, so there is no on-call rotation — the operator is the responder. The point is a repeatable process, not improvisation.

In general terms, incident response is a loop: prepare, detect, triage, contain, eradicate, recover, review. In this system, detection comes from the SIEM and the two IDS layers, containment comes from the Ansible playbooks and OPNsense, and the record of what happened lives in Git and the drill write-ups.

## 2. What counts as an incident, and how bad it is
| Severity | Meaning | Examples |
|---|---|---|
| **SEV-1 · critical** | OT integrity or safety at risk | A Modbus write to a pump's safety-limit register; a setpoint override from the wrong host |
| **SEV-2 · high** | A foothold or a crossed boundary | Successful SSH from a non-management source; lateral movement toward OT; a confirmed web-app breach |
| **SEV-3 · medium** | A probe or a failed attempt | Brute-force login attempts; a port scan; a blocked cross-zone attempt |
| **SEV-4 · low** | Noise worth noting | A single failed login; an agent that reconnected on its own |

The rule of thumb: anything touching CMD or FLEET starts one tier higher than it would on the enterprise side.

## 3. Roles
- **Operator (Jason):** the responder. Runs every containment action, holds every credential, makes the call to e-stop or isolate.
- **AI agents (Huginn, Heimdall):** advise-only. Huginn triages the alert and drafts the next step; Heimdall proposes a block or lock during a drill. Neither acts on OT, and a person runs every action.
- **Assistant (Claude):** reviews and documents after the fact. Never operates the live lab.

## 4. The response loop, step by step
1. **Detect.** An alert fires in Wazuh (the SIEM), the Suricata IDS emails a warning, or the OT Modbus monitor flags a write. Huginn can triage it into a cited note.
2. **Triage.** Confirm it is real, set the severity from the table above, and identify the source address, the target, and the zone.
3. **Contain.** Stop the spread with the smallest action that works (see the playbooks below). On OT, containment is manual and favors safety — never an automated block or lock on a control device.
4. **Eradicate.** Remove the cause: close the port, rotate the exposed key, fix the vulnerable code, remove the foothold.
5. **Recover.** Restore normal state from a known-good source (Ansible re-run, a snapshot, or the DR restore), and confirm the detection that caught it still fires.
6. **Review.** Write it up: what happened, what caught it, what was missing, and the one change that closes the gap. Commit the write-up to the repo.

## 5. Playbooks by scenario
Each playbook is detection → contain → recover, grounded in a drill already run.

### 5.1 Brute-force / credential attack
- **Detect:** Wazuh repeated-failure rules; a success after many failures is the escalation.
- **Contain:** `firewall-block.yml` cuts the source at OPNsense and drops its open connections (Heimdall does this in a drill, or the operator runs it). If a login was used, `account-lock.yml` locks that person everywhere.
- **Recover:** unblock/unlock once clean, rotate the affected password, confirm the alert still fires. _Proven 2026-11-28: ten failed logins from Kali, blocked in one turn, unblocked at the end._

### 5.2 Lateral movement / unauthorized cross-zone SSH
- **Detect:** Wazuh rule 100504 alerts on any accepted SSH from a non-management source (the CDB allowlist is `192.168.56.1` and `10.60.0.11`).
- **Contain:** block the source at OPNsense; the ENT-interface backstop already denies ENT→OT:22 below the Ansible pass, so the firewall holds even if a host's rules were wiped.
- **Recover:** confirm the host's SSH scoping is intact, re-run `harden.yml`, verify the backstop with `wazuh-logtest`.

### 5.3 Web-app attack (SQL injection on the Well Records Portal)
- **Detect:** the portal logs every request; Wazuh's web-attack rule (31103) raises "SQL injection attempt" within seconds.
- **Contain:** block the source; if needed, stop the portal container.
- **Recover:** confirm parameterized queries are in place, re-run the injection, confirm the alert fires. _The portal is a deliberately weak practice target, never exposed outside the lab._

### 5.4 Denial of service (SYN flood)
- **Detect:** a watcher sees the service go from healthy to timing out; the firewall's connection-table use spikes (one 15-second flood filled ~65% of the table).
- **Contain:** the per-source rate-limit caps how many connections one host may hold; synproxy makes the firewall answer the handshake itself so half-open floods record nothing.
- **Recover:** confirm the table drains and the service answers. _Lesson: watch resources and rates, not only blocked traffic — the flood passed because the port was allowed._

### 5.5 OT Modbus tampering (SEV-1)
- **Detect:** the passive Modbus write-monitor on Pumps flags a write to a safety-limit register — rule 100601 (SAFETY-LIMIT WRITE, level 12) / 100602 (CONTESTED REGISTER, level 10) on the SIEM.
- **Contain — manual, safety-first:** the operator decides. Options in order of preference: isolate the source host at the firewall, drop the WireGuard tunnel to the affected fleet host, or e-stop the pump from the screen. **No automated block or lock ever runs against a control device.** The pump's own fixed-threshold trip is the last-resort safety, independent of the network.
- **Recover:** confirm the setpoint/limit is back to its authorized value, confirm the write-monitor still detects, and record which control path was abused.

### 5.6 Agent disconnect / tamper (log blinding)
- **Detect:** the custom `fenrir-agent-watch` (rule 100501, disconnect; 100502, reconnect) catches a silenced agent — the built-in Wazuh rule 504 is broken in this release, so a silent agent is itself an alert.
- **Contain:** treat a silenced agent as hostile until proven otherwise; isolate the host and investigate.
- **Recover:** restore the agent via `siem-agents.yml`, confirm it reports and the disconnect alert still fires.

### 5.7 Malware / C2 callout
- **Detect:** Suricata ET Open malware/attack-response sets at the firewall; any OT host attempting outbound is already impossible (OT default-deny, no internet).
- **Contain:** block the source and destination at OPNsense (the blocklist is evaluated first on every interface).
- **Recover:** image the host from a clean snapshot, rotate any exposed secrets, confirm the detection.

## 6. Communication & records
Single operator, so "communication" is the record. Every incident gets a short write-up in `drills/` in the repo: timeline, severity, detection, actions, root cause, and the one fix that closes the gap. The SIEM alert mail goes to the sysadmin mailbox. Nothing about a real employer, asset, or credential goes into a write-up headed for the public showcase.

## 7. Detection-to-action map
| Signal | Rule / sensor | First action |
|---|---|---|
| Repeated SSH failures | Wazuh brute-force | `firewall-block.yml` |
| SSH from non-mgmt source | Wazuh 100504 | block source; verify backstop |
| SQL injection | Wazuh 31103 | block source; stop portal |
| Modbus safety-limit write | OT monitor 100601/100602 | **manual** isolate / e-stop |
| Agent silenced | agent-watch 100501 | isolate host; restore agent |
| Scan / malware pattern | Suricata ET Open | block at OPNsense |

## 8. Maintenance
Reviewed after every drill and before the public release. A new detection or playbook is added here the same day it is built, so this plan and the live rule set never drift apart. Indexed by the System Security Plan (`Fenrir_System_Security_Plan.md`).
