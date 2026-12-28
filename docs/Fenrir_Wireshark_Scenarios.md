# Fenrir Lab — Wireshark Practice Scenarios

_A set of capture-and-analyze exercises tied to the lab's real traffic. Each scenario: the goal, where/how to capture, what to look for, and the display filter. Build packet-analysis muscle on protocols actually in use. House style: general → this system → steps._

---

## 0. The basics (read once)

- **Wireshark** (GUI) / **tshark** (CLI) / **tcpdump** (lightweight CLI) all capture frames off an interface. On a headless host, capture with `tcpdump -i <iface> -w cap.pcap` and open the `.pcap` in Wireshark later.
- **Capture filter** (BPF, set *before* capture, limits what's recorded): `tcp port 502`. **Display filter** (set *after*, filters the view): `modbus`. Capture filters save disk; display filters explore.
- **Where capture happens matters.** A switch only forwards a port its own traffic + broadcast/multicast unless a SPAN/mirror port is configured. In Fenrir, capture **on the host that sees the traffic** (e.g. on `pumps` for Modbus), which is the realistic OT approach anyway.
- **Run as root** for capture (`sudo`). Add the capture user to the `wireshark`/`pcap` group to avoid it on a workstation.
- Encrypted protocols (SNMPv3, WireGuard, TLS) show the envelope, not the contents — that's a lesson in itself.

## 1. Modbus/TCP writes on the wire (the OT headline)
- **Goal:** see the unauthenticated control writes the IDS watches — FC06/FC16 to the pumps.
- **Capture:** on **pumps**, on the WireGuard interface, filtered to Modbus: `sudo tcpdump -i wg0 -w modbus.pcap tcp port 502`
- **Generate traffic:** let the Pump Master drive the fleet, or run the Drill 6 rate-hammer.
- **Look for:** `Write Single Register` (FC 06) / `Write Multiple Registers` (FC 16), the **unit id**, the **register address** (e.g. 2 = RATE_SP, 3 = PRESS_LIMIT), and the **value** — right there in cleartext, no auth. That cleartext-write visibility is exactly why passive detection works and why Modbus needs segmentation.
- **Display filter:** `modbus` · narrow to writes: `modbus.func_code == 6 || modbus.func_code == 16`

## 2. SNMPv3 — encrypted vs readable
- **Goal:** understand why SNMPv3 is safe to run across the OOB plane.
- **Capture:** on the **monitor** (`ens37`): `sudo tcpdump -i ens37 -w snmp.pcap udp port 161`
- **Look for:** SNMPv3 packets show the **msgAuthoritativeEngineID**, auth, and **privacy flags** set — but the varbind payload is **encrypted** (the OID values can't be read). Contrast with SNMP v1/v2c (which Fenrir is NOT running), where the community string and all values are cleartext. This is the concrete "why v3" demonstration.
- **Display filter:** `snmp`

## 3. ARP spoofing (the MITM drill)
- **Goal:** see a man-in-the-middle poison the ARP cache.
- **Capture:** on the victim segment (e.g. **ws** on ENT): `sudo tcpdump -i ens33 -w arp.pcap arp`
- **Generate:** run the MITM/ARP-spoof drill from Kali.
- **Look for:** a flood of **gratuitous ARP replies** claiming the gateway's IP maps to the attacker's MAC; the same IP announced by **two different MACs** (the tell). Wireshark even flags `duplicate use of <IP> detected`.
- **Display filter:** `arp.duplicate-address-detected || arp.opcode == 2`

## 4. DNS spoofing
- **Goal:** catch a forged DNS answer beating the real one.
- **Capture:** on the victim: `sudo tcpdump -i ens33 -w dns.pcap udp port 53`
- **Look for:** two responses to one query id — the attacker's forged `A` record (pointing somewhere attacker-controlled) arriving before/after the legitimate resolver's. Compare the answer IPs.
- **Display filter:** `dns` · `dns.flags.response == 1`

## 5. Phishing SMTP (the mail path)
- **Goal:** read the lure as it crosses the wire to the DMZ mail server.
- **Capture:** on **srv** (DMZ): `sudo tcpdump -i ens33 -w smtp.pcap tcp port 25`
- **Generate:** send the phishing drill email.
- **Look for:** the full SMTP conversation in cleartext — `MAIL FROM`, `RCPT TO`, `DATA`, headers, and the body/lure. Right-click a packet → **Follow → TCP Stream** to read the whole message. (This is why mail needs TLS — STARTTLS would turn this opaque.)
- **Display filter:** `smtp` · follow the stream for the full exchange.

## 6. WireGuard — the tunnel itself
- **Goal:** see that the field link is actually encrypted.
- **Capture:** on an endpoint (**pumps**/**blender**) outer interface: `sudo tcpdump -i ens33 -w wg.pcap udp port 51820`
- **Look for:** the WireGuard **handshake** (initiation/response) then **transport data** messages — but the inner Modbus/CAN traffic is **unreadable** (encrypted). Capturing on `wg0` (scenario 1) shows the decrypted inside; capturing on `ens33` here shows the encrypted outside. Seeing both sides of the same tunnel is the lesson.
- **Display filter:** `wg`

---

## Display-filter cheat sheet
`ip.addr == 10.1.50.50` (host) · `tcp.port == 502` · `modbus.func_code == 16` · `arp.opcode == 2` · `dns.flags.response == 1` · `smtp` · `snmp` · `wg` · `tcp.flags.syn == 1 && tcp.flags.ack == 0` (new connections) · `!(arp || dns)` (hide noise). Combine with `&&` / `||` / `!`.
