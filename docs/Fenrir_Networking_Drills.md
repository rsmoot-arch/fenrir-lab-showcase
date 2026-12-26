# Fenrir Lab — Networking Troubleshooting Drills

_A hands-on troubleshooting track to build real network-engineer muscle on the Fenrir topology. Mirrors the attack/defense drills, but the "attack" is a **broken network** to inject, diagnose, and fix. The transferable skill is the **method**, not the memorized command — so each drill says what to break, what appears, how to reason about it, and only then the commands and the fix._

_House style: general idea → how it applies in Fenrir → numbered steps. Every fault is **reversible**; each drill lists its revert._

---

## 0. Safety and setup (read once)

- **These are network-layer drills** — host IP/DNS/firewall, CML device config, OPNsense rules. They do **not** touch the pump/blender PLC logic. Keep it that way: never "fix" a network problem by writing to an OT control register.
- **Back up before breaking things:**
  - **CML devices (OT-R1/OT-SW1):** before a drill, `copy running-config flash:pre-drill.cfg` (or snapshot the CML node). Only `copy run start` once it is **fixed**, so a reload restores known-good.
  - **OPNsense:** System → Configuration → Backups → download a config before firewall drills (one-click restore if a change strands the connection).
  - **Linux hosts:** note the current value before changing it (`ip a`, `cat /etc/resolv.conf`, `sudo firewall-cmd --list-all`), so revert is exact.
- **Don't get locked out.** The fleet is managed over the scoped srv2/OOB SSH path — if a drill could cut that path (ACL/firewall drills especially), keep a second way in (CML console for OT-R1/OT-SW1, VMware console for a host, OPNsense GUI on the OOB leg).

## 1. The method (the actual skill)

A repeatable loop beats memorized fixes. Use this every drill:

1. **Define it precisely.** What exactly fails, from where to where? "ws can't reach the Well Portal" is not "the internet is down." Scope it: one host or many? One service or all? One direction?
2. **Reproduce it.** Get a reliable command that fails the same way every time (`ping`, `curl`, `ssh`). That's the test.
3. **Divide the path.** Walk the OSI layers bottom-up, or split the path in half (divide-and-conquer): link → IP/mask → gateway (local) → routing (remote) → DNS/name → application/policy. Find the **first** place it breaks.
4. **One change at a time.** Change one thing, re-run the test, observe. Never shotgun.
5. **Confirm and document.** Prove the fix with the same test, then write down root cause + fix (this is what the write-ups are for).

Keep a layer map in mind for Fenrir: **host NIC (ens33) → local switch/VLAN (OT-SW1 for OT) → gateway (OPNsense `.1` for IT, OT-R1 `.1` for OT VLANs) → inter-zone routing + ACLs (OT-R1) → firewall policy (OPNsense).**

---

## Drill N1 — Workstation troubleshooting (the host layer)

**In general:** most "network" tickets are actually host-side — IP, gateway, DNS, or a local firewall. Always rule the host out first.

**In Fenrir — on ws (`10.60.0.20`, ENT):**

1. **Inject one of these (pick one per run):**
   - Wrong default gateway: `sudo ip route replace default via 10.60.0.99 dev ens33` (nonexistent gw).
   - Break DNS: `sudo mv /etc/resolv.conf /etc/resolv.conf.bak && echo "nameserver 10.60.0.99" | sudo tee /etc/resolv.conf`.
   - Local firewall block: `sudo firewall-cmd --add-rich-rule='rule family=ipv4 destination address=10.70.0.10 drop'` (blocks the DMZ portal).
