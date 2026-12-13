# End device settings

| Device | Port on SW1 | IP settings | Notes |
|---|---|---|---|
| PC-A1 | Fa0/5 (through a hub) | DHCP | Allowed device 1 (sticky MAC) |
| PC-A2 | Fa0/5 (through the same hub) | DHCP | Allowed device 2 (sticky MAC) |
| PC-B | Fa0/10 | DHCP | Normal user |
| PRINTER | Fa0/15 | Static 192.168.10.50 / 24, gateway 192.168.10.1 | MAC must match the ARP ACL (set it, or update the ACL with the real MAC) |
| ROGUE-DHCP | Fa0/7 | Static 192.168.66.1 / 24 | Server-PT, DHCP service ON, pool 192.168.66.0/24, gateway 192.168.66.1 |
| ATTACKER | Fa0/9 | DHCP | Used for the port security and ARP spoofing scenarios |
| Extra laptop | Fa0/5 (hub) | DHCP | The "third device" that triggers the port security violation |

To find a device's MAC in Packet Tracer: device > Config > the interface, or `ipconfig /all` on the PC.
