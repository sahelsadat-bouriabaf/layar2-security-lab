# Attack simulations (isolated lab only)

Each scenario shows the network **without** the defence, then **with** it. Run them in the lab only.

## 1. Unauthorised device on a desk port → port security

| | Action | Expected result |
|---|---|---|
| Without | Connect a third PC to the hub on Fa0/5 | It gets an address and full access |
| With | Same | `%PORT_SECURITY-2-PSECURE_VIOLATION`, Fa0/5 err-disabled (ticket 01) |

Evidence: `show port-security interface fa0/5`, `show interfaces status err-disabled`

## 2. Rogue DHCP server → DHCP snooping

Setup: ROGUE-DHCP (Server-PT) on Fa0/7 with its DHCP service on, handing out 192.168.66.0/24 and gateway 192.168.66.1.

| | Action | Expected result |
|---|---|---|
| Without | PC-B: `ipconfig /release`, `ipconfig /renew` (repeat) | Sometimes gets 192.168.66.x (whichever server answers first) |
| With | Same | Always 192.168.10.x; switch logs `DHCP_SNOOPING drop message on untrusted port ... DHCPOFFER` |

Evidence: `ipconfig /all`, `show ip dhcp snooping binding`, switch log

## 3. ARP spoofing → DAI

Setup: the ATTACKER sends ARP replies claiming 192.168.10.1 (on real hardware or CML, with a tool such as `arpspoof`, which isn't available in Packet Tracer; in Packet Tracer, set the attacker's static IP to 192.168.10.1 to create a conflicting ARP).

| | Action | Expected result |
|---|---|---|
| Without | Attacker announces 192.168.10.1 | PC-B's ARP table maps the gateway IP to the attacker's MAC (`arp -a`) |
| With | Same | `%SW_DAI-4-DHCP_SNOOPING_DENY ... Invalid ARPs ... on Fa0/9`; PC-B keeps the real gateway MAC |

Evidence: `arp -a` on PC-B, `show ip arp inspection statistics vlan 10`

## 4. Broadcast storm → storm control

Create a loop between two user ports with a cable (with BPDU guard off on those ports in the lab), or generate heavy broadcast traffic.

| | Expected result |
|---|---|
| With storm control | Broadcast on the port is capped at 20%; `trap` action sends an alert |

Evidence: `show storm-control broadcast`

## 5. Rogue IPv6 router → RA guard

Needs IOS on CML or real hardware (not supported on Packet Tracer 2960). A host sending RAs on a user port should be dropped and logged.
