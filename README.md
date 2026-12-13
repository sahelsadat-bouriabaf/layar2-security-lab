# Layer 2 Security Lab with Troubleshooting (Cisco)

A Cisco lab that hardens the access switch of the Bologna branch of **Northbridge Logistics**, the fictional company from my other network projects. Most attacks inside a LAN start at a wall socket, so the switch gets five protections (CCNA 200-301 v2.0, objective 4.7):

| Attack | Defence in this lab |
|---|---|
| Unauthorised devices, MAC flooding | **Port security** (max 2 MACs, sticky, violation shutdown) |
| Rogue DHCP server | **DHCP snooping** (trusted uplink only, rate limit) |
| ARP spoofing / man-in-the-middle | **Dynamic ARP Inspection** (checked against the snooping binding table) |
| Broadcast storms | **Storm control** (broadcast capped at 20%) |
| Rogue IPv6 router | **RA guard** (host policy on user ports) |

The repo also has **five troubleshooting tickets**. They cover what really goes wrong when these features are switched on: an err-disabled port, an untrusted uplink, Cisco's option 82 behaviour, static hosts dropped by DAI, and snooping enabled on the wrong VLAN.

> Part of my CCNA (200-301) preparation. Related projects:
> [acl-security-lab](https://github.com/sahelsadat-bouriabaf/acl-security-lab) ·
> [nat-pat-troubleshooting](https://github.com/sahelsadat-bouriabaf/nat-pat-troubleshooting) ·
> [dhcp-dns-troubleshooting](https://github.com/sahelsadat-bouriabaf/dhcp-dns-troubleshooting)

## Topology

```
                         R1  (gateway + real DHCP server)
                         G0/0  192.168.10.1/24
                          |
                          | Gi0/1  uplink: TRUSTED (DHCP snooping + DAI)
                   +------+------------------------------------+
                   |                SW1 (VLAN 10)              |
                   +--+---------+---------+--------+--------+--+
                 Fa0/5       Fa0/7     Fa0/9    Fa0/10   Fa0/15
                   |           |         |        |        |
                 [hub]      ROGUE-    ATTACKER   PC-B    PRINTER
                 /    \      DHCP     laptop    (DHCP)   static
             PC-A1   PC-A2  server   (ARP spoof)         192.168.10.50
          (port security: max 2 MACs, sticky)
```

| Device | Port | IP address | Role |
|---|---|---|---|
| R1 | G0/0 | 192.168.10.1/24 | Gateway, real DHCP server (pool from .100) |
| SW1 | VLAN 10 SVI | 192.168.10.2/24 | Access switch (management) |
| PC-A1, PC-A2 | Fa0/5 (via hub) | DHCP | Two allowed devices on one port |
| ROGUE-DHCP | Fa0/7 | 192.168.66.1 | Attacker's DHCP server |
| ATTACKER | Fa0/9 | DHCP | ARP spoofing laptop |
| PC-B | Fa0/10 | DHCP | Normal user |
| PRINTER | Fa0/15 | 192.168.10.50 (static) | Static host (needs a DAI exception) |

## Configuration summary

| Feature | Key commands | Where |
|---|---|---|
| Port security | `switchport port-security maximum 2`, `mac-address sticky`, `violation shutdown` | Fa0/5 |
| DHCP snooping | `ip dhcp snooping vlan 10`, `ip dhcp snooping trust`, `limit rate 10` | Global, Gi0/1 trusted, Fa0/1-24 limited |
| Option 82 | `no ip dhcp snooping information option` | Global (router is the DHCP server) |
| DAI | `ip arp inspection vlan 10`, `ip arp inspection trust` | Global, Gi0/1 trusted |
| DAI exception | `arp access-list STATIC-HOSTS`, `ip arp inspection filter` | Printer 192.168.10.50 |
| Storm control | `storm-control broadcast level 20.00`, `action trap` | Fa0/1-24 |
| RA guard | `ipv6 nd raguard policy HOSTS`, `device-role host` | Fa0/1-24 |

Full configs: [configs/SW1-working.txt](configs/SW1-working.txt) and [configs/R1.txt](configs/R1.txt)

## Troubleshooting tickets

| # | Symptom | Root cause | Fix |
|---|---|---|---|
| [01](tickets/ticket-01-err-disabled-port.md) | Desk port dead after a laptop was plugged in | Port security violation, port err-disabled | Remove the device, `shutdown` / `no shutdown` |
| [02](tickets/ticket-02-uplink-not-trusted.md) | Nobody gets an IP after DHCP snooping was enabled | Uplink to the DHCP server not trusted | `ip dhcp snooping trust` on Gi0/1 |
| [03](tickets/ticket-03-option-82.md) | Uplink is trusted, still no IP addresses | Switch inserts option 82; IOS DHCP server drops it | `no ip dhcp snooping information option` |
| [04](tickets/ticket-04-dai-static-host.md) | Printer unreachable after DAI was enabled | Static IP has no snooping binding | ARP ACL + `ip arp inspection filter` |
| [05](tickets/ticket-05-rogue-dhcp-wrong-vlan.md) | Users get 192.168.66.x addresses | Snooping enabled globally but on no VLAN | `ip dhcp snooping vlan 10` |

How I troubleshoot Layer 2 security: [docs/methodology.md](docs/methodology.md)

## Repository structure

```
configs/
  SW1-working.txt        final hardened access switch
  R1.txt                 gateway and real DHCP server
  end-devices.md         settings for PCs, printer, rogue server, attacker
  broken/                faulty configs that recreate each ticket
tickets/                 one report per ticket: symptom, diagnosis, cause, fix, verification
docs/
  l2-security-concepts.md  how each feature works and what it protects
  attack-simulations.md    how to run each attack in the lab and what should happen
  methodology.md           step-by-step troubleshooting order
  build-guide.md           how to rebuild the lab + test plan
  fault-injection.md       how to break the lab again to practise
  command-cheatsheet.md    configuration and verification commands
screenshots/             evidence
```

## Key lessons

- **Trust only the uplink** towards the real DHCP server and gateway. Every user port stays untrusted.
- **DAI depends on DHCP snooping.** Hosts with static IPs have no binding, so they need an ARP ACL.
- Turning on snooping globally does nothing until a **VLAN** is enabled.
- When the switch inserts **option 82** and the router itself is the DHCP server, clients get no address unless option 82 insertion is disabled (or the router trusts it).
- An **err-disabled** port stays down until someone fixes the cause and bounces the port (or err-disable recovery is configured).
- Verify with `show port-security`, `show ip dhcp snooping binding`, `show ip arp inspection statistics` and the switch logs.

## Lab platform note

The configs are written for Catalyst switches running IOS 15. **Cisco Packet Tracer's 2960 doesn't support every feature** (RA guard in particular, and DAI support depends on the Packet Tracer version). I'll mark in the test results which features were verified in Packet Tracer, and which need Cisco Modeling Labs or real hardware.

## What I learned

_To be written after building the lab myself._

## Status

- [x] Design, configurations and attack scenarios
- [x] Ticket reports and methodology
- [ ] Built and verified (Packet Tracer / CML)
- [ ] Screenshots added

## Tools

Cisco Packet Tracer · Cisco IOS 15 (Catalyst 2960) · Cisco Modeling Labs (for features not in Packet Tracer)

---
Lab environment only. The "attacks" are simulated inside an isolated lab to show how the defences work.
