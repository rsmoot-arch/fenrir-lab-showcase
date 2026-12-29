# Fenrir Lab — AI Bill of Materials (AI-BOM)

_Date: 12-29-2026. The AI value chain of the lab's agentic stack — every model, SDK/runtime, and dependency the AI layer uses, with where each credential lives. CycloneDX-style, vendor-neutral. Companion to `Fenrir_External_Dependencies.md` (all external services) and `Fenrir_AI_Risk_Assessment.md` (the risk analysis this feeds). Internal governance doc._

> This file holds **NO secret values** — only component names, versions, purposes, and credential *locations*.
> **Sanitize key:** 🔴 secret — never in showcase · 🟡 identifier — mask at publish · 🟢 safe / public / generic.
> **Rule 8 note:** any version marked _(verify)_ is to be pinned from the live system (command given), not estimated.

## 1. Purpose
An AI-BOM is to the AI layer what an SBOM/CBOM is to software and crypto: a standing inventory of what the agents are built on, so a dependency compromise, a model change, or a supply-chain question has a single source of truth. It satisfies the supply-chain expectations of **NIST AI RMF** (Map 4 / Manage 3), the **NIST GenAI Profile** (value-chain / third-party risk), and **ISO/IEC 42001** Annex A (AI system resources & third-party). It is the detail behind risk **AI-4** in `Fenrir_Risk_Register.md`.

## 2. Models
| Component | Role | Model | Provenance | Where invoked | Sanitize |
|---|---|---|---|---|---|
| **Mimir** | RAG over the doc corpus | `claude-haiku-5-5` | Anthropic API | srv2 | 🟢 model name public |
| **Huginn** | alert/event triage | `claude-sonnet-5-5` | Anthropic API | srv2 | 🟢 |
| **Heimdall** | blue / defensive advisor | Anthropic API _(model string — verify/pin)_ | Anthropic API | srv2 | 🟢 |
| **Loki** | red / offensive advisor (guard-railed, deferred) | Anthropic API _(model string — verify/pin)_ | Anthropic API | kali | 🟢 |
| **Local inference** | offline fallback inference | Ollama local model(s) _(exact models — verify)_ | Ollama registry (one-time pull) | srv2 | 🟢 |

**Verify models in use:** on srv2 `cd ~/fenrir-lab` → grep the agent configs for the model strings; and `ollama list` for the local models.

## 3. SDKs / runtimes
| Component | Purpose | Version | How to pin | Sanitize |
|---|---|---|---|---|
| Anthropic SDK (agent clients) | calls to the Claude API | _(verify/pin)_ | srv2: `pip show anthropic` (and in each agent's venv) | 🟢 |
| `fenrir-mcp` | the lab's MCP tool server the agents call | _(verify — git rev)_ | srv2: `cd ~/fenrir-lab && git rev-parse --short HEAD` | 🟢 |
| Ollama | local inference runtime | _(verify)_ | srv2: `ollama --version` | 🟢 |
| Python runtime | agent host interpreter | _(verify)_ | srv2: `python3 --version` | 🟢 |

## 4. Credentials (locations only — never values)
| Key | Used by | Location | Mode | Sanitize |
|---|---|---|---|---|
| `heimdall-lab` API key | Heimdall / Mimir / Huginn | srv2 `~/.fenrir/anthropic-api.txt` | 600 | 🔴 |
| `loki-lab` API key | Loki | kali `~/.loki/anthropic-api.txt` | 600 | 🔴 |
| Drive service-account JSON | Mimir corpus sync | srv2 `~/.fenrir/mimir-drive-sa.json` | 600 | 🔴 |

Rotation + expiry clocks: `Fenrir_Expiring_Secrets.md`; full key census: `Fenrir_Key_Inventory.md`.

## 5. Posture (what makes this low-risk)
- **Advise-only / read-only to OT.** No agent has a tool that writes to a control device; the safe-word HITL gate is out-of-band and two-tier. (See `Fenrir_Threat_Model.md` §4a, `Fenrir_AI_Risk_Assessment.md`.)
- **Offline fallback.** Local Ollama models mean an Anthropic API outage degrades, not breaks, the AI layer; the control plane never depends on it.
- **Scoped, rotated keys** in `~/.fenrir` / `~/.loki`, never in any doc or the showcase.

## 6. Maintenance
Refresh when a model, SDK, or key changes, and before the public release. Feeds `Fenrir_AI_Risk_Assessment.md` (AI-4), `Fenrir_External_Dependencies.md` §6, and `Fenrir_Control_Framework_Mapping.md` §4a. Replace every _(verify)_ with the live value from the command given, per Rule 8.
