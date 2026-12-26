# Fenrir Lab — Drill 6 Command Reference (OT: Modbus)

Companion to `Fenrir_Drill_Commands.md` (Drills 1-5) — kept as its own file so the
validated 1-5 command blocks weren't touched. Fold into the main file later if wanted.
Narrative + findings: `Fenrir_AttackDefense_Writeups.md` (WRITE-UP 006).

---

## Drill 6 — Modbus Setpoint / Safety-Parameter Manipulation (OT) (status: COMPLETE 2026-12-09)

# Scenario (Option B): attacker already on a COMPROMISED Pump Master (fleet HMI/C2,
# 10.55.2.20 / wg0 10.99.0.1). Target: frac pump PLC unit 50, Modbus/TCP 10.1.50.50:502
# (inside the WireGuard tunnel). The network path TO Pump Master = a separate lateral-movement
# drill (parked). Red tools run ON Pump Master (living off the compromised C2); the detector
# runs on the Pumps host (the only trustworthy vantage). MITRE ICS: T0836 Modify Parameter.

# --- Register map (0-based, zero_mode). Holding = writable (FC06/16); Input = read-only (FC04) ---
# HR_RATE_SP=reg2 (bpm x100)   HR_PRESS_LIMIT=reg3 (psi, the writable protection limit = the gap)
# IR_PUMP_STATE=reg4   IR_ACTUAL_RATE=reg8 (bpm x100)   IR_DISCHARGE_PRESS=reg10   IR_FAULT_FLAGS=reg14
# faults: COMMS=1<<0(0b00001)  OVERPRESS=1<<1(0b00010)  OVERTEMP=1<<2(0b00100)  ESTOP=1<<3  SENSOR=1<<4

# --- A. Recon on Pump Master (confirm reach + the live fleet controller) ---
ps aux | grep -iE 'fpcm|fleet|master|pump' | grep -v grep   # -> hmi.py mastering 10.1.50.50-54:502
timeout 3 bash -c 'echo > /dev/tcp/10.1.50.50/502' 2>/dev/null && echo '502 OPEN' || echo '502 BLOCKED'
python3 -c 'import pymodbus' 2>/dev/null || echo 'no pymodbus -> use the stdlib client below'

# --- B. The attack client (am.py) -- pure-stdlib Modbus/TCP, no deps. Dropped on Pump Master. ---
# Big paste into a terminal mangles/duplicates; ship as a SINGLE-LINE base64 UNDER ~4096 chars,
# or split into 2 pieces pasted one at a time (printf '%s' '<part>' > f ; printf '%s' '<part>' >> f ; base64 -d f > am.py).
# am.py commands: baseline | rate | choke [psi] | defeat | restore
python3 /root/am.py baseline   # read-only: state, actual rate, discharge, setpoint, press-limit, faults

# --- C. Red, two findings + the real attack ---
# Finding 0: a ONE-SHOT write loses -- the HMI re-asserts RATE_SP *and* HR_PRESS_LIMIT every cycle.
# The injected value flaps against the HMI's; nothing sticks. (naive injection = a write-race)
python3 /root/am.py rate   # Stage 1: HAMMER RATE_SP=20.00 to win the race
# -> rate pins at 20, discharge ~9000psi (UNDER the 9500 limit -> protection never engages),
# and OVERTEMP (fault=0b00100) sets: overdriving damages the unit thermally.
# NOTE: max rate can't exceed 9500 here, so RAISING the limit (defeat) shows nothing -- honest sim limit.
python3 /root/am.py choke 5000   # Stage 2 (the real T0836): HAMMER HR_PRESS_LIMIT down to 5000
# -> pump goes PRESS_LIMITED, servos rate 14 -> 8.3 bpm, discharge ~6900 -> ~4900, held at the bogus limit,
# while the operator's setpoint stays 14.00. Covert sabotage: commands 14, delivers 8.3, reads "pressure limited".
python3 /root/am.py restore   # stop injecting; the HMI pulls rate/limit back to normal (idempotent)

# --- D. Blue side: a PASSIVE Modbus IDS on the Pumps host (NOT pump telemetry -> SIEM; a SOC
# doesn't ingest pump fault bits, and the PLC log shows the effect, not the writes). ---
# ids.py = ~2.8KB pure-stdlib sniffer; read-only (never writes -> safe on the OT side). Ship like am.py.
# KEY capture gotcha: raw AF_PACKET/SOCK_RAW saw NOTHING -- the pump traffic rides wg0 (L3, no Ethernet
# header). Use COOKED capture: socket(AF_PACKET, SOCK_DGRAM, ntohs(0x0800)) -> hands up the IP packet
# uniformly on the bridge AND the tunnel.
# Two detectors, each tuned to the register's NORMAL behavior:
#  * PRESS_LIMIT (reg3): a commissioned limit must stay constant -> any off-value write / any variation = signal.
#  * RATE_SP (reg2): legitimately RAMPS -> flag only oscillation (amplitude >=300 AND >=4 reversals),
#    not mere multiplicity. (A naive "more than one value" detector FALSE-POSITIVED on all
#    5 pumps from the HMI's normal ramps -- the core OT-IDS tuning lesson.)
#  + an alert throttle so a hammered attack doesn't flood.
python3 /root/ids.py   # on the Pumps host (root); leave running, then run the attack from Pump Master

# What it prints on the choke (src names the compromised C2):
# ALERT SAFETY-LIMIT WRITE  pump=10.1.50.50 unit=50 PRESS_LIMIT=5000 (commissioned=9500) src=10.55.2.20
# ALERT CONTESTED REGISTER  pump=10.1.50.50 unit=50 PRESS_LIMIT values=[5000, 9500] (two writers) src=10.55.2.20
# and on the rate-hammer: ALERT CONTESTED REGISTER ... RATE_SP min=.. max=.. reversals=.. (tuned, no ramp false-positives)

# --- E. Mitigation (OT: detection-only on the plant; never auto-block a running pump) ---
#  * REAL fix: an INDEPENDENT HARDWIRED over-pressure trip (DI OVERPRESS_SW + DO KICKOUT) the network can't
#    move -- the current software HR_PRESS_LIMIT being network-settable IS the vulnerability. (on the PLC-I/O to-do)
#  * Segmentation + write-allowlist: only the fleet controller writes pump holding regs; safety regs read-only
#    from the network / set at commissioning only.
#  * This passive IDS as the monitoring layer; forward its ALERTS (a security event, unlike raw telemetry) to the SOC.
#  * Modbus has no auth/integrity -- the tunnel protects transit, nothing once an endpoint is owned.

# Cleanup: remove am.py from Pump Master (attacker artifact / blue-side forensic evidence); ids.py stays as the sensor.
