# Fenrir Lab — Access Control & Identity Policy
_Date: 2026-12-18. Internal governance doc._

## 1. General
Access control governs who (or what) may reach each system and at what privilege, on the principle of
least privilege: every account gets the minimum access its role needs, and access is reviewed and revoked
as roles change. Identity governs how those accounts are defined and authenticated.

## 2. This system
- **Account model:** operator accounts per host/zone; service accounts for automation (Ansible, rclone
  service account, SIEM agents). The access model is codified in `ansible/vars/users.yml` and resolved
  by zone via Ansible groups.
- **Least privilege:** administrative access is scoped to the zones a role needs. Known root-yielding
  services are documented as deliberate attack targets, not accidents.
- **Machine identity:** GitHub push uses a per-repo SSH **deploy key** (not an account-wide token);
  SNMPv3 uses a single managed username fleet-wide; the Drive integration uses a scoped **service
  account**. No shared long-lived tokens.

## 3. Policy
1. **Least privilege by default** — new access is denied unless a role requires it.
2. **No shared interactive logins** for privileged actions once FreeIPA is in place _(pending — FreeIPA
   central identity is the roadmap item that retires shared logins and also fixes internal DNS)_.
3. **Account review cadence:** review accounts and their privilege quarterly, and immediately on any role
   change; deprovision promptly.
4. **Privileged/root access:** minimized; any intentional root-yielding target is recorded in the SSP and
   the hardening baseline, with a hardening path noted.
5. **MFA:** required on externally reachable logins (mailboxes) _(pending — MFA-on-mailboxes roadmap
   item; also restrict the mail relay to sender-login match)_.
6. **Credential handling:** secrets never enter Git or any assistant-authored file; the operator holds all
   credentials (see `Fenrir_Key_Management.md`).

## 4. Tie-in
Underpins the SSP; pairs with Key Management (machine identity / keys) and the Hardening Baseline (host
account controls). FreeIPA and MFA items are tracked in the ToDo as roadmap.
