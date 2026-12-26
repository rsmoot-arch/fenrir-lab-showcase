# Fenrir Lab — Sysadmin Drill Track
_Created 2026-12-06_

A practice track parallel to the security drills, exercising core system-administration
duties on the live Fenrir lab. Same three-gear format as the offensive side:
walk-through -> solo scenario -> automated scenario. Keeps the portfolio framed broadly
(sysadmin + security) while the field is still open.

**Scale:** the lab is an SMB / small-site network (~10 hosts, 4 zones: ENT / DMZ /
Command Center / fleet). That's the generalist "one admin wears every hat" profile small
shops hire for — which is exactly what drilling every category below trains.

## Format — three gears
1. **Walk-through** — Claude leads once on the live lab, explaining the why.
2. **Solo scenario** — a defined task + a success check Jason runs on his own.
3. **Automated scenario — "Ratatoskr"** — the sysadmin analogue of Loki/Heimdall: a
   fault-injection + checker referee that drops a problem (disk full, dead service, broken
   config, expired account) or hands a "ticket," Jason fixes it, and it scores, coaches with
   graded hints, and logs the attempt. Cadence-based like the real job (daily / weekly /
   monthly / quarterly). Built later — parked for now; same cost approach as the security
   agents (cheapest model, turn-passing).

## Categories (each maps to lab machinery already built)
1. **User & access management** — accounts, groups, sudo, onboarding/offboarding.
   Lab: the five named users (Matt/Jamie/Perry/Kyle/Keith) + access tiers + the Ansible
   users role; FreeIPA central directory later.
2. **Server & OS / services** — keep services up to an uptime goal.
   Lab: srv, srv2, siem; the systemd units (wellportal, mail, proxy, time).
3. **Monitoring, logging & alerting** — health, capacity, CPU/mem/disk, log review.
   Lab: Wazuh SIEM, central logs on srv, the firewall watchdog emails.
4. **Backup & recovery** — backups PLUS tested restores (the classic quarterly task).
   Lab: the srv -> srv2 nightly backup; the DR restore test is still pending.
5. **Patching, updates & change management** — security patches, controlled change.
   Lab: the harden role, proxy-fed package updates, Git-tracked Ansible changes.
6. **Networking & name services** — LAN/WAN, DNS, DHCP, routing.
   Lab: OPNsense DHCP/DNS; CML switching/VLANs (also the CCNA surface).
7. **Security & hardening** — access control, threats, incident response (overlaps the
   security track most — good bridge between the two career paths).
8. **Automation & scripting** — script the routine so it runs itself.
   Lab: Ansible roles, the nightly backup timer, the PowerShell bring-up/shutdown scripts.
9. **Documentation & support** — runbooks, asset inventory, troubleshooting. The core
   skill underneath all of it is systematic problem-solving under constraints.
   Lab: the slides/blueprint, the asset inventory, the write-up logs.

## Scenario log (filled as drills are run — like the security drill log)

