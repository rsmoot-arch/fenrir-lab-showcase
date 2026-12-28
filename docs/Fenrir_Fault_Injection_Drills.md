# Fenrir Fault-Injection (Break/Fix) Drills

*Created 2026-12-02. A self-service troubleshooting range: a tool injects a realistic fault into
the lab, hands the operator a task that makes the fault blatant, to diagnose and fix. Builds
diagnostic muscle across networking, switching, routing, firewall, Linux, and "hardware."*

---

## Design decision — why it's automated and self-contained

The drill has to be **blind** (the operator shouldn't know which fault fired) and an assistant **can't inject
faults live**, because every change an assistant makes is a visible tool call it has to surface — which
would spoil the drill, and would also create a dependency on an assistant being in the loop.

**So the model is a self-contained runner the operator runs:**
- The operator launches it → **it** picks a random scenario and applies the fault → the answer is sealed
  until it is requested.
- No assistant is **ever in the runtime loop**, which makes the permission problem disappear entirely.
- The assistant's role: **build the catalog + runner once**, then **coach** at runtime (the operator pastes
  symptoms, the assistant guides Socratically) and **review** the method afterward.

Blindness comes from the runner's own randomizer at run time — the operator installs it, but doesn't
know which fault fires on a given run unless the state file is read (honor system + a `reveal`
command).

---

## Architecture

**Lives on srv2** — it already has Ansible + SSH to the whole fleet and is the control node. Kali
stays out of it (attack box, not a managed target).

**It reaches targets the same ways the lab is already managed:**
- Linux hosts → Ansible / SSH (nmcli on NetworkManager hosts; netplan on Blender).
- OPNsense → the firewall API (same pattern already used for rules).
- CML routers/switches (OT-R1, OT-SW1) → IOS CLI over SSH (or the CML API).

**Scenario record (data):** each scenario is
`{ id, category, level, target, trigger, break, restore, verify, hints[], answer }`.

**Runner commands:**
- `drill start [--category X] [--level N]` → snapshots the current good value, injects a random
  matching fault, prints the **task card**.
- `drill hint` → next graduated hint.
- `drill verify` → checks whether the fix matches known-good.
- `drill reveal` → shows the answer.
- `drill restore` → cleanly undoes the fault from the snapshot.
- `drill status` / `drill log` → active drill, elapsed time, history, score.

**Safety (non-negotiable):** every `break` captures the exact pre-change value *first* (the file,
the config line, the firewall-rule enabled-state, the router running-config) so `restore` is an
exact reverse and nothing is stranded. Reuses the "known-good baseline" idea from the existing
audit playbooks (harden-audit, etc.): audits check compliance, drills inject faults, both lean on
the same baseline.

**The trigger is the point.** The runner hands the operator a realistic job; the fault surfaces when they
tries it. No guessing whether a drill is even active.

---

## Difficulty ladder

- **L1** — one obviously-wrong value: wrong IP, wrong subnet mask, wrong gateway, interface down.
- **L2** — a stopped service, wrong file permission, expired password, a dropped container.
- **L3** — a changed firewall rule, wrong VLAN, a shut router subinterface, a missing static route.
- **L4** — subtle/layered: an ACL that blocks one port, MTU mismatch, duplicate IP, bad DNS resolver.
- **L5** — combinations and intermittent faults (two small things at once; a flapping interface).

---

## Seeded catalog (L1–L3 to start; grows over time)

Hosts: pumps 10.1.1.10 (NetworkManager), blender 10.1.1.11 (netplan), frac-master 10.55.2.10,
pump-master 10.55.2.20, srv 10.70.0.10, siem 10.70.0.20, srv2 10.60.0.11, ws 10.60.0.20;
OT-R1 / OT-SW1 in CML; OPNsense. Commands below are the *intended* break/restore the runner
automates — exact connection names/interfaces get confirmed at build time.

### Networking

**NET-01 · L1 · pumps** — *Task: "Bring up the frac equipment and confirm all five pumps report
to Pump Master."*
- Break: set pumps to a wrong mask — `nmcli con mod <conn> ipv4.addresses 10.1.1.10/16` → `up`.
- Symptom: pumps can't reach gateway 10.1.1.1 / control; fleet shows dropped.
- Verify: `ping -c1 10.1.1.1` ok **and** Pump Master sees all 5. Restore: back to `/24`.
- Hints: (1) can the box reach its own gateway? (2) `ip a` — look hard at the mask. (3) /16 vs /24.

