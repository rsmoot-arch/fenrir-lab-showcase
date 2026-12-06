# Fenrir — Asset Inventory

A complete inventory of the simulated environment: every host and device, the zone it lives in,
its address, operating system, role, and the protocols it speaks. This is the kind of artifact an
OT security program lives on — you can't protect what you haven't inventoried.

*All addresses are private lab ranges. The environment is a clean-room simulation; no production
or vendor data appears here.*

## Zones and segments

| Zone | Segment | Subnet | Purpose |
|---|---|---|---|
| Enterprise LAN | `ENT` | 10.60.0.0/24 | Office/IT: workstation, automation control node, attacker |
| DMZ | `DMZ` | 10.70.0.0/24 | The guarded middle: proxy, mail, time, central logs, SIEM |
| Command Center | `CMD` | 10.55.2.0/24 (VLAN 55) | Control room: SCADA/historian and fleet control |
| Plant | `PLANT` | 10.1.1.0/24 (VLAN 11) | The frac equipment: pump and blender controllers |
| Transit | — | 10.50.0.0/30 | Point-to-point link, OPNsense ↔ the OT router |
| Management | — | 192.168.56.0/24 | Out-of-band admin/Ansible; never routed through the OT switches |

Inter-zone traffic crosses the **OPNsense** firewall (default deny, IDS on). Inside the OT cell,
a Cisco router-on-a-stick (**OT-R1**) does inter-VLAN routing between Command Center and Plant
with ACLs, while OPNsense remains the security chokepoint. Management is deliberately out-of-band
so a switch misconfiguration can't cut off administration.

## Hosts

### Enterprise LAN (`ENT`, 10.60.0.0/24)
| Host | Address | OS | Role |
|---|---|---|---|
| `ws` | 10.60.0.20 | Fedora | Admin workstation (firewall/SIEM UIs) |
| `srv2` | 10.60.0.11 | Debian | Ansible control node; blue-team automation |
| `kali` | 10.60.0.50 | Kali | Attack box (never holds a target component) |

### DMZ (`DMZ`, 10.70.0.0/24)
| Host | Address | OS | Role |
|---|---|---|---|
| `srv` | 10.70.0.10 | Rocky | Squid proxy, mail (587/TLS), time, central syslog; hosts a deliberately vulnerable web app as a red-team target |
| `siem` | 10.70.0.20 | — | Wazuh SIEM manager (agents on every host) |

### Command Center (`CMD`, 10.55.2.0/24, VLAN 55)
| Host | Address | OS | Role |
|---|---|---|---|
| `frac-master` | 10.55.2.10 | Ubuntu | SCADA + historian; blender control-room screen |
| `pump-master` | 10.55.2.20 | Rocky | Fleet controller (FPCM): PID, watchdog, pump HMIs |

### Plant (`PLANT`, 10.1.1.0/24, VLAN 11)
| Host | Address | OS | Role |
|---|---|---|---|
| `pumps` | 10.1.1.10 | Rocky | Five simulated frac-pump controllers (containers) |
| `blender` | 10.1.1.11 | Ubuntu | Blender + chem/boost/hydration unit controllers (containers); acts as the field-network gateway |

### Edge / network
| Device | Role |
|---|---|
| `OPNsense` | Firewall, IDS, DHCP; north-south chokepoint between every zone |
| `OT-R1` | Cisco IOSv router — inter-VLAN routing (CMD↔PLANT) with ACLs |
| `OT-SW1` | Cisco IOSvL2 switch — VLAN 55 (CMD) and VLAN 11 (PLANT), 802.1Q trunk to OT-R1 |

## Simulated field devices (inside the Plant containers)
These are modeled inside the pump and blender controllers, not separate hosts:
- **Pumps:** per unit — engine ECU, RPM, coolant temp, oil pressure, suction/discharge pressure,
  gear, kickout. Modeled on J1939 over a virtual CAN bus; see the container-internals design.
- **Blender:** electric tub-inlet valve + seven VFDs (suction, discharge, agitator, two augers,
  blower, genset) on the LAN side; chem skid, boost pumps, sand conveyor, hydration unit on the
  WAN/datavan side. Modeled as Modbus devices.

## Protocols in use
| Protocol | Where | Notes |
|---|---|---|
| Modbus/TCP | Pumps/blender ↔ Command Center | The OT control/telemetry protocol |
| J1939 / SocketCAN | Inside each pump container | Engine + sensor field bus |
| WireGuard | Command Center ↔ Plant equipment | Simulates the encrypted wireless radio links |
| HTTPS/HTTP | Proxy (Squid :3128), web target (:8000) | — |
| SMTP (587/TLS) | Mail on `srv` | Login + encryption required |
| Syslog | All hosts → `srv` and `siem` | Central logging |
| SSH | Management network | Admin + Ansible |
| Wazuh agent | All hosts → `siem` | Host-based detection |

## Exposure summary (defender's view)
- **Only** path from Enterprise into the control room is **through the DMZ**, through OPNsense.
- Plant equipment is reached over the **encrypted** links; the plant VLAN is isolated behind the
  OT router with ACLs.
- The attacker (`kali`) sits in the Enterprise zone — the realistic starting point for an OT
  intrusion (compromise corporate, then pivot toward the plant).
- Management is out-of-band and never crosses the OT switches.