### Drill 1 — User & access management (Category 1), Gear 1 WALK-THROUGH — DONE 2026-12-09
**Host:** ws (ENT workstation), as `labadmin` (the box's admin).

**Inventory (always the first move — access can't be managed until it's enumerated):**
- Three paths to root on ws: `labadmin` (via `wheel`), `matt` (via `%sysadmins`), and `ansible`
  (via a NOPASSWD sudoers drop-in). `keith` is `officeadmins` tier only — no sudo (the Drill 5
  cleanup holds). Service accounts all password-locked (`L`) — correct.
- Access is **tier-by-group**: `sysadmins` (gid 5001) = admin, `officeadmins` (gid 5005) = office.
  Onboarding = put the person in the right tier group. The clean model — the opposite of the
  per-user landmine from Drill 5.
- Both sudo drop-ins are Ansible-managed ("edit vars/users.yml"). `ansible ALL=(ALL) NOPASSWD:ALL`
  = owning that account/key is root on every managed host (a lateral-movement jackpot).
- Gotcha: `sudo cat /etc/sudoers.d/*` printed nothing — the non-root shell expands the `*` glob
  and can't read the dir, so sudo got a literal `*`. Name the files explicitly; sudo elevates the
  command, not the shell's globbing.

**Onboard, by hand (to see the primitives the Ansible users role drives):**
- `useradd -m -s /bin/bash -c "<real name>"` (-m home, -s shell, -c GECOS = self-documenting);
  `usermod -aG officeadmins` (**-a is mandatory** — `usermod -G` without it REPLACES all
  supplementary groups); `sudo passwd` (Jason types it); `chage -d 0` (force password change at
  first login — admin-set pw is a one-time handoff, user picks their own); `chage -M 90 -W 7` (aging).
- UID auto-assigned **5107** — this box's `/etc/login.defs` has `UID_MIN` raised (~5000) so even a
  by-hand useradd lands in the 51xx people block. Convention enforced at the OS-config level.

**Scoped sudo (the direct counter-lesson to Drill 5):**
- Granted exactly `tjones ALL=(root) /usr/bin/systemctl restart cups.service` via drop-in
  `30-tjones-print` (mode 440, root-owned), validated with `visudo -cf <file>` + `visudo -c` (whole set).
  `sudo -l -U tjones` showed the single command and nothing else.
- Rules: pin the command AND its args (a command listed with no args lets the user pass ANY args);
  make sure the binary can't shell-escape with those args — **bare `systemctl` is a GTFOBin**
  (`status` pages through less -> `!sh`), but a locked `restart <unit>` opens no pager and takes no file.
- `visudo -c` is non-negotiable: a sudoers syntax error can make sudo refuse to run at all.

**Offboard — DISABLE before delete:**
- `usermod -L` (lock pw) + `chage -E 0` (expire the whole account = the hard stop; a locked password
  alone doesn't stop SSH-key auth) + `gpasswd -d <user> <tier>` + `rm` the sudo drop-in (revoke is a
  SEPARATE control from login) + `loginctl terminate-user` (cut live sessions now).
- Why not delete-first: UID reuse -> a future user inherits the departed user's file ownership;
  broken audit trail; orphaned cron/timers/processes; retention/legal hold. Disable is instant and
  reversible. Then `userdel -r` only after the retention window (here: a throwaway practice account,
  so deleted immediately to leave no drift).

**Audit sweep (the recurring monthly/quarterly access review):**
- UID-0 check (`awk -F: '$3==0'` — a 2nd uid-0 account = backdoor root); empty-password check
  (`awk -F: '$2==""' /etc/shadow`); full active sudo-rule listing (groups + drop-ins — the sweep that
  catches a Drill-5 landmine); stale logins (`lastlog -b 90` — candidates to disable).

**Change-management tie-off:** all of the above is codified in the Ansible `users` role
(`vars/users.yml`). By-hand = drift (next playbook run reverts it); the managed workflow is edit vars
-> commit to Git -> run the playbook; offboard the managed way = `state: absent` + re-run. By-hand is
for understanding and emergencies.

### Drill 1 — Gear 2 SOLO SCENARIO (Jason, on his own)
**Task (on ws):** onboard a contractor `pquinn` ("Pat Quinn, contractor") into the `officeadmins`
tier with:
1. an **account expiry 30 days out** (contract end) — `chage -E $(date -d +30days +%F) pquinn`,
2. forced password change at first login,
3. exactly **one** scoped sudo command: restart `chronyd.service` (drop-in, mode 440, validated).
Then **offboard**: disable first (lock + expire-now + revoke tier + remove the drop-in + kill sessions),
verify, then `userdel -r`.

**Success check:**
- After onboard: `sudo -l -U pquinn` lists exactly `/usr/bin/systemctl restart chronyd.service`;
  `sudo chage -l pquinn` shows "Account expires" ~30 days out; `id pquinn` shows `officeadmins`.
- After offboard (before delete): `passwd -S pquinn` = `L`, account expires a past date, `id` has no
  `officeadmins`, `sudo -l -U pquinn` = not allowed.
- After delete: `id pquinn` = no such user; `sudo -l -U pquinn` = unknown user; no `/home/pquinn`;
  no leftover `/etc/sudoers.d/*pquinn*`.

### Drill 1 — Gear 3 (Ratatoskr automated) — later, when the referee is built.

### Drill 2 — Backup & Recovery (Category 4), Gear 1 WALK-THROUGH — DONE 2026-12-10
**Host:** srv2 (the control node that pulls and stores srv's backups).

**The backup, understood before trusting it:**
- Driven by Ansible, not a shell script: `fenrir-backup.service` runs `ansible-playbook backup.yml` as `labadmin` nightly at 02:30 via `fenrir-backup.timer` (`Persistent=true` — a missed run fires at next boot). The backup is itself infrastructure-as-code.
- `backup.yml` → role `backup`, `vars/backup.yml`: captures **/etc, /home, /root, /var/log/remote** from srv; archives land on srv2 at `~/fenrir-backups/srv/srv-<iso8601>.tar.gz`, mode 0600, **keep newest 14**.
- Method: on srv, `tar -czf … -C / <relative paths>` → `fetch` to srv2 (fetch verifies checksum) → role lists the archive and asserts every folder is present → prunes to 14. gzip tar, members **relative to /** (leading slash dropped), which is what makes a safe scratch-restore possible.
- Sensitivity: archives hold `/etc/shadow` + private keys → 0600, kept out of git.

**Restore test (the heart — proved restorable, no production touched):**
- Newest archive `srv-20261210T023004.tar.gz` (confirms the 02:30 timer fired). `gzip -t` OK; 2178 entries; listing showed etc/ home/ root/ var/log/remote/. Extracted into a private scratch dir on srv2; `etc/hostname` ("srv") and `etc/postfix/main.cf` (29,614 B) came back non-empty. **PASS** — the standing DR "untested restore" gap is closed for a scratch restore. Scratch removed afterward (held shadow + keys).

**Restore runbook written:** `Fenrir_Restore_Runbook.md` — quarterly restore test (= the Section A run above), plus single-file / whole-service / full-host-rebuild procedures and the pull-model restore path (srv2 → srv, since srv holds no key for srv2).

**Gaps:** 3-2-1 not met — both copies live on the one laptop, so an **off-host SSD copy** is the open DR item. No automated restore test yet (a natural future Ratatoskr fault / a scheduled scratch-restore that alerts on gzip/extract failure = silent-archive-rot detection). If new stateful data ever lands outside the four backed-up paths, add it to `backup_paths` or it won't be in the archive.

### Drill 2 — Gear 2 SOLO SCENARIO (Jason, on his own)
**Task (on srv2):** (a) do a **single-file restore end to end** (runbook Section B) — restore last night's `/etc/chrony.conf` (or another known config) from the newest srv archive into scratch, review it, and stage it to srv's `/tmp` — WITHOUT overwriting production; state where on srv it would be installed and which service to restart. (b) Run `ansible-playbook backup.yml --check` and explain what `--check` does and why a backup still reports "changed."
**Success check:** the scratch copy extracts non-empty and is the right config; the install path on srv and the service to restart can be named; `--check` completes without creating a new archive; scratch cleaned up after.

### Drill 2 — Gear 3 (Ratatoskr automated) — later: a scheduled scratch-restore that alerts on gzip/extract failure (silent-archive-rot detection).

### Drill 3 — Monitoring, Logging & Alerting (Category 3), Gear 1 WALK-THROUGH — DONE 2026-12-10
**Hosts:** siem (Wazuh manager); ws (agent 006 "fedora") as the test subject.

**Gear-1 health pass (the daily "is the SOC itself healthy" sweep) — all green:**
- **Health snapshot:** daemons running, manager `active`, enrolled agents reporting (srv / pump-master / frac-master / srv2 Active; some OT agents expected-down).
- **Capacity:** CPU / mem / disk headroom on siem fine; `/var/ossec` has room; no runaway growth.
- **Log review:** alerts flowing to `alerts.log` / `alerts.json` and the indexer. Only recurring noise is `wazuh-modulesd:content-updater` CVE-feed timeouts — **expected**: siem is isolated and can't reach the feed (its own to-do; unrelated to alerting).

**Step 4 — "alert when an agent drops" (the blind-spot detection) — and the finding:**
- **Why it matters:** an agent that stops reporting is a monitoring blind spot — and a dead agent is a classic attacker move (kill the sensor, then act unseen).
- **Original plan:** custom rule 100500 chaining Wazuh's built-in **rule 504** ("agent disconnected"), level 10.
- **FINDING — the built-in disconnection alert is broken in Wazuh 4.14.10-rc2.** Verified exhaustively: agent flips to Disconnected (confirmed via `agent_control -l`), `wazuh-monitord` running, `monitord.monitor_agents=1`, `agents_disconnection_time=30s`, raised `agents_disconnection_alert_time` 0→10s, restarted the manager, held a clean active→disconnected transition 5+ minutes — **zero** rule 504 or 100500 in `alerts.log`/`alerts.json`, and **no** monitord disconnection line in `ossec.log`. Status tracking (remoted/DB) works; monitord's *alert generation* produces nothing. Root cause: the classic monitord disconnection alert is non-functional in this RC. (Portfolio-worthy: found + documented an upstream alerting regression with evidence, then engineered around it.)
- **What was built instead (vendor-independent):** a timer-driven detector that parses `agent_control -l`, logs state-change lines, and feeds Wazuh via a custom `localfile` + decoder + rules — **100501** (agent_disconnected, level 10, **T1562.001** Defense Evasion / Disable or Modify Tools) and **100502** (agent_reconnected, level 3). Full build + all code: **Fenrir_Drill3_AgentWatch_Detection.md**.
- **Verified two ways:** `wazuh-logtest` fired 100501 at level 10 with fields resolved ("agent fedora (006) stopped reporting", `mail: True`); then a **live** test — stopped ws's agent → 100501 fired in `alerts.log`; started it → 100502. End-to-end through timer → log → logcollector → decoder → rule → alert.
- **Lesson:** never assume a stock control actually works — verify it fires; and detection engineering (choose a data source, parse it, map to MITRE, set severity) beats a stock rule when the stock rule is broken. `mail: True` also answered the original "will it even email" question — level 10 clears the email threshold.
- **Config left behind:** reverted `agents_disconnection_alert_time` to its original `0` (that path is unused now); left `agents_disconnection_time` at **30s** for fast lab detection — production would lengthen it (minutes) to ride out brief blips, trading detection latency for fewer false alarms, since the detector keys off that "Disconnected" state.

### Drill 3 — Gear 2 SOLO SCENARIO (Jason, on his own)
**Task:** (a) **Fire the detection on a different agent** — stop the **blender** agent (005), watch `alerts.log`, and confirm **rule 100501** fires naming `blender` (not fedora); then restart it and confirm **100502**. (b) **Health/capacity half** (the Gear-1 skills, solo): report siem's free space on the `/var/ossec` (log) partition with `df -h`, and check whether log rotation is configured for `/var/ossec/logs` (the Wazuh `<logging>`/`<global>` rotation settings in `ossec.conf`, or a logrotate drop-in).
**Success check:** 100501 fires with `target_name=blender` and 100502 on recovery; siem's `/var/ossec` headroom and whether/how logs rotate can be stated. Restore blender's agent to Active when done.

### Drill 3 — Gear 3 (Ratatoskr automated) — later: a fault that silently stops a random agent; the referee checks the trainee notices the drop (via the 100501 alert / dashboard), names which host went dark, and explains the blind-spot risk — then scores time-to-detect.

### Drill 4 — Server & OS / Services (Category 2), Gear 1 WALK-THROUGH — DONE 2026-12-10
**Host:** srv (DMZ — runs the app services: wellportal, mail, proxy, time).

**The three independent levers (people conflate the first two):**
- **enabled** = starts at boot (a symlink in `multi-user.target.wants/`, created by `systemctl enable`).
- **active/running** = up right now.
- **`Restart=`** (in the unit) = self-heals after a crash. Independent of the other two.
A real "are the services OK" check verifies all three, not just "is it up."

**Inventory (srv):** `systemctl --failed` = 0; chronyd / dovecot / postfix / squid / wellportal all **running AND enabled** — matched, so no reboot surprise. Gotcha nailed: `list-unit-files` prints `UNIT STATE PRESET`; the 2nd column (`disabled` for the app services) is the *vendor preset*, NOT the live state — the 1st column (`enabled`) governs. Only chronyd is on-by-preset; the rest were explicitly enabled (correct).

**Unit anatomy (`systemctl cat wellportal`):** `After=network.target` (ordering only — the *weak* form; `network-online.target` + `Wants=` is the strong form for apps needing a reachable network at launch); `Restart=on-failure` (self-heal present); `WantedBy=multi-user.target` (the enable hook); **`User=root`** — the finding (below). Flask debug mode off (good — debug on = RCE).

**Live self-heal demo (the payoff):** `kill -9` the MainPID (SIGKILL = non-clean exit = a "failure"; a `systemctl stop` would NOT trigger `Restart=`, because it's intentional). Caught it mid-recovery (`activating (auto-restart) (Result: signal)`), then it landed: MainPID 966→9791, **NRestarts=1**, active. Nuance: `Restart=` is rate-limited (`StartLimitBurst=5` / `StartLimitIntervalSec=10s`) — a crash-looping service burns its burst then stays `failed`, which is exactly why the Drill-3 agent-drop alert matters (auto-restart covers transients; a truly broken service needs a human).

**FINDING — `wellportal` runs as `User=root`.** A web-facing app as root means popping the app = root on srv. Least-privilege fix = a dedicated unprivileged `wellportal` account via a drop-in override. NOTE: wellportal is also the deliberate attack *target*, so root may be intentional (a web-exploit drill would then yield root). Decision for Jason: harden it, or document it as an intentional root-yielding target. The Gear-2 solo practices the hardening either way.

### Drill 4 — Gear 2 SOLO SCENARIO (Jason, on his own)
**Task (on srv):** harden a service to least-privilege WITHOUT editing its original unit file. (a) `sudo useradd --system --no-create-home --shell /usr/sbin/nologin wellportal`. (b) `sudo chown -R wellportal:wellportal /opt/wellportal`. (c) drop-in: `sudo systemctl edit wellportal.service` → `[Service]` / `User=wellportal` (overrides without touching the vendor unit), then `daemon-reload` + restart. (d) Verify it still serves AND still self-heals.
**Success check:** `systemctl show -p User --value wellportal` = `wellportal`; `systemctl status` shows the process as that user (not root); `curl -s localhost:8000` still returns the portal; `kill -9` the PID → it auto-restarts (NRestarts increments). To keep wellportal as an intentional root target, do the exercise on `squid` instead and document wellportal's root as deliberate.
**Concepts:** drop-in overrides (never edit vendor units), dedicated service accounts, `daemon-reload`, verifying both function and resilience after a change.

### Drill 4 — Gear 3 (Ratatoskr automated) — later: inject a service fault (mask a unit, break an ExecStart path, or crash-loop a service into its StartLimit) and score whether the trainee finds the down service, diagnoses why `Restart=` didn't save it, and recovers it.

### Drill 5 — Networking & Name Services (Category 6), Gear 1 WALK-THROUGH — DONE 2026-12-10
**Host:** ws (ENT workstation, 10.60.0.20/24) looking outward. Doubles as CCNA reinforcement.

**Addressing + routing (the address-vs-route decision):**
- `ip -br addr`: ens33 = **10.60.0.20/24** → ENT zone = 10.60.0.0/24 (/24 = 254 usable, .0 net, .255 bcast).
- `ip route`: **two routes, and the decision between them is the whole CCNA routing concept.** `10.60.0.0/24 … scope link` = the **connected route** (in-subnet → reach directly via ARP, L2, no router). `default via 10.60.0.1` = the **gateway of last resort** (off-subnet → hand to OPNsense, L3). Host asks one question per packet — "is the destination in its /24?" — and picks direct vs gateway by longest-prefix match.
- Gateway `10.60.0.1` is **also** the DNS server — OPNsense is router + resolver (normal for a small site).

**Name resolution — the finding (`getent` vs `dig` told different stories):**
- `getent hosts srv` resolved `srv → srv.fraclab.lan → 10.70.0.10`, but `dig srv.fraclab.lan @10.60.0.1` returned **NXDOMAIN with the root zone's SOA**. Reason: `getent` walks nsswitch (`files` first) and found srv in **`/etc/hosts`**; `dig` asks DNS only, and DNS has nothing. 
- **FINDING: there is no internal DNS zone for `fraclab.lan`.** Unbound isn't authoritative for it, so internal lookups recurse to the public internet root (hence NXDOMAIN + root SOA). Two problems: (1) name resolution leans on per-host `/etc/hosts` (drifts, doesn't scale — only `srv` was in ws's file); (2) **internal `*.fraclab.lan` queries leak outbound to public DNS** and couple internal resolution to internet reachability. Fix: Unbound host overrides / local authoritative zone (+ reverse, + DHCP-pushed `search fraclab.lan`); FreeIPA long-term. External forwarding itself is healthy (`cisco.com` resolved via OPNsense).
- CCNA: authoritative vs recursive; DNS status codes (NXDOMAIN vs NOERROR+answer vs SERVFAIL); the SOA names who owns the namespace.

**Routing + segmentation across zones (the "ping lies through a firewall" lesson):**
- `ping 10.60.0.1` (same subnet) OK, direct L2. `ping 10.70.0.10` (srv, DMZ) = 100% loss; `traceroute` = all `* * *` **including hop 1** → OPNsense drops ICMP and won't emit TTL-exceeded, so ICMP/traceroute go blind. **Ping failing ≠ host down.**
- Tested the real services with TCP (`nc -zv`): **993 (IMAPS) and 587 (submission) OPEN** — srv was reachable all along; only ICMP was filtered. Route + firewall permit both fine.
- **FINDING: SSH (22) ENT→DMZ is OPEN from the workstation** (predicted blocked; it Connected). Any ENT host — including a phished/compromised workstation — can reach management SSH on the DMZ server: a direct lateral-movement enabler (ties straight to the saved-for-last ENT→DMZ→CC→Pump Master drill). Fix: scope ENT→DMZ:22 to an admin host/subnet (OPNsense rule) or srv's host firewall; don't allow it from the whole user LAN.
- CCNA: stateful filtering = permit specific services + implicit-deny; ICMP vs TCP reachability; the live face of ACL logic.

### Drill 5 — Gear 2 SOLO SCENARIO (Jason, on his own)
**Part A — map the real ENT→DMZ policy (segmentation):** from ws, `nc -zv -w3 10.70.0.10 <port>` across 22, 80, 110, 143, 443, 587, 993, 3128, 8000; write the exact open-port allow-list and map each to its service, flagging segmentation concerns (e.g. 22). _Success:_ the resulting allow-list states which ports ENT→DMZ permits and why each should or shouldn't be open.
**Part B — fix the DNS finding in OPNsense (name services):** add Unbound **host overrides** for srv/srv2/siem (+ IPs) and push a `search fraclab.lan` via DHCP. _Success:_ `dig srv2.fraclab.lan @10.60.0.1` returns **NOERROR + an A record** (not NXDOMAIN to root), and `getent hosts siem` works from ws with no `/etc/hosts` entry.

### Drill 5 — Gear 3 (Ratatoskr automated) — later: inject a name-resolution or routing fault (break the resolver, drop a host override, add a bad static route) and score whether the trainee distinguishes "DNS vs route vs firewall" and fixes the right layer — the exact `getent`-vs-`dig`, `ping`-vs-`nc` discrimination this drill taught.

### Drill 6 — Patching, Updates & Change Management (Category 5), Gear 1 WALK-THROUGH — DONE 2026-12-11
**Hosts:** ws (patch posture) + srv2 (Ansible control node / Git repo `~/fenrir-lab`) + srv (dry-run target).

**Patch posture (ws) — triage by severity, not count:**
- `dnf check-update` = many pending; `dnf updateinfo list --security` = two Fedora advisories, all **Moderate** (libreoffice, samba, qt6, freerdp/libwinpr, thunderbird…). No Critical/Important = no fire drill, but Moderate security fixes shouldn't linger. Thunderbird prioritized (processes untrusted external content — the Drill-4 phishing target). Apply just security with `dnf upgrade --security`; leave cosmetic bumps for a window.
- Reboot awareness: `needs-restarting -r` (dnf-utils) — "patched but not rebooted" on kernel/glibc is a false sense of safety.

**Change management as code (srv2 = control node, `~/fenrir-lab` = Git repo with an `origin` remote):**
- **Anti-pattern spotted:** home dir littered with `Fenrir_Ansible_*_v2/v3.tar.gz`, `Heimdall_source_v1..v4` — versioning-by-tarball (no diff, no "why", no clean rollback). Git replaces all of it. (Cleanup item.)
- **Audit trail:** 15 commits, descriptive messages, pushed to `origin` (offsite). The right pattern.
- **Drift detected** (`git status -s`): ` M ansible/inventory.ini`, ` M heimdall/alerts.py`, ` D open-vm-tools.yml` (root copy; reorg into ansible/), `?? drills/2026-12-01-phase7-validate.md` — all uncommitted. Status columns: 2nd col = working tree; ` M`/` D` = unstaged modify/delete, `??` = untracked.
- **The inventory diff caught a design-vs-reality gap:** the uncommitted change documents the VMware/CML migration (OOB 192.168.56.0/24 → in-zone; srv2 now 10.60.0.11 ENT) and states management is **"scoped to srv2, SSH only, logged."** But Drill 5 proved ws (a plain ENT workstation) can SSH to srv in the DMZ → **the written intent and the firewall disagree.** Strengthens the ENT→DMZ:22 finding (gap against stated design, not opinion). And the migration note sat uncommitted = that record + the stated control would vanish if srv2 died.

**The two review gates (review before applying):**
- `--list-hosts`: harden.yml targets **`all` = 7 hosts incl. OT** (blender/pumps/pump-master/frac-master + ws/srv/siem). Know the blast radius before connecting; narrow with `--limit`, especially to keep OT out of range.
- `--check --diff --limit srv`: dry-run, writes nothing → **`ok=11 changed=0`** = srv already matches baseline, no drift.
- **The harden role is defensively written** (portfolio highlight): guard tasks that *"Refuse to run against the attack box,"* *"Refuse to write a rule that would lock out Ansible or the owner,"* *"Refuse to name a group that does not exist here,"* and *"Stop if sshd's effective rule is not the one in vars/harden.yml"* — validates preconditions, refuses dangerous actions, and verifies its own result instead of blindly applying. Mature, safe IaC.

### Drill 6 — Gear 2 SOLO SCENARIO (Jason, on his own)
**Part A — resolve the drift (change management):** on srv2, `git diff` each uncommitted change, then **commit related changes separately** with clear messages (inventory migration note as one commit; open-vm-tools reorg as another; `git add` the untracked drill report), and `git push`. _Success:_ `git status` clean + "up to date with origin/main"; commits on origin.
**Part B — patch the controlled way (ws):** `sudo dnf upgrade --security`, then reboot-awareness (`dnf needs-restarting -r`; reboot if required), then confirm `dnf updateinfo list --security` is empty. _Success:_ security advisories cleared; reboot handled deliberately.
**Stretch:** `ansible-playbook harden.yml --check --diff --limit ws` — see whether ws has drifted, decide whether to let the play correct it (preview → apply).

### Drill 6 — Gear 3 (Ratatoskr automated) — later: inject drift (hand-edit a config the harden play manages, or leave an uncommitted change) and score whether the trainee detects it (`--check` / `git status`), explains it, and resolves it through the managed workflow rather than by hand.

### Drill 7 — Automation & Scripting (Category 8), Gear 1 WALK-THROUGH — DONE 2026-12-11
**Host:** srv2 (automation hub). The lesson isn't "scripting ability" — it's the three properties that make automation trustworthy: **idempotent** (re-run converges, no harm), **observable** (logs what it did), **safe / fails-closed** (stops on error, can't run away).

**Automation inventory (enumerate first):**
- `systemctl list-timers --all` → `fenrir-backup.timer` (custom) among stock timers; notably `apt-daily-upgrade.timer` is active (srv2 is **Debian** — multi-distro fleet: srv Rocky, ws Fedora, all `dnf`). `crontab -l` empty; system cron bone-stock → **single-scheduler discipline** (all custom work on systemd timers, nothing hiding in cron).
- **Live `Persistent=true` demo:** `fenrir-backup` last ran ~34 min after this morning's boot though NEXT was Saturday — the 02:30 run was missed while srv2 was off overnight and systemd fired the catch-up on boot. `Result=success`, built `srv-20261211T043734.tar.gz` (2185 entries, all four paths), self-verified. The Drill-2 Persistent concept caught working in the wild.

**Reading the automation (fenrir-backup units):** `# Managed by Ansible (backup-schedule.yml). Do not edit here.` — the automation is itself IaC (change the schedule via the playbook, not by hand). `OnCalendar=*-*-* 02:30` + `Persistent=true`; service uses **`Wants=/After=network-online.target`** — the *strong* network dep (correct, it must reach srv to pull), a deliberate contrast to wellportal's weak `network.target` in Drill 4. `Type=oneshot`, `User=labadmin`. Scored: idempotent ✓ (Ansible converges — why a playbook beats a raw `tar` script), observable ✓ (journal + the role asserts the archive holds every folder), safe ✓ (oneshot, non-root, network-gated). **Gap:** no `OnFailure=` / staleness alert → the backup-freshness finding.

**Two directives captured (Jason, 2026-12-11):**
1. *"Script to auto-backup if a scheduled backup is missed"* — **already solved** by `Persistent=true` (just observed it fire); a hand script would duplicate systemd and risk a double-run race. The real gap is **detection**, not catch-up → backup-freshness alert (to-do).
2. *"Standardize patch posture across all nodes"* — agreed: inconsistent today (Debian auto-patches, dnf hosts manual). Standard = enterprise auto security-only (`dnf-automatic` to match unattended-upgrades), OT/control hosts **manual, maintenance-window only** (to-do).

**Category 9 (Documentation & Support) — covered in the same stroke:** built a consolidated, color-coded **Findings & Action Register** (HTML dashboard — Red/Yellow/Green/Blue, filter/sort/search) rolling up every finding across the drills, published to a URL and saved to Drive as `Fenrir_Findings_Dashboard.html`. The reader-friendly answer to "the findings are widespread."

### Drill 7 — Gear 2 SOLO SCENARIO (Jason, on his own)
**Task — build the backup-freshness alert end to end** (reuses the Drill-3 detection pattern, closes a real gap). On srv2: a small script finds the newest `~/fenrir-backups/srv/srv-*.tar.gz`, computes its age, and if older than ~26h emits a syslog line (`fenrir_backup_watch: event=stale age_h=NN file=…`); a systemd timer runs it every ~6h; srv2's Wazuh agent ingests it via a `localfile`; a decoder + **rule 100503** (level 10) on the siem manager fires on `event=stale`. _Success:_ temporarily lower the threshold (or `touch -d` an old archive) so the alert fires on siem naming the stale backup; then restore the threshold. Judge the script against the three properties (idempotent / observable / safe).
**Stretch:** add an `OnFailure=` unit to `fenrir-backup.service` that also raises an alert when the backup *run itself* fails (vs just going stale).

### Drill 7 — Gear 3 (Ratatoskr automated) — later: break an automation (mask a timer, point an ExecStart at a missing script, let an archive go stale) and score whether the trainee finds the silent failure, explains which of the three properties it violated, and fixes it the managed (Ansible/Git) way.

### Drill 8 — Security & Hardening (Category 7), Gear 1 WALK-THROUGH — DONE 2026-12-11
**Host:** ws. The proactive mirror of the offensive track: *shrink the attack surface and lock to a baseline before anyone tries* — so detection has less to catch. Method: attack surface → exposure/access → baseline/MAC → local hardening.

**Attack surface (`ss -tlnp` / `-ulnp`) — read the Local Address:**
- Exposed on `0.0.0.0`/`[::]`: **`:22` sshd** (inbound SSH to a *workstation* — questionable surface), **`:5355` LLMNR** and **`:5353` avahi/mDNS** (name-resolution **poisoning vectors** — the Responder attack). Everything else (cupsd 631, resolved stub 53, chronyd 323, the sshd X11 forward 6010) is **loopback-only** = safe.

**Firewall (`firewall-cmd --list-all`) — the root-cause finding:**
- ws is in the **`FedoraWorkstation`** zone, which opens **`ports: 1025-65535/udp 1025-65535/tcp`** — *that's* the "open high ports" the to-do flagged. It's Fedora's desktop convenience default; on a managed net it means **any high-port listener (incl. malware) is instantly LAN-reachable** — which is exactly why 5353/5355 are reachable. Close the range → those become unreachable even while still bound. `services: dhcpv6-client samba-client ssh`. **Firewall is the highest-leverage fix here.** Lesson echo (Drill 5): listening ≠ reachable — the firewall decides.

**Baseline / MAC:**
- `getenforce` = **Enforcing** ✓ (SELinux confining — a solid control in place).
- avahi-daemon **enabled + active** ✗ = **drift from the `avahi off` harden baseline** (Drill-6 commit). `LLMNR=resolve` ✗ (on; should be `no`).

**Findings:** FedoraWorkstation zone opens all high ports (root cause of "open high ports"); avahi/mDNS running against baseline; LLMNR on; inbound SSH on a workstation. One green: SELinux enforcing.

### Drill 8 — Gear 2 SOLO SCENARIO (Jason, on his own)
**Task — harden ws through the harden role (managed, not ad-hoc).** On srv2, edit the harden role so it: (a) removes the `1025-65535/tcp+udp` firewall range and permits only what's needed — **keep `ssh` (Jason's decision 2026-12-11; he uses inbound SSH to ws), drop the rest**; (b) masks + stops `avahi-daemon`; (c) sets `LLMNR=no` via a systemd-resolved drop-in. Then `--check --diff --limit ws` (preview — the Drill-6 gate), apply, and **commit + push** the role change.
**Success check:** `ss -tlnp` + `firewall-cmd --list-all` show the high-port range gone and 5353/5355 unreachable; `getenforce` still Enforcing; a second `--check` = `changed=0` (converged); the fix is a Git commit, not a hand-edit on ws.

### Drill 8 — Gear 3 (Ratatoskr automated) — later: re-open a hardening hole (widen the firewall zone, re-enable avahi/LLMNR, weaken an sshd setting) and score whether the trainee finds it via an attack-surface sweep (`ss` + `firewall-cmd`), explains the exposure, and closes it through the harden role rather than by hand.

### Drill 9 — Documentation & Support (Category 9), Gear 1 WALK-THROUGH — DONE 2026-12-11
**Scope:** the whole folder. This category is the skill *underneath* all the others — systematic problem-solving plus leaving a record a future maintainer (and an employer) can actually use. Rather than a host walk-through, this drill builds and audits the **documentation system** itself.

**The documentation system, as it now stands:**
- **Drill logs:** this file (sysadmin track) + `Fenrir_AttackDefense_Writeups.md` (offensive/defensive) + command companions.
- **Runbooks:** `Fenrir_Restore_Runbook.md`, `Fenrir_Disaster_Recovery_Plan.md`, `Fenrir_Hardening_Cleanup_Runbook.md`, the rename procedure — each in a discovery → do → verify → rollback shape.
- **Live, reader-friendly views:** `Fenrir_Findings_Dashboard.html` (color-coded findings) and `Fenrir_Network_Map_Living.html` (topology + layers) — the answer to "the findings are widespread, consolidate them."
- **New this drill:** `Fenrir_Asset_Inventory.md` (the consolidated host enumeration the drills kept leaning on) and `Fenrir_INDEX.md` (a navigable map of the entire folder — start-here).
- **Designs/build-plans** captured so parked work is build-ready, not lost.

**The "support" half — troubleshooting methodology, demonstrated across the track (and reusable):**
- `getent` vs `dig` (Drill 5) — "it resolves" ≠ "DNS has a record."
- `ping` vs `nc` (Drill 5) / `ss` vs `firewall-cmd` (Drill 8) — bound/listening ≠ reachable; the firewall decides.
- `--list-hosts` + `--check --diff` before apply (Drill 6) — know the blast radius, preview the change.
- enabled vs active vs `Restart=` (Drill 4); the three automation properties (Drill 7).
These are a repeatable diagnostic playbook, not one-offs — the real transferable skill.

### Drill 9 — Gear 2 SOLO SCENARIO (Jason, on his own)
**Task:** (a) **Fill every `_confirm_` cell** in `Fenrir_Asset_Inventory.md` from the actual hosts — OS via `/etc/os-release`, IPs via `ip -br a`, agent IDs via `agent_control -l` — practicing enumeration + documentation together. (b) **Write one new runbook** for a recurring task that lacks one (e.g. "onboard a new host + enroll its Wazuh agent"), in the same discovery → do → verify → rollback shape as the existing runbooks.
**Success check:** the inventory has no `_confirm_` left; the new runbook is complete enough that someone else could follow it unaided.

### Drill 9 — Gear 3 (Ratatoskr automated) — later: hand the trainee a vague "ticket" (a symptom, no cause) and score whether they diagnose it with the right tool from the methodology above, fix it, and **write it up** so the next person doesn't re-solve it.

---

## ✅ Sysadmin drill track — COMPLETE (all 9 categories, 2026-12-11)
Nine walk-throughs, each covering one category (drills were run in a practical order, not category-number order):
- Drill 1 → User & access management
- Drill 2 → Backup & recovery
- Drill 3 → Monitoring, logging & alerting
- Drill 4 → Server & OS / services
- Drill 5 → Networking & name services
- Drill 6 → Patching, updates & change management
- Drill 7 → Automation & scripting
- Drill 8 → Security & hardening
- Drill 9 → Documentation & support

Gear-2 solos are banked for Jason to run; Gear-3 (Ratatoskr) builds later. Next: finish the saved-for-last offensive / fault-injection drills.

_(Each entry records the task, walk-through notes, the solo scenario + success check, and the
Ratatoskr automated version once built. These scenarios also feed the portfolio slides so employers
see exactly what's been practiced.)_
