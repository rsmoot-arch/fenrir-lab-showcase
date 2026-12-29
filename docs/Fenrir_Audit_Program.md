# Fenrir Lab — Component Audit Program

_Per-component **configuration-hygiene** audits: each platform reviewed on its own, on a cadence, to catch drift and the **leftover cruft** that iterative builds leave behind — orphaned rules, stale agents, dead objects, unused config. This complements `Fenrir_Audit_Report.md` (a point-in-time **controls** audit: "is it secure?"); this program asks, per component, "is it clean and as-intended?" Motivated by real finds — e.g., a stray OPNsense DHCP scope (ENT range bound to the DMZ interface) caught 2026-12-20. Last updated: 2026-12-20._

> **Palette:** 🔴 high cruft-likelihood / do first · 🟡 medium · 🔵 light. **How-to** blocks name the host and start with the `cd`/context. Audits are **read-only**; every fix is a separate change through the lab-change gate (`Fenrir_Change_Management.md`).

---

## 1. Principles

- **One component at a time, checklist-driven.** The value is thoroughness on a single surface, not a once-a-year everything-sweep.
- **Observe, then change.** An audit only *finds*; remediation is a separate, gated change, so an audit never destabilizes a working system.
- **Every finding is logged** → triaged → added to `Fenrir_ToDo.md` if it needs work → fixed via the change gate → re-baselined → marked resolved. Findings surface in `Fenrir_Findings_Dashboard.html`.
- **Record before removal.** Anything deleted gets its full config captured first (screenshot/export), in case it was load-bearing — same discipline as the DHCP-scope removal.

## 2. Cadence (rotation)

Two tracks, run during off-weeks / lab time:

| Track | What | When |
|---|---|---|
| **Scheduled rotation** | 1–2 component audits per lab session, working down the catalog | rolling; a **full cycle ≈ quarterly** |
| **Event-driven** | after any significant change to a component, audit *that* component before moving on | immediately, every time |

Suggested first rotation (highest cruft-likelihood first): **VMware host → OPNsense → Wazuh → Ansible repo → CML → per-host baseline → FreeIPA/identity → the rest.**

## 3. The audit catalog

Each: **Scope · Check for · How · Findings-to.** (Findings-to is `Fenrir_Findings_Dashboard.html` + `Fenrir_ToDo.md` for all — omitted per-entry below.)

### 3.1 🔴 OPNsense — firewall / router / DNS / DHCP / IDS
- **Scope:** interfaces, firewall rules, NAT, aliases, DHCPv4 scopes, Unbound overrides/forwarders, Suricata, users, certs, WireGuard.
- **Check for:** disabled-but-present or duplicate rules; aliases no longer referenced; **stray DHCP scopes/reservations** (the 10.60.0.100-199-on-DMZ scope is the known example); NAT for removed hosts; Unbound overrides pointing at dead IPs; noisy/disabled Suricata rules; stale user accounts; cert expiry; WG peers that don't match `Fenrir_Key_Inventory.md` §4.
- **How:** OPNsense UI — Firewall → Rules/NAT/Aliases; Services → DHCPv4; Services → Unbound; Services → IDS; System → Access → Users; System → Trust → Certificates; VPN → WireGuard. Export (System → Configuration → Backups) for a diff baseline. _(Oxidized, once built, makes this a continuous config diff.)_

### 3.2 🔴 CML — OT-R1 (IOSv) + OT-SW1 (IOSvL2)
- **Scope:** running-config, ACLs, VLANs, interfaces/sub-ints, routing, trunking.
- **Check for:** ACL lines for removed hosts; unused VLANs/SVIs; interfaces configured but unused; leftover test config; the `permit ip any any` tails (already a ToDo item); running-config vs `Fenrir_Per_VM_Wiring.md` / `Fenrir_IP_Map.md`.
- **How (on OT-R1 / OT-SW1 console):** `show running-config`, `show ip access-lists`, `show vlan brief`, `show ip interface brief`, `show interfaces status`, `show cdp neighbors`. Diff against documented intent. _(Batfish one-time analysis + Oxidized will automate the drift check.)_

