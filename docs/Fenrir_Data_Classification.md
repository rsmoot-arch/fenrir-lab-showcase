# Fenrir Lab — Data Classification Policy
_Date: 2026-12-18. Formalizes the four data tiers the CBOM references. Internal governance doc._

## 1. General — what and why
Data classification assigns every artifact a handling tier so that sharing, storage, and the
pre-release sanitize decisions are consistent and defensible. It is the backbone of the clean-room
discipline: it says, up front, what may ever go public and what never can. Each tier defines **who may
see it**, **where it may live**, and **what must happen before it moves outward**.

## 2. This system — the four tiers
| Tier | What it covers (Fenrir) | Handling |
|---|---|---|
| **OT-Operational** | Live control/process data, Modbus/CAN register maps, control logic, pump/blender internals, detailed OT topology and addressing | **Never public.** Private lab/Drive only. The sanitize HARD GATE exists to keep this out of any public artifact. |
| **Sensitive** | Secrets & keys, credentials, employer/personal identifiers, real vendor/model/asset names (clean-room), equipment teardown notes | **Never public.** Quarantine (move, not delete) during sanitize. Claude never writes key material to any file. |
| **Internal** | Working docs, runbooks, the ToDo, design proposals, write-ups not yet cleared for release | Private Drive. Reviewed before any item is promoted to Public-Showcase. |
| **Public-Showcase** | Sanitized portfolio: the Overview + Network Diagram decks, the `fenrir-lab-showcase` repo, cleared write-ups | **Only after** the sanitize HARD GATE passes. |

## 3. Classification procedure
1. **Default to Internal.** Every new artifact is Internal until explicitly cleared.
2. **Tag up front** anything that is OT-Operational or Sensitive so it is never accidentally shared.
3. **Promotion is one-way and gated:** Internal → Public-Showcase happens **only** at the pre-release
   sanitize pass, after the content scrub (real names/models/assets, "CCC", secrets, employer/personal).
4. **OT-Operational and Sensitive never promote.** If a public artifact needs to reference them, it uses
   a sanitized, vendor-neutral abstraction instead.
5. **Move, never delete.** Anything pulled from a would-be-public artifact is relocated to a private
   quarantine location; originals are preserved.

## 4. Tie-in
- The **CBOM** (`Fenrir_CBOM.md`) carries a data-class field per row; those values draw from the tiers above.
- The **sanitize checklist** (`Fenrir_Sanitize_Prep_Checklist.md`) enforces step 3 as the HARD GATE.
- Pairs with the **Key Management & Approved-Cryptography policy** (`Fenrir_Key_Management.md`).
