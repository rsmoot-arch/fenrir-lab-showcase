# Fenrir Lab — Change Management
_Date: 2026-12-19. How changes to the lab are proposed, made, verified, and recorded — and what "normal" traffic looks like so a change (or an attack) stands out. Internal governance doc._

## 1. Purpose
Every change to a running system is a chance to break it or to open a hole. This policy keeps changes deliberate and reversible, and keeps a record of what changed and why. In a one-operator lab the discipline matters more, not less — there's no second set of eyes, so the process is the second set of eyes.

In general terms, change management is: propose → review → apply → verify → record, with a way to roll back. In this system the mechanism already exists — **Git is the change log and Ansible is the apply step** — so this policy mostly formalizes what the tooling already enforces.

## 2. What counts as a change
A change is anything that alters configuration, access, code, or the network: a firewall rule, a user or group, a playbook, a host's services, a VLAN or ACL, a container, a credential. Reading state is not a change. The `*-audit.yml` playbooks and `show` commands are read-only and need no gate.

## 3. The mechanism
- **Source of truth:** the `fenrir-lab` Git repo on srv2. Configuration-as-code lives there; the host is built to match the repo, not the other way around.
- **Apply:** Ansible pushes the repo's state to the hosts, scoped to srv2 and logged, over the zone addresses through OPNsense. Kali is never in the inventory.
- **Change log:** the Git commit history. Every change is a commit that can be read, diffed, and reverted. There is no separate change ticket — the commit message is the record ("what and why").

## 4. The change process, step by step
1. **Branch.** Make the change on a branch, never straight to main.
2. **Preview.** For an Ansible change, run `--syntax-check` then `--check --diff` to see exactly what would change before anything is applied.
3. **Review.** Open a pull request; read the diff. For a change touching OT or the firewall, re-read it against the IR plan and the segmentation rules.
4. **Apply.** Merge, then on srv2 pull and run the playbook.
5. **Verify.** Run the playbook again — it must end `changed=0`. A second run that still shows changes means something is wrong; stop and look. Confirm the relevant detection still fires.
6. **Record.** The merge commit is the record. If the change alters a ground-truth fact, update `Fenrir_System_State.md` the same day (see the gate below).

## 5. The lab-change gate
Some changes ripple into the written record. When any of these change, update `Fenrir_System_State.md` first, cite where it was confirmed, and keep the old value in parentheses if the history matters:
- addressing, zones, VLANs, or ACL names (e.g. the `PLANT-IN`→`FLEET-IN` rename);
- a host's role, OS, or firewall engine;
- a new detection rule or agent;
- a credential rotation (the fact of it, never the secret).
Decks and the affected docs follow from System State, not independently.

## 6. Baseline-traffic profile (what "normal" is)
Anomaly detection only works if normal is written down. On a quiet lab, the only flows that should appear are the ones below (from the Data-Flow Map, LibreNMS/Netdisco, and the Wireshark scenarios). Anything else is worth a look.

| Flow | Protocol / port | Where |
|---|---|---|
| Fleet control | Modbus 502, inside WireGuard only | Pump/Frac Master → pump/blender containers |
| Tunnel keepalive | WireGuard UDP 51820 | Pumps/Blender → OPNsense hub |
| Monitoring poll | SNMPv3 (read-only), OOB | monitor → all 12 devices |
| Logs & time | syslog 514, NTP 123 | OT/DMZ hosts → srv |
| Agent reports | 1514-1515 | all zones → siem |
| Name lookups | DNS 53 | hosts → OPNsense |
| Enterprise web/mail | proxy 3128, mail 587/993 | ENT/OT → srv proxy |
| Admin | SSH 22 from 192.168.56.1 and 10.60.0.11 only | OOB/Ansible → hosts |

Red flags against this baseline: Modbus outside the tunnel, any OT host reaching the internet, SSH from any other source, east-west CMD↔FLEET, or a host that goes quiet (a silenced agent).

## 7. Maintenance
Reviewed when the tooling or the baseline changes. Indexed by `Fenrir_System_Security_Plan.md`.
