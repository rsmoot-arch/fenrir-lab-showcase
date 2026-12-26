# Fenrir — an OT &amp; enterprise network lab

Fenrir is a self-built, end-to-end lab that models an industrial hydraulic-fracturing site — an
enterprise office, a guarded DMZ, a supervisory command center, and a live process-control fleet,
all on a single workstation. It is engineered like a production network and defended like a
critical one, so one build demonstrates **network engineering** and **OT security** side by side.

**▶ Live showcase:** https://rsmoot-arch.github.io/fenrir-lab-showcase/

> Clean-room simulation — no secrets, and no proprietary or employer material.

---

## Two lenses, one build

Fenrir is presented once and read two ways. Most of what it contains counts twice — segmentation
is a design choice *and* a control; automation is NetOps *and* drift detection; monitoring is
operations *and* detection.

### Network engineering
- **Routing &amp; switching** — inter-VLAN routing on Cisco IOS (router-on-a-stick), L2 switching, ACLs, static routes, a point-to-point transit link
- **Segmentation** — VLANs, zoned subnets, an out-of-band management plane
- **Perimeter** — a multi-leg OPNsense firewall governing WAN / ENT / DMZ / transit / OOB
- **Encrypted transport** — WireGuard site-to-site tunnels into the plant
- **Automation &amp; source-of-truth** — NetBox IPAM, Oxidized config versioning, Ansible dynamic inventory, Batfish validation
- **Monitoring &amp; discovery** — LibreNMS, Netdisco, SNMPv3 over the OOB plane
- **Services** — DNS, DHCP, internal PKI / CA, FreeIPA identity

### OT &amp; enterprise security
- **Architecture** — Purdue model, IEC 62443 zones &amp; conduits, control-plane isolation, availability-first categorization
- **Detection** — Wazuh SIEM / HIDS and a purpose-built OT Modbus IDS watching for unsafe writes
- **Threat-informed defense** — coverage mapped to MITRE ATT&amp;CK for ICS
- **Identity &amp; crypto** — FreeIPA, Kerberos, an internal certificate authority, TLS everywhere
- **Purple team** — a constrained red agent (Loki) vs. a defensive agent (Heimdall) behind a safe-word gate
- **Governance** — system security plan, threat model, incident response, audit program, asset inventory
- **Resilience** — chaos / game-day drills: break it on purpose, then recover by hand

**Where they meet:** the firewall and router enforce a segmentation design that Batfish then
*formally proves* (command center and fleet cannot reach each other). NetBox is both the network's
source-of-truth and the baseline that config drift is measured against. The out-of-band plane is
clean network hygiene and a monitoring channel that stays up during an incident.

## Architecture at a glance

North-south from the office to the plant floor. Every zone is a separate subnet; crossings are
mediated by the OPNsense firewall or the OT router's ACLs. The management plane is out-of-band by
design.

| Zone | Subnet | Segment | Gateway | What lives there |
|---|---|---|---|---|
| Enterprise | `10.60.0.0/24` | VMnet3 | OPNsense .1 | Workstation, Ansible control, NetBox, attack box |
| Industrial DMZ | `10.70.0.0/24` | OPNsense leg | OPNsense .1 | Well-records portal, mail, proxy, Wazuh manager |
| Command Center | `10.55.2.0/24` | VLAN 55 | OT-R1 .1 | HMIs, Modbus master, OT router &amp; switch |
| Process Fleet | `10.1.1.0/24` | VLAN 11 | OT-R1 .1 | Pump / blender sims, OT Modbus IDS, PLC over WireGuard |
| OOB Management | `192.168.56.0/24` | VMnet2 | OPNsense .2 | LibreNMS + Netdisco monitoring plane |

## Tech stack

VMware Workstation · Cisco Modeling Labs (IOSv / IOSvL2) · OPNsense · Wazuh SIEM · NetBox ·
Oxidized · Ansible · Batfish · LibreNMS · Netdisco · WireGuard · FreeIPA · Docker · Kali ·
Rocky / Debian / Ubuntu / Fedora · Modbus/TCP · J1939 / SocketCAN · Python

## About

Built and maintained by Jason Galt. Fenrir is a working portfolio — production-grade network
engineering and the security practices a critical environment demands, in a lab that routes,
filters, monitors, detects, and recovers for real. It is deliberately all-encompassing: the same
build stands up to a networking interview and a security interview, because it was designed and
operated as both.

Detailed writeups are being added on a rolling basis.
