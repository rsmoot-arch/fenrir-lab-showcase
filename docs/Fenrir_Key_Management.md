# Fenrir Lab — Key Management & Approved-Cryptography Policy
_Date: 2026-12-18. The policy the CBOM is measured against. Internal governance doc. Contains NO key material._

## 1. General
Key management governs how cryptographic material is generated, stored, rotated, and retired, and which
algorithms are approved. It exists so that every cryptographic asset in the lab has a known owner, a known
storage location, and a known end-of-life — and so the CBOM can be checked against a standard instead of
against opinion.

## 2. Approved algorithms (aligned to the CBOM + NIST)
- **Symmetric / AEAD:** AES-256, ChaCha20-Poly1305 — quantum-resistant at 256-bit; approved.
- **Hashing / integrity:** SHA-256 / SHA-384 / SHA-512 — approved.
- **Asymmetric, current:** Ed25519 (SSH), RSA-2048+ / ECDSA P-256+ (TLS) — approved **now**, but flagged
  quantum-vulnerable; on the migration clock below.
- **Post-quantum forward path (hybrid KEX):** SSH `mlkem768x25519`, TLS `X25519MLKEM768`, WireGuard
  Rosenpass — per NIST **FIPS 203 (ML-KEM) / 204 (ML-DSA) / 205 (SLH-DSA)** and **IR 8547**: deprecate
  quantum-vulnerable public-key crypto by **2030**, disallow by **2035**. Symmetric/hash need no change.

## 3. Storage rules
1. **No key material in Git or in any Claude-authored file** — ever. Claude never generates, types, or
   stores keys; the operator handles all key material by hand.
2. Secrets live in **owner-controlled files on their own hosts**, `chmod 600`, outside any repo.
3. The authoritative census is `Fenrir_Key_Inventory.md`; the expiry view is `Fenrir_Expiring_Secrets.md`.

## 4. Rotation & retirement cadence
| Asset | Cadence | Notes |
|---|---|---|
| Anthropic API keys | Rotate **before expiry** | Build the expiry-alert so it warns N days out (ToDo). |
| SSH deploy keys | No expiry; rotate on **compromise or role change** | Per-repo, write-scoped. The model: deploy key over long-lived PAT (2026-12-18). |
| TLS cert (`srv.fraclab.lan`) | Rotate **before the 1095-day expiry** | Self-signed lab CA. |
| SNMPv3 credentials | Rotate on fleet credential refresh | Standardized on one managed username fleet-wide. |
| Personal Access Tokens | **Retired** | Replaced by SSH deploy keys; all prior tokens deleted. |

**Retirement:** on rotation, the superseded credential is revoked/deleted at its source, not just replaced.

## 5. Measurement
Each CBOM row is checked against this policy. A row using an algorithm not on the approved list, or a
quantum-vulnerable public-key asset past its migration milestone, becomes a tracked migration item.