2. **Symptoms to expect:** gateway fault → can reach `10.60.0.x` locally but nothing beyond ENT. DNS fault → `ping 10.70.0.10` works but `ping srv.fraclab.lan` fails (**"ping IP vs name" is the classic DNS tell**). Firewall fault → one specific destination times out while others work.
3. **Diagnose (method):** `ip a` (link + IP/mask up?) → `ip r` (default route sane?) → `ping <gateway>` → `ping <remote IP>` → `ping <name>` → `resolvectl status` / `getent hosts srv.fraclab.lan` → `sudo firewall-cmd --list-all`.
4. **Root cause & fix:** correct the one thing that was broken (route, resolv.conf, rich-rule).
5. **Teaches:** the host-first discipline, and the IP-vs-name split that isolates DNS in seconds.
6. **Revert:** restore the route (`sudo ip route replace default via 10.60.0.1 dev ens33`), `sudo mv /etc/resolv.conf.bak /etc/resolv.conf`, or `sudo firewall-cmd --remove-rich-rule=...`.

## Drill N2 — LAN troubleshooting (one segment, L1/L2)

**In general:** within a single broadcast domain, connectivity is link + correct addressing + ARP. No routing involved.

**In Fenrir — within ENT (ws ↔ srv2, both `10.60.0.0/24`):**

1. **Inject:** wrong mask (`sudo ip addr flush dev ens33 && sudo ip addr add 10.60.0.20/28 dev ens33`) so srv2 (`.11`) falls outside ws's subnet; **or** a duplicate IP (set a second host to `.20`); **or** down the link (`sudo ip link set ens33 down`).
2. **Symptoms:** mask too small → can't reach `.11` though both are "on ENT"; duplicate IP → intermittent, ARP flaps; link down → nothing at all, `ip a` shows `DOWN`/no-carrier.
3. **Diagnose:** `ip -br a` (is the link UP, is the mask right?) → `ping 10.60.0.11` → `ip neigh` (ARP — is the MAC learned, or `FAILED`?) → `arping 10.60.0.11`. For duplicate IP, `ip neigh` shows the MAC flapping.
4. **Fix:** restore `/24`, remove the duplicate, `ip link set ens33 up`.
5. **Teaches:** subnet math in the wild (why `/28` breaks a `/24` neighbor), ARP as the L2 truth source, link state first.
6. **Revert:** `sudo ip addr flush dev ens33 && sudo ip addr add 10.60.0.20/24 dev ens33` (or bring the link up); if NetworkManager owns it, `sudo nmcli con up <conn>` restores the profile.

## Drill N3 — VLAN troubleshooting (OT-SW1 / OT-R1, L2)

**This covers the CML wiring question — and it works fine as-is.** The VLAN surfaces are exactly: OT-SW1's **access ports** (Gi0/1 = VLAN 55/CMD, Gi0/2 = VLAN 11/FLEET), OT-SW1's **trunk** Gi0/0 to OT-R1 (dot1q 11,55), and OT-R1's **sub-interface encapsulation** (`Gi0/0.55`/`Gi0/0.11`). Break any of those and real VLAN faults appear.

**In Fenrir — on OT-SW1 / OT-R1 (CML console):**

1. **Inject one:**
   - **Access port in the wrong VLAN:** on OT-SW1, put the FLEET port into 55 — `interface Gi0/2 / switchport access vlan 55`. Now a FLEET host sits in the CMD broadcast domain.
   - **VLAN pruned off the trunk:** on OT-SW1, `interface Gi0/0 / switchport trunk allowed vlan 55` (drops 11). FLEET can no longer cross to its router sub-interface.
   - **Encapsulation mismatch:** on OT-R1, `interface Gi0/0.11 / no encapsulation dot1Q 11` then re-add as `12`. Tagging no longer matches.
