# Fenrir Lab — IT Troubleshooting Methodology
_Governance / methodology doc. The standing method behind every drill in the lab (networking, sysadmin, security). The transferable skill an employer is buying is **the method**, not a memorized fix — this doc writes it down so the drills have something to exercise against. House style: the method, then the frameworks, then how it's practiced in Fenrir._

## 1. Why a method
Under pressure, the instinct is to start changing things. That's how a one-variable problem becomes a three-variable mess. A disciplined method is faster *because* it prevents guessing: it localizes the fault before touching anything, changes one thing at a time, and leaves a record. It also maps directly to how real NOC/SOC/OT teams work a ticket.

## 2. The core loop
1. **Define it precisely.** What exactly fails, from where to where, in which direction? "The internet is down" is useless; "ws can reach 10.60.0.x but nothing beyond ENT" is actionable. Scope it: one host or many? one service or all? one direction or both? since when, and what changed?
2. **Reproduce it.** Get a single command that fails the same way every time (`ping`, `curl`, `ssh`, a service probe). That reliable failing test is the instrument — a fix can't be confirmed without it.
3. **Isolate the fault — divide the path.** Don't inspect everything; bisect. Walk the layers bottom-up (link → addressing → gateway → routing → name resolution → policy/application) or split the path in half and test the midpoint. Find the **first** place it breaks; everything upstream of that is innocent.
4. **Hypothesize, then change one thing.** Form a specific guess ("the ACL on OT-R1 is dropping this"), make exactly one change, re-run the test, observe. Never shotgun multiple changes — otherwise it's impossible to know which one worked, or what new problem it introduced.
5. **Confirm with the same test.** Prove the fix reproduces as success, not just "seems better." Then check that nothing adjacent broke.
6. **Document root cause + fix.** One or two lines: what was actually wrong (not the symptom) and what resolved it. This is what the drill write-ups and the IR/change records are built from, and it's what turns a fix into institutional knowledge.

## 3. Frameworks to localize fast
- **Top-down vs bottom-up the OSI stack.** Bottom-up (cable/link → IP → transport → app) when infrastructure is the suspect; top-down (app → down) when a single app misbehaves on an otherwise-healthy host. Start from the end least trusted.
- **Divide and conquer.** Test the middle of the path first (a `traceroute`, a ping to the gateway vs a ping past it) to halve the search space each step — the capstone networking skill.
- **Follow the path.** Trace the request end to end and name every device/layer it crosses; the fault is at the first hop that fails. In Fenrir: host NIC → local switch/VLAN (OT-SW1) → gateway (OPNsense `.1` for IT, OT-R1 `.1` for OT VLANs) → inter-zone routing + ACLs (OT-R1) → firewall policy (OPNsense) → service host.
- **Compare to a known-good.** A second host, a prior config, a snapshot — difference isolates cause. (The lab's Git source-of-truth and config backups exist for exactly this.)
- **Recent-change-first.** Most faults correlate with the last change. Check the change log / `git log` / `ansible-playbook --check` drift before deep forensics.
- **The IP-vs-name split.** `ping <IP>` works but `ping <name>` fails ⇒ DNS, isolated in seconds. Keep this reflex.

## 4. Discipline rules
- **Evidence over assumption.** Deal in what a command or log *shows*, never what is assumed — read the actual state (`ip a`, `show ip route`, hit counters, the live firewall log) before concluding. (This is the lab's standing "hard facts, not guesses" rule applied to diagnosis.)
- **One change at a time**, and note the pre-change value so revert is exact.
- **Don't lock yourself out.** Keep a second way in (console, OOB) before touching the path currently connected over — especially ACL/firewall/routing changes.
- **Know when to stop and escalate.** Time-box it. If bisection reaches a layer that can't be resolved, escalate *with the evidence* (what was tested, what was seen, where it breaks) — a good hand-off is itself a skill.
- **Symptom ≠ root cause.** Restarting a service that "fixed it" without knowing why means it'll be back. Chase the cause.

## 5. How it's practiced in Fenrir
- **Networking faults** → `Fenrir_Networking_Drills.md` (N1–N7: host → LAN → VLAN → router/switch → ACL → firewall → end-to-end capstone).
- **Sysadmin faults** → `Fenrir_Sysadmin_Drills.md`, and (planned) the **Ratatoskr** referee that injects reversible faults and grades the diagnosis.
- **Security incidents** → the attack/defense write-ups + `Fenrir_IR_Plan.md` (the IR plan is this method under incident conditions: scope → contain → eradicate → recover → document).
- **Command recall** → `Fenrir_Command_References.md` for the Linux/Cisco/PowerShell syntax once the *method* has determined what to run.

## 6. The one-line version
**Define → reproduce → bisect the path → change one thing → confirm → write it down.** Memorize the loop, not the fixes; the loop works on a problem never seen before.