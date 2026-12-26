# Fenrir Lab — Privilege Escalation #3: PwnKit (CVE-2021-4034), Detection on a Patched Fleet (write-up)
_2026-12-12 · write-up 009 / Drill 5 priv-esc track, path #3. A known-CVE local-root (polkit `pkexec`, "PwnKit") run as a DETECTION exercise against an already-patched host — not a live exploit. Vuln-mgmt evidence → sensor pivot → journald-based detection. Can fold into Fenrir_AttackDefense_Writeups.md as write-up 009._

## Why this build (vs the alternatives)
Three ways to stage a known-CVE local-root drill. Chose **detection against the patched fleet (C)**:
- **A — purpose-built vulnerable target** (old container/VM): gets a real root pop, but on an artificial box that isn't part of the real environment; the exploit theatre adds little over the detection.
- **B — build a vulnerable `pkexec` from source on ws**: real root on ws, but compiling 2021-era polkit on a 2026 Fedora 45 toolchain (mozjs/autotools churn) is a time sink, and "an admin deliberately built an old vulnerable version" is a rare real-world scenario.
- **C — detection on the patched fleet (chosen):** ws is Fedora 45 / polkit-127, many versions past the fix, so a vulnerable downgrade isn't even installable. The realistic scenario is an attacker throwing a public exploit at an already-patched host — and the transferable skill is *seeing the attempt*, not re-creating a four-year-old bug. Matches the lab's actual patch posture.

## Vuln-management evidence (the patch-hygiene win)
- `rpm -q polkit` → **polkit-127-5.fc45**. CVE-2021-4034 was fixed in **polkit-0.120** — ws is far past it, not vulnerable.
- `dnf --showduplicates list polkit` → only 127-5 on offer; a 2021 vulnerable RPM won't install on FC45 (glib / mozjs / glibc ABI gap). The easy downgrade road is closed — a direct consequence of keeping the fleet current.
- `pkexec` is SUID root (`-rwsr-xr-x root root`) — normal; the fix is in the code, not the perms.

## The detection problem + the auditd detour (a real finding)
PwnKit's cleanest signature is an `execve` of `/usr/bin/pkexec` with an **empty argument vector (argc==0)** — something no legitimate call produces. The natural sensor is auditd. **auditd execve capture would not work on this FC45 host:**
- Tried three rule forms — path+perm (`-F path=/usr/bin/pkexec -F perm=x`), inode watch (`-w /usr/bin/pkexec -p x`), and explicit execve syscall rules (`-S execve -F exe=/usr/bin/pkexec`, b64+b32). All loaded (confirmed in `auditctl -l`), but **none produced SYSCALL/EXECVE records** — `ausearch -k pwnkit` and `ausearch -c pkexec` stayed empty across repeated real pkexec runs.
- `auditctl -s`: `enabled 1` but `failure 1`, `backlog_limit 64` (tiny) — syscall auditing isn't effectively materializing execve events on this host (almost certainly not booted with `audit=1`). Fixable, but parked as a follow-up.
- **Lesson (systematic-debugging):** confirm the data source actually carries the event *before* building rules on it. Three rule rewrites were wasted motion until `ausearch -c pkexec` proved the execve simply wasn't there.

## The detection shipped (journald — the sensor that works here)
`pkexec` logs every invocation to the journal, and the ws agent already forwards journald (from the MITM drill, Drill 3). The existing reader filtered `_COMM=arpwatch` only, so added a second journald localfile filtered `_COMM=pkexec`. Two manager rules:
- **100530 (level 7, T1548.001):** `program_name pkexec` + `Executing command` → **visibility** on every pkexec-to-root. **Proven live** — a real `pkexec /usr/bin/id` as keith fired it (`pkexec: a command was executed as root via pkexec`).
- **100531 (level 12, T1068):** `program_name pkexec` + the documented PwnKit log strings (`variable was not found the /etc/shells`, `contains suspicious content`, `GCONV_PATH`) → the **exploit-attempt alarm**. **Proven via `wazuh-logtest`** with the public PwnKit signature line (`pre-decode program_name=pkexec` → rule 100531, level 12).

## The honest limitation (patched-box caveat)
On a patched pkexec a real PwnKit attempt is **near-silent** — the fix rejects the argc==0 call early and emits little to the journal. That's the whole point of the patch, but it means journald detection of a *failed* attempt on a *patched* box is weak. The robust sensor for the raw abnormal execve is **auditd** — exactly what wasn't working here. Follow-ups logged in the to-do:
1. Fix auditd execve capture on ws (boot with `audit=1`, raise `backlog_limit`), then add an auditd-backed rule for the argc==0 pkexec signature — the complete detector.
2. 100531 as written catches a *vulnerable* host loudly (the SHELL/suspicious-content lines fire at volume during a working exploit), which is the higher-value case: the vulnerable window before a patch lands. The staged (non-firing) `/etc/audit/rules.d/pwnkit.rules` is left in place for when auditd is fixed.

## Portfolio value
"A public local-root CVE (PwnKit / CVE-2021-4034) was treated as a detection exercise against an already-patched fleet: the patch evidence was documented, the intended auditd sensor was found not to be capturing execve on that host, the work pivoted to journald, and two Wazuh rules were shipped — pkexec-to-root visibility and the PwnKit exploit signature — validating the high-severity one with the documented IOC. The honest gap was then named: patching makes a failed attempt low-signal, so auditd execve monitoring is the compensating control to restore." Vuln-management + detection engineering + sensor-validation discipline + candor about coverage limits.
