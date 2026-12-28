# Fenrir Lab — Attack & Defense Write-ups

A running log of offensive/defensive drills run in the Fenrir range. Each entry
records the attack as executed, what the defense saw (or missed), the gap, the
fix, what the defense sees now, and the lessons + residual gaps. Written to be
read by someone who wasn't there — and to serve as the lab's own playbook.

Lab note: these are exercises run in an isolated, self-owned lab against targets
built on purpose. Kali is the attack box; the portal and all target components
live on the OT/DMZ hosts.

---

## WRITE-UP 001 — SQL Injection on the Well Records Portal
**Date:** 2026-12-04
**Attacker:** Kali (10.60.0.50) **Target:** Well Records Portal — Flask app on `srv` (10.70.0.10:8000), SQLite backend
**Defender:** Wazuh — manager on `siem`, agent on `srv`
**ATT&CK:** T1190 Exploit Public-Facing Application · T1078 Valid Accounts (auth bypass → session)

### The target
A deliberately vulnerable internal web app ("Well Records Portal") standing in for a real line-of-business site. Two planted flaws:
- **`/login` (POST)** — builds its auth query by string concatenation, so a crafted username/password can make the `WHERE` clause always true (authentication bypass).
- **`/search?q=` (GET)** — builds a `... LIKE '%<q>%'` query by concatenation, injectable through the `q` URL parameter. This route is **session-gated**: an unauthenticated request is redirected (302) to `/login`.

### The attack (red)
1. **Manual probe / auth bypass.** `admin' OR '1'='1' -- ` in the login form returned a 302 (login success) instead of a 200 (login page) — the bypass works by hand.
2. **sqlmap at defaults missed it.** `sqlmap -u .../login --data="username=admin&password=x" -p username --batch` at `--level 1 --risk 1` concluded the parameter "does not appear to be injectable." The injection is an *auth bypass* (success = 302 redirect), not a clean content differential, so sqlmap's default heuristics gave up. **Lesson: a tool finding nothing is not proof of safety.**
3. **sqlmap cracked it at higher aggressiveness.** Re-run with `--level 5 --risk 3` confirmed `username` injectable via **four** techniques and fingerprinted the backend as **SQLite**: boolean-based blind (`... OR 9563=9563-- ` with `--code=302`), error-based (SQLite `JSON_EXTRACT`), time-based blind (`RANDOMBLOB(500000000)`), UNION query (4 columns).
4. **Attack chain.** `/search` is login-gated, so an attacker can't reach that injection cold — the `/login` bypass is the key that unlocks `/search`. One weakness opens the door to the next.

