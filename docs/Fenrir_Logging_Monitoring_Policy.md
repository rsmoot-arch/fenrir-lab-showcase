# Fenrir Lab — Logging & Monitoring Policy
_Date: 2026-12-18. Internal governance doc._

## 1. General
Logging & monitoring defines what events are recorded, how long they are kept, how they are reviewed, and
how anomalies raise alerts. The goal is that nothing security-relevant happens without a record, and that
the record is actually watched — including watching the monitor itself.

## 2. This system
- **SIEM:** Wazuh (`siem`) is the central log + alert engine; agents on every managed host forward events;
  custom OT rules cover Modbus safety-parameter writes.
- **Network monitoring:** LibreNMS + Netdisco on the OOB monitor (SNMPv3) for device health and topology.
- **OT detection:** the passive Modbus IDS (`ids.py`) flags safety-limit tampering (direction-aware,
  source-aware) and contested-register (two-writer) activity → Wazuh.
- **Triage:** Huginn (advise-only) produces grounded, cited notes on alerts; OT-involved alerts stay
  investigate/notify-only.

## 3. Policy
1. **What is logged:** authentication and privilege use; OT control-plane writes (Modbus setpoints/coils);
   network/device health; host integrity and service state; firewall decisions at the zone conduits.
2. **Retention:** keep SIEM alert data and host logs long enough to investigate across multi-day gaps;
   set explicit journald caps on single-`/` hosts so logs can't crowd the root filesystem.
3. **Review cadence:** alerts triaged on arrival (Huginn-assisted); a periodic review of lower-severity
   trends against the **baseline-traffic profile** (built from the monitoring stacks + the Wireshark
   scenarios) _(baseline profile pending)_.
4. **Alert tiers:** CRITICAL = OT safety-parameter tamper / interlock bypass; HIGH = auth/priv-esc,
   lateral movement; MEDIUM/LOW = health and hygiene.
5. **Monitor-the-monitor (required):** because the SIEM can fail silently (analysisd stopped while the
   manager ran — observed 2026-12-16), a **SIEM-health alarm runs off-SIEM and alerts through an
   independent channel** (loud local marker on the OOB monitor). Companion reliability alarms:
   backup-freshness and TLS-cert expiry _(all three pending build)_.

## 4. Tie-in
Supports the SSP; feeds the IR plan and the detection catalog; the reliability alarms are tracked in the
ToDo.
