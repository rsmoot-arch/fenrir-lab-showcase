# Fenrir Lab — Cryptography Bill of Materials (CBOM)

_A structured inventory of every cryptographic asset in the lab — algorithm, cryptographic purpose, data classification, system owner, and post-quantum readiness — plus the plan to carry it into a post-quantum world. House style: general → this system → numbered steps. Last updated: 2026-12-18._

> **No secret VALUES live in this file** — only names, algorithms, locations, purposes, and readiness. Where the keys physically live and how they rotate is in `Fenrir_Key_Inventory.md`.
> `(verify)` = confirm the exact algorithm/size from the box with the matching command in the Appendix.
> **Companion docs:** `Fenrir_Key_Inventory.md` (key census + rotation), `Fenrir_Expiring_Secrets.md` (expiry clocks), `Fenrir_System_State.md` (canonical facts).

---

## 1. What a CBOM is (general)

A Cryptography Bill of Materials is a structured, machine-readable inventory of the cryptographic assets in a system — algorithms, keys, certificates, and protocols — and the dependencies between them. It is the SBOM idea applied to cryptography. It matters now for one blunt reason: **cryptography that has not been found cannot be migrated**, so a CBOM is the mandated first step of every post-quantum migration program (NSA CNSA 2.0, NIST IR 8547, the EU Cyber Resilience Act all start with "produce an inventory").

The de facto standard format is **OWASP CycloneDX** (cryptographic-asset support added in v1.6, April 2024; refined in 1.7). It models each item as a `cryptographic-asset` component — `algorithm`, `certificate`, `protocol`, or `related-crypto-material` (keys/secrets) — with directed dependencies (`dependsOn` / `provides`) linking software and services to the crypto they use.

## 2. What it is in this system

Fenrir's cryptography spans six surfaces:
1. **TLS** — mail (srv), Wazuh indexer/dashboard/agent enrollment (siem), the pump HMI (pump-master), and outbound HTTPS to external APIs.
2. **SSH** — admin access across all hosts, and the GitHub deploy key on srv2.
3. **WireGuard** — the `pumplink` fleet tunnel (OPNsense ↔ pumps/blender).
4. **SNMPv3** — authenticated/encrypted monitoring polls.
5. **Symmetric / at-rest** — host password hashes, Wazuh agent keys, backup storage.
6. **No crypto (by reality)** — Modbus/TCP and CAN/J1939 on the OT side run in plaintext. That is not an oversight to "fix" with a key; real field protocols lack transport crypto, which is exactly why Fenrir carries their integrity with **segmentation (zones/conduits) + detection (`ids.py` → Wazuh)** instead.

**Format:** CycloneDX 1.6 JSON is the machine-readable target; this markdown is the human/portfolio view. **Optional auto-discovery:** run CBOMkit-theia against the pumps/blender container images and CBOMkit-hyperion against the `fenrir-lab` repo to generate a real CycloneDX CBOM to sit beside this doc.

## 3. Data-classification key

The tiers used in the inventory's "Data class" column (formalized separately in the planned Data Classification scheme):

| Tier | Meaning | Examples |
|---|---|---|
| **OT-Operational** | Live control/telemetry; integrity & availability critical, confidentiality low in-lab | Modbus, CAN, fleet tunnel payload |
| **Sensitive** | Secrets, keys, credentials, security telemetry | SSH/WG keys, SIEM data, password hashes |
| **Internal** | Lab operations data not for public release | mail, monitoring, configs |
| **Public-Showcase** | Sanitized material bound for the public repo | (post-sanitize artifacts only) |

## 4. The inventory

Graded 🟢 quantum-safe · 🟡 mixed (safe bulk, vulnerable handshake) · 🔴 quantum-vulnerable · ⚪ no crypto. `(verify)` = confirm exact algorithm from the box (Appendix).

