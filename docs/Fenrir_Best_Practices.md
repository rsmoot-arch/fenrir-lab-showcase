# Fenrir Lab — Security & Ops Best-Practices
_Date: 2026-12-19. The operating principles the lab is actually run by — least privilege, no secrets in git, read-only OT, and the rest — each with how it is done and why. Internal governance doc; a summary rides in both decks._

## 1. Purpose
This is the short list of rules the lab holds to, distilled from how it's actually operated rather than copied from a textbook. Each one is a principle (the general rule), how it shows up in this system, and why it matters. These are the habits a reviewer looks for.

## 2. The practices

### 2.1 Least privilege
Rights belong to the group, not the person, and each account gets only what its job needs. In this system: five roles with group-based sudo and SSH, identical on every host, every command logged by name. Why: a stolen operator login can't install software or reach the fleet; a compromised account is bounded by its group.

### 2.2 Management is out-of-band and scoped
Admin access rides a separate plane, not the data path. In this system: SSH is accepted only from the management box (`192.168.56.1`) and the Ansible host (`10.60.0.11`); an OPNsense backstop denies cross-zone SSH even if a host's own rules are wiped; the management network is off the CML/VLAN fabric so a VLAN mistake can't lock out management. Why: the path the site is managed through must survive the site breaking.

### 2.3 Default-deny and segmentation
Nothing crosses a zone unless a rule allows it. In this system: OPNsense is default-deny between all zones; CMD↔FLEET is blocked at OT-R1; the DMZ can't reach inward; the fleet has no internet. Why: a breach in one zone doesn't become a breach of the whole site.

### 2.4 OT control is advise-only and read-only
Automation never writes to a control device. In this system: the AI agents (Loki, Heimdall, Huginn, Mimir) surface findings and draft actions, but a person runs every one; the OT Modbus monitor and SNMP polling are read-only; containment on OT is manual and safety-first. Why: an automated block or lock on a live control system can cause the incident it was meant to prevent.

### 2.5 No secrets in git, ever
Keys, passwords, and tokens never enter a repo or any Claude-authored file. In this system: secrets live in `~/.fenrir` on srv2; the operator types every credential; Ansible pulls from a vault, not plaintext. Why: a public repo plus a committed key is a breach waiting to be indexed.

### 2.6 Deploy keys over long-lived tokens
Prefer scoped, revocable credentials to broad standing ones. In this system: GitHub access uses an SSH deploy key scoped to the one repo rather than a long-lived personal access token; API keys are rotated and inventoried (`Fenrir_Expiring_Secrets.md`). Why: a scoped key that leaks costs one repo, not the whole account.

### 2.7 Key rotation and a crypto bill of materials
Know every algorithm in use and have a plan to move off the weak ones. In this system: the CBOM inventories each algorithm with its data class and PQC-readiness; the Key Management policy sets lengths and rotation cadence; keys were rotated during the migration. Why: crypto that isn't inventoried can't be protected, and the post-quantum deadlines are already dated.

### 2.8 Detect on the segment where the attack happens
Put the sensor where the traffic is, not only at the edge. In this system: Suricata watches every zone crossing at the firewall; a passive Modbus monitor sits on the Pumps host to see writes the firewall can't read inside the tunnel; Wazuh agents report from every zone. Why: a sensor is blind to any attack hidden in a log it isn't reading — the injection drill proved that exactly.

### 2.9 Back it up and prove the restore
A backup that hasn't been restored is a guess. In this system: all VMs are cold-backed-up off-host to an external SSD, weekly full plus daily snapshots, with the restore tested. Why: DR only counts once it has been watched coming back.

### 2.10 Patch the isolated zones without opening them
Keep the sealed zones sealed while still updating them. In this system: a single Squid proxy on srv fetches packages for the control room and fleet; no OT host touches the internet directly. Why: patch posture and isolation don't have to trade off.

### 2.11 Clean-room discipline
The public record carries no real-world identifiers. In this system: vendor-neutral names throughout (PLC, FLEET), no real asset tags, model codes, OEM names, or employer references in anything headed to the showcase; a sanitize gate before release. Why: a portfolio shouldn't leak what a real site wouldn't want leaked.

## 3. Maintenance
A new practice is added here the day the decision is made (first entry: the SSH-deploy-key-over-PAT choice, 2026-12-18). Indexed by `Fenrir_System_Security_Plan.md`; summarized on the Overview and Network Diagram decks.
