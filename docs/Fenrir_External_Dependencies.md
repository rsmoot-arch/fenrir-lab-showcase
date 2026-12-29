# Fenrir Lab — External Dependencies & Services

_Every external service the lab reaches out to: what it's for, where its credentials live (if any), and how it bears on sanitize/showcase. Broader than `Fenrir_Expiring_Secrets.md` (which tracks only things that **expire**) and `Fenrir_Key_Inventory.md` (the key census) — this doc also covers the **no-credential** dependencies (package registries, NTP) and the **egress posture**. Last updated: 2026-12-20 · AI-governance 12-29-2026._

> This file holds **NO secret values** — only service names, purposes, where creds live, and expiry. Companion docs: `Fenrir_Expiring_Secrets.md` (renewal clocks), `Fenrir_Key_Inventory.md` (full key census), `Fenrir_Data_Classification.md`, `Fenrir_Cleanroom_Sanitize_Policy.md` (what gets masked at publish).
> **Sanitize key:** 🔴 secret — never in showcase · 🟡 identifier — mask at publish · 🟢 safe / public / generic.

---

## 1. At a glance

| Service | Purpose | Reached from (zone) | Credential | Where it lives | Expiry | Sanitize |
|---|---|---|---|---|---|---|
| **Anthropic API** (`api.anthropic.com`, `console.anthropic.com`) | LLM inference for the AI stack — Mimir (RAG, `claude-haiku-5-5`), Huginn (triage, `claude-sonnet-5-5`), Heimdall, Loki | ENT (srv2), ENT-attack (kali) | API keys `heimdall-lab`, `loki-lab` | srv2 `~/.fenrir/anthropic-api.txt`; kali `~/.loki/anthropic-api.txt` (mode 600) | ~2027-12 | 🔴 the keys · 🟢 "runs on the Claude API" is fine to state |
| **Google Drive / Google Cloud** | Off-site DR second copy **+** Mimir corpus source (rclone `gdrive:`, scope `drive.readonly`) | ENT (srv2) | Service-account JSON | srv2 `~/.fenrir/mimir-drive-sa.json` (mode 600) | none (SA keys) | 🔴 the SA JSON · 🟡 corpus folder ID + robot email |
| **GitHub** (`github.com`, `ssh.github.com:443`) | `fenrir-lab` private repo = source of truth (push from srv2); `fenrir-lab-showcase` public repo (planned) | ENT (srv2) | SSH deploy key `fenrir-lab_deploy` (ed25519) | srv2 `~/.ssh/fenrir-lab_deploy` (mode 600) | none | 🔴 the deploy key · 🟡 `rsmoot-arch` account (see §3) |
| **OS package repos** (dnf / apt) | Patching + packages (Rocky, Fedora, Debian, Ubuntu) | ENT, DMZ | none (anonymous) | — | — | 🟢 public — supply-chain ingress (Threat Model E6) |
| **PyPI / npm** | Python & Node deps for the sim, agents, tooling | ENT, DMZ | none | — | — | 🟢 public — supply-chain ingress |
| **Container registries** (Docker Hub / ghcr) | Base images for the OT containers + stack services | ENT, DMZ, FLEET (build-time) | none (public pulls) | — | — | 🟢 public — pin digests (hardening) |
| **Ollama model registry** | One-time pull of the local models for offline inference `(verify exact models/source)` | ENT (srv2) | none | — | — | 🟢 public |
| **NTP** (external pool) `(verify source)` | Time sync — underpins TLS validity, Kerberos (FreeIPA, coming) and SIEM log correlation | ENT, DMZ (gateway) | none | — | — | 🟢 public |

---

## 2. Egress posture — the part that matters for OT

The security headline: **the OT zones have no external dependencies.** Every service in §1 is reached only from **ENT** and **DMZ**. **CMD (VLAN55) and FLEET (VLAN11) — the actual frac control plane — make no outbound internet calls at all.** The pump and blender containers pull nothing from the internet at runtime; their only outward reachability is the tightly-filtered **DMZ chokepoint**, and OT→outside is the only direction that path exists for.

That means the lab's entire internet-facing attack surface lives in **ENT/DMZ** — which is exactly where `Fenrir_Threat_Model.md` places the primary vector (ENT is the way in; OT is reached *through* it, not directly). All egress leaves through **OPNsense** → the host uplink; there is no second path out.

---

## 3. Management planes (where these are administered)

- **console.anthropic.com** — issue / rotate the Anthropic keys.
- **Google Cloud Console** (IAM & Admin) — the DR service account + its key.
- **github.com** — repo settings + deploy keys, under the **`rsmoot-arch`** account.

These are browser logins to **personal accounts** — 🔴 their passwords/MFA are personal and never appear in lab docs or the showcase.

> **`rsmoot-arch` (🟡):** the `fenrir-lab-showcase` repo is **public**, so the hosting account is visible via the repo URL. This is the one external identifier that cannot be masked — a public repo exposes its owner by definition — and the showcase is published under the `rsmoot-arch` account intentionally.

---

## 4. What the lab does NOT depend on (by design — worth stating)

- **No external Certificate Authority / ACME (e.g. Let's Encrypt).** srv's mail TLS is self-signed, and the coming **internal PKI/CA** keeps all certificate issuance in-house.
- **No cloud-hosted inference.** All models run locally via **Ollama**; the Anthropic API is the only off-box LLM call, and the agents that use it are **advise-only / read-only to OT**.
- **No external SIEM or log shipping, no external telemetry.** Wazuh, LibreNMS and Netdisco all run on-box (OOB plane).

This short list is itself a selling point: a prospective employer can see the lab is **deliberately low-dependency** — it runs offline except for four well-understood services, and the control plane runs with zero.

---

## 5. Sanitize summary (feeds the sanitize pass)

- 🔴 **Never publish:** all API keys, the SA JSON, the SSH deploy key. (None are in any doc — this file names *locations only*.)
- 🟡 **Mask at publish:** the corpus Drive folder ID, the SA robot email, and host/user identifiers per `Fenrir_Cleanroom_Sanitize_Policy.md`. `rsmoot-arch` is the exception — see §3.
- 🟢 **Safe to state:** that the lab uses the Claude API for its AI layer, GitHub for version control, Google Drive for off-site DR, and standard public package registries — and that the **OT plane reaches none of them**.
---

## 6. AI-BOM (AI bill of materials)

The AI value chain — models, SDKs/runtimes, and where each key lives — is inventoried in full in `Fenrir_AIBOM.md` (model provenance + versions, CycloneDX-style). It extends §1 for the AI layer specifically and feeds the AI supply-chain / third-party risk in `Fenrir_AI_Risk_Assessment.md` (risk **AI-4**) and the AI mapping in `Fenrir_Control_Framework_Mapping.md` §4a.

**Summary (full detail + any open "verify" items in `Fenrir_AIBOM.md`):** Anthropic API models — `claude-haiku-5-5` (Mimir RAG), `claude-sonnet-5-5` (Huginn triage), plus Heimdall and Loki (model string — verify/pin); local **Ollama** models for offline inference (exact models — verify); agent SDK/runtime versions pinned per host. Keys live in `~/.fenrir` (srv2) and `~/.loki` (kali), mode `600` — 🔴 never in any doc or the showcase.
