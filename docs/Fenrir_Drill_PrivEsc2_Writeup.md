# Fenrir Lab: Privilege Escalation #2: Writable Root-Run Script (write-up)
_2026-12-12 · write-up 008 / Drill 5 priv-esc track, path #2. keith (no sudo) → root via a world-writable script executed by a root systemd timer. Red → FIM detection → fix. Can fold into Fenrir_AttackDefense_Writeups.md as write-up 008._

## Premise
Continues the kill chain: the attacker holds the phished **keith** account on **ws** (ENT) with **no sudo** (the Drill-5 sudo-GTFOBin grant was removed). Objective: local root by a second, independent path: proving one foothold yields multiple escalation routes when host hygiene slips.

## The vuln (planted)
A "maintenance" script `/opt/maint/cleanup.sh` left **world-writable (`0777`)** and executed as **root** by a systemd timer (`fenrir-maint.timer` → `fenrir-maint.service`, **no `User=`**, every 2 min). The classic sloppy-admin `chmod 777` on a root-run job. MITRE **T1053** (Scheduled Task/Job) + **T1548** (Abuse Elevation Control Mechanism).

## Red: keith → root
1. **Enumerate** (living off the land, no sudo):
   - `find / -xdev -type f -perm -0002 ! -type l 2>/dev/null` → surfaced `/opt/maint/cleanup.sh`
   - `systemctl list-timers --all` + `systemctl cat fenrir-maint.service` → `ExecStart=/opt/maint/cleanup.sh`, **no `User=`** ⇒ runs as root
   - Two facts = root: *user-writable* + *run by root*. (The 2-min timer also doubles as the delivery clock: no reboot/nightly-cron wait.)
2. **Inject** (keith can write the file): appended `cp /bin/bash /tmp/rootbash && chmod 4755 /tmp/rootbash`.
3. **`nosuid` wrinkle (real-world adaptation):** `/tmp/rootbash -p` ran as **keith, not root**. Cause: `/tmp` is mounted **`nosuid`** (Fedora default, `findmnt /tmp` → `rw,nosuid,nodev,seclabel`), so the kernel ignores the SUID bit there. Re-aimed the payload at the root fs: `cp /bin/bash /opt/.rootbash && chmod 4755 /opt/.rootbash`.
4. **Root:** after the next timer tick, `/opt/.rootbash -p` → `id` = `uid=5105(keith) … euid=0(root)`, `whoami` = `root`. Local root from a no-sudo account.

## Blue: FIM / syscheck detection
- **Agent (ws):** added `/opt/maint` to syscheck with `check_all="yes" realtime="yes" report_changes="yes"` in `ossec.conf`. Agent log confirmed `Directory set for real time monitoring: '/opt/maint'` and `Real-time file integrity monitoring started`.
- **Manager (siem):** custom rule **100520** (level **12**, `if_group syscheck`, `field name="file" type="pcre2" ^/opt/maint/`, MITRE T1053/T1548), appended as a new group at EOF of `local_rules.xml`.
- **Proof:** keith's tamper fired **100520 in realtime**. The alert carried before/after hashes, **`Permissions: rwxrwxrwx`** (root cause visible right in the event), and a **`What changed:`** diff showing the literal injected line:
  ```
  What changed:
  6a7
  > # tamper test 1797089172
  ```
  That's `report_changes` earning its keep: it reports "here's the attacker's line," not just "the file changed."

## The gap plain FIM leaves (enhancement, noted not built)
`realtime` FIM reports **that** the file changed, not **who** changed it, and restoring the script as root re-fired 100520, indistinguishable at the rule level from an attacker's edit. The level-up is **`whodata="yes"`** (auditd-backed), which stamps the acting UID (keith) on the change. Parallels the Drill-5 note that in-program shell escapes need auditd `execve` monitoring. Worth a future "who-data" pass across the high-value root-run paths.

## Fix (verified)
- `chown root:root` + `chmod 0755 /opt/maint/cleanup.sh` (root-owned, not writable by others); `chmod 0755 /opt/maint` (dir not writable, so the file can't be swapped out either).
- Removed the planted SUID shells (`/opt/.rootbash`, `/tmp/rootbash`).
- **Verified closed:** as keith, `echo 'x' >> /opt/maint/cleanup.sh` → `bash: /opt/maint/cleanup.sh: Permission denied`. The write that popped root twice is now refused.
- Deeper options (not required to close it): run the unit as a dedicated non-root service account if it doesn't truly need root, and/or add a systemd sandbox (`ProtectSystem=strict`, `ReadOnlyPaths`). The `fenrir-maint` timer was left in place, now correctly permissioned, as a benign maintenance unit.

## Portfolio value
"From a no-sudo foothold, root was reached on a hardened Fedora host by overwriting a world-writable script executed by a root systemd timer, adapting around a `nosuid /tmp` mount that blocked the usual SUID drop, so a realtime FIM detection was then built that caught the tamper with a full content diff, and the `whodata` enhancement needed to attribute the change to the acting user was documented." An independent second privesc path off the same phishing foothold (the first was a sudo/GTFOBins misconfiguration, Drill 5 / write-up 005).
