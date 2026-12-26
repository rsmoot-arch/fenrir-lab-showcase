# Fenrir Lab — Full-System Writeup

_The end-to-end description of the Fenrir lab, written for Mimir's corpus and for a reader who wasn't there. House style: each section gives the general idea first, then **how it's built in Fenrir**, then the concrete facts. Authoritative values live in `Fenrir_System_State.md`; this doc is the narrative that ties them together. Numbered steps are used where something is a procedure._

---

## 1. What Fenrir is

**In general:** a cyber-physical range is a self-contained model of a real operational environment — the network, the servers, the control systems, and the tools that run and defend them — built so it can be operated, broken, and fixed without touching production.

**In Fenrir:** a single laptop runs a complete, segmented **IT + OT environment** that simulates a hydraulic-fracturing (frac) operation end to end — enterprise network, DMZ, a command center, and the frac equipment on the wire — plus the systems administration, network engineering, automation, monitoring, and now AI tooling that operate it. It is a working portfolio: it demonstrates network design and segmentation, multi-host Linux administration, infrastructure automation, observability, and locally-run AI ops tooling, with offensive/defensive security drills used to pressure-test the build.

**Core facts:** one Dell Latitude 5420 (64 GB RAM, 2 TB SSD) running VMware Workstation + Cisco Modeling Labs (CML); ~9 VMs plus CML's virtual router and switch; five network zones; a Wazuh SIEM; an Ansible control node; and three AI assistants (Mimir, fenrir-mcp, Huginn).

## 2. The machine and virtualization

**In general:** virtualization lets one physical host run many isolated machines and networks; a network-simulation platform (CML) adds real router/switch operating systems so the network behaves like real gear, not just virtual NICs on a bridge.

**In Fenrir:**
- One **Dell Latitude 5420**, 64 GB RAM, 2 TB SSD (host `FENRIR-HOST`). All VM folders live in `C:\Users\Dell\VMware VMs`; off-host backups go to external SSD **D:** at `D:\FenrirDR\<date>\`.
- **VMware Workstation** runs the ~9 Linux/firewall VMs on named VMnets (VMnet2–6, 8).
- **Cisco Modeling Labs (CML)** runs the OT network devices — an IOSv router (OT-R1) and an IOSvL2 switch (OT-SW1); three connectors bridge VMware nets into the CML VLANs.
- Everything runs at once on the one host, which is why RAM headroom and VM stability matter (e.g. the Pump Master's lean ~1.6 GB allocation).

## 3. Network architecture (the networking backbone)

**In general:** good OT/IT design puts systems into **zones** by trust and function, routes between them through a controlled choke point, and denies by default so a compromise in one zone can't freely reach another. This is the Purdue-model idea — enterprise at the top, control systems at the bottom, a DMZ between.

**In Fenrir** — five zones plus a transit link, with OPNsense as the IT choke point and CML as the OT network:

| Zone | VLAN | Subnet | VMware net | Reached via |
|---|---|---|---|---|
| ENT (enterprise LAN) | — | `10.60.0.0/24` | VMnet3 | OPNsense directly |
| DMZ | — | `10.70.0.0/24` | VMnet4 | OPNsense directly |
| CMD (Command Center) | 55 | `10.55.2.0/24` | VMnet5 | CML, behind OT-R1/OT-SW1 |
| FLEET (frac equipment) | 11 | `10.1.1.0/24` | VMnet6 | CML, behind OT-R1/OT-SW1 |
| Transit (OPNsense↔OT-R1) | — | `10.50.0.0/30` | — | point-to-point |
| OOB management | — | `192.168.56.0/24` | VMnet2 (host-only) | management box |

- **OPNsense** is the IT router/firewall/DNS(Unbound)/DHCP/IDS. It is the gateway `.1` in each IT zone, enforces **zoned default-deny** between all areas, and emails IDS alerts. Its OOB management leg is `192.168.56.2`.
- **CML** carries the OT side as a classic **router-on-a-stick**: `OT-R1` trunks VLAN 55 (CMD) and VLAN 11 (FLEET) on sub-interfaces (`Gi0/0.55 = 10.55.2.1`, `Gi0/0.11 = 10.1.1.1`) and connects to OPNsense over the transit `/30` (`Gi0/1 = 10.50.0.1`). **OT-R1 ACLs block CMD↔FLEET lateral traffic.** `OT-SW1` is a pure-L2 switch (VLAN 55 on Gi0/1, VLAN 11 on Gi0/2, dot1q trunk Gi0/0 to OT-R1); it has a management SVI `10.55.2.2` with `no ip routing`.
- The authoritative, per-interface firewall/ACL ruleset is captured in `Fenrir_Firewall_Reference.md`.

**Why it matters for the portfolio:** this is real network engineering — VLANs, sub-interfaces, inter-VLAN routing, ACLs, a transit link, and defense-in-depth segmentation — not a flat virtual LAN.

## 4. The hosts (the systems-administration fleet)

**In general:** a realistic environment needs servers and workstations with real services, run across the distros commonly found in the field, each administered and firewalled to its role.

**In Fenrir** — a nine-host, multi-distro fleet (Debian, Rocky, Ubuntu, Fedora, Kali):

| Host | Zone | IP | OS | Firewall | Role |
|---|---|---|---|---|---|
| ws | ENT | `10.60.0.20` | Fedora Workstation | firewalld | Admin workstation (`labadmin`); phishing/priv-esc target |
| srv2 | ENT | `10.60.0.11` | Debian | nftables | **Ansible control node**, backup target, Git repo `~/fenrir-lab`; hosts the AI stack (Mimir, fenrir-mcp, Huginn, Heimdall) |
| Kali | ENT | `10.60.0.50` | Kali | — | **Attack box (red team)** — never a target, off the Ansible inventory |
| srv | DMZ | `10.70.0.10` | Rocky 9 | firewalld | Proxy (Squid 3128), mail (Postfix/Dovecot), time (chrony), web (wellportal 8000) |
| siem | DMZ | `10.70.0.20` | Rocky 9 | firewalld | **Wazuh manager**, indexer, dashboard |
| Frac Master | CMD | `10.55.2.10` | Ubuntu | nftables | SCADA / historian / operator console |
| Pump Master | CMD | `10.55.2.20` | Rocky 9 | firewalld | **Fleet controller + C2**; pump screens `https://10.55.2.20:8443`; Modbus master; WireGuard to fleet |
| Pumps | FLEET | `10.1.1.10` | Rocky 9 | firewalld + Docker | 5 pump sims (containers); OT Modbus IDS sensor |
| Blender | FLEET | `10.1.1.11` | Ubuntu Server | nftables + Docker | Blender + unit sims (containers); Docker host |