### 3.3 🔴 Wazuh / SIEM (`siem`, Rocky 9)
- **Scope:** agent roster, custom rules/decoders, SCA, integrations, indices/disk, version.
- **Check for:** **orphaned/duplicate agents** (removed hosts still registered; the `006`-vs-`008` ws ID disagreement); long-disconnected agents; overlapping/conflicting custom rules; disabled integrations; index growth / disk pressure; known-broken built-ins (rule 504); version drift.
- **How (on siem):**
```
sudo /var/ossec/bin/manage_agents -l      # roster + IDs
sudo /var/ossec/bin/agent_control -l      # status
sudo sed -n '1,999p' /var/ossec/etc/rules/local_rules.xml
ls -l /var/ossec/etc/decoders/
df -h /var/ossec
```

### 3.4 🟡 LibreNMS + Netdisco (`monitor`, OOB)
- **Scope:** device list, SNMP creds, poller health, alert rules, discovery scope.
- **Check for:** devices down/removed but still polled; duplicate device entries; stale SNMP creds; alert rules that never fire or over-fire; stale Netdisco nodes/ARP; discovery reaching anything it shouldn't.
- **How (on monitor):** LibreNMS UI (Devices, Alerts, Settings → SNMP) + `lnms device:list` and `lnms validate`; Netdisco UI `:5000` (Nodes/Devices).

### 3.5 🟡 `srv` — DMZ services (Rocky 9)
- **Scope:** squid proxy, postfix/dovecot mail, chrony, wellportal, TLS certs.
- **Check for:** proxy ACLs for removed hosts; mail relay/alias cruft; **wellportal running as root** (ToDo); listening ports beyond intent; self-signed certs pending the CA migration; chrony sources.
- **How (on srv):** `sudo ss -tlnp`, review `squid.conf`, `postconf -n`, `systemctl status postfix dovecot squid chronyd`, `openssl x509 -enddate -noout -in /etc/pki/tls/certs/srv.fraclab.lan.crt`.

### 3.6 🔴 Ansible + `fenrir-lab` repo (`srv2`)
- **Scope:** playbooks/roles, inventory, repo hygiene, config drift.
- **Check for:** **tarball / version sprawl** (`Fenrir_Ansible_*_v2/v3`, `Heimdall_source_v1..v4` — ToDo item); unused roles/playbooks; inventory hosts vs reality; secrets in the repo (pre-commit scan); running-state drift (`--check --diff` should be `changed=0`).
- **How (on srv2):**
```
cd ~/fenrir-lab && git status && git log --oneline -15 && ls -la roles/ playbooks/ 2>/dev/null
grep -rInE 'BEGIN (RSA|OPENSSH|EC) PRIVATE KEY|api[_-]?key|password:' . --exclude-dir=.git | head
# then spot-run a key play read-only:
ansible-playbook -i inventory harden.yml --check --diff
```

### 3.7 🟡 AI stack — `srv2` (Mimir / Ollama / fenrir-mcp / Huginn)
- **Scope:** services, API keys, corpus freshness, systemd units, models.
- **Check for:** dead/duplicate systemd units; API-key file perms (`600`); rclone corpus-sync freshness; unused Ollama models; fenrir-mcp tool set vs intended; Huginn timer health.
- **How (on srv2):** `systemctl status mimir huginn-poll.timer`, `ls -l ~/.fenrir/`, `ollama list`, `rclone ls gdrive: | head`, `systemctl list-timers | grep -i huginn`.

### 3.8 🟡 WireGuard tunnels (OPNsense + pumps/blender)
- **Scope:** peers vs expected, keys, allowed-IPs.
- **Check for:** **unexpected/extra peers** (rogue-peer check), allowed-IP drift, peers for removed hosts; cross-check `Fenrir_Key_Inventory.md` §4.
- **How:** OPNsense VPN → WireGuard (instance + peers); on pumps/blender `sudo wg show`.

