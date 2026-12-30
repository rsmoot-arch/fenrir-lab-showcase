# Fenrir Lab: Detection Catalog
_Date: 2026-12-19. Every detection in the lab, what it catches, and the MITRE ATT&CK technique it maps to. Internal governance doc. Pairs with `Fenrir_Logging_Monitoring_Policy.md` and `Fenrir_IR_Plan.md`._

## 1. Purpose
A list of rules isn't a detection program until it is clear what each one catches and what it leaves uncovered. In general terms, a detection catalog maps each rule to an attacker technique (here, MITRE ATT&CK, the Enterprise matrix for IT, the ICS matrix for OT) so coverage and gaps are visible. In this system the sensors are Suricata at the firewall, Wazuh across every host, and the passive Modbus monitor on Pumps.

## 2. The sensors
- **Suricata (OPNsense):** network IDS on every zone crossing; ET Open rule sets; alert-only.
- **Wazuh (siem):** host agents on all 8 hosts; log correlation, file-integrity, custom rules; the alerting brain.
- **OT Modbus monitor (Pumps):** passive read of Modbus writes inside the tunnel the network IDS can't see.
- **Host sensors:** arpwatch on ws, agent-watch on siem.

## 3. The catalog
| Rule / signal | Sensor | What it catches | ATT&CK technique | Level |
|---|---|---|---|---|
| ET Open · scan | Suricata | Network mapping / port scans | T1595 Active Scanning (Ent) | low |
| ET Open · exploit | Suricata | Exploitation of a known flaw | T1190 Exploit Public-Facing App (Ent) | high |
| ET Open · malware / C2 | Suricata | Known malware calling home | T1071 App-Layer C2 (Ent) | high |
| ET Open · attack-response | Suricata | Replies that show a break-in worked | T1203 (Ent) | high |
| ET Open · SCADA | Suricata | Attacks on industrial protocols (Modbus) | T0855 Unauthorized Command Message (ICS) | high |
| Brute-force (repeated failures) | Wazuh | Password spraying on SSH / screens | T1110 Brute Force (Ent) | medium |
| 31103 SQL injection | Wazuh | Injection against the Well Records Portal | T1190 (Ent) | high |
| 100501 agent disconnect | Wazuh (custom) | A silenced / tampered agent | T1562.001 Impair Defenses (Ent) | high |
| 100502 agent reconnect | Wazuh (custom) | Agent back online (context) | n/a | info |
| 100504 non-mgmt SSH accepted | Wazuh (custom, CDB) | SSH from outside the mgmt allowlist | T1021.004 Remote Services: SSH (Ent) | high |
| 100601 SAFETY-LIMIT WRITE | OT Modbus monitor | A write to a pump safety-limit register | T0836 Modify Parameter (ICS) | critical |
| 100602 CONTESTED REGISTER | OT Modbus monitor | A disputed/out-of-range register write | T0831 Manipulation of Control (ICS) | high |
| arpwatch change | Host (ws) | ARP spoof / MITM on the segment | T0842 / T1557 (ICS/Ent) | medium |

## 4. Coverage and gaps
- **Strong:** cross-zone network attacks, OT setpoint/limit tampering, credential attacks, defense-impairment, and web injection are all covered by a named rule.
- **Gaps (honest):**
  - Login-form injection hides in the request body: the current web rule catches the address bar; a WAF is the next step.
  - Suricata sees only traffic crossing the firewall, not intra-zone or inside the encrypted tunnels: the OT monitor covers the Modbus, but other in-tunnel protocols are unmonitored.
  - No detection yet for slow/low-and-slow credential attacks below the brute-force threshold.
  - The ICS coverage is the techniques the drills exercise, but a full ATT&CK-for-ICS coverage matrix isn't mapped end to end.

## 5. How it's maintained
Every new Wazuh rule or IDS signature is added here the day it's built, with its ATT&CK mapping. Reviewed against the IR plan so every playbook has a detection behind it. Indexed by `Fenrir_System_Security_Plan.md`.
