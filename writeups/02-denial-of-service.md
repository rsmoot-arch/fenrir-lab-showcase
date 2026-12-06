# One laptop, 15 seconds, and 65% of my firewall was gone

*A red→blue drill in Fenrir, my simulated frac-site cyber range. Clean-room lab; no production or
vendor data.*

## The idea

You don't have to break into a service to take it down — you can just exhaust a shared resource.
I wanted to see that happen and then stop it. Target: the throwaway web app in the lab's DMZ.
Attacker: Kali in the enterprise zone. Tool: `hping3`, a SYN flood.

*(This is the enterprise DoS. Flooding actual plant control is a separate, carefully-scoped drill —
you don't DoS the equipment.)*

## Red: the flood

```
sudo hping3 -S -p 8000 --flood 10.70.0.10
```

A watcher in a second terminal — one request a second — told the story: the service went from a
healthy `200` to `000` timeouts, and recovered the instant I stopped the flood. Resource
starvation, not a crash. The single-threaded dev server simply couldn't complete handshakes fast
enough.

## The finding that got my attention

The real damage wasn't the web app — it was the **firewall**. Every half-open SYN becomes an entry
in OPNsense's connection **state table**. I watched it climb from ~70 entries to **131,279** in
about fifteen seconds. The firewall's maximum is 200,500 — so **one laptop, one short flood, ate
~65% of the entire firewall's capacity.**

That table is shared by *every* zone. If it fills, the firewall stops tracking new connections for
the whole network — a flood against a throwaway web app becomes a site-wide outage. That's the
actual danger, and it's why an exposed service matters even when the service itself doesn't.

And the SIEM? Quiet. The port was **allowed**, so the firewall dutifully passed the flood — no
deny events, nothing for a block-watching rule to catch. The only signal was the resource curve
itself. **Detection has to watch resources and rates, not just denied traffic.**

## Blue: bounding the blast radius

Two changes on the firewall rule:

1. **Per-source limits** — cap how many states a single host may hold (500) and how fast it may
   open new connections. Re-running the flood now **pinned the state count at ~1,000 and stable**,
   versus 131,279 unbounded. A ~99% reduction, and no longer a threat to the ceiling. Legitimate
   users are untouched — each source gets its own budget; only the abuser is throttled.
2. **SYN-proxy** — the firewall completes the TCP handshake itself and only creates a state once a
   *full* handshake finishes. A flood of half-open SYNs now creates **nothing**. That's the clean
   kill for this attack class.

## Takeaways

- An allowed service is still a DoS target. You don't need to get past a deny rule; you need to
  exhaust something shared and finite.
- The firewall's state table is exactly that shared, finite thing — and one host can eat it.
- A SIEM watching only deny events is blind to an allowed-port flood. Watch utilization and rate.
- Per-source limits bound the damage; SYN-proxy removes it for TCP.

*Part of a running series of attack/defense drills in the Fenrir range.*
