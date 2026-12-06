# Fenrir — an IT/OT cyber range for a simulated frac site

Fenrir is a self-built security lab that models a **simulated industrial control system of a
hydraulic fracturing site, married to a simulated enterprise office environment with a DMZ in
between** — all running on a single laptop. I built it to learn OT/ICS security hands-on: to
attack it, defend it, automate it, and document what I find.

I come from the plant floor. I work in hydraulic fracturing, so I know how this equipment
actually behaves — and I rebuilt it in software from scratch (clean-room; no vendor material),
down to the field-bus protocols, so I could practice securing it the way a real site would be
secured.

> This repository is a **portfolio**. It documents the architecture, the asset inventory, the
> framework mapping, and the attack/defense drills. It contains **no secrets and no proprietary
> or employer material** — the whole environment is a clean-room simulation.

---

## What it demonstrates

- **Converged IT + OT network design** with real zoning: Enterprise LAN → DMZ → Command Center
  → Plant, separated by a firewall that defaults to deny.
- **Realistic OT internals** — simulated frac pumps and a blender built as containers that
  behave like real cRIO controllers: sensors speak **J1939 over a CAN bus** inside the
  container, a control layer runs the logic, and it exposes **Modbus/TCP** up to the SCADA.
- **A full defensive stack** — an OPNsense firewall with IDS, a Wazuh SIEM with agents on every
  host, central logging, and encrypted links simulating the wireless radios on a real site.
- **Infrastructure as code** — the whole fleet is configured and hardened from a Git-controlled
  Ansible source of truth (users, hardening, backups, SIEM agents, incident-response playbooks).
- **Attack and defense, documented** — red-team drills (SQL injection, denial of service, more
  coming) each run end to end: attack → detect (or watch the SIEM miss it) → fix → re-prove,
  with a write-up for each.

## The architecture at a glance

```
  Internet/WAN
       │
   [ OPNsense ]  ── firewall · IDS · north-south chokepoint · default deny
   ┌───┴─────────────────────────────┐
 ENTERPRISE LAN        DMZ            transit
 (office, admin,   (proxy, mail,         │
  attack box)       SIEM, logs)     [ Cisco OT cell ]  ── router-on-a-stick + L2 switch, VLANs
                                     ┌────┴─────────────┐
                               COMMAND CENTER        PLANT
                               (SCADA, fleet         (pump + blender
                                control)              controllers)
```

Full detail: **[docs/asset-inventory.md](docs/asset-inventory.md)**.

## Contents

| Doc | What it is |
|---|---|
| [docs/asset-inventory.md](docs/asset-inventory.md) | Every host, zone, address, OS, role, and protocol |
| [docs/container-internals.md](docs/container-internals.md) | How a simulated pump is built as a container that behaves like a real PLC — J1939 in, Modbus out |
| [docs/framework-mapping.md](docs/framework-mapping.md) | Fenrir mapped to the Purdue model, IEC 62443 zones/conduits, and MITRE ATT&CK (ICS + Enterprise) |
| [writeups/01-sql-injection.md](writeups/01-sql-injection.md) | Red→blue drill: a SQL injection the SIEM was blind to, and the detection pipeline that caught it |
| [writeups/02-denial-of-service.md](writeups/02-denial-of-service.md) | Red→blue drill: a SYN flood that ate 65% of the firewall's state table, and the mitigation that bounded it |

## Tech stack

VMware Workstation · Cisco Modeling Labs (IOSv / IOSvL2) · OPNsense · Wazuh SIEM · Ansible ·
Docker · Kali · Rocky / Debian / Ubuntu / Fedora · Modbus/TCP · J1939 / SocketCAN · WireGuard ·
Squid · Python

## Why I built it

Most "cyber home labs" are a Kali VM and one vulnerable target. OT security is different: the
risk is physical, the protocols are industrial, and the hardest part is understanding both the
network *and* the process. I wanted a range that forced me to learn all of it — so I built the
site I already know how to run, and then started attacking and defending it.

*Built and maintained by Jason Galt.*
