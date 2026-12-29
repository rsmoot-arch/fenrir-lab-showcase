# Fenrir — AI Risk Assessment

_Date: 12-29-2026. Governance doc. The risk assessment for the AI/agentic components of the Fenrir lab, mapped to recognized frameworks. Satisfies ISO/IEC 42001 §6.1.2 (AI risk assessment) and §6.1.4 (AI system impact assessment) for the lab's AI management. Live component state tracks `Fenrir_System_State.md`; this doc assesses risk, not configuration._

## 1. Purpose & scope

Fenrir uses AI not only as a subject of defense but as an active component: constrained agents assist detection, triage, and purple-team exercises, and the lab depends on a third-party model API. This assessment identifies the risks those AI components introduce and the controls that manage them, so the AI is run with the same rigor as the rest of the critical environment.

**AI systems in scope**
- **Defensive / triage agents** — the detect → triage → recommend loop (Huginn-class triage; Heimdall-class defensive agent): consume IDS/SIEM signal, classify and advise. **Detect-and-advise only on OT; nothing writes to a control device.**
- **Offensive agent (Loki)** — a constrained red agent used in purple-team drills, gated.
- **Corpus / retrieval (Mimir-class)** — retrieval + synthesis over the lab's own documentation.
- **In-session assistant** — the coaching/build assistant used to design and review the lab (never operates the live lab).
- **Third-party model dependency** — the Anthropic API (`claude-haiku-5-5`), keyed from `~/.fenrir` on srv2. This is the lab's AI **value chain**.

**Out of scope:** the OT process logic itself (covered by the SSP and threat model); conventional host/network risk (covered by the risk register).

## 2. Frameworks applied

| Framework | Version | Role in this assessment |
|---|---|---|
| **NIST AI RMF** (AI 100-1) | 1.0, Jan 2023 (revision in progress) | Top-level structure — Govern / Map / Measure / Manage |
| **NIST Generative AI Profile** (AI 600-1) | Jul 2024 | The 12 GenAI-specific risks + suggested actions |
| **OWASP Agentic Top 10 / ASI** | Dec 2025 / Feb 2025 | Agent-specific threats (goal hijack, tool misuse, memory poisoning, rogue agents) |
| **ISO/IEC 42001** | 2023 | AI management system alignment (§6.1.2 / §6.1.4; Annex A controls) |
| **AI-BOM / model provenance** | CycloneDX ML-BOM, SPDX 3.0 | Value-chain inventory + provenance of the model dependency |

## 3. NIST AI RMF mapping (Govern / Map / Measure / Manage)