| Asset | Algorithm | Cryptographic purpose | Data class | System owner | PQC readiness |
|---|---|---|---|---|---|
| `srv.fraclab.lan` mail cert | RSA-2048 + SHA-256 `(verify)` | TLS server auth (Postfix/Dovecot) | Internal | srv (DMZ) | 🔴 asym vulnerable → TLS1.3 hybrid KEX; cert sig → ML-DSA later |
| Mail TLS session crypto | AES-GCM + ECDHE `(verify)` | SMTP/IMAP transport confidentiality | Internal | srv | 🟡 AES safe; ECDHE handshake vulnerable |
| Wazuh indexer/dashboard/agent TLS | RSA + AES `(verify)` | Encrypt agent↔manager, dashboard, enrollment | Sensitive | siem | 🔴 asym vulnerable; AES transport safe |
| Pump HMI TLS `:8443` | self-signed `(verify)` | Operator-screen transport | Internal (OT-adjacent) | pump-master | 🔴 verify algorithms |
| SSH transport (fleet access) | X25519 KEX + Ed25519 keys + AES/ChaCha20 | Admin access across all hosts | Sensitive | all hosts | 🔴 handshake+keys vulnerable → enable OpenSSH hybrid KEX (`mlkem768x25519`) now |
| GitHub deploy key `fenrir-lab_deploy` | Ed25519 + X25519 KEX (SSH-over-443) | git push auth srv2 → GitHub | Sensitive | srv2 | 🔴 as SSH; GitHub offers PQ hybrid KEX |
| WireGuard `pumplink` / `wg0` ×3 | X25519 + ChaCha20-Poly1305 + BLAKE2s | Fleet tunnel confidentiality/integrity | Sensitive (OT transport) | OPNsense / pumps / blender | 🟡 bulk safe; X25519 handshake HNDL-exposed → Rosenpass PQC add-on |
| SNMPv3 `fenrirSNMP` | HMAC-SHA (auth) + AES-CFB (priv) `(verify sizes)` | Authenticated+encrypted monitoring | Internal | monitor + SNMP hosts | 🟢 symmetric/HMAC quantum-safe (prefer SHA-256 / AES-256) |
| Modbus/TCP (OT control) | **none — plaintext** | PLC/VFD control + telemetry | OT-Operational | pumps/blender/masters | ⚪ N/A — no crypto; segmentation + `ids.py` carry it |
| CAN / J1939 (pump ECU bus) | **none — plaintext** | Engine/pump ECU signaling | OT-Operational | pumps containers | ⚪ N/A — bus-level, no crypto |
| Host password hashes (`/etc/shadow`) | yescrypt / SHA-512 `(verify)` | Local credential storage | Sensitive | all hosts | 🟢 hash-based, quantum-safe |
| Wazuh agent enrollment keys | pre-shared (symmetric) | Agent↔manager authentication | Sensitive | siem + agents | 🟢 symmetric, safe |
| External API HTTPS (Anthropic/Google/GitHub) | TLS 1.3, peer-negotiated (often X25519MLKEM768) | External API transport | Internal→External | srv2 / kali | 🟡 depends on peer; hybrid increasingly default |
| GDrive service-account key | RSA (JWT signing for OAuth) `(verify)` | rclone auth to Google Drive | Sensitive | srv2 | 🟡 RSA sig — vendor (Google)-controlled migration |
| DR backup at rest (`D:\FenrirDR`) | none `(verify)` | Backup-at-rest confidentiality | Sensitive | Windows host | 🔴 / verify — consider AES-256 (BitLocker / VeraCrypt) |

## 5. PQC readiness assessment

Three buckets fall out of the inventory:
- 🟢 **Already quantum-safe — the symmetric/hash layer.** AES (GCM/CFB), ChaCha20-Poly1305, SHA-2, HMAC, BLAKE2s, yescrypt, the Wazuh pre-shared keys, SNMPv3 priv/auth. A quantum computer (Grover) only halves symmetric strength, so AES-256 / SHA-256+ stay sound. **Action: prefer 256-bit symmetric and SHA-256+ everywhere.**
- 🔴 **Quantum-vulnerable — every public-key handshake and signature.** RSA/ECDSA TLS certs, Ed25519 SSH/deploy keys, X25519 key exchange in TLS/SSH/WireGuard, the RSA JWT on the Google SA key. These are the **harvest-now-decrypt-later (HNDL)** exposures: traffic captured today can be decrypted once a cryptographically-relevant quantum computer exists.
- ⚪ **No crypto to migrate — Modbus and CAN.** The gap here is confidentiality/integrity *entirely*; it is addressed by zones & conduits (segmentation) and `ids.py` detection, not by algorithm choice.