### 3.9 🔴 Per-host baseline (all 8 hosts)
- **Scope:** services, listening ports, users/sudoers, SSH authorized_keys, timers/cron, packages, firewall.
- **Check for:** services enabled that shouldn't be; unexpected open ports; stale accounts / sudoers entries; **unknown `authorized_keys`**; leftover cron/timers from old experiments; firewall rules not produced by the harden role; orphaned packages.
- **How (per host):**
```
sudo ss -tlnp
systemctl list-unit-files --state=enabled
getent passwd | awk -F: '$3>=1000'; sudo grep -rvE '^#|^$' /etc/sudoers /etc/sudoers.d/ 2>/dev/null
cut -d' ' -f1,3 ~/.ssh/authorized_keys 2>/dev/null   # key types/comments only, never key material
systemctl list-timers --all; crontab -l 2>/dev/null
```
_(Automate later with an `*-audit.yml` playbook + Wazuh SCA/CIS.)_

### 3.10 🟡 Containers — pumps / blender (Docker)
- **Scope:** running containers vs expected, images/volumes, compose files.
- **Check for:** **leftover `.bak` compose files** (sanitize ToDo); dangling images/volumes; containers outside the intended set; legacy vendor/employer terms in comments/paths (sanitize).
- **How (on pumps / blender):** `docker ps -a`, `docker images`, `docker volume ls`, `ls -la` the compose dirs.

### 3.11 🟡 Certs & keys (cross-cutting)
- **Scope:** all TLS certs + SSH / WG / API / SNMP keys.
- **Check for:** expiry (`Fenrir_Expiring_Secrets.md`); self-signed → internal CA (the TLS migration); orphaned keys; file perms.
- **How:** the discovery-command appendices in `Fenrir_Key_Inventory.md` / `Fenrir_Expiring_Secrets.md` / `Fenrir_CBOM.md`.

### 3.12 🟡 Backups / DR
- **Scope:** backup freshness, restore testability, DR target.
- **Check for:** stale backups (the freshness alarm); hosts not backed up (`srv2` self-backup ToDo); restore not recently tested.
- **How:** `Fenrir_Backup_Recovery_Plan.md` checks + the backup-freshness alarm.

