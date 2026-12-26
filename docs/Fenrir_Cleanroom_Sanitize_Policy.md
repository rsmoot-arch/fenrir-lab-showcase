# Fenrir Lab — Clean-room / Sanitize Policy
_Governance policy. The standing rule that keeps the public Fenrir showcase free of any real vendor, employer, or site material. The `Fenrir_Sanitize_Prep_Checklist` is the pre-release gate that enforces this policy; the `Fenrir_Rename_cRIO_to_PLC_Procedure` is the remediation pattern for naming fixes._

## 1. Purpose
Fenrir is a clean-room reconstruction: a frac-site OT architecture built entirely from public, industry-typical knowledge, deliberately carrying nothing proprietary from any real controller, vendor product, employer, or site. This policy defines what "clean-room" means so the showcase can demonstrate the engineering and security work without exposing anything real.

## 2. Scope
Every artifact that is a candidate for the public `fenrir-lab-showcase` repo or for material sent to recruiters — docs, decks, diagrams, code, configs — and the RAG corpus Mimir indexes. Real teardown and reference material is out of scope for the showcase and lives only in the private quarantine folder and private repo.

## 3. The rules
1. **Vendor-neutral naming.** Use generic, industry-typical terminology, never a specific OEM product line, model, or vendor brand. Controllers are "PLCs"; zones are FLEET / CMD / DMZ / ENT; equipment is described by type ("quintuplex frac pump," "Tier-4 engine," "SCADA historian"), never by a real make, model, or product name. Clean-room code names follow the same rule (the pump controller is `plc.py`, not a vendor term).
2. **No real asset identifiers.** No real model codes, serial or asset tags, part numbers, firmware image tags, or site/well identifiers. Representative values are fine and are labeled as representative.
3. **No employer or site references.** Nothing ties the lab to a real company, site, or job.
4. **No secrets, ever.** No API keys, OAuth client secrets, service-account JSON, WireGuard/SSH private keys, passwords, or tokens in any file. Configuration reads secrets from environment variables or a vault/key file at runtime; credentials are typed by the operator, never written into a doc, deck, or repo. A credential that is ever exposed is rotated at its source — **redaction is not revocation** — and if its value must be retained it goes to a secure store outside the corpus.
5. **Personal identifiers.** The author's own name may appear. Internal system identifiers that embed personal identity (the admin username, the host name) are **masked in published copies**; private working docs keep the real values so they stay accurate to the live system. Where an identifier is load-bearing — a service `User=` line, a filesystem path, an SSH target — it is **masked, not deleted**, so the material still reads correctly.
6. **Separation of real material.** Real vendor, proprietary, or employer material never enters the showcase corpus. It stays in the private quarantine folder and the private repo, clearly marked, and is audited out of anything bound for the showcase.

## 4. Enforcement
- **Standing rule.** This policy applies continuously; new material is authored clean-room from the start (see CLAUDE.md).
- **Pre-release gate.** Nothing is published until `Fenrir_Sanitize_Prep_Checklist` passes — every blocking item cleared, plus a corpus-wide sweep for vendor terms, secrets, employer references, and stray pre-rename ("plant") naming.
- **Remediation.** Naming violations are corrected with the documented rename pattern (`Fenrir_Rename_cRIO_to_PLC_Procedure`), keeping live code and the docs in step so nothing diverges from ground truth.
- **Review.** The showcase subset is reviewed against this policy before any repo goes public or any deck is sent out.