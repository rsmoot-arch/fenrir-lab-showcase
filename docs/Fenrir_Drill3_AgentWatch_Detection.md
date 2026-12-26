# Fenrir Lab — Agent-Disconnect Detection (Wazuh)
_Created 2026-12-10 — built during Sysadmin Drill 3 (Monitoring, Logging & Alerting)._

Detects when a Wazuh agent stops reporting and raises a **level-10** alert. An agent
going dark is a monitoring blind spot — and killing the sensor is a classic attacker
move before acting unseen (MITRE **T1562.001**, Defense Evasion / Disable or Modify Tools).

## Why this exists (the finding)
The intended approach was a custom rule chaining Wazuh's built-in **rule 504**
("agent disconnected"). **That path is broken in Wazuh 4.14.10-rc2.** Verified:
- `wazuh-monitord` running; `monitord.monitor_agents=1`; `agents_disconnection_time=30s`;
  `agents_disconnection_alert_time` raised from `0`→`10s`; manager restarted.
- Held a clean **active→disconnected** transition for 5+ minutes.
- Result: the agent flips to Disconnected (confirmed by `agent_control -l`), but **zero**
  rule 504 / 100500 in `alerts.log` or `alerts.json`, and **no** monitord disconnection
  line in `ossec.log`. Status tracking (remoted/DB) works; monitord's *alert generation*
  produces nothing.

Conclusion: don't depend on the built-in path in this build. This detection is
vendor-independent — it keys off `agent_control` output, which works.

## Architecture
```
systemd timer (every 30s)
  └─ fenrir-agent-watch.sh   # parse `agent_control -l`, compare to saved state
       └─ /var/log/fenrir/agent-watch.log   # one syslog line per state CHANGE
            └─ Wazuh <localfile> (logcollector)
                 └─ custom decoder (fenrir-agent-watch)
                      └─ rule 100501 (disconnect, level 10) / 100502 (reconnect, level 3)
                           └─ alert → alerts.log / alerts.json / indexer / email
```
State comparison means it alerts **on a change** (one line when an agent drops, one when
it returns) instead of every tick. All components run on **siem**. No secrets anywhere.

## Components (all on siem)

### 1. Detector script — `/usr/local/bin/fenrir-agent-watch.sh` (mode 750, root)
```bash
#!/bin/bash
# fenrir-agent-watch.sh
# Detect Wazuh agent connectivity changes and emit syslog-style lines for
# Wazuh to ingest (custom decoder + rule). Enterprise detection, no secrets.
set -uo pipefail

AGENT_CONTROL="/var/ossec/bin/agent_control"
LOG="/var/log/fenrir/agent-watch.log"
STATE="/var/lib/fenrir/agent-watch.state"
TAG="fenrir_agent_watch"
HOST="$(hostname -s)"

mkdir -p "$(dirname "$LOG")" "$(dirname "$STATE")"
touch "$STATE"

emit() {  # $1=event  $2=id  $3=name
  echo "$(date '+%b %e %H:%M:%S') $HOST $TAG: event=$1 id=$2 name=$3" >> "$LOG"
}

current="$("$AGENT_CONTROL" -l 2>/dev/null \
  | awk -F',' '/Disconnected/ {
      id=""; name="";
      for (i=1;i<=NF;i++) {
        if ($i ~ /ID:/)   { gsub(/[^0-9]/,"",$i); id=$i }
        if ($i ~ /Name:/) { sub(/.*Name:[ ]*/,"",$i); gsub(/^[ ]+|[ ]+$/,"",$i); name=$i }
      }
      if (id != "") print id"|"name
    }' | sort)"

prev="$(sort "$STATE" 2>/dev/null)"

# Newly disconnected (in current, not in prev)
while IFS='|' read -r id name; do
  [ -z "$id" ] && continue
  grep -qxF "$id|$name" <<<"$prev" || emit agent_disconnected "$id" "$name"
done <<<"$current"

# Recovered (in prev, not in current)
while IFS='|' read -r id name; do
  [ -z "$id" ] && continue
  grep -qxF "$id|$name" <<<"$current" || emit agent_reconnected "$id" "$name"
done <<<"$prev"

printf '%s\n' "$current" > "$STATE"
```

### 2. systemd service + timer (`/etc/systemd/system/`)
`fenrir-agent-watch.service`:
```ini
[Unit]
Description=Fenrir agent connectivity watch

[Service]
Type=oneshot
ExecStart=/usr/local/bin/fenrir-agent-watch.sh
```
`fenrir-agent-watch.timer`:
```ini
[Unit]
Description=Run Fenrir agent watch every 30s

[Timer]
OnBootSec=30
OnUnitActiveSec=30
AccuracySec=1s

[Install]
WantedBy=timers.target
```

