# Fenrir Lab: Agentic-Defense (AI-SOC) Drills

_Drills for the AI-defense skill: running a small, bounded, human-in-the-loop "agentic SOC" against the Fenrir lab. The premise is the real one, and AI-orchestrated attacks move at machine speed, so detection, triage, and response have to be AI-assisted while a human keeps control of the consequential calls. These build directly on what is already in place: Loki (offense, Kali), Wazuh (SIEM), the Modbus IDS, and Huginn (triage)._

_Style matches the networking/attack-defense drills: general idea → how it maps in Fenrir → steps → what it teaches. Every drill is reversible and safe._

---

## 0. Safety frame (non-negotiable, applies to every drill)

- **Advise-only by default.** The AI triages and *recommends*; it does not act on its own.
- **Human-in-the-loop for consequences.** Any response that changes state (blocking, isolating, disabling) is proposed to the operator and executed only on approval.
- **OT is read-only, always.** On the OT side (Modbus IDS, pumps/blender) the loop may detect and advise **only**, never auto-write to a control register, never auto-block an OT path. Containment actions are **IT-side only**.
- **Attacks stay on the range.** Loki runs from Kali against lab targets only. Snapshot/know-the-revert before each run.
- **Measure, don't just watch.** Most of these drills have a clock or a count, and the point is to *see* the speed/volume asymmetry, not just that an alert fired.

## 1. The loop being drilled

Detect (IDS/Wazuh) → **Triage** (Huginn: what is this, how bad, what's the evidence) → **Recommend** (a next step or a response) → **Human decides** → Act (the operator, or an approved playbook) → **Learn** (close the gap). Each drill below exercises one or two links in that chain.

---

## Drill D-A: Machine-speed detection

**Idea:** a human SOC can't keep pace with an automated attack, so the job is to measure whether the AI-assisted pipeline can.

**Fenrir:** Loki runs a fast, scripted multi-step attack (recon → exploit attempt → lateral move) from Kali against an IT target, and Wazuh + Huginn are the defense.

**Run:**
1. Snapshot the target host. Note the time.
2. From Kali, launch Loki's chained sequence against the IT target (e.g. a scan → a known-vuln probe → an attempt to pivot).
3. Watch Wazuh for the alerts, then run `huginn latest` to triage the top one.
4. **Record two timestamps:** attack start → first useful triaged verdict from Huginn. That gap is the detection-to-understanding time.

**Teaches:** the speed asymmetry made concrete, and where the pipeline is slow (rule lag, triage latency). Revert: restore the snapshot.

## Drill D-B: Analyst as agent-manager (advise → approve → act)

**Idea:** the realistic agentic SOC isn't lights-out: the analyst becomes the manager who approves the agent's proposed actions.

**Fenrir:** Huginn triages a confirmed IT-side intrusion and **proposes** a containment action: e.g. "block `10.60.0.50` at OPNsense" or "isolate this host." The operator reviews the evidence and approves or rejects; the **operator** executes the approved action (or an approved playbook).

**Run:**
1. Trigger a clear IT-side detection (Loki from Kali).
2. `huginn latest` → read the verdict + the recommended next step.
3. Make the call: approve → apply the OPNsense block manually; or reject with a reason.
4. Confirm the action had the intended effect, then undo it.

**Teaches:** the human-in-the-loop discipline, writing/approving a bounded response, and why the AI must *propose* not *execute*. Guardrail: never wire this to auto-apply; never target an OT path. Revert: remove the OPNsense rule.

## Drill D-C: Alert-flood triage

**Idea:** real SOCs drown in volume; the AI's value is prioritization, not just detection.

**Fenrir:** generate a burst of mixed alerts, some benign (noisy scans, expected admin traffic), some real (an actual exploit attempt), and use Huginn to rank what matters.

**Run:**
1. From Kali, kick off several low-value noisy events plus one or two genuine attacks, close together.
2. Let Wazuh collect them, run Huginn across the batch.
3. Judge: did it surface the real ones and down-rank the noise? Note any false-positive it over-weighted or real one it missed.

**Teaches:** triage under volume, false-positive/false-negative judgment, and tuning what Huginn treats as high-signal. Revert: none needed (read/triage only); clear test alerts if desired.

## Drill D-D: AI-vs-AI engagement

**Idea:** the arms race in one box, automated offense against automated defense, then learn from the replay.

**Fenrir:** Loki (automated offense, Kali) runs an engagement end-to-end against an IT target while Wazuh + Huginn defend. Afterward the full session logs on both sides are reviewed.

**Run:**
1. Snapshot. Start capture (Wazuh is already logging; optionally a pcap on the target).
2. Run Loki's fullest automated sequence.
3. Afterward, line up **offense log vs defense log**: what did Loki do, what did the defense catch, and where's the gap (dwell time between an action and its detection)?

**Teaches:** reading an engagement as a timeline, measuring dwell time, and seeing exactly what slips past current coverage: the input to D-E. Revert: restore the snapshot.

## Drill D-E: Detection-gap / threat engineering

**Idea:** the modern analyst writes detections; every missed attack becomes a new rule.

**Fenrir:** take something D-D or D-A let through, and close it with a new Wazuh rule (or an IDS tweak).

**Run:**
1. Pick one attacker action that produced no (or a weak) alert.
2. Find its signal in the raw logs (the log line/field that betrays it).
3. Write a Wazuh rule to catch it; set a sane level.
4. Re-run just that attack step and confirm the new rule fires and Huginn triages it.

**Teaches:** the detect-engineering loop (observe → signal → rule → verify): the single most valuable defensive habit. Revert: keep the rule if good; otherwise remove it. Commit good rules to the repo.

## Drill D-F: OT agentic-defense (read-only, highest stakes)

**Idea:** the same loop on the OT side, where the guardrails are strictest, detect and advise only, a human always decides, nothing writes to control.

**Fenrir:** simulate an OT attack, a Modbus **safety-limit write** toward the pumps, and run the detect → triage → advise chain. The Modbus IDS flags it, Wazuh raises the rule (100601/100602), Huginn triages with the `[OT-INVOLVED]` badge and recommends a step for a **human** to take.

**Run:**
1. From the attack side, issue the simulated safety-parameter write (the existing Modbus drill scenario).
2. Confirm the IDS logs it and Wazuh fires the OT rule.
3. `huginn <rule_id>` → read the OT-badged verdict and its recommended next step.
4. The **operator** decides the response (e.g. notify, investigate the master, physically verify): the loop does **not** act on OT.

**Teaches:** OT detection at machine speed with absolute human control; why OT defense is advise-only; reading an OT-specific triage. Guardrail: never let any step write to a control register or auto-block an OT path. Revert: the simulated write is already modeled as reversible in the Modbus drill.

---

## Where this is going

D-A, D-B, and D-C are the highest-value and closest to buildable on what is already running. D-E is the skill that compounds, so every run should end with "what to add to catch that next time." Capture good runs as short write-ups for the portfolio, and they're direct evidence of the AI-defense skill the agentic-SOC roles are hiring for. The model-driven Huginn upgrade (on the ToDo) turns D-B from a fixed pipeline into a real agent loop, so do that one here when it is reached.