Each host is firewalled to its role (firewalld rich-rules or nftables), runs its services under systemd, and — except Kali — reports to the SIEM via a Wazuh agent and is managed by Ansible.

## 5. The OT layer (control systems on the wire)

**In general:** the bottom of an OT network is the actual control equipment speaking industrial protocols (here Modbus/TCP and CAN), reached by a controller/HMI, often over a radio or tunnel link from the command center to the field.

**In Fenrir:**
- **Pump Master** (CMD) is the fleet controller / HMI / C2 and the Modbus **master**; it reaches the field over **WireGuard** (`10.99.0.x`, UDP 51820) — simulating the site radio link.
- **Pumps host** (`10.1.1.10`) runs 5 containers `pump-50..pump-54` at tunnel addresses `10.1.50.50`–`.54`; each is an engine ECU (CAN bus) + a Modbus controller on port `502`. The PLC logic is `plc.py` (vendor-neutral; renamed from `crio.py`).
- **Blender host** (`10.1.1.11`) runs 8 containers: controller `10.1.51.20`, an inner `172.30.0.0/24` network (suction/discharge hidden behind the controller), backside units `10.1.51.23`–`.26` (boost1, boost2, chem, hydration), and the blender HMI `10.1.51.30`. The controller is `frac_device.py`.
- **The `10.1.50.x` / `10.1.51.x` addresses exist only inside the encrypted tunnels** — they are not host IPs.
- **PLC register model (pump unit 50, Modbus/TCP `10.1.50.50:502`):** holding registers `HR_MASTER_HEARTBEAT(0)`, `HR_RUN_CMD(1)`, `HR_RATE_SP(2)`, `HR_PRESS_LIMIT(3)`, `HR_GEAR(4)`, `HR_ESTOP(5)`; input registers for state/rate/discharge/fault. Modbus has **no authentication** — the realism and the risk both live there.

## 6. Monitoring and observability

**In general:** visibility is a prerequisite for operating or defending a network; SNMP polling plus L2/L3 discovery gives health, inventory, and a topology map.

**In Fenrir** — out-of-band on the OOB plane (`192.168.56.0/24`), so monitoring never rides the production paths:
- **snmp** monitor VM (Ubuntu 26.04, `192.168.56.10`, VMnet2 `ens37`). A temporary NAT NIC `ens33` exists for installs only — **remove before go-live.**
- **LibreNMS** (Docker, `:8000`) — health/alerting across **12 devices** via SNMPv3 (user `fenrirSNMP`, SHA auth / AES-128 priv, read-only).
- **Netdisco** (Docker, `:5000`) — L2/L3 discovery + node map (second stack).
- SNMP reaches OT-R1/OT-SW1 at their SVIs (`10.55.2.1`/`10.55.2.2`) and OPNsense at `192.168.56.2`. Full per-VLAN MAC-to-port mapping is gated on per-VLAN SNMP contexts (open item).

## 7. Automation (Ansible)

**In general:** a control node pushes configuration to the fleet over SSH so changes are repeatable, reviewable, and version-controlled instead of hand-typed per host.

**In Fenrir:**
- **srv2** is the Ansible control node; the repo `~/fenrir-lab` is the source of truth (Git).
- The managed hosts have no dedicated management NICs after the VMware/CML migration, so the inventory uses **in-zone IPs** reached over an **OPNsense-mediated management path, scoped to srv2, SSH-only, logged** — i.e. only srv2 (and the OOB box `192.168.56.1`) may cross zones on SSH; everyone else, including ws, is blocked.
- Roles/playbooks live under `ansible/` — e.g. the `snmpd` role (SNMPv3 across the fleet; passphrases supplied at runtime via `vars_prompt`, never stored), and `ot-modbus-ids.yml` (deploys the OT Modbus IDS — see §9).
- Inventory groups: `control_room` (pump-master, frac-master), `plant` (pumps, blender), `dmz` (srv, siem), `office` (ws); roll-up group `fenrir`.

