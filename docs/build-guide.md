# Build guide

Estimated time: 60 minutes.

## 1. Devices (Cisco Packet Tracer)

| Device | Model |
|---|---|
| R1 | 2911 router |
| SW1 | 2960-24TT switch |
| HUB | Hub-PT (on Fa0/5, to put two PCs on one port) |
| PC-A1, PC-A2, PC-B, ATTACKER, extra laptop | PC-PT / Laptop-PT |
| PRINTER | Printer-PT |
| ROGUE-DHCP | Server-PT |

## 2. Cabling

| From | To |
|---|---|
| R1 G0/0 | SW1 Gi0/1 |
| HUB | SW1 Fa0/5 |
| PC-A1, PC-A2 | HUB |
| ROGUE-DHCP | SW1 Fa0/7 |
| ATTACKER | SW1 Fa0/9 |
| PC-B | SW1 Fa0/10 |
| PRINTER | SW1 Fa0/15 |

## 3. Configure

1. R1: `configs/R1.txt`
2. SW1: `configs/SW1-working.txt`. Commands that Packet Tracer rejects (e.g. RA guard) should be noted in the test results, not hidden.
3. End devices: `configs/end-devices.md`. Update the ARP ACL with the printer's real MAC.
4. Leave ROGUE-DHCP **powered off / disconnected** until the attack test.

## 4. Test plan

| # | Test | Expected result | Screenshot |
|---|---|---|---|
| 1 | PC-A1, PC-A2, PC-B `ipconfig /renew` | 192.168.10.100+ addresses | `01-dhcp-ok.png` |
| 2 | `show port-security interface fa0/5` | Secure-up, 2 sticky MACs | `02-port-security.png` |
| 3 | Connect the extra laptop to the hub and ping | Fa0/5 err-disabled | `03-violation.png` |
| 4 | Recover Fa0/5 (`shutdown` / `no shutdown`) | Secure-up again | `04-recovered.png` |
| 5 | Connect ROGUE-DHCP, renew PC-B several times | Always 192.168.10.x, drop logs on Fa0/7 | `05-rogue-dropped.png` |
| 6 | `show ip dhcp snooping binding` | All DHCP clients listed | `06-bindings.png` |
| 7 | PC-B `ping 192.168.10.50` (printer) | Replies (ARP ACL works) | `07-printer-ok.png` |
| 8 | `show ip arp inspection statistics vlan 10` | Forwarded, ACL permits | `08-dai-stats.png` |
| 9 | `show storm-control broadcast` | 20% on Fa0/1-24 | `09-storm-control.png` |

Save screenshots in `/screenshots`. Mark in the README which tests ran in Packet Tracer and which needed CML.

## 5. Then break it

Follow [fault-injection.md](fault-injection.md).