- **GOVERN** — The agent program runs under written scope and hard limits: a **safe-word / out-of-band unlock gate**, a two-tier authorization model, and the rule that **a human always decides and nothing writes to OT control**. API keys are never in Git; the operator types every credential (keys live in `~/.fenrir`). Governs third-party AI risk (**Govern 6**).
- **MAP** — Context is framed: each agent's purpose, inputs, tools, and blast radius are enumerated (this doc + the agentic-defense drills). Third-party components — the model API — are mapped as a dependency (**Map 4**).
- **MEASURE** — Agent behavior is observed: actions are logged, drills score and review the loop, and detections are validated against known-good/known-bad. Effectiveness is exercised in game-day drills.
- **MANAGE** — Risks are treated by constraint (scope, gating, read-only OT), monitored (logs, SIEM), and recovered (human override, kill the agent, the pump's own fixed-threshold trip as last-resort safety). Third-party failure is handled by the human-in-the-loop fallback (**Manage 3**).

## 4. GenAI Profile (NIST AI 600-1) — which of the 12 risks apply

| GenAI risk | Applies to Fenrir? | Lab mitigation |
|---|---|---|
| **Information security** | **High** — agents hold API access and tool permissions | Scoped credentials, keys off Git, least-tool, logged actions, blast-radius limits |
| **Human-AI configuration** (over-reliance, automation bias) | **High** — agents advise on security actions | Human-decides gate; agents recommend, never act on OT; drills teach the method, not the answer |
| **Confabulation** (hallucination) | **High** — triage/corpus synthesis can be wrong | Advice is evidence-cited; a human adjudicates; no agent output auto-executes |
| **Value chain & component integration** | **High** — depends on a third-party model/API | §6 below: provenance, version pinning, key handling, AI-BOM |
| **Information integrity** | Medium — agent could be fed poisoned signal | IDS/SIEM corroboration; human review; detection validation |
| **Data privacy** | Medium — lab data to the API | Clean-room data only; no secrets/PII in prompts |
| **Dangerous / CBRN / obscene / IP / bias / environmental** | Low / N/A for this lab | Noted and dismissed with rationale; revisit if scope changes |

## 5. Agentic risk — OWASP Agentic Top 10 (Dec 2025)

The defensive, offensive, and triage agents are **tool-using, memory-maintaining, multi-step** systems, so the agentic taxonomy is the sharpest lens.

| OWASP ASI risk | Fenrir exposure | Control in place / planned |
|---|---|---|
| **ASI01 Agent Goal Hijack** (e.g. prompt injection via read content — EchoLeak CVE-2025-32711) | Triage agent reads attacker-influenced logs/alerts | Treat all ingested content as untrusted; human adjudication; no auto-action |
| **ASI02 Tool Misuse** | Agents invoke lab tools | Least-tool scoping; allow-list of actions; OT tools read-only |
| **ASI03 Identity & Privilege Abuse** | Agents hold credentials | Short-lived / scoped keys; operator-held; no standing OT write |
| **ASI04 Memory Poisoning** | Agents retain state/corpus | Corpus is the lab's own clean docs; validate retrieval; reset paths |
| **ASI05–06 Resource / cascading** | Multi-step reasoning drift | Drills bound scope; step limits; human checkpoints |
| **ASI07 Insecure Inter-Agent Comms** | Loki ↔ Heimdall / triage | Safe-word gate between red/blue; out-of-band unlock |
| **ASI08 Human-Trust Manipulation** | Over-trust of agent advice | Human-decides; show evidence, not verdicts |
| **ASI10 Rogue Agents** | Autonomy expansion (Loki) | **Deferred**; guard-railed, gated; strictly bounded when enabled |

**Top-three agentic risks (per OWASP field data): memory poisoning, tool misuse, privilege compromise — all three are directly addressed by the lab's read-only-OT + scoped-credential + human-in-the-loop design.**

## 6. AI supply chain & third-party risk

The lab's AI value chain is a **single third-party dependency: the Anthropic model API (`claude-haiku-5-5`)**, reached with an operator-held key.

- **Provenance / AI-BOM** — record the model name/version, the API endpoint, the SDK/library versions, and the key's storage location as a lightweight AI-BOM. Pin versions; note that a model version change is a change-managed event.
- **Key handling** — keys never enter Git or any generated file; stored in `~/.fenrir`; operator types them. (Already a lab standing practice — this assessment formalizes it as the primary supply-chain control.)
- **Integrity** — prompt/response integrity relies on TLS to the API; no local model weights to poison (reduces the training-data/serialization attack surface). The residual exposure is **downstream prompt injection** (covered under ASI01) and **vendor availability** (covered by the human-in-the-loop fallback).
- **Framework note** — NIST AI RMF covers third-party under **Govern 6 / Map 4 / Manage 3**; ISO 42001 Annex A covers AI system/data provenance; neither mandates a cryptographic provenance structure, so the AI-BOM here is descriptive, not signed.

## 7. AI risk register (top items)

| ID | Risk | Likelihood | Impact | Residual control | Status |
|---|---|---|---|---|---|
| AI-1 | Prompt injection hijacks the triage agent (ASI01) | Med | Med | Untrusted-input handling + human adjudication; no auto-action | 🟡 monitor |
| AI-2 | Agent tool/privilege abuse reaches OT control | Low | High | OT read-only; scoped creds; no standing write | 🟢 controlled |
| AI-3 | Over-reliance on agent advice (automation bias) | Med | Med | Human-decides; evidence-first; drill training | 🟡 monitor |
| AI-4 | Third-party model/API change or outage | Med | Low | Version pinning; human-in-the-loop fallback | 🟢 controlled |
| AI-5 | Rogue autonomous behavior if Loki autonomy enabled | Low | High | Deferred; safe-word gate; bounded scope | 🔵 roadmap |
| AI-6 | Confabulated detection/triage | Med | Med | Evidence citation; corroboration; human review | 🟡 monitor |

## 8. ISO/IEC 42001 alignment

This document satisfies **§6.1.2 (AI risk assessment)** and **§6.1.4 (AI system impact assessment)** for the lab's AI management, and supports Annex A objectives for AI policy, impact assessment, AI system lifecycle, and third-party/supply-chain. Combined with the existing SSP, risk register, threat model, change-management, and audit program, the lab operates an AIMS-equivalent governance set for its AI components — not certified, but structured to the standard.

## 9. Open items / roadmap

- 🟡 Stand up a lightweight **AI-BOM** entry (model, SDK, endpoint, key location, pinned versions) — can live in `Fenrir_External_Dependencies.md` or a small `Fenrir_AIBOM.md`.
- 🟡 Add the **agentic-AI threats** (goal hijack, tool misuse, memory poisoning) as a category in `Fenrir_Threat_Model.md`, and the AI risk-register items to `Fenrir_Risk_Register.md`.
- 🟡 Add **NIST AI RMF / GenAI Profile / ISO 42001 / OWASP Agentic** to `Fenrir_Control_Framework_Mapping.md`.
- 🔵 Re-score AI-5 when/if Loki autonomy is enabled (post-CVP, gated).
- 🔵 Revisit against the **revised NIST AI RMF** when it publishes (in progress under the 2025 AI Action Plan).

---
_Frameworks referenced: NIST AI RMF (AI 100-1, 2023); NIST Generative AI Profile (AI 600-1, 2024); OWASP Agentic Top 10 (2025) + OWASP ASI Threats & Mitigations (2025); ISO/IEC 42001:2023; AI-BOM (CycloneDX ML-BOM / SPDX 3.0)._
