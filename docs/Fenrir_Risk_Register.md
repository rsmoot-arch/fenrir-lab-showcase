# Fenrir Lab — Risk Register
_Date: 2026-12-19. The standing list of risks to the lab, each scored and tied to the control that treats it. Internal governance doc. Draws on `Fenrir_Threat_Model.md`._

## 1. Purpose
A threat model says what could go wrong; a risk register says how likely and how bad, what is done about it, and whether it's still open. In general terms, risk = likelihood × impact, treated down to a residual the owner accepts. In this system the owner is the single operator, and most treatments are controls already built — this register is the scorecard that ties each risk to its control and flags what's left.

## 2. How risk is scored
Likelihood and impact are each Low / Medium / High. The rating is the higher-weighted combination, with the OT rule applied: anything that can reach a control device is scored one impact tier up, because the overpressure case is the catastrophic hazard.

| Rating | Meaning |
|---|---|
| **Critical** | High impact on OT integrity or safety; treat first |
| **High** | A breach or foothold with real blast radius |
| **Medium** | Contained or unlikely, but real |
| **Low** | Residual; accepted and monitored |

## 3. The register
| ID | Risk | Likelihood | Impact | Rating | Treatment (control) | Residual / status |
|---|---|---|---|---|---|---|
| R-01 | Modbus tamper drives a pump to overpressure | Low | High (safety) | **Critical** | OT-R1 ACLs + Modbus-in-tunnel-only; OT write-monitor (100601/102); fixed-threshold trip independent of network; manual IR | Low — open (hardwired trip is proposed, not yet applied) |
| R-02 | Lateral movement from ENT into OT | Medium | High | **High** | OOB-only SSH; OPNsense ENT→OT backstop; Wazuh 100504; segmentation | Low — closed by OOB lockdown; monitored |
| R-03 | Credential compromise (screen or SSH) | Medium | Medium | **High** | Per-person logins; group rights; brute-force rules; `account-lock.yml` | Low — monitored |
| R-04 | Secret or key leaked in the public repo | Medium | High | **High** | No-secrets-in-git; secrets in `~/.fenrir`; sanitize gate + secrets sweep before release | Low — gated; sweep pending release |
| R-05 | Real vendor/employer material reaches the showcase | Medium | High | **High** | Clean-room policy; the blender-host `~/frac-lab` stays private; sanitize checklist | Open — hard gate before go-public |
| R-06 | DoS exhausts the shared firewall state table | Medium | Medium | **Medium** | Per-source rate-limit + synproxy; resource/rate monitoring | Low — treated in drill |
| R-07 | Agent blinding / log tampering hides an attack | Low | High | **High** | Custom agent-watch (100501); central logs off-host; silent agent is itself an alert | Low — closed |
| R-08 | Supply-chain: package or API dependency compromised | Low | Medium | **Medium** | Pinned proxy egress; package copy on srv2; API keys scoped + rotated | Medium — accepted, monitored |
| R-09 | Backup fails or restore doesn't work when needed | Low | High | **High** | Off-host DR, weekly full + daily snapshot, restore tested | Low — closed |
| R-10 | VLAN/ACL misconfig locks out management | Low | Medium | **Medium** | Management kept out-of-band, off the CML/VLAN fabric; console always works | Low — closed by design |
| R-11 | Single-operator / knowledge concentration | High | Low | **Medium** | Everything documented for Mimir; Git history; runbooks | Medium — accepted (lab reality) |
| R-12 | Post-quantum: today's key exchange harvest-now-decrypt-later | Low | Medium | **Medium** | CBOM + staged PQC migration (hybrid SSH/TLS/WireGuard) | Medium — accepted, roadmapped |

## 4. How it's maintained
A new risk is added when a drill or a change surfaces one; a risk moves to closed only when its control is built and verified. Reviewed before the public release and at each major lab change. The ratings here feed the control-framework gap assessment. Indexed by `Fenrir_System_Security_Plan.md`.
