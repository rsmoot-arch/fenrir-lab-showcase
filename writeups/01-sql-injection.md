# The attack my SIEM couldn't see — and the 40 minutes it took to fix that

*A red→blue drill in Fenrir, my simulated frac-site cyber range. Clean-room lab; no production or
vendor data.*

## The setup

I stood up a deliberately vulnerable internal web app in the lab's DMZ — a "Well Records Portal"
with two planted flaws: a login form and a search page that both build their SQL queries by
gluing strings together instead of using parameters. The classic bug. My attack box (Kali) sits
in the enterprise zone, the realistic place an OT intrusion actually starts.

## Red: finding it, and a lesson about tools

By hand, the login bypass was immediate — `admin' OR '1'='1' --` logs you straight in. The query's
`WHERE` clause is forced always-true.

Then I pointed **sqlmap** at it on default settings. It reported the parameter *"does not appear to
be injectable."* That's a trap worth sitting with: the injection is an **authentication bypass**
(success shows up as a redirect, not a data leak), which the default heuristics don't flag. A tool
finding nothing is **not** proof of safety.

Cranked to `--level 5 --risk 3`, sqlmap cracked it open four different ways — boolean-blind,
error-based, time-based, and UNION — and fingerprinted the backend. Same endpoint, same parameter;
the only thing that changed was how hard I looked.

## Blue: the part that actually mattered

Here's the uncomfortable bit. While I threw 165+ malicious requests at that app, my Wazuh SIEM
showed **zero** attack alerts. The only events from that host in the whole window were unrelated
background noise.

Why? The app logged to the console, not to a file, and nothing was watching it. **A host-based
SIEM is blind to any attack that lives in a log it isn't reading.** The network attack sailed right
past the sensor sitting on the same box.

## The fix: a detection pipeline

1. Gave the app a real **access log** in Apache combined format — and decoded the URLs on the way
   in, so evasion-encoded payloads get logged readable (log normalization, the way a WAF would).
2. Pointed the Wazuh agent at that log file.
3. Re-ran the injection — and this time it surfaced in seconds as a labeled, severity-rated
   **"SQL injection attempt"** alert an analyst would actually triage.

The exact attack that was invisible 40 minutes earlier was now sitting in the SIEM.

## What's still true (the honest part)

The pipeline catches the **GET** injection because the payload rides in the URL. It does **not**
catch the **POST** login injection — that payload is in the request body, and access logs only
record the request line. That's not a gap I hid; it's the real-world reason shops layer a WAF over
access-log monitoring. The true remediation for the app itself is parameterized queries.

## Takeaways

- Absence of a tool finding is not safety. Corroborate with manual testing and higher aggressiveness.
- A sensor is only as good as the log source feeding it. Detection engineering is mostly *getting
  the right log, in a parseable form, in front of the right rule.*
- Attacks chain: an auth bypass becomes the key to a gated page behind it.

*Next drill: a denial-of-service that quietly eats the firewall's state table.*
