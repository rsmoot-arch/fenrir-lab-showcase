# Fenrir Lab — Platform Capability Drills (OPNsense · Wazuh · LibreNMS · Netdisco)
_A tour of what each lab platform can actually do — weighted toward the **less-exercised** features, so the lab stretches its range instead of repeating the familiar. For each platform: a one-line "already done" marker, then a progression into new ground. House style: do each hands-on, capture the good ones as write-ups. Command blocks name the host._

> Legend: 🟢 done / familiar · 🟡 new ground to drill · 🔵 stretch / optional. Many of these are lab changes — run them through the change-gate, and back up the device config first (OPNsense: Configuration → Backups; CML: `copy run flash:pre-drill.cfg`).

## OPNsense (firewall / IDS / gateway)
🟢 Zone rules, aliases, the OOB monitor rule, Suricata enabled (emerging-scada/-scan/-malware/-attack_response/-exploit), WireGuard `pumplink`, Unbound→dnsmasq, the read-only `fenrir-api` account.
Drill into:
- 🟡 **Suricata tuning** — move from "enabled" to *operated*: enable/disable specific rule categories, write a local custom rule, read `alerts` under Services → Intrusion Detection, and suppress a noisy false positive. Pair with a Loki scan to generate hits.
- 🟡 **NAT deep-dive** — port-forward (DNAT) a lab service, source-NAT (outbound) behavior, and 1:1 NAT; watch the state table in Diagnostics → States.
- 🟡 **Traffic shaping / QoS** — a pipe + queue to rate-limit one zone; see it in the shaper stats.
- 🟡 **Reporting & Insight** — the traffic graphs, the firewall-log Insight view, and NetFlow export to a collector.
- 🔵 **Authoritative internal DNS** — stand up the `fraclab.lan` zone (Unbound host-overrides / a local zone) — this also closes the Drill-5 / Asset-Inventory finding (on the ToDo).
- 🔵 **HA / CARP concepts** — read how a CARP pair and config sync work (no second firewall needed to study the design).

## Wazuh (SIEM)
🟢 Agents fleet-wide, custom decoders + rules (100501/100502 agent-watch, 100504 non-mgmt SSH, 100601/100602 OT Modbus, 100701/100702 reliability health, SQLi/phishing/priv-esc rules), manager-health recovery.
Drill into:
- 🟡 **File Integrity Monitoring (FIM)** — put `syscheck` on `/etc` of a host, change a file, watch the alert; tune what's monitored and real-time vs scheduled.
- 🟡 **Security Configuration Assessment (SCA)** — run the built-in CIS benchmark policy against a host; read the pass/fail and remediate one finding. Direct CCNA/CIS-hardening value.
- 🟡 **Vulnerability Detection** — enable the vuln-detector module; let it correlate installed packages against CVE feeds (ties to the patch-hygiene work).
- 🟡 **Active Response** — Wazuh's own auto-response (e.g. firewall-drop on brute-force) — study it as the *built-in* analogue of Heimdall's playbooks; keep OT exempt.
- 🟡 **Agent groups & centralized config** — group hosts (ENT/DMZ/OT) and push `agent.conf` per group instead of per-host.
- 🟡 **MITRE ATT&CK module & the query/log tools** — pivot alerts by technique; use the API (see API drills) for `/sca`, `/syscheck`, `/vulnerability`.
- 🔵 **Custom dashboards** in the Wazuh UI for the OT Modbus and reliability rules.

## LibreNMS (health / metrics)
🟢 12 devices polling via SNMPv3 `fenrirSNMP`, web UI, DR callout. Mostly stood-up, lightly operated.
Drill into:
- 🟡 **Alerting** — write an alert rule (e.g. device-down, high-interface-utilization, cert-expiry), wire a transport (email/webhook/Slack-style), and fire it by downing a test interface.
- 🟡 **Service & custom checks** — add a Nagios-style service check (HTTP 200 on the well portal, port 502 reachability) beyond pure SNMP.
- 🟡 **Custom OIDs / graphs** — graph a non-default OID; build a custom graph for an OT host metric.
- 🟡 **Maps & the API** — the auto + custom network map; drive devices/ports/alerts via the API token (API drills, Drill C).
- 🔵 **Per-VLAN SNMP contexts** — the known gap (vios_l2 wouldn't serve them) — revisit if a switch image that supports them is added, to unlock host-to-port mapping for both LibreNMS and Netdisco.
- 🔵 **Distributed poller / Oxidized config-backup** integration — study the architecture.

## Netdisco (L2/L3 discovery)
🟢 Deployed on the monitor (`:5000`), arpnip/macsuck of OT-R1/OT-SW1/OPNsense, node map across zones.
Drill into:
- 🟡 **Scheduled discovery** — set the backend's recurring `discover`/`arpnip`/`macsuck` schedule instead of manual runs; confirm fresh data.
- 🟡 **Port control & inventory reports** — explore the device/port inventory, VLAN membership views, and (read-only here) the admin-down/port-control concept.
- 🟡 **Topology from CDP/LLDP** — extend neighbor discovery; compare Netdisco's node map to the authoritative Network Diagram and reconcile differences.
- 🔵 **Postgres hardening** — move the DB creds off inline `.env` to Docker secrets (`_FILE` vars) — same hardening item flagged for LibreNMS's MariaDB.

## How to use this
Pick one 🟡 per platform per session; do it hands-on, and when a drill produces something demonstrable (an alert written, a CIS finding remediated, a Suricata rule tuned), capture a short write-up. Target order by career payoff: **Wazuh (SCA/FIM/vuln) → OPNsense (Suricata/NAT) → LibreNMS (alerting) → Netdisco (scheduled discovery)**. These are the "operated it, not just installed it" stories that separate a portfolio from a tutorial.