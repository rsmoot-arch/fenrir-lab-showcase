# Fenrir Lab — Lateral-Movement Drill (write-up)
_2026-12-11 · the "saved-for-last" offensive drill. Red recon → a critical segmentation finding → the fix across 8 hosts._

## Premise
Continue the completed kill chain: the attacker has root on **ws** (ENT) from the phishing (Drill 4) + sudo-GTFOBin priv-esc (Drill 5). Objective: reach the fleet C2, **Pump Master**, the way a real attacker would — hop by hop, defeating default-deny at each zone boundary. This is the path the Modbus drill (Drill 6) *assumed* (it started already on Pump Master).

## Red — recon from the foothold (living off the land, no Kali tools)
1. **DMZ door:** `nc -zv 10.70.0.10 22` from ws → **open** (the ENT→DMZ:22 gap from Drill 5).
2. **Direct to the target:** `nc -zv 10.55.2.20 22` (Pump Master) → **CONNECTED**; `:502` (Modbus) → timeout.

## The finding (CRITICAL)
There is a **direct ENT→OT SSH path**: any ENT host — including a phished workstation — can SSH **straight into the Command Center / Pump Master**, bypassing the DMZ, then run the Drill-6 Modbus attack locally. **The lateral-movement chain collapses to one hop.** Modbus/502 is correctly blocked ENT→CMD, but SSH/22 is wide open — and the Ansible `inventory.ini` says management is supposed to be "scoped to srv2," so this is a gap against the lab's own written design. Severity: **High.**

Lesson: test, don't trust the diagram. The drill set out to build a multi-hop pivot and instead found there was no wall to climb.

## The constraint (why not just block all SSH)
All hosts are administered via **MobaXterm** from the Windows host. The admin source is confirmed: all admin SSH arrives from **`192.168.56.1`** (the VMware host-only adapter, routed to the zones by OPNsense). So the fix isn't "block SSH" — it's "**permit SSH only from the admin host, deny VM-to-VM/inter-zone SSH**." Out-of-band management, which the lab had before the in-zone migration removed it.

## Blue / fix — host tier (DONE 2026-12-11)
SSH scoped to `192.168.56.1` on **all 8 hosts**, add-then-test-then-remove each (full procedure: **Fenrir_OOB_Management_Runbook.md**), console open on OT:

| Host | OS / firewall | Method |
|---|---|---|
| srv | Rocky 9 / firewalld | rich-rule from .56.1 + remove `ssh` service |
| ws | Fedora / firewalld | same + also closed the 1025-65535 high-port range (Drill-8 finding) |
| siem | firewalld | same (agent/dashboard ports untouched) |
| srv2 | Debian / nftables | had **no firewall** — added `/etc/nftables.conf` drop rule, enabled service |
| pump-master | firewalld | rich-rule (C2 — console open); **closed the critical path** |
| frac-master | Ubuntu / nftables | no firewall — nftables.conf drop rule + service |
| pumps | Rocky / firewalld (+Docker) | rich-rule scoped to `public` zone; 5 pump containers verified Up |
| blender | Ubuntu / nftables (+Docker fleet) | **isolated `mgmt_ssh` table, NO `flush`** so Docker's rules survive; fleet verified Up |

**Proof:** from ws, `nc 10.70.0.10 22` and `nc 10.55.2.20 22` now fail ("No route to host"); MobaXterm still reaches every host; all OT sims kept running throughout (OT-safety held — only host SSH touched, never Modbus/WireGuard/Docker forwarding).

OT-safety notes that mattered: pumps/blender run their Modbus sims in **Docker** (NAT/forward chains, different hooks than host input), so scoping host SSH never touched pump traffic. On blender, `flush ruleset` was deliberately avoided to preserve Docker's live rules.

## Blue / fix — firewall + detection tiers (DONE 2026-12-11)
- **OPNsense backstop (DONE):** one block rule on the **ENT** interface — TCP, source ENT net `10.60.0.0/24` → `ot_zones` (DMZ/CMD/FLEET), dest port 22 — placed *below* the srv2→zones:22 Ansible pass (seq 3) and *above* ws's SSH pass rules. DMZ and OT were already covered by their existing RFC1918 / OT-default-deny rules, so only ENT (ws's cross-zone SSH passes, seq 60/70) needed the explicit block; port-22-only so ws→CMD:443 dashboard access survives. **Proof:** from ws, `nc 10.55.2.20 22` and `nc 10.70.0.10 22` → "No route to host" (now blocked at the firewall too, not just the host); `nc 10.70.0.20 443` still connects; `ansible fenrir -m ping` all 7 green (seq 3 above the block); MobaXterm still reaches every host.
- **Detection — Wazuh rule 100504 (DONE):** CDB allowlist `/var/ossec/etc/lists/mgmt_hosts` (`192.168.56.1` + `10.60.0.11` srv2); rule 100504 (level 10, `if_sid 5715`, `not_address_match_key`) fires on an sshd **Accepted** from any source not in the list. The CDB approach was used because `<srcip>` negation is broken in 4.14 (Drill-4 gotcha). **srv2 is in the allowlist** so Ansible's cross-host SSH doesn't false-positive. Verified with `wazuh-logtest`: a login from `10.60.0.20` (ws) fires 100504; from `10.60.0.11` (srv2) decodes as 5715 only. MITRE T1021/T1078.

**Drill complete (2026-12-11):** finding → host-tier lockdown → firewall backstop → SIEM tripwire. Defense-in-depth: an attacker who wipes a host's firewall still can't cross zones (OPNsense), and any login accepted from the wrong place alerts (100504).

## Summary
A lateral-movement assessment of the lab found a direct enterprise→OT-control SSH path that bypassed the DMZ, reconciled it against the documented "management scoped to srv2" intent, and closed it across an 8-host mixed-distro fleet with an out-of-band management design — without interrupting the running control sims.
