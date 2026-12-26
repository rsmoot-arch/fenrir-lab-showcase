# Fenrir Lab — Secure Configuration / Hardening Baseline
_Date: 2026-12-18. Internal governance doc. The hardening drills are the evidence against this baseline; items that a drill delivers are marked PENDING._

## 1. General
A hardening baseline is the known-good, minimal-attack-surface configuration each class of system must meet (CIS-benchmark style): only required services, locked-down remote access, default-deny networking, and auditable settings. Drift from the baseline is a finding.

## 2. This system — host classes & baseline controls
| Class | Hosts | Baseline controls |
|---|---|---|
| **Enterprise Linux (Fedora)** | `ws` | SSH only inbound (close the firewalld high-port range) **[PENDING — Drill 8]**; mDNS/avahi + LLMNR disabled ✅; SELinux enforcing ✅ |
| **Debian server** | `srv2` | host firewall scoped ✅; `systemd-networkd-wait-online` masked ✅; security auto-patch ✅; secrets off-repo ✅ |
| **DMZ server** | `srv` | service least-privilege — run wellportal as a dedicated unprivileged account **[PENDING — Drill 4]**; malware scanning on web/mail _(optional)_ |
| **OT/control hosts** | pumps, blender, pump-master, frac-master | nftables/firewalld default-deny with explicit permits only **[PENDING — OT-edge hardening]**; manual patch windows; advise-only/read-only control plane |
| **Firewall** | OPNsense | zone rules as conduits; RAM sized ✅; keep current |
| **Network (Cisco)** | OT-R1, OT-SW1 | segment ACLs default-deny at the OT edge **[PENDING]**; `FLEET-IN` ACL in place on `Gi0/0.11 in` (renamed from `PLANT-IN`, 2026-12-19) ✅; OT-SW1 pure-L2 ✅ |
| **Windows HMIs** | Pump Master, Frac Master | least-privilege logins; keep setpoints across restarts **[PENDING]**; RAM headroom (pump-master is lean) |

## 3. Baseline rules (all classes)
1. **Minimal services** — only what the role needs; disable discovery/responder surfaces (mDNS, LLMNR).
2. **Remote access** — SSH only, from management sources; no broad high-port exposure.
3. **Default-deny networking** — host firewalls and segment ACLs deny by default, permit explicitly.
4. **Auditability** — host logging to the SIEM; journald capped on single-`/` hosts.
5. **Patch posture** — per the Vulnerability Management policy (ENT auto security-only; OT maintenance-window only).
6. **Config as code** — baselines applied via Ansible roles where possible, so a re-run restores the baseline (fold the manual OOB SSH-source rules into the harden role **[PENDING]**).

## 4. Tie-in
Supports the SSP; the PENDING items are the hardening drills / OT-edge work in the ToDo; drift is tracked via change management and the detection catalog.