### 3.13 🔴 VMware Workstation — the hypervisor host (`FENRIR-HOST`)
- **Scope:** the virtualization layer everything runs on — VM inventory, snapshots, virtual networks, disk/RAM allocation, and host disk.
- **Check for (where build cruft accumulates most):** **orphaned/leftover VMs** from earlier builds and experiments (powered-off, no longer part of the lab); **snapshot sprawl** (old test snapshots + long chains eating the 2 TB and slowing disk — keep only intentional baselines); **orphaned disk files** (`.vmdk` / delta files on disk not referenced by any current VM); **virtual-network drift** (VMnet mappings vs intent — VMnet2 = OOB `192.168.56.0/24`, VMnet3 = ENT `10.60.0.0/24`, VMnet4 = DMZ `10.70.0.0/24` — plus unused VMnets and **VMware's own per-VMnet DHCP left enabled**, a second DHCP source that can conflict, same class as the OPNsense scope); **resource allocation** (per-VM RAM/CPU vs the run profiles; total committed RAM vs 64 GB — the host runs ~88%; stray autostart flags); **attached leftovers** (ISOs still mounted, shared folders, USB passthrough, unused virtual devices); **versions** (Workstation version; `open-vm-tools` present/current on each guest).
- **How (on the Dell host):** VMware Workstation **Library** (inventory + power state); **VM → Snapshot → Snapshot Manager** per VM (prune old ones); **Edit → Virtual Network Editor** (VMnet subnets + DHCP toggles); each VM's **Settings** (RAM/CPU, mounted ISO, shared folders); and on disk, scan the VM storage folders for orphaned `.vmdk`/delta files and total space. Cross-check the VM list against `Fenrir_System_State.md` / `Fenrir_Per_VM_Wiring.md`.

### 3.14 🔴 FreeIPA / identity (`idm`) — 389-DS, Kerberos, Dogtag CA, DNS
- **Check for (where identity cruft accumulates):** **stale host entries** (`ipa host-find` vs the real host list — decommissioned/renamed hosts left enrolled); **orphaned DNS records** (`fraclab.lan` + both reverse zones — A/PTR/SSHFP for hosts that no longer exist, duplicates from re-enrollment; confirm forward↔reverse agree); **disabled/stale users & service principals** (leftover test accounts, SPNs with no service); **HBAC/sudo drift** (rules granting more than the role model intends — test with `ipa hbactest`); **certs** (expiring/orphaned Dogtag certs once the TLS migration starts); **service health** (`ipactl status` all RUNNING; `/var/log/dirsrv` + `krb5kdc.log` clean); **recursion/ACL posture** (DMZ stays non-recursive by design; ENT recursion as intended); **backups** (a current `ipa-backup` off-box; CA bundle still safe). **OT must remain unenrolled** — verify no CMD/FLEET host crept into the domain.
- **How (on idm, `kinit admin` first):** `ipa host-find --pkey-only`; `ipa dnsrecord-find fraclab.lan`, `ipa dnsrecord-find 0.60.10.in-addr.arpa`, `ipa dnsrecord-find 0.70.10.in-addr.arpa`; `ipa user-find` / `ipa service-find`; `ipa hbacrule-find` + `ipa hbactest`; `ipa cert-find` (+ `ipa-getcert list` on members); `su -` then `ipactl status`; `ls /var/lib/ipa/backup/`. Cross-check enrolled hosts against `Fenrir_System_State.md` (Identity domain) + `Fenrir_Asset_Inventory.md`. Drills: `Fenrir_FreeIPA_Drills.md`, `Fenrir_Kerberos_Drills.md`.

### 3.15 🟡 AI-agent governance controls — the AI stack (`srv2`)
- **Scope:** the agent-use *controls* (not just hygiene — §3.7 covers hygiene): agent permissions / least privilege, the safe-word HITL gate, API-key handling, agent action logging, detection-rule validation, and AI-BOM currency.
- **Check for:** any tool wired that could write to OT (**must be none**); the out-of-band safe-word gate present and two-tier (exercise an unlock path end-to-end); API-key file perms `600` and rotation current (`Fenrir_External_Dependencies.md` §1); agent actions logged and shipped to the SIEM (advise-only actions still leave a trail); rogue-agent / Modbus-write detection still firing (rule 100601); the AI-BOM (`Fenrir_AIBOM.md`) matches the models + SDKs actually in use; Mimir corpus sourced only from sanitized material.
- **How (on srv2):** review the agent configs + `fenrir-mcp` tool manifest and confirm no OT-write capability; exercise the safe-word gate; `ls -l ~/.fenrir/` (perms); confirm agent logs reach Wazuh; diff `Fenrir_AIBOM.md` against `ollama list` + the Anthropic model strings in use. Ties to `Fenrir_AI_Risk_Assessment.md` (AI-1–AI-6).

## 4. Findings workflow

**log → triage (severity) → ToDo (if work needed) → fix via the lab-change gate → re-baseline → mark resolved.** Findings live in `Fenrir_Findings_Dashboard.html`; open work in `Fenrir_ToDo.md`; the fix is a Git-tracked change.

## 5. How this gets easier (roadmap tie-ins)

- **Oxidized** (planned) auto-captures OPNsense / OT-R1 / OT-SW1 configs → §3.1–3.2 become continuous diffs.
- **NetBox** (planned, source-of-truth) → audits become "reality vs SoT."
- **Ansible `*-audit.yml`** playbooks (backup / harden / siem already exist) → extend to automate §3.9.
- **Wazuh SCA / CIS** → automates host-baseline checks.

This program is the **manual discipline now**; the automation items on the roadmap make it continuous.

## 6. First pass

Given the system's build history, run one **full cycle** soon, logging everything. Known finding already in hand: the stray **OPNsense DHCP scope** (10.60.0.100-199 on the DMZ interface) — screenshot, then delete (tracked). Start the rotation with **the VMware host → OPNsense → Wazuh → Ansible repo** (and fold in the newly-built **FreeIPA/identity** audit, §3.14), where leftover cruft is most likely (old VMs and snapshots on the hypervisor especially).