**One-line posture:** Fenrir's bulk/at-rest crypto is already quantum-safe; the entire exposure is in public-key handshakes and signatures, and the OT protocols are a segmentation/detection problem, not a crypto-migration one.

## 6. The three NIST standards + the migration clock

NIST finalized the first three post-quantum standards on **August 13, 2024**:
- **FIPS 203 — ML-KEM** (Module-Lattice Key-Encapsulation Mechanism, from CRYSTALS-KYBER) — key establishment.
- **FIPS 204 — ML-DSA** (Module-Lattice Digital Signature Algorithm, from CRYSTALS-Dilithium) — signatures.
- **FIPS 205 — SLH-DSA** (Stateless Hash-Based DSA, from SPHINCS+) — signatures.

Coming: **FIPS 206 (FN-DSA, from FALCON)** is in development; **HQC** was selected March 2025 as a backup KEM (NIST IR 8545).

**The clock — NIST IR 8547, *Transition to PQC Standards* (finalized Oct 27, 2026):** quantum-vulnerable public-key algorithms (RSA, ECDH/ECDSA, DH — including RSA-3072, P-256, Ed25519) are **deprecated after 2030 and disallowed after 2035**. Federal high-value/high-impact systems must adopt PQC key establishment by **Dec 31, 2030** and PQC signatures by **Dec 31, 2031**. Symmetric cryptography (AES, SHA-2/3) is **not** on the clock.