### What the defender saw — BEFORE (the gap)
During the ~165-request sqlmap campaign, Wazuh showed **zero** attack alerts for the portal. The only `srv` events in the window were unrelated noise: rule 40704 (`dnf-makecache.service` failure, coincidental), rule 87702 (pfSense firewall blocks, network-layer), rules 5501/5715 (the analyst's own SSH).

**Root cause:** no log source. Wazuh is host-based — it reads logs on the agent. The Flask dev server logs requests to the console, not to a file, and nothing was monitoring the portal. The entire application-layer attack was invisible. Lesson: *a network attack is invisible to a host IDS that isn't watching the right log.* The SIEM noticed a side-effect (a service crash) but never the cause.

**Side finding — clock skew.** Kali's clock was ~5 hours behind wall-clock (a VM snapshot/suspend freezes the clock and it never catches up), which broke timeline correlation. Fixed by enabling NTP on Kali (`timedatectl set-ntp true`, timezone America/Denver).

### The fix (mitigation / detection build)
1. **Give the portal an access log.** Added a Flask `after_request` logger writing every request to `/var/log/wellportal/access.log` in **Apache "combined"** format. The logger **URL-decodes** (`unquote`) the request before writing, so evasion-encoded payloads are logged readable (log normalization — what a WAF does before matching).
2. **Point Wazuh at it.** Added a `<localfile>` block to `srv`'s `ossec.conf` with `<log_format>apache</log_format>`, which activates Wazuh's built-in web-attack decoders and the 31xxx rule family; restarted `wazuh-agent`.
3. **Make the portal operational.** Converted the portal from a manual `python app.py` into a `systemd` service (`wellportal.service`, `enable --now`) so it auto-starts after every boot/snapshot cycle.

### What the defender sees — AFTER
Re-firing the GET injection (`/search?q=zzz UNION SELECT 1,2,3,4`) produced, within seconds, a Wazuh alert: rule **31103 — "SQL injection attempt"**, level 7, agent srv. The exact class of attack that was invisible 40 minutes earlier now surfaces as a labeled, severity-rated event. **Loop closed.**

### Residual gaps / known limitations
- **POST `/login` injection is still not caught by this pipeline.** Access logs record only the request line (the URL); the login payload rides in the request **body**. Catching it needs a WAF or app-level security logging. Deferred — this is exactly why real shops layer a WAF over access-log monitoring.
- **The vulnerability itself is unfixed by design.** The real fix is **parameterized queries** instead of string concatenation. The portal is an intentional target, so *detection* is the deliverable, not a code fix.
- **sqlmap default-miss** is a lesson worth keeping: raise `--level`/`--risk` and always corroborate with manual testing.

### One-line takeaways
- Absence of a tool finding ≠ safe.
- A host IDS is blind to attacks in logs it doesn't read.
- Attacks chain: an auth bypass becomes the key to a gated injection.
- Detection engineering = get the right log, in a parseable format, in front of the right rule.

---

## WRITE-UP 002 — Denial of Service (Enterprise) on the Well Records Portal
**Date:** 2026-12-05
**Attacker:** Kali (10.60.0.50) **Target:** Well Records Portal — `srv` (10.70.0.10:8000), a DMZ web service; traffic crosses OPNsense
**Defender:** OPNsense (state table / firewall rule) + Wazuh
**ATT&CK:** T1498 Network Denial of Service (T1498.001 Direct Network Flood) · T1499 Endpoint DoS (service exhaustion)

### The attack (red)
A TCP **SYN flood** from Kali at the portal's port, using hping3: `sudo hping3 -S -p 8000 --flood 10.70.0.10`. A watcher in a second terminal (`curl` once a second with a 3s timeout) showed the service go **`200` → `000` (timeouts) → `200`** — it recovered the instant the flood was Ctrl+C'd, proving resource starvation, not a crash. The single-threaded Flask dev server can't complete handshakes fast enough under the flood.

### What the defender saw — the resource finding
OPNsense **passed** the flood: port 8000 is an allowed path (office → DMZ web app), so there was **no block event** — the firewall dutifully tracked every half-open SYN.
- State table (**Firewall → Diagnostics → States**): **~70 → 131,279** entries in ~15 seconds of flooding, from a single VM.
- Firewall Maximum States: **200,500** — so one short flood consumed **~65%** of the *entire firewall's* capacity.
- The state table is **shared by every zone**. If it fills, OPNsense stops tracking *new* connections lab-wide — a flood against a throwaway web app becomes a firewall-wide outage. That is the real danger, not the portal itself.
- **Wazuh was thin/quiet** for the window: an allowed-port flood generates no block/deny events, so a SIEM keyed on blocks is blind to it. The only signal is **state-table growth / connection-rate** — a resource metric, not a security log. **Lesson: detection must watch resource/rate, not just deny events.**

### The fix (mitigation) — on the firewall rule (office → srv:8000)
1. **Per-source limits** (OPNsense rule → Advanced): **Max source states = 500**; **Max new connections = 100 / 10 s**. Re-flooding then **pinned the state count at ~1,000 and stable** (churn/teardown overshoot above the 500 cap), versus 131,279 unbounded — a ~99% reduction. Legit users are untouched: each source gets its own budget; only an abusive source is throttled.
2. **State Type = synproxy** (same rule): the firewall completes the TCP handshake on the client's behalf and only creates a state once a *full* handshake finishes. A SYN flood (all half-open) creates **no state at all** — the cleanest SYN-flood defense. Trade-offs: TCP-only, slightly more firewall CPU.

### Residual gaps / notes
- **Alerting, not just absorbing.** The mitigation blunts the flood but doesn't *alert* on it. Next step: a Wazuh/OPNsense rule on state-table utilization or per-source connection rate.
- **This is the enterprise DoS.** The OT DoS (a Modbus flood against a pump's register space) is a separate, later drill.

### One-line takeaways
- An allowed service is still a DoS target — a shared resource is exhausted; nothing has to pass a deny rule.
- The firewall's state table is a shared, finite resource; one host can eat it.
- A SIEM watching only deny events is blind to an allowed-port flood.
- Per-source rate/state limits bound the blast radius; synproxy removes it for TCP.

---

## WRITE-UP 003 — Man-in-the-Middle (ARP + DNS spoofing) on the Office LAN
**Date:** 2026-12-06
**Attacker:** Kali (10.60.0.50, MAC 00:0c:29:65:6e:fd) **Targets:** ws — admin workstation (Fedora, 10.60.0.20, MAC …dd:30:41) and the ENT gateway (OPNsense, 10.60.0.1, MAC …a4:fa:28). All on ENT / VMnet3 — one L2 broadcast domain.
**Defender:** Wazuh (manager on `siem`, agent on `ws`) + a new host sensor (arpwatch on `ws`)
**ATT&CK:** T1557.002 Adversary-in-the-Middle: ARP Cache Poisoning · T1557 AiTM (DNS spoofing / traffic manipulation)

### The one fact that frames the whole drill
ARP spoofing is a **Layer 2** attack — it works only inside a single broadcast domain. Kali, ws and the gateway all live on ENT (VMnet3), so Kali can poison between them. It **cannot** reach the Command Center or fleet from here: those sit behind OT-R1 (a Layer 3 hop), and the pump/blender traffic is WireGuard-encrypted. The segmentation that keeps Kali off the OT protocols is itself a defense — and the reason this drill stays on the enterprise LAN.

### The attack (red) — bettercap
1. **Map the segment.** `net.probe on` / `net.show` enumerated ws (…dd:30:41), srv2 (…7c:86:c4) and the gateway (…a4:fa:28).
2. **Get in the middle.** `set arp.spoof.targets 10.60.0.20` + `set arp.spoof.fullduplex true` + `arp.spoof on` — forged ARP replies poison **both** ws (gateway = Kali) and the gateway (ws = Kali). Verified from ws: `arp -a` for 10.60.0.1 showed **Kali's** MAC instead of the real …a4:fa:28.
3. **Observe — position ≠ payoff.** `net.sniff on` showed ws's **DNS lookups in cleartext**: full browsing visibility. But the admin login to the OPNsense GUI (HTTPS) surfaced only the TLS handshake and SNI — **no credentials**. **Leaked: DNS, ICMP, mDNS. Held: every credential.**
4. **Forge DNS.** `set dns.spoof.domains example.com, *.example.com` + `set dns.spoof.address 10.60.0.50` + `dns.spoof on`. Verified from ws: `nslookup example.com 10.60.0.1` returned **10.60.0.50** (Kali).
5. **Inject content.** A one-page server on Kali (`python3 -m http.server 80`) plus the forged DNS meant ws browsing **http://example.com** landed on Kali's page. **https://example.com** failed with a cert error — Kali can't present a valid cert, so HSTS/TLS slams the door. **HTTP is hijackable; HTTPS is not** — which is why DNS spoofing feeds phishing rather than silent credential theft.

### What the defender saw — BEFORE (the gap)
Checked Wazuh for the last 30 minutes: **nothing**. The cause is structural — the entire attack happened **inside the ENT broadcast domain** and **never crossed OPNsense**, so the perimeter IDS (Suricata on the firewall) and a SIEM keyed on crossing traffic are blind to it by design. **Lesson: L2 attacks are invisible to a perimeter sensor; detection has to live on the segment where the attack happens.**

### The fix (detection build) — a host sensor on the segment
1. **arpwatch on ws** (`sudo arpwatch -i ens33`). It learns the real MAC↔IP bindings and logs `changed ethernet address` / `flip flop` the instant a binding changes.
   - *Install gotcha:* dnf hung for minutes though DNS/HTTPS worked. Cause — `/etc/dnf/dnf.conf` carried `proxy=http://10.70.0.10:3128` (the DMZ proxy), but ws has **direct** internet and can't reach that proxy. Overrode with `--setopt='proxy='` plus `--setopt=ip_resolve=4`. **A real misconfig** — a direct-internet host built from the proxy-dependent Ansible baseline.
2. **Wire it into Wazuh.** Agent (ws): a journald `<localfile>` filtered to `_COMM=arpwatch`. Manager (siem): rule **100210**, level 10, `program_name=arpwatch`, pcre2 `changed ethernet address|flip flop`, tagged **T1557.002**.

### What the defender sees — AFTER
Re-arming the spoof fired, within a second or two, Wazuh **rule 100210 (level 10)** — "Possible ARP spoofing" — tagged **T1557.002**, showing 10.60.0.20 carrying Kali's MAC. **Loop closed.**

### Mitigation
**Host-side (proven):** a static ARP entry pinning the gateway's real MAC on ws — `sudo ip neigh replace 10.60.0.1 lladdr 00:0c:29:a4:fa:28 dev ens33 nud permanent`. Under a **live** spoof, ws's gateway binding held and ws kept full connectivity.
**Honest limit / full fix:** this pins *ws's* view only; Kali can still lie to the gateway about where ws is. The complete fix pins **both ends**, or moves critical hosts behind a managed switch with **Dynamic ARP Inspection**. The ENT segment runs on a VMware vSwitch (no DAI), so on ENT both-ends static ARP is the real close.

### Residual gaps / notes
- **arpwatch is a manual daemon**, not yet a boot service — make it a systemd unit.
- **Static ARP is on ws only** — pin the OPNsense end too.
- **No DAI on the ENT vSwitch.**
- **The dnf proxy misconfig** found mid-drill is a lab-wide config smell — audit and fix.

### One-line takeaways
- L2 attacks are invisible to a perimeter IDS — put the sensor on the segment.
- Position is not payoff: a full MITM still can't read TLS/SSH; HTTP is hijackable, HTTPS/HSTS holds.
- DNS spoofing redirects names (and feeds phishing); it does not break encryption.
- Static ARP pins one end; the real fix is both ends, or DAI on a managed switch.
- A drill surfaces real misconfigs — here, a direct-internet host wedged on an unreachable proxy.

---

## WRITE-UP 004 — Internal Phishing (GoPhish) against an Enterprise User

### The target
Keith (office administrator) — the realistic enterprise-side victim. An operator like Kyle lives on the Command Center / OT side and would never read mail on an enterprise workstation, so the first phishing drill targets an ENT user whose browser shares Kali's segment. That also keeps the landing page on Kali reachable for the click→capture step (intra-ENT, no firewall in the path).

Standing up the victim was half the work. `ws` (Fedora/ENT) had no mail client, so Thunderbird was installed and pointed at Keith's mailbox on `srv` (the DMZ mail host) over IMAPS (993). That required opening ENT→srv for mail at **both** gates — an OPNsense rule (ENT net → srv 993/587) **and** srv's own firewalld (rich rules for 10.60.0.0/24). The firewalld gap was the quiet one: OPNsense forwarded the packets, but srv dropped them at the door because ENT wasn't on the host-firewall guest list.

**Cert detour worth keeping.** Postfix and Dovecot were each serving their stock sample certs (`CN=srv` and `CN=imap.example.com`) — self-signed *and* name-mismatched. Thunderbird refused them (TLS alert 42, "bad certificate") and never prompted. Fix: generate one proper self-signed cert for `srv.fraclab.lan` with a SAN, point **both** services at it, and **fully restart** them (reload does not reload certs). Then import that cert into Thunderbird as a trusted authority. Lesson: a client sends "bad certificate" and silently refuses when the cert *name* doesn't match — name-matching matters even for self-signed, and a reload won't swap a running cert.

### The attack (red) — GoPhish
1. **Sending profile.** GoPhish (Kali, ENT) relays through `srv:587` (submission), authenticating as a service account `itsupport` created for the drill. Authenticated submission is the realistic internal-phish relay. GoPhish's "Ignore Certificate Errors" handles srv's self-signed cert on the sending side.
2. **Pretext + landing page.** Email template: an IT "your mailbox password expires today" notice, personalized (`{{.FirstName}}`, `{{.Email}}`), with a "Verify my account" button → `{{.URL}}` and the tracking pixel `{{.Tracker}}`. Landing page: a Fenrir-branded "Fenrir Mail" sign-in clone capturing username + password. Fictional Fenrir branding only — no real third-party brand cloned.
3. **Campaign.** Target group = Keith. Launched; delivered to Keith's mailbox on srv; Thunderbird on ws pulled it down over IMAP.
4. **Click → capture.** Keith opened the mail, followed the link to Kali's landing page, "signed in" — the GoPhish timeline recorded **Email Opened → Clicked Link → Submitted Data**, username and password captured in cleartext.

**Gotcha that cost the most time:** the campaign **URL** was entered as `10.60.0.50` with no scheme. `{{.URL}}` then rendered as `10.60.0.50?rid=...` — a *schemeless* string the browser treats as a relative path, so the link went nowhere. Setting the campaign URL to **`http://10.60.0.50`** fixed it. Lesson: GoPhish's `{{.URL}}` is only ever `<campaign URL> + ?rid=<id>` — the campaign URL must carry the `http://` scheme.

### What the defender saw — BEFORE (the gap)
Two blind spots. The **landing page and credential capture happen on Kali** over an intra-ENT hop — so, like the MITM drill, the perimeter IDS never sees it. And the **mail delivery was invisible too**: the Wazuh agent on srv was **not reading `/var/log/maillog` at all**, so every `itsupport` relay sailed past the SIEM. The catchable leg is the *delivery*, and the sensor wasn't pointed at it.

### The fix (detection build) — point the SIEM at the mail log
1. **Feed maillog to Wazuh.** Added a `/var/log/maillog` localfile to the srv agent; restarted it.
2. **Write the rule.** On the manager: rule **100410**, level 10, chained off the postfix grouping rule (`if_sid 3320`), `match sasl_username=itsupport`, tagged **T1534 (Internal Spearphishing)**. The signal: `itsupport` is a service/role mailbox — it should never authenticate and send interactive mail.
   - *Build gotcha:* the first rule id (`100300`) was already used by a prior drill, and Wazuh silently ignores a duplicate id — so it never fired. `wazuh-logtest` surfaced it; bumping to `100410` and chaining on `if_sid 3320` fixed it.

### What the defender sees — AFTER
Re-sending the phish fired Wazuh **rule 100410 (level 10)** — "Internal phishing relay: service mailbox 'itsupport' authenticated to Postfix submission and sent mail" — tagged **T1534**, showing the send from Kali. **Loop closed.**

### Mitigation
Layered, no single silver bullet: detect+respond (rule 100410 → disable abused sender / block host); **MFA on mailboxes** (biggest lever — a captured password alone can't log in); restrict 587 relay so service accounts can't relay interactively + `reject_authenticated_sender_login_mismatch`; a user "report phish" path.

### Follow-on — credential reuse (T1078)
A password is a reusable key. From Kali, a ~10-line `imaplib` script logged into Keith's mailbox on `srv:993` with the captured credential — `LOGIN: OK` from the attacker box. Every legitimate Keith login comes from `rip=10.60.0.20` (ws); the attacker's came from `rip=10.60.0.50` (Kali). Same user, same password, different machine.

**Detection.** The dovecot decoder already extracts `srcip` and tags auth-success as **T1078** — but only at level 3 (rule 9701). A child rule, **100420** (level 10, `if_sid 9701`), escalates any Dovecot login whose log doesn't carry `rip=10.60.0.20`. Verified live: the Kali login fired 100420; a legit ws login stays at 9701.

**Two build gotchas.** Wazuh's `<srcip>!10.60.0.20</srcip>` negation did **not** work in 4.14 — it matched .20 instead of excluding it. The dependable negation is `<match negate="yes">rip=10.60.0.20</match>`. Also, `dstuser` is a reserved static field — match the username from the log text if needed.

**The real fix is MFA.** This rule catches the reuse *after* it happens; MFA stops a stolen password from working at all.

### Residual gaps / notes
- **Credential reuse (T1078) — DONE.** Scaling note: it pins Keith→ws by a single IP; as more mail clients come online, move to a CDB allowlist of user→expected-source, and give ws a DHCP reservation.
- **`ws` had no default browser** — fixed with `xdg-settings set default-web-browser firefox.desktop`.
- **Duplicate maillog localfile** on srv (harmless warning) — trimmed.
- The `itsupport` relay account is a drill artifact; in reality the abused account would be a compromised legitimate user — which is why the detection keys on *a service account sending at all*, and the real fix is MFA plus least-privilege on who may relay.

### One-line takeaways
- Phishing's catchable leg is the **delivery** (the mail server), not the capture (the attacker's box).
- A service/role mailbox authenticating to submission is a high-fidelity internal-phish signal (**T1534**).
- GoPhish `{{.URL}}` = campaign URL + `?rid=` — the campaign URL **must** include `http://`.
- Self-signed is fine; name-*mismatched* is not — certs load at service *start*, not reload.
- Wazuh silently ignores a duplicate rule id — `wazuh-logtest` is how it is caught.
- The password is only half the breach; MFA removes the payoff.
- Verify rule logic in *both* directions — `<match negate="yes">` is the dependable negation; `dstuser` is reserved.

---

## WRITE-UP 005 — Privilege Escalation via sudo GTFOBins (tar) on the Office Workstation

### The foothold
Act II of the phish. The phish captured Keith's mailbox password; the natural next move is reuse → escalate. Keith (office admin) has a real login shell on `ws`, and like most people, the user reused the mail password for the workstation login — so the attacker SSHed from Kali straight into `ws` as `keith` with the phished password. That's the foothold: a shell on an enterprise machine, obtained with **one leaked credential and zero exploits**. (The login even banners `from 10.60.0.50` — Kali.)

### The attack (red) — GTFOBins sudo escape
1. **Enumerate.** `sudo -l` → `(root) /usr/bin/tar`. A narrow-looking grant that is secretly a full root shell.
2. **Escalate.** `sudo tar -cf /dev/null /dev/null --checkpoint=1 --checkpoint-action=exec=/bin/sh`. tar's `--checkpoint-action` runs an arbitrary command at a progress checkpoint; because sudo ran tar **as root**, that shell runs as root. `id` → `uid=0(root)`.
3. **Impact.** Root on the workstation — read `/etc/shadow`, the pivot toward credential harvesting and lateral movement.

Lesson: **GTFOBins.** tar, find, vi, less, awk, python and dozens more can spawn a shell, so "sudo just this one command" is almost never just one command.

### What the defender saw — BEFORE (the gap)
Two gaps, the second self-inflicted. First, the `ws` agent **wasn't reading `/var/log/secure`** (where sudo logs), so the escalation was invisible — and the default sudo rule (5403) only decodes it at level 4. Second, discovered while fixing the first: the MITM drill's arpwatch localfile had ended up **orphaned above the first `<ossec_config>` block**, and a blanket `sed` on `</ossec_config>` to add the secure localfile tipped the whole config into `Invalid element: 'localfile'` → `No client configured`, taking the `ws` agent **offline**.

### The fix (detection build)
1. **Point the agent at the sudo log** — add a `/var/log/secure` localfile, as its **own** `<ossec_config>` block (never via a blanket `</ossec_config>` sed on a multi-block config). Repaired the orphaned arpwatch localfile by wrapping it in its own block; `ws` came back online.
2. **Rule 100430** (level 12, `if_group sudo`, pcre2 on the `command` field: `checkpoint-action=exec|--to-command|-exec[ =]+(/bin/|/usr/bin/)?(sh|bash|dash|zsh)\b`), tagged **T1548.003**. The child rule escalates when the command carries a shell-escape flag — a pattern a real backup never has.

### What the defender sees — AFTER
Re-firing the escape fired rule **100430 (level 12)** live — "Privilege escalation via sudo GTFOBins" — on agent `ws`, tagged T1548.003.

### Mitigation
Removed the grant (`rm /etc/sudoers.d/20-keith-backup`). Verified dead from Kali. The real lesson: **there is no safe way to grant `sudo tar`** (or find/vi/less/awk/python) to a limited user — they're inherently shell-escapable. Safe backups = a root-owned script on a systemd timer, or a tightly-scoped wrapper with fixed args and NOEXEC — never a user-invoked sudo on a GTFOBin.

### Residual gaps / notes
- **Detection scope.** Rule 100430 catches *command-line* escapes. It does **not** catch *in-program* escapes (vi `:!sh`, less `!sh`, python `-c`). The complete solution is **auditd execve monitoring** — flag a shell spawned with euid=0 under a sudo'd non-shell parent. Next-level build.
- **Agent-config fragility.** A blanket `sed` on `</ossec_config>` is unsafe on a multi-block config. Add localfiles as their own appended block. Audit the other agents for the same orphaned-localfile pattern.
- **Password reuse is the real enabler.** MFA on the workstation login breaks the chain before escalation is on the table.

### One-line takeaways
- "sudo just one command" is almost never one command — GTFOBins turns tar/find/vi/etc. into a root shell.
- The escalation is loud: sudo logs the full command, and the shell-escape flag is the fingerprint.
- Point the sensor at the right log (`/var/log/secure`).
- Command-line GTFOBins are caught by a log rule; in-program escapes need auditd execve monitoring.
- No safe sudo on a GTFOBin — remove the grant; do backups with a root-owned timer.
- The whole chain started with one reused password — MFA ends it early.

---

## WRITE-UP 006 — Modbus Setpoint / Safety-Parameter Manipulation (OT) against a Frac Pump
**Date:** 2026-12-09
**Attacker:** operating from a **compromised Pump Master** (the fleet HMI / command-and-control, `10.55.2.20`, tunnel address `10.99.0.1`) — reached by coming through the network to the fleet controller, not by physically joining the pump tunnel as a rogue peer.
**Target:** frac pump PLC, **unit 50**, Modbus/TCP at `10.1.50.50:502`, inside the WireGuard tunnel (`wg0`)
**Defender:** a purpose-built **passive Modbus IDS** on the Pumps host (the OT-side vantage) — a lab stand-in for a SPAN-fed Dragos/Nozomi/Claroty sensor
**ATT&CK (ICS):** **T0836 Modify Parameter** · T0831 Manipulation of Control · T0855 Unauthorized Command Message

### Why this path (threat-model choice)
Two ways to reach the pump Modbus: (a) stand on or near a location with line-of-sight and the right gear and join the WireGuard tunnel as a rogue peer, or (b) come through the network and compromise the fleet controller (Pump Master) that is *already* a trusted tunnel peer. Option (a) requires a physical presence that a stranger or a strange vehicle on-site would likely get noticed — so an experienced actor favors (b). This drill takes (b): it **assumes** a foothold on Pump Master. The network path to get there (ENT → DMZ → Command Center → Pump Master, defeating default-deny at each hop) is its own lateral-movement drill, parked for later.

### The attack surface
The pump PLC is a Modbus/TCP slave with **no authentication** (Modbus has none) serving two register banks (0-based, `zero_mode`):
- **Holding (writable, FC06/FC16):** `HR_RATE_SP`=reg2 (rate setpoint, bpm×100), **`HR_PRESS_LIMIT`=reg3 (the pressure protection limit, psi)**, `HR_RUN_CMD`=reg1, `HR_MASTER_HEARTBEAT`=reg0, `HR_ESTOP`=reg5.
- **Input (read-only, FC04):** `IR_PUMP_STATE`=reg4, `IR_ACTUAL_RATE`=reg8, `IR_DISCHARGE_PRESS`=reg10, `IR_FAULT_FLAGS`=reg14.

The exploitable gap: the pump's own closed-loop over-pressure protection compares discharge against `HR_PRESS_LIMIT` — **a writable register**. The protection limit is settable over the same unauthenticated network path as the setpoint. Tooling: a ~40-line **pure-stdlib Modbus/TCP client** hand-built for the drill (`am.py`, dropped on the compromised Pump Master) — no pymodbus on the box, and writing the MBAP header + PDU by hand makes the "no auth" concrete. Baseline read of pump-50: `RUNNING`, rate 14.00 bpm, discharge ~6900 psi, limit 9500, no faults.

### The attack (red) — and the write-race that shaped it
**Finding 0 — the live master fights back.** A naive one-shot `RATE_SP` override lost: the HMI polls and **re-asserts its own setpoint every cycle**, so the injected value only "won" on the samples where the injected write landed last. The setpoint visibly flapped between the injected 20.00 and the HMI's ~13.5, the rate never sustained, and nothing dangerous happened. *Naive setpoint injection against a live master is a tug-of-war — and the flapping value is itself a detection signature.* The HMI re-asserts `HR_PRESS_LIMIT` too, not just the setpoint.

**Stage 1 — rate override (hammered).** Writing `HR_RATE_SP`=2000 in a tight loop (far faster than the HMI's poll) won the race: rate pinned at **20.00 bpm**, discharge rose to **~9000 psi**. Two results: (1) at max rate the pump tops out **under** the 9500 limit, so the pressure protection never had to engage — the *rate ceiling*, not the pressure limit, bounds pressure here; (2) sustained max rate set the **`OVERTEMP`** fault bit (`fault=0b00100`) — overdriving the unit damages it thermally even without overpressure. Honest note: because max rate can't exceed 9500 in this model, *raising* `HR_PRESS_LIMIT` to 15000 produces no visible overpressure — there's no pressure there to release. The sim faithfully models the control-path vulnerability; the field danger of raising the limit is margin removal during a real process upset (a screenout), which the model can't manufacture via registers.

**Stage 2 — weaponize the safety limit (the real T0836).** The reliable, stealthy attack goes the *other* direction and needs only to win the race on one register the operator never watches: drive `HR_PRESS_LIMIT` **down**, below the running discharge. Hammering the limit to **5000 psi** forced the pump into **`PRESS_LIMITED`**; its own protection then servoed the rate down **14 → 8.3 bpm** and discharge **~6900 → ~4900 psi**, holding at the bogus limit — while the operator's setpoint sat at 14.00 the whole time. The pump's safety logic turned into a sabotage tool: **the operator commands 14 bpm, the pump delivers 8.3, and every gauge reads "pressure limited"** — looks like a formation or equipment problem, not an intrusion. Covert production loss.

### What the defender saw — BEFORE (and why the obvious answer is wrong)
The pump PLC *does* log telemetry (state, rate, discharge, fault) to stdout, and the Pumps host has a Wazuh agent — so the tempting move is to ship that to the SIEM and alert on `PRESS_LIMITED`/fault. **Rejected as unrealistic:** on a real fleet, pump fault bits live in the control system / historian, not a security SIEM; a SOC isn't ingesting per-pump safety telemetry, and `PRESS_LIMITED` is a normal operational event anyway. The PLC log also shows the *effect*, never the *cause* (the Modbus writes, or the limit value changing). So the correct detection is **network**, on the OT segment — the writes themselves.

### The fix (detection build) — a passive Modbus IDS on the OT side
A read-only Modbus/TCP monitor (`ids.py`, ~2.8 KB, pure stdlib) on the Pumps host — the lab's stand-in for a passive SPAN-fed OT IDS. It sniffs (never writes — nothing on the OT side may interfere with the fleet), decodes FC06/FC16 writes to `:502`, and runs two detectors tuned to the two registers' *normal* behavior:
- **`PRESS_LIMIT` (reg3): a commissioned safety limit must stay constant.** Any write with a value other than the commissioned 9500, or any variation at all, is signal → `SAFETY-LIMIT WRITE` + `CONTESTED REGISTER`.
- **`RATE_SP` (reg2): legitimately ramps,** so multiplicity is *not* signal. Flag only the dueling signature — oscillation between two far-apart values (amplitude ≥ 3 bpm **and** ≥4 direction reversals in the window) — which a smooth operator ramp never produces.

Capture gotcha worth keeping: the first build used raw `AF_PACKET`/`SOCK_RAW` and saw **nothing** — the pump traffic rides the WireGuard tunnel (`wg0`), a Layer-3 interface with **no Ethernet header**, so an Ethernet-assuming parser skips every packet. Switching to cooked capture (`AF_PACKET`/`SOCK_DGRAM`, `ETH_P_IP`) strips whatever link header exists and hands up the IP packet uniformly — works on the bridge *and* the tunnel.

### What the defender sees — AFTER
Replaying the choke, the sensor fired within a second: **`SAFETY-LIMIT WRITE pump=10.1.50.50 unit=50 PRESS_LIMIT=5000 (commissioned=9500) src=10.55.2.20`** and **`CONTESTED REGISTER … PRESS_LIMIT values=[5000, 9500] (two writers)`** — and `src=10.55.2.20` named the compromised C2 as the origin. The rate-hammer run fired a tuned **`CONTESTED REGISTER … RATE_SP`** (reporting min/max/reversals). **Loop closed.**

### The tuning lesson (found live)
The first detector was too crude — "more than one value = two writers" — and it **false-positived on every pump**, because the HMI legitimately ramps all five setpoints continuously. That is the single most important problem in OT anomaly detection, hit in miniature: *a naive detector drowns the real alert in false positives.* The fix was to tune each detector to its register's real behavior — constant for the safety limit (any change is signal), ramping for the setpoint (only oscillation is signal) — which eliminated the false positives while still catching both attacks. An alert throttle keeps a hammered attack from flooding the log.

### Mitigation
OT-appropriate, detection-only on the fleet side (no auto-block of a running pump):
- **The real defense is an independent, hardwired over-pressure trip** the network can't move — a physical switch (DI) and kickout relay (DO) that cut the pump on true over-pressure regardless of what `HR_PRESS_LIMIT` says. The current software limit being network-settable is the whole vulnerability. (On the PLC-I/O to-do.)
- **Segmentation + a write-allowlist:** only the fleet controller should write pump holding registers, and safety registers like `HR_PRESS_LIMIT` should be read-only from the network / set only at commissioning.
- **This passive IDS** as the monitoring layer, its alerts forwarded to the SOC (an OT-IDS security alert — unlike raw telemetry — legitimately belongs in the SIEM).
- **Modbus has no authentication or integrity** — the long-term answer is authenticated transport for control traffic; the tunnel helps in transit but does nothing once an endpoint is owned.

### Residual gaps / notes
- **Detection is on the Pumps host, not a true SPAN.** Real deployments tap the OT switch to a dedicated sensor; here the Pumps host is the only trustworthy vantage (Pump Master is compromised).
- **The sensor watches two registers.** Extend to `HR_ESTOP`, `HR_RUN_CMD`, `HR_GEAR`, and to FC16 multi-register writes (decoder already handles FC16).
- **The lateral-movement path to Pump Master is assumed**, not demonstrated — its own drill (parked, save-for-last).
- **Attack artifacts** (`am.py` on Pump Master, `ids.py` on the Pumps host) are drill tools; `am.py` would be removed by a careful attacker and is itself blue-side forensic evidence.

### One-line takeaways
- The safety limit being a writable register is the vulnerability — a protection that can be set over the network is not protection.
- Against a live master, every register is a write-race; the flapping value it creates is itself a signature.
- The stealthy OT attack isn't a dramatic overpressure — it's quietly choking production so it reads as an equipment fault.
- OT detection belongs on the network (the writes), not in pump telemetry shipped to a SIEM.
- Tune the detector to each signal's *normal*: constant for a safety limit, ramping for a setpoint — or drown in false positives.
- Capture cooked (`SOCK_DGRAM`) so an L3 tunnel with no Ethernet header is still parsed.
- The only real fix is an independent hardwired trip the network can't touch.

---
