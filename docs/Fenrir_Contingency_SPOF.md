# Fenrir Lab — Contingency & Single-Point-of-Failure Register
_Date: 2026-12-18. Internal governance doc. Pairs with `Fenrir_Backup_Recovery_Plan.md`._

## 1. General
A contingency/SPOF register names the components whose failure degrades the whole system, states the
impact, the current mitigation, the residual risk, and the action. It also records the recovery targets
(how fast, how much data loss is tolerable) so a bare "backups exist" becomes a measurable claim.

## 2. Recovery targets (RTO / RPO)
Set explicit targets referencing the DR plan (off-host cold backup + daily snapshots / weekly fulls):
- **RPO (tolerable data loss):** ≤ 1 day for configs/docs/repo (Git + Drive are near-real-time); ≤ 1 week
  for full VM images.
- **RTO (tolerable downtime):** best-effort for a learning lab; the tested restore path is the control.
- A **fresh clean baseline backup** is due at the next lab parking (the last full predates the snapshot
  delta repair) — tracked in the ToDo.

## 3. SPOF register
| Component | Impact if it fails | Current mitigation | Residual / action |
|---|---|---|---|
| **SIEM (`siem`)** | Blind to all alerts; can fail **silently** (observed 2026-12-16, analysisd stopped) | SIEM-health alarm off-SIEM via loud local marker on the OOB monitor _(pending build)_ | Single manager; acceptable for a lab once the health alarm lands |
| **Host memory pressure** | pump-master froze hard; blender stalls — the fleet is near host RAM limits | Restart recovers; lean VMs flagged | **Action:** track host RAM headroom; bump pump-master (~1.6 GB) if it recurs _(decision pending)_ |
| **OPNsense firewall** | All inter-zone routing/segmentation down | Config backed up; RAM sized to 4 GB | Single firewall by design; restore from backup |
| **`srv2`** | Hosts the AI stack **and** the backup/rclone path — double duty | Git + Drive copies; host firewall done | **Action:** back up srv2 itself (tracked); consider splitting roles later |
| **OOB monitor** | Loss of topology/health visibility **and** the SIEM-health marker channel | OOB-only, hardened | Single monitor; accept for a lab |
| **External SSD (DR target)** | Primary off-host backup gone | Second DR target (Google Drive) evaluated _(pending)_ | Add the Drive copy to remove the single-target risk |

## 4. Tie-in
Supports the SSP; the SIEM-health alarm (Logging & Monitoring policy), the RAM/capacity items, srv2 backup,
and the second DR target are all tracked in the ToDo.