### 3. Wazuh ingestion — appended `<ossec_config>` in `/var/ossec/etc/ossec.conf`
```xml
<ossec_config>
  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/fenrir/agent-watch.log</location>
  </localfile>
</ossec_config>
```

### 4. Decoder — appended to `/var/ossec/etc/decoders/local_decoder.xml`
```xml
<decoder name="fenrir-agent-watch">
  <program_name>fenrir_agent_watch</program_name>
</decoder>

<decoder name="fenrir-agent-watch-fields">
  <parent>fenrir-agent-watch</parent>
  <regex type="pcre2">event=(\w+) id=(\d+) name=(\S+)</regex>
  <order>event, target_id, target_name</order>
</decoder>
```

### 5. Rules — appended to `/var/ossec/etc/rules/local_rules.xml`
```xml
<group name="fenrir,agent_monitoring,">
  <rule id="100501" level="10">
    <program_name>fenrir_agent_watch</program_name>
    <field name="event">agent_disconnected</field>
    <description>Fenrir: Wazuh agent $(target_name) ($(target_id)) stopped reporting - possible agent tampering or host down</description>
    <mitre>
      <id>T1562.001</id>
    </mitre>
    <group>agent_disconnected,</group>
  </rule>

  <rule id="100502" level="3">
    <program_name>fenrir_agent_watch</program_name>
    <field name="event">agent_reconnected</field>
    <description>Fenrir: Wazuh agent $(target_name) ($(target_id)) resumed reporting</description>
    <group>agent_reconnected,</group>
  </rule>
</group>
```

## Deploy (order matters)
1. Create the script (section 1), `chmod 750`.
2. Create the two unit files (section 2), then:
   `sudo systemctl daemon-reload && sudo systemctl enable --now fenrir-agent-watch.timer`
3. Append the `localfile`, decoder, and rules (sections 3–5).
4. `sudo systemctl restart wazuh-manager` (also validates the XML — a bad decoder/rule
   stops the manager from coming up), then `sudo systemctl is-active wazuh-manager`.

## Verify
- **Synthetic (fast):** feed one line through the engine —
  ```bash
  echo 'Dec 10 13:05:14 siem fenrir_agent_watch: event=agent_disconnected id=006 name=fedora' \
    | sudo /var/ossec/bin/wazuh-logtest
  ```
  Expect Phase 2 decoder `fenrir-agent-watch` with `event`/`target_id`/`target_name`, and
  Phase 3 **rule 100501 level 10**, `mail: True`, MITRE T1562.001.
- **Live (end-to-end):** `tail -f /var/ossec/logs/alerts/alerts.log | grep -E '100501|100502|reporting'`,
  then on a target host `sudo systemctl stop wazuh-agent` → 100501 fires within ~45–75s
  (30s disconnect window + up to 30s timer); `start` it → 100502.
  Verified live 2026-12-10 against ws (agent 006).

## Tuning notes
- **Detection latency is governed by `agents_disconnection_time`** (`<global>` in ossec.conf),
  because the detector keys off the "Disconnected" state `agent_control` reports. Lab value
  **30s** = fast detection. Production would lengthen it (a few minutes) to ride out brief
  network blips, trading latency for fewer false alarms.
- `agents_disconnection_alert_time` is **irrelevant** to this detection (it only governs the
  broken monitord path); left at its default `0`.
- Timer cadence (`OnUnitActiveSec=30`) is the other half of latency — tighten/loosen to taste.
- Agent names with spaces would truncate at `name=(\S+)`; lab agent names are single tokens.
  Widen to `name=(.+)$` if multi-word names ever appear.

## v2 — Wazuh API version (future level-up)
Reimplement the detector against the **Wazuh API** instead of parsing `agent_control`:
- Authenticate: `POST https://localhost:55000/security/user/authenticate` → JWT.
- Query: `GET /agents?status=disconnected` → parse with `jq`, emit the same log lines
  (decoder + rules stay identical).
- Teaches API auth / JWT / jq — the "proper enterprise" pattern.
- **Credential handling:** needs an API user/password in a cred file **Jason owns and
  locks down** (e.g. `root:root 600`), never committed to git and never handled by Claude.
- Keep the local version as the fallback (works even if the API is down).
