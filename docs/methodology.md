# How I troubleshoot Layer 2 security features

Security features fail in two ways: they **block legitimate traffic** (misconfigured trust, missing exceptions), or they **don't block attacks** (not enabled where I think). I check in this order:

| Step | Command | What I look for | Ticket |
|---|---|---|---|
| 1 | Switch logs (`show logging`) | PSECURE_VIOLATION, DHCP_SNOOPING drop, SW_DAI deny | all |
| 2 | `show interfaces status err-disabled` | Ports shut by a security feature, and the reason | 01 |
| 3 | `show port-security interface <int>` | Status, max, sticky MACs, last violating MAC | 01 |
| 4 | `show ip dhcp snooping` | VLANs listed? Uplink trusted? Option 82 on/off? | 02, 03, 05 |
| 5 | `show ip dhcp snooping binding` | Does each DHCP client have a binding? | 02, 04 |
| 6 | `show ip arp inspection statistics vlan <id>` | DHCP drops vs ACL permits | 04 |
| 7 | DHCP server side: `show ip dhcp binding`, `debug ip dhcp server packet` | Requests arriving but rejected? | 03 |
| 8 | `show mac address-table address <mac>` | Which port a suspicious device is on | 05 |

## Symptom guide

| Symptom | Most likely cause |
|---|---|
| Port dead, err-disabled, reason psecure-violation | Too many / unknown MACs (01) |
| Everyone gets 169.254.x.x after enabling snooping | Uplink not trusted (02) |
| Uplink trusted, still no DHCP, server gets requests | Option 82 + IOS DHCP server (03) |
| Static device unreachable after enabling DAI | No binding, so it needs an ARP ACL (04) |
| Clients receive foreign subnet/gateway | Rogue DHCP; snooping not active on that VLAN (05) |

## Rollout checklist (to avoid these tickets)

1. List all static-IP devices **before** enabling DAI, and prepare the ARP ACL.
2. Enable DHCP snooping per VLAN, trust the uplinks, and decide on option 82.
3. Check `show ip dhcp snooping binding` fills up **before** turning on DAI.
4. Start port security with `restrict` to see who would be blocked, then move to `shutdown`.
5. Change in a maintenance window, and keep console access in case management traffic is blocked.