**The 2026 policy acceleration (newer than IR 8547's technical clock):**
- **Executive Order 14409, “Securing the Nation Against Advanced Cryptographic Attacks” (June 22, 2026)**, with **OMB M-26-15** (which replaced M-23-02), set *binding* federal migration deadlines and pulled the high-value/high-impact target **forward from 2035 to 2031**, on a five-phase execution plan.
- **NSA advisory, Dec 2, 2026** — told National Security System owners, operators and vendors to **“immediately accelerate”** PQC migration. It set no new date; it reaffirmed **CNSA 2.0's procurement gate: from Jan 1, 2027, new NSS acquisitions must support quantum-resistant cryptography.** NSA again stated it does **not** recommend QKD for NSS.
- **Why it matters here (Fenrir is not a federal system):** federal mandates set the market — vendors and partners increasingly must support PQC, and the Jan-2027 procurement gate signals that “PQC-capable” is becoming a buying requirement. For the portfolio, tracking the Dec-2026 advisory while already holding a CBOM + a hybrid-KEX plan (§7) is the point. The HNDL exposures in §5 are exactly what the acceleration targets.

## 7. PQC migration plan (this system, staged)

1. **Inventory** — maintain this CBOM; it is the foundation everything else rests on.
2. **Prioritize** by HNDL exposure × data classification — long-lived Sensitive data crossing public-key handshakes ranks first (SSH/WG/TLS), ephemeral or already-symmetric last.
3. **Enable hybrid where libraries already support it — the hands-on lab wins:**
   - **SSH:** turn on OpenSSH hybrid KEX (`mlkem768x25519` / `sntrup761x25519`) across the fleet — a one-line `KexAlgorithms` change (RFC 10042 PQ/T hybrid).
   - **TLS 1.3:** prefer `X25519MLKEM768` on services whose stack supports it (RFC 10024); modern clients already default to it outbound.
   - **WireGuard:** evaluate **Rosenpass** (PQC handshake feeding WG's PSK slot) for the fleet tunnel.
4. **Plan signatures/certs** — regenerate TLS certs with ML-DSA once the PKI/tooling supports it; track FIPS 206 for FALCON.
5. **Track NIST deadlines** — deprecate-after-2030 / disallow-after-2035; keep symmetric at 256-bit.
6. **Flag out-of-scope** — OT device/vendor firmware crypto and the Google SA RSA JWT are vendor-controlled; Modbus/CAN have no crypto to migrate (segmentation/detection carry them).
7. **Re-inventory on change** — the CBOM is living; regenerate (CBOMkit) after architecture changes.

**Role note (honest framing):** as a network engineer / sysadmin the realistic ownership here is *execute the hybrid configs, maintain the inventory, and advise* — enterprise crypto governance (PKI strategy, approved-algorithm policy) is a security-architect / CISO function, except in a small organization where one person wears both hats. This doc demonstrates fluency across both.

## 8. Tooling & format

- **Standard:** OWASP CycloneDX (ECMA-424) — CBOM support in v1.6+, cryptographic-asset model, JSON or XML, IANA-registered media types.
- **Open-source discovery:** **CBOMkit** (IBM → Linux Foundation PQC Alliance): `CBOMkit-hyperion` (source-code scan via the Sonar Cryptography plugin), `CBOMkit-theia` (container-image/directory scan), `CBOMkit-coeus` (viewer), compliance engine with a built-in quantum-safe policy check. Docker-compose quickstart.
- **To generate a real CycloneDX companion (optional):**
  1. `git clone https://github.com/PQCA/cbomkit` on srv2; bring it up via docker-compose.
  2. Point CBOMkit-hyperion at the `fenrir-lab` repo → CBOM of the code's crypto calls.
  3. Run CBOMkit-theia against the `frac-pump` / `frac-fleet` images → CBOM of container crypto.
  4. Merge/attach as `fenrir-cbom.cdx.json` beside this doc.

## Appendix — discovery commands to close the `(verify)` cells

```bash
# TLS cert algorithm + key size (from the box that serves it) ── srv
cd ~/fenrir-lab/ansible
ansible srv -m shell -a "openssl x509 -in /etc/pki/tls/certs/srv.fraclab.lan.crt -noout -text | grep -E 'Signature Algorithm|Public-Key'" --become
# Any TLS service remotely (pump HMI example) ── from a host that can reach it
echo | openssl s_client -connect 10.55.2.20:8443 2>/dev/null | openssl x509 -noout -text | grep -E 'Signature Algorithm|Public-Key'

# SSH key-exchange + host-key algorithms actually offered ── any host
sshd -T 2>/dev/null | grep -iE 'kexalgorithms|hostkeyalgorithms'
ssh -Q kex   # what this OpenSSH build supports (look for mlkem768x25519 / sntrup761x25519)

# WireGuard (ciphers are fixed: Curve25519 + ChaCha20-Poly1305 + BLAKE2s) ── pumps/blender
sudo wg show

# SNMPv3 auth/priv protocols (NOT the passphrases) ── a host running snmpd
sudo grep -iE 'authProtocol|privProtocol' /etc/snmp/snmpd.conf 2>/dev/null

# Password-hash scheme ── any host
grep -iE '^ENCRYPT_METHOD|yescrypt' /etc/login.defs /etc/pam.d/* 2>/dev/null

# Negotiated PQC group to an external API (look for the key-share group) ── srv2
echo | openssl s_client -connect api.anthropic.com:443 -tls1_3 2>/dev/null | grep -iE 'Negotiated|group'
```

## References

- FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA) — NIST, Aug 13 2024.
- NIST IR 8547, *Transition to Post-Quantum Cryptography Standards* — final, Oct 27 2026 (deprecate 2030 / disallow 2035).
- Executive Order 14409 / OMB M-26-15, *Execution of the Migration to PQC* — June 2026 (pulled federal HVAs from 2035 to 2031).
- NSA PQC advisory — Dec 2, 2026 (“immediately accelerate”; CNSA 2.0 procurement gate Jan 1, 2027; QKD not recommended for NSS).
- `Fenrir_Technology_Radar.md` §2 (the 2026 PQC acceleration in context).
- OWASP CycloneDX — Authoritative Guide to CBOM; CycloneDX 1.6/1.7 spec (ECMA-424).
- CBOMkit — PQC Alliance (Linux Foundation).

## Changelog

- **2026-12-18** — Created. Inventory, data-classification key, PQC readiness + migration plan, NIST FIPS 203/204/205 + IR 8547 references, CycloneDX/CBOMkit tooling. Several algorithm cells `(verify)` pending box confirmation (Appendix).
- **2026-12-20** — Added the 2026 policy-acceleration layer to §6 (EO 14409 / OMB M-26-15 pulling federal HVAs 2035→2031; NSA Dec-2 advisory; CNSA 2.0 Jan-2027 procurement gate). Cross-referenced `Fenrir_Technology_Radar.md`.