## 8. The AI stack (the differentiator)

**In general:** a RAG answers from a document corpus (retrieval + a language model); an MCP server exposes tools/data to an AI client; an agent chains tools to do a bounded job. See `Fenrir_RAG_MCP_Explainer.md` for the concepts.

**In Fenrir** — three assistants on srv2, all keyed from `~/.fenrir/anthropic-api.txt`, synthesis on Claude `claude-haiku-5-5`:
1. **Mimir (RAG)** — read-only knowledge assistant over the lab docs. Local Ollama `nomic-embed-text` embeddings → Chroma (table-aware chunks) → cited answers that refuse when the docs don't cover it. `mimir` CLI + Runestone web UI at `http://10.60.0.11:8080` (systemd `mimir.service`). Corpus = this Drive folder (rclone, read-only) + the repo.
2. **fenrir-mcp (MCP server)** — read-only, four tools: `search_lab_docs`, `query_siem`, `host_status`, `lookup_user_access`. Shared implementations in `mimir/labtools.py`.
3. **Huginn (ops triage agent)** — on a Wazuh alert, gathers context with the four tools in a fixed order, then one model call writes a grounded, cited triage note (summary / likely cause / evidence / recommended next step / doc citations / confidence). **Advise-only; never acts, never writes to OT**; `[OT-INVOLVED]` badge on OT alerts. `huginn <rule_id>` | `huginn latest`.

All three run **locally** against a segmented OT network — the uncommon part, and the reason the lab doubles as an AI-for-operations portfolio.

## 9. Security posture and detection

**In general:** detection belongs where the attack happens (host logs, network segment, or the SIEM), and on OT it must be **detection-only** — never auto-block a running process.

**In Fenrir:**
- **Wazuh SIEM** on `siem` (manager + indexer + dashboard); agents on every host except Kali. Custom rules live in `/var/ossec/etc/rules/`.
- **SSH is management-only** fleet-wide (only the OOB box + srv2 may cross zones); backstopped at OPNsense and alerted by Wazuh rule 100504.
- **Custom detections** include agent-disconnect (100501/100502), lateral-movement (100504), and the OT Modbus IDS feed: `ids.py` on Pumps runs as `ot-modbus-ids.service`, logs to `/var/log/ot-modbus-ids.log`, and fires manager rules **100601** (safety-limit write, T0836) / **100602** (contested register, T0831).
- **Drills (validation, not the point):** SQLi, enterprise DoS, MITM (ARP/DNS), internal phishing + credential reuse, privilege escalation (sudo GTFOBins, writable root-run script, PwnKit detection), Modbus safety-parameter manipulation, and lateral movement — each with the attack, what the defense saw, the gap, and the fix. Full narratives in `Fenrir_AttackDefense_Writeups.md`.
- **OT safety rule:** automated defenses on OT/control systems are detection-only — never auto-block or auto-lock.

## 10. Operations

- **Access / OOB:** lockout-safe management procedure in `Fenrir_OOB_Management_Runbook.md`; everything management rides the OOB plane or the scoped srv2 path.
- **Backups / DR:** off-host cold backups of all VMs to external SSD `D:\FenrirDR\`; procedure in `Fenrir_Backup_Recovery_Plan.md`. A backup-freshness alarm and a second off-site target (Google Drive) are planned.
- **Change management:** the lab's config and code are version-controlled in `~/fenrir-lab`; no secrets in Git (keys/passphrases typed at runtime, never committed).
- **Clean-room:** no proprietary vendor material; vendor-neutral names (PLC, not cRIO); the pre-release sanitize pass is a hard gate before anything goes public.

## 11. How it fits together (one pass end to end)

1. An operator at the **Command Center** (Frac Master / Pump Master) commands the frac job.
2. **Pump Master** drives the field equipment as the Modbus master, over **WireGuard** to the **Pumps** and **Blender** hosts, whose containers run the PLC logic.
3. The IT side — enterprise **ws**, DMZ services on **srv**, the **Ansible** control node **srv2** — sits above, separated from OT by **OPNsense** and the **CML** OT router, with default-deny between zones and SSH scoped to management only.
4. **Monitoring** (SNMP/LibreNMS/Netdisco) watches health out-of-band; **Wazuh** collects logs fleet-wide and raises alerts; the **OT Modbus IDS** watches the control writes on the wire.
5. The **AI stack** sits on srv2: Mimir answers questions from the documentation, fenrir-mcp exposes live lab data as tools, and Huginn triages Wazuh alerts into grounded, advise-only notes.

_This writeup is v1 — the backbone. Deeper per-VM wiring, the command references (PowerShell / Debian / Red Hat / Cisco, with how-to), and the Ollama / Google-Cloud-API writeups are separate corpus docs on the ToDo._