2. **Symptoms:** wrong-access-VLAN → host gets no/incorrect DHCP or lands in the wrong subnet, can't reach its real gateway. Pruned trunk → that VLAN's hosts lose their gateway entirely (inter-VLAN routing dead for VLAN 11). Encap mismatch → sub-interface up but no traffic passes.
3. **Diagnose (device CLI):** `show vlan brief` (which ports in which VLAN?) → `show interfaces trunk` (which VLANs allowed/active on Gi0/0?) → `show interfaces Gi0/2 switchport` (access VLAN) → on OT-R1 `show running-config interface Gi0/0.11` (encapsulation vs the switch's VLAN id) → `show ip interface brief`.
4. **Fix:** restore the access VLAN / the allowed-VLAN list / the correct `encapsulation dot1Q 11`.
5. **Teaches:** access vs trunk, the allowed-VLAN list, and that **the router sub-interface's dot1Q tag must equal the switch VLAN id** — the #1 router-on-a-stick bug.
6. **Revert:** reapply the original (`switchport access vlan 11` on Gi0/2; `switchport trunk allowed vlan 11,55`; `encapsulation dot1Q 11`). Don't `copy run start` until it's back to known-good.

## Drill N4 — Router & switch troubleshooting (CML, L3 / interfaces)

**In general:** when a whole subnet can't get off its segment, suspect the router interface, routing table, or a down/misconfigured link before anything upstream.

**In Fenrir — OT-R1 / OT-SW1:**

1. **Inject:** shut a sub-interface (`interface Gi0/0.55 / shutdown`) so CMD loses its gateway; **or** remove/typo the transit route so OT-R1 can't reach the IT side (`no ip route 0.0.0.0 0.0.0.0 10.50.0.2`, if a static default is used); **or** `shutdown` the transit link `Gi0/1`.
2. **Symptoms:** sub-interface shut → every CMD host loses its default gateway (local VLAN still works, nothing routes). Transit down/route gone → CMD/FLEET can reach each other's gateways but nothing in ENT/DMZ.
3. **Diagnose:** `show ip interface brief` (which interfaces up/up vs admin-down?) → `show ip route` (is there a path to `10.60/10.70`? a default via `10.50.0.2`?) → `show cdp neighbors` (is the neighbor seen?) → from a host, `traceroute` to see the last hop that answers.
4. **Fix:** `no shutdown` the interface; restore the route/transit link.
5. **Teaches:** "up/up" vs "administratively down," reading a routing table, and that a dead gateway interface looks like "the whole subnet is offline."
6. **Revert:** `no shutdown`; re-add the route; `copy run start` only after verifying.

## Drill N5 — ACL troubleshooting (OT-R1)

**In general:** an ACL problem is usually order, direction, or the implicit `deny all` at the end — and hit counters tell which.

**In Fenrir — OT-R1 `CMD-IN` / `FLEET-IN` ACLs (the ones that block CMD↔FLEET lateral):**

1. **Inject:** add a line that blocks a legitimate flow (e.g. deny the monitor `192.168.56.10` or a management source), **or** reorder so a `deny` sits above the `permit` that should win, **or** remove the final `permit ip any any` so the implicit deny drops everything.
2. **Symptoms:** a flow that should pass is silently dropped (timeout, not refused); other flows fine. Removing the trailing permit blackholes the whole segment.
3. **Diagnose:** `show access-lists` — **watch the hit counters**: the line incrementing on the failing test is the culprit. `show ip interface Gi0/0.11` tells **which ACL is applied in which direction**. Match the ACL direction to the traffic's direction (in vs out relative to the interface).
4. **Fix:** reinsert/reorder the ACE; restore the trailing `permit`.
5. **Teaches:** top-down ACL evaluation, inbound vs outbound, the implicit deny, and hit counters as the fastest ACL debugger.
6. **Revert:** restore the original ACL from `pre-drill.cfg`. (ACLs are easy to strand yourself with — keep the CML console open.)

## Drill N6 — Firewall rule troubleshooting (OPNsense)

**In general:** firewall faults are rule order, interface assignment, direction, or state — and the live log shows the verdict per packet.

**In Fenrir — OPNsense (IT zone policy):**

1. **Inject:** disable the pass rule for a known-good flow (e.g. ENT → DMZ portal `10.70.0.10:8000`), **or** add a block rule above it, **or** apply a rule to the wrong interface.
2. **Symptoms:** the flow times out (default-deny drop) while other flows on the same host work; the OPNsense log shows a red block on that rule/interface.
3. **Diagnose:** Firewall → Log Files → **Live View**, filter on the source/destination — the log shows which rule (or the default deny) dropped it. Check Firewall → Rules on the **ingress interface** (rules act on the interface where traffic enters), check rule **order** (first match wins), and Diagnostics → States if it's a stuck/asymmetric state.
4. **Fix:** re-enable/reorder the rule, or move it to the correct interface; kill a stale state if needed.
5. **Teaches:** first-match-wins, rules evaluated on the ingress interface, the difference between a **block** (silent drop/timeout) and a **reject** (refused), and reading a firewall log.
6. **Revert:** re-enable the rule / delete the injected block, or restore the config backup.

## Drill N7 — WAN / end-to-end troubleshooting (tying it together)

**In general:** the hardest tickets span layers and devices — "A can't reach B" where A, B, a switch, two routers, and a firewall are all in the path. The skill is **localizing** the break fast instead of guessing.

**In Fenrir — a CMD host (`10.55.2.10`) → the DMZ portal (`10.70.0.10:8000`), which crosses OT-SW1 → OT-R1 → transit → OPNsense → DMZ:**

1. **Inject (have a partner or an earlier self pick, so the fault is unknown):** any single fault from N3–N6 — a pruned VLAN, a shut sub-interface, an ACL deny, or an OPNsense block.
2. **Symptoms:** end-to-end failure with everything local looking fine.
3. **Diagnose (localize, don't guess):**
   - `traceroute 10.70.0.10` from the CMD host — **the last hop that answers is one hop before the break.**
   - If it dies at the host's own gateway → it's L2/VLAN or the router sub-interface (go to N3/N4).
   - If it reaches OT-R1 but not the transit/OPNsense → ACL or route on OT-R1 (N5/N4), or OPNsense policy (N6).
   - Confirm at the suspected device: `show access-lists` hit counters, OPNsense live log, `show ip route`.
4. **Fix + confirm:** fix the one thing, re-run `curl 10.70.0.10:8000` end-to-end.
5. **Teaches:** the capstone skill — using traceroute + per-device evidence to bisect a multi-device path, which is exactly how OT/enterprise network engineers work a real outage.
6. **Revert:** restore whatever was injected.

---

## Suggested order & cadence

Run them roughly in this order (each builds on the last): **N1 → N2 → N3 → N4 → N5 → N6 → N7.** Do each 2–3 times with a different fault variant until the *method* is automatic, not the specific command. When N7 feels routine — localizing a cross-device break in a couple of traceroutes and a show command — that's the core job of an OT/enterprise network engineer. Capture any good ones as short write-ups (same shape as the attack/defense docs) for the portfolio.

---

## Extensions — CCNA / CCNP objectives & Linux networking (added 2026-12-20)
_Drills mapped to cert objectives and feasible on the current lab. Same method as N1–N7: configure → verify → (where it's a drill) break → diagnose → fix. CML free tier = 5 nodes, so items needing extra routers/switches are flagged **[paid CML]** (ties to the "paid CML labs" ToDo). Back up device configs first (`copy run flash:pre-drill.cfg`)._

### CCNA-level (feasible now on OT-R1 / OT-SW1 + hosts)
- **C1 — Static & default routing + administrative distance.** On OT-R1, add specific static routes and a **floating static** (higher AD) as a backup path; verify failover with `show ip route`. Teaches AD, longest-prefix match.
- **C2 — OSPF single-area.** Run OSPFv2 between **OT-R1 and OPNsense** (OPNsense does OSPF via the FRR plugin) so the OT routes are learned dynamically instead of static. `show ip ospf neighbor`, `show ip route ospf`. The headline CCNA routing objective. _(A second CML router for a cleaner two-router adjacency is **[paid CML]**.)_
- **C3 — DHCP on IOS.** Configure an IOS DHCP pool on OT-R1 for a VLAN (or troubleshoot OPNsense DHCP); watch a client lease, then break it (wrong pool/excluded range) and fix. `show ip dhcp binding`.
- **C4 — Switching hardening on OT-SW1.** Port security (sticky MAC, violation action), PortFast/BPDU guard, and STP basics on the IOSvL2 — verify with `show port-security`, `show spanning-tree`. _(Some IOSvL2 features are image-limited — note which the image supports.)_
- **C5 — Extended/named ACLs.** Beyond the CMD↔FLEET ACLs, write a named extended ACL filtering by protocol+port (e.g. permit only Modbus 502 + mgmt SSH on a segment), apply it, and read hit counters (extends drill N5).
- **C6 — Device management plane.** Syslog to srv, SNMPv3 (already `fenrirSNMP`), NTP, and SSH-only VTY with an ACL — the CCNA "device hardening / management" objectives, mostly already in place; verify and document each.
- **C7 — IPv6 addressing (concepts + lab touch).** Assign link-local + a ULA on a test sub-interface; `show ipv6 interface brief`. CCNA now includes IPv6 fundamentals even if the lab runs v4.

### CCNP-level (stretch; several need more nodes)
- **P1 — OSPF multi-area + summarization + LSA types** — **[paid CML]** (needs ≥3 routers for a clean ABR/area design).
- **P2 — EIGRP + route redistribution (OSPF↔EIGRP↔static)** — **[paid CML]**; redistribution + route-maps is a core CCNP ENARSI skill.
- **P3 — First-hop redundancy (HSRP/VRRP)** — **[paid CML]** (two routers sharing a virtual gateway).
- **P4 — EtherChannel (LACP)** between switches — **[paid CML]** (two L2 nodes).
- **P5 — QoS classification/marking** on OT-R1 (prioritize Modbus/control traffic) — feasible now as a config+verify exercise.
- **P6 — Troubleshooting methodology at scale** — the N7 capstone *is* the CCNP ENARSI troubleshooting skill; run it with multi-fault variants.

### Linux networking projects (on the hosts — no CML needed)
- **L1 — Addressing across the distro spread.** Set a static IP three ways: `nmcli` (Fedora/RHEL), `netplan` (Ubuntu monitor), and `/etc/network` or `systemd-networkd` (Debian srv2). Compare the models.
- **L2 — Linux as a router.** Enable `net.ipv4.ip_forward`, route between two interfaces on a spare host, and watch it with `ip route` + `tcpdump` — the concept under every appliance.
- **L3 — Policy routing.** `ip rule` + a second routing table to send one source subnet out a different path. Teaches that routing isn't only the main table.
- **L4 — Firewall from scratch.** Build an `nftables` (Debian/OT) and a `firewalld` (RHEL) ruleset from empty to a default-deny-with-explicit-permits posture; ties straight into the OT-edge hardening ToDo.
- **L5 — WireGuard from scratch.** Stand up a second WG tunnel (separate from `pumplink`) between two hosts — keys, `AllowedIPs`, routing — so the pump tunnel stops being a black box.
- **L6 — Traffic shaping / impairment.** `tc`/`netem` to inject latency, loss, and bandwidth caps on an interface; measure with `iperf3`/`ping`. Great for reproducing "the network is slow" tickets.
- **L7 — Authoritative internal DNS.** Run `unbound`/`dnsmasq` as an authoritative `fraclab.lan` resolver (forward + reverse) — **this is the lab's open DNS gap** (Asset Inventory / Drill 5): do it as a project and close the finding.
- **L8 — Capture & analyze.** `tcpdump`/`tshark` filters on real lab traffic (pairs with `Fenrir_Wireshark_Scenarios.md`): isolate a Modbus write, an SNMPv3 session, a DNS query.
- **L9 — Tunnels & forwarding.** SSH local/remote/dynamic forwarding and `socat`/`ncat` relays — understand (and later detect) pivoting.
- **L10 — VLAN sub-interfaces on Linux.** `ip link add link … type vlan id …` to tag from a host — see 802.1Q from the endpoint side of drill N3.

**Priority:** C2 (OSPF) and C5 (ACLs) are the highest-yield CCNA reps on the current gear; L4 (firewall-from-scratch) and L7 (authoritative DNS) double as real lab-hardening wins. Capture C2, L4, and L7 as write-ups — they're concrete network-engineering artifacts for the portfolio.