**NET-02 · L1 · frac-master** — *Task: "Pull up the SCADA view on Frac Master."*
- Break: wrong default gateway (`nmcli con mod <conn> ipv4.gateway 10.55.2.254`).
- Symptom: on-subnet works, nothing off-subnet (can't reach srv/fleet).
- Verify: `ip route` default is 10.55.2.1; `ping -c1 10.70.0.10`. Restore: gateway 10.55.2.1.

**NET-03 · L1 · ws** — *Task: "Open the OPNsense firewall GUI from ws."*
- Break: wrong IP on ws (off-subnet, e.g. 10.60.1.20).
- Symptom: can't reach 10.60.0.1 / the firewall. Verify: ws in 10.60.0.0/24, GUI loads.

**NET-04 · L2 · srv** — *Task: "From srv, resolve a hostname / pull updates."*
- Break: bad `/etc/resolv.conf` nameserver (e.g. 10.70.0.253).
- Symptom: IPs work, names don't. Verify: `getent hosts <name>` resolves. Restore: known resolver.

**NET-05 · L2 · blender (netplan)** — *Task: "Bring up the blender and confirm it answers Modbus."*
- Break: wrong address in `/etc/netplan/*.yaml` → `netplan apply`.
- Symptom: blender unreachable. Verify: reachable + `nc -z 10.1.1.11 502`. Restore: file back + apply.
- (Reinforces the netplan key-permission lesson from Phase 6.)

### Switching (CML / OT-SW1)

**SW-01 · L3 · OT-SW1** — *Task: "Frac Master and Pump Master can't see the fleet — find out why."*
- Break: move the Command Center access port to the wrong VLAN (55 → 11).
- Symptom: CMD host stranded in the wrong broadcast domain.
- Verify: `show vlan brief` / `show interfaces status` — port back on VLAN 55. Restore: reassign.

**SW-02 · L3 · OT-SW1** — *Task: "The Command Center lost the fleet."*
- Break: prune VLAN 55 from the trunk Gi0/0 (`switchport trunk allowed vlan remove 55`).
- Symptom: VLAN 55 can't traverse the trunk. Verify: `show interfaces trunk`. Restore: add 55 back.

### Routing (CML / OT-R1)

**RT-01 · L3 · OT-R1** — *Task: "Nothing in the Command Center can reach anything."*
- Break: `interface Gi0/0.55` → `shutdown` (kills the CMD gateway subinterface).
- Symptom: CMD gateway down. Verify: `show ip int brief` — subif up/up. Restore: `no shutdown`.

**RT-02 · L4 · OT-R1** — *Task: "Pump Master can't poll the pumps on Modbus."*
- Break: tighten an ACL to drop TCP 502 CMD→FLEET.
- Symptom: Modbus blocked at the router (ping may still work — the subtle part).
- Verify: `nc -z` 502 succeeds. Restore: ACL back to known-good.

### Firewall (OPNsense)

**FW-01 · L3 · OPNsense** — *Task: "Confirm the control room is syncing time from srv."*
- Break: disable the CMD→srv NTP/syslog permit (the `H_CMD → H_srv : P_srv_mgmt` rule).
- Symptom: `chronyc sources` on Frac/Pump Master can't reach srv:123; blocks pile up in the log.
- Verify: chrony shows 10.70.0.10 reachable/selected. Restore: re-enable the rule.

**FW-02 · L3 · OPNsense** — *Task: "Run the Ansible audit — `ansible all -m ping`."*
- Break: disable the scoped srv2→targets SSH permit (ENT seq 85).
- Symptom: Ansible can't reach the fleet. Verify: all hosts pong. Restore: re-enable.

**FW-03 · L2 · OPNsense** — *Task: "Confirm Frac Master can reach the blender on Modbus."*
- Break: disable the Frac→blender:502 transit permit.
- Symptom: `nc -z 10.1.51.20 502` fails from Frac Master. Verify: succeeds. Restore: re-enable.

### Linux

**LNX-01 · L2 · srv** — *Task: "Check time-sync health on srv."*
- Break: `systemctl stop chronyd`. Symptom: service dead, clients drift.
- Verify: `systemctl is-active chronyd` = active. Restore: start + enable.

**LNX-02 · L2 · ws** — *Task: "Log into ws as the admin user."*
- Break: expire the password (`chage -d 0 <user>` or `-E` in the past).
- Symptom: forced change / locked at login. Verify: can log in. Restore: `chage` back.

**LNX-03 · L2 · srv2** — *Task: "Run Ansible from srv2."*
- Break: wrong perms on the SSH private key (`chmod 644 ~/.ssh/id_...`) — SSH refuses it.
- Symptom: Ansible auth fails with a perms warning. Verify: key is `600`, ping works. Restore: 600.

**LNX-04 · L2 · pumps** — *Task: "Confirm all five pumps report."*
- Break: `docker stop frac-pump-5x` (one pump container). Symptom: PUMP-5x dropped from the fleet.
- Verify: `docker ps` shows five up. Restore: `docker start`. (Mirrors the real PUMP-51 incident.)

**LNX-05 · L2 · a host** — *Task: "SSH into <host>."*
- Break: edit `sshd_config` (wrong Port, or `AllowUsers` excluding the admin) → reload sshd.
- Symptom: SSH refused/filtered. Verify: SSH works on the right port/user. Restore: config back.

**LNX-06 · L3 · siem** — *Task: "The SIEM isn't collecting — check Wazuh on siem."*
- Break: stop/mis-start the Wazuh manager service, or break one line of its config.
- Symptom: no new alerts arriving. Verify: service healthy, test alert lands. Restore: config/service back.

### Hardware (VM / interface level)

**HW-01 · L1 · any host** — *Task: "Host X is completely offline — get it back."*
- Break: `ip link set <iface> down`. Symptom: no connectivity at L1.
- Verify: link up, reachable. Restore: `ip link set <iface> up`.

**HW-02 · L2 · a link** — *Task: "Small pings to X work, big transfers to X fail."*
- Break: drop MTU on an interface (e.g. 1500 → 900). Symptom: classic MTU black-hole.
- Verify: large `ping -s` / transfer succeeds. Restore: MTU back to 1500.

**HW-03 · L2 · two hosts** — *Task: "Connectivity to X is intermittent."*
- Break: duplicate IP — set a second host to an in-use address. Symptom: ARP conflict, flapping.
- Verify: unique IPs, stable. Restore: correct the second host.

---

## The coaching role at runtime

- **Coach, not solver.** When stuck, the operator pastes what they're seeing; the coach asks the next diagnostic
  question (does it reach its gateway? what does `ip a` show? is the service running?) rather than
  handing the answer — matching the muscle-memory approach.
- **Reviewer.** After a fix, the operator can paste the steps and the coach critiques the *method* (did they
  check layer 1 → up the stack, or jump around?).
- **Catalog author.** The catalog keeps growing — scenarios added and difficulty raised over time.

## Build plan (later, block-by-block at the keyboard)

1. **Baseline + restore spine** — snapshot/restore for each target type (file backup, nmcli/netplan
   capture, OPNsense rule-state read, IOS `show run` capture). Safety first.
2. **Runner MVP** — `start / verify / reveal / restore / status` driving 4–5 L1 Linux + networking
   scenarios end to end.
3. **Add categories** — firewall (API), switching/routing (CML CLI).
4. **Escalate** — L3–L5 scenarios, scoring, history, randomized multi-fault rounds.
5. **Slides** — a "Troubleshooting Drills" section once it's in use.

## Integration notes

- Reuses the Ansible/SSH plumbing and the known-good baseline behind the audit playbooks.
- Never touches Kali.
- Pairs with the offensive side: the attack drills test *defending*; these test *operating and
  troubleshooting*. Together they cover the full "run the range" skill set.

---

## v1 BUILD — the runner is live (2026-12-03)

`fenrir-drill.py` (in the Drive folder; put it on **srv2** to run) implements the
MVP from the build plan: `start / status / hint / verify / reveal / restore /
list / log`, with the capture→break→restore safety spine.

**Install (on srv2):**

    cp fenrir-drill.py ~/fenrir-lab/ansible/      # lives with the inventory
    chmod +x ~/fenrir-lab/ansible/fenrir-drill.py

It sets `ANSIBLE_CONFIG` to `~/fenrir-lab/ansible/ansible.cfg` itself, so it
resolves the inventory the same way the playbooks do — from any directory.

**Enabled scenarios (v1):**

- NET-01 · L1 · pumps — wrong subnet mask (/16 instead of /24)
- NET-02 · L1 · frac-master — wrong default gateway
- NET-04 · L2 · srv — dead DNS resolver
- LNX-01 · L2 · srv — chronyd stopped
- LNX-04 · L2 · pumps — a pump container stopped
- LNX-02 · L2 · ws — a lab user's account expired

**Run a drill:**

    ./fenrir-drill.py start                 # random fault
    ./fenrir-drill.py start --category net  # or: --category linux
    ./fenrir-drill.py start --level 1
    ./fenrir-drill.py hint        # graduated hints
    ./fenrir-drill.py verify      # did the fix take?
    ./fenrir-drill.py reveal      # show the answer
    ./fenrir-drill.py restore     # undo it cleanly

**Safety:** every scenario captures the exact good value *before* breaking
anything, and `restore` reverses it from that capture. Management is
out-of-band, so a broken zone IP / mask / gateway / DNS never cuts Ansible's
path back in. If `start` can't capture the baseline, it changes nothing.

**Adding scenarios:** append to the `SCENARIOS` list in the script — each needs
`id, category, level, host, task, symptom, capture, break, restore, verify,
hints, answer` (plus optional `find` to locate the NetworkManager connection by
its zone IP). The OPNsense / CML / riskier Linux scenarios catalogued above are
the next block to wire up — they need the firewall API or IOS-over-SSH, so they are
built and tested together against the live gear.
