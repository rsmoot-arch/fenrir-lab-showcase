# Fenrir — Future Architecture: Private Cloud + Multi-Site WAN
_Drafted 2026-12-09 — NORTH-STAR / BACKBURNER. Build only after everything else, including the AI assistant, is complete. This captures intent so it's ready (and shows employers the direction) even before it's built._

## The vision
Grow Fenrir from a single-laptop lab into a **home private cloud + a simulated multi-office WAN**, reachable from the operator's laptop anywhere, and wired into Cisco Modeling Labs so the cloud workloads live *behind* a real routed network. Models a company expanding to multiple offices, with real dynamic routing (OSPF / EIGRP / BGP) and secure site-to-site + remote-worker connectivity. Carries the Fenrir security discipline forward: default-deny segmentation, out-of-band management, VPN-only access (no exposed ports), secrets kept out of git.

## The gate: compute (decide at buy-time on future prices)
Everything else is configuration; the real constraint is a dedicated host (the Latitude can't carry this).
- **Leaning:** a used enterprise server (e.g. Dell PowerEdge R730/R740, HPE DL380 Gen9/10) — dual Xeon, best $/GB-RAM, a few hundred to ~$1k used. Trade-off: loud, power-hungry.
- **Open option:** a quiet custom build / used workstation (Ryzen/Threadripper, Dell Precision, Lenovo P-series) if future pricing favors it — quieter, more efficient, pricier per GB.
- **Sizing — RAM is the number that matters.** A rich 40-node CML topology on heavy IOSv images can want 48–96 GB by itself (much less on the lighter IOL images); add the cloud workloads and Proxmox overhead. **Target 128 GB minimum, 256 GB comfortable.** Many cores help (used dual-Xeon gives 24–48 threads cheaply).
- **Budget: TBD** — depends on future prices. Decide server-vs-build then.

## The stack (decisions made 2026-12-09)
1. **Private cloud layer — Proxmox VE** (chosen). Free, open-source hypervisor/cloud controller: web console, VMs + LXC containers, cloud-init templates, snapshots, software-defined networking, full API. A legitimate private-cloud/IaaS platform and a strong résumé keyword. CML runs as a VM (or bare-metal) on this host.
   - _Not chosen (noted):_ OpenStack / Apache CloudStack are the heavyweight multi-tenant IaaS stacks — the literal "private cloud" badge, but a big complexity jump. Revisit only if that specific keyword is wanted later.
2. **Remote access — self-hosted WireGuard mesh: Headscale or Netbird** (chosen). Fully self-hosted (keeps it private, and the control-server itself is a skill to show). Laptop reaches the whole lab from anywhere, no port-forwarding, NAT traversal handled. Builds directly on the WireGuard already used in Fenrir.
   - _Not chosen (noted):_ managed Tailscale — easiest, but hands the control plane to a third party.
3. **Multi-office WAN = that same mesh.** Each "office" is a site (VMs/VLANs behind a site router in CML). Interconnect sites with **WireGuard site-to-site tunnels** (hub-and-spoke or mesh) and run a routing protocol *over* them — exactly how real multi-site / SD-WAN networks work. "Add an office" = new site subnet + router, bring up the tunnel, let OSPF/BGP/EIGRP converge. The roaming laptop is just a remote-worker site on the same fabric.
4. **CML integration.** CML's **external connector** bridges simulated nodes to real host networks (same mechanism as the current VMware VMnet→CML bridges). On Proxmox: a Linux bridge/VLAN that a CML external connector attaches to, so a cloud VM sits *behind a simulated branch router* — e.g. a web server at "Branch Office 3," reachable only after the packet crosses the simulated OSPF/BGP core.

## CML licensing (verified 2026-12-09)
- **CML-Personal Plus — $349/yr (or 4 Cisco Learning Credits): 40 Cisco nodes, single user, non-expandable.** This is the "40-node version." (CML-Personal is $199/20 nodes; CML-Free is 5 network devices + up to 5 auxiliary nodes since 2.11.)
- **Helpful nuance:** on every paid tier (not Free), third-party / host VMs do **not** count against the node limit — only Cisco routers/switches do. So Linux boxes inside CML don't eat the 40-node budget.
- Above that: CML-Enterprise is licensed per concurrent user (multi-user), not per node.

## One-line summary
One big **Proxmox** host → **CML** as a VM for the routed multi-site network → cloud workload VMs bridged into CML via external connectors → a self-hosted **Headscale/Netbird** WireGuard mesh for anywhere-access and site-to-site WAN — with Fenrir's security model carried throughout.

## Résumé / skills this demonstrates
Data-center virtualization (Proxmox), private cloud / IaaS, multi-site dynamic routing (OSPF / EIGRP / BGP), SD-WAN / site-to-site VPN, self-hosted zero-trust-style remote access (WireGuard/Headscale), infrastructure-as-code and segmentation discipline — i.e. the IT-infrastructure / network-engineering breadth beyond the single-site Fenrir lab.

## Open decisions (revisit at build time)
- Hardware: used server vs. custom/quiet build — decide on future pricing; budget TBD.
- Whether to add OpenStack/CloudStack later purely for the "private cloud" keyword (on top of Proxmox).
- Scope of the simulated WAN (how many offices, hub-spoke vs. mesh, which routing protocol is the showcase).

## Status
Backburner. Sequence: finish the offensive drills (remaining OT + lateral-movement + rogue-peer), the sysadmin drill track, disaster recovery, the AI assistant — *then* this. Captured now as intent; a "where this is headed" slide goes in the deck at the next portfolio pass so employers see the direction even before it's built.
