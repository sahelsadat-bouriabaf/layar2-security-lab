# Fault injection: break the lab to practise

Start from the working lab each time. Apply **one** fault and solve it without reading the ticket report.

| Ticket | How to create it | Expected symptom |
|---|---|---|
| 01 | `configs/broken/ticket-01-extra-device.md` (plug a 3rd device into the hub) | Fa0/5 err-disabled, PC-A1 and PC-A2 offline |
| 02 | `configs/broken/ticket-02-SW1-uplink-untrusted.txt` | All clients 169.254.x.x |
| 03 | `configs/broken/ticket-03-SW1-option82-on.txt` | Clients 169.254.x.x, uplink still trusted |
| 04 | `configs/broken/ticket-04-SW1-no-arp-acl.txt` | Printer unreachable, PCs fine |
| 05 | `configs/broken/ticket-05-SW1-no-vlan.txt` + connect ROGUE-DHCP | Clients get 192.168.66.x |

## Extra challenges (write your own ticket report)

- Change Fa0/5 to `violation restrict` and repeat ticket 01. What's different for PC-A1 and PC-A2? What does the counter show?
- Set `ip dhcp snooping limit rate 1` on Fa0/10 and renew PC-B several times quickly. What happens to the port?
- Move the printer to Fa0/16. Does the ARP ACL still allow it? Why?
- Enable DAI **before** DHCP snooping has built any bindings. What happens to every DHCP client?

Save your answers as `tickets/ticket-06-<name>.md` in the same format.
