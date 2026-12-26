# Fenrir Lab — Disaster Recovery Plan

_Internal governance doc. Catalyst: 2026-12-05, a coffee spill killed the Latitude's keyboard (the machine survived). The near-miss made the point — the whole lab lives on one laptop. This plan sets the DR strategy; its executable companions are `Fenrir_Backup_Recovery_Plan.md` (VM cold backups to the external SSD), `Fenrir_Restore_Runbook.md` (srv config/data restore), and `Fenrir_GoogleDrive_DR_Setup_Runbook.md` (offsite copy)._

---

## 1. What counts as a "disaster"
- **Host loss** — the Latitude dies, is stolen, or is destroyed.
- **VM corruption** — a guest won't boot, a disk image goes bad, a bad change bricks a host.
- **Compromise** — ransomware or an attacker (ironic in a security lab) encrypts/wipes data.
- **Accidental deletion** — a wrong `rm`, a snapshot pruned too far, a dropped database.
- **Failed change** — an Ansible run or a config edit breaks the fleet.

## 2. What is protected (asset tiers)
**Tier 1 — irreplaceable, small (must be offsite):**
- `fenrir-lab` Git repo (playbooks, agents, configs) — *already on GitHub*.
- Docs, decks, write-ups — *already in Google Drive*.
- OPNsense configuration (the firewall/IDS/rules — hand-built, not in Git).
- Wazuh/SIEM: `/var/ossec` config, custom rules/decoders, and the alert data.
- srv2 nightly backup archives.
- App/data stores: the Well Records Portal DB, the historian data, any pump/agent state.

**Tier 2 — large but rebuildable (nice to have off-host):**
- The VM images themselves (~tens of GB). Rebuildable from ISO + Ansible, but slow — having images means hours-to-restore instead of days-to-rebuild.

## 3. Targets (realistic for a lab)
- **RPO** (how much can be lost): **1 day** for Tier 1 (nightly), 1 week for images.
- **RTO** (how fast back up): **a few hours** restoring from images; **1–2 days** rebuilding from scratch (ISO + Ansible) if there are no images.

## 4. What already protects the lab
- **GitHub** = offsite copy of all code/config-as-code (srv2 pushes over an SSH deploy key).
- **Nightly srv→srv2 backups** (Ansible backup role, 02:30 timer, `Persistent=true`).
- **External SSD cold backups** of all 11 VM folders — the off-host copy, drive D: at `D:\FenrirDR\<date>\`, battle-tested during the 2026-12-13 snapshot-corruption recovery. Procedure: `Fenrir_Backup_Recovery_Plan.md`.
- **A written, tested restore runbook** — `Fenrir_Restore_Runbook.md` (quarterly restore test performed; single-file / whole-service / full-host paths).
- **Config-as-code**: Ansible can rebuild any host's users/hardening/services from Git.

## 5. Remaining gaps
1. **Offsite cloud copy of the Tier-1 set is in progress** — a monthly rclone push of the srv archives to Google Drive (`Fenrir_GoogleDrive_DR_Setup_Runbook.md`, auth being finished). Until it's live, the srv archives and the SSD both sit with the laptop.
2. **VM-image copies are manual** — the cold SSD backup covers the VM folders, but weekly image generations aren't yet automated.
3. **Restore drills are manual/quarterly** — no scheduled, alerting restore test yet (a natural Ratatoskr fault; also the silent-archive-rot detector).

## 6. Strategy — the 3-2-1 rule
Three copies, two media types, one offsite.
- Copy 1: the live lab on the Latitude.
- Copy 2: the **external SSD** (drive D:) — VM folder backups + the Tier-1 critical set.
- Copy 3 / offsite: **GitHub** (code, already) + a **cloud copy of the Tier-1 set** (Google Drive, monthly rclone — being finished).

## 7. Implementation status
1. **External SSD (≥1 TB):** in use (drive D:, ~931 GB). ✅
2. **VM cold backup to the SSD:** `Fenrir-Backup.ps1`, cold (lab off), robocopy restartable, verified by size + log. ✅ (`Fenrir_Backup_Recovery_Plan.md`)
3. **Tier-1 critical export** (OPNsense `config.xml`; Wazuh `/var/ossec/etc` + rules/decoders + alert index; srv2 archives copied off-host; portal/historian DB dumps; a `git bundle` of `fenrir-lab`): partially covered by the above; a consolidated nightly/shutdown export script is a remaining build item.
4. **Restore runbook:** written and test-restored. ✅ (`Fenrir_Restore_Runbook.md`)
5. **Offsite cloud copy:** rclone → Google Drive, monthly timer — auth being finished. ⏳ (`Fenrir_GoogleDrive_DR_Setup_Runbook.md`)

## 8. Restore runbooks (by scenario)
- **Laptop dead / replaced:** new machine → install VMware Workstation + CML → copy the VM folders back from the SSD → import → run Fenrir-Bringup → `ansible all -m ping` to verify → spot-check the fleet (pumps at rate) and the SIEM.
- **One VM corrupt:** restore its latest dated backup; if the image is bad, restore the VM folder from the SSD and apply the delta-repair recipe in `Fenrir_Backup_Recovery_Plan.md`; re-verify with Ansible.
- **Service/data loss (portal, historian, mail, SIEM):** restore that data store from the nightly backup (`Fenrir_Restore_Runbook.md`); re-run the owning Ansible role to rebuild config.
- **Compromise (ransomware/attacker):** isolate; rebuild hosts from **known-good** Git + the last clean image generation (not the most recent, which may be encrypted); rotate credentials.

## 9. Test cadence
- **Quarterly restore drill** (one VM + one service, timed). An untested DR plan fails when it is needed. Each drill is also a portfolio artifact — "designed and *tested* a DR plan for a converged IT/OT environment" is exactly the line OT employers want to see.

## 10. Off-host target (decided)
External SSD (VM images + Tier 1) **plus** Google Drive for the small Tier-1 set (configs, DB dumps, Git bundle) — cheap, simple, and Drive is already in use. A dedicated versioned cloud backup (e.g. Backblaze B2) remains an option if hands-off versioned offsite is wanted later.
