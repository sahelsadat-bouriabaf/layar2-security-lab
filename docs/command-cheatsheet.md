# Layer 2 security command cheat sheet (Cisco IOS)

## Port security

| Command | Purpose |
|---|---|
| `switchport mode access` | Required before port security |
| `switchport port-security` | Enable (default max 1, shutdown) |
| `switchport port-security maximum 2` | Allow 2 MACs |
| `switchport port-security mac-address sticky` | Learn MACs into the running-config |
| `switchport port-security mac-address 0011.2233.4401` | Add a static secure MAC |
| `switchport port-security violation protect / restrict / shutdown` | Violation mode |
| `errdisable recovery cause psecure-violation` | Automatic recovery |
| `errdisable recovery interval 300` | Recovery after 300 s |

## DHCP snooping

| Command | Purpose |
|---|---|
| `ip dhcp snooping` | Enable globally |
| `ip dhcp snooping vlan 10` | Enable on VLAN 10 (required!) |
| `ip dhcp snooping trust` | (interface) trust the uplink |
| `ip dhcp snooping limit rate 10` | (interface) max 10 DHCP packets/s |
| `no ip dhcp snooping information option` | Stop inserting option 82 |

## Dynamic ARP Inspection

| Command | Purpose |
|---|---|
| `ip arp inspection vlan 10` | Enable on VLAN 10 |
| `ip arp inspection trust` | (interface) trust the uplink |
| `arp access-list STATIC-HOSTS` | ARP ACL for static hosts |
| `permit ip host 192.168.10.50 mac host 0011.2233.4450` | Allow one IP/MAC pair |
| `ip arp inspection filter STATIC-HOSTS vlan 10` | Apply the ARP ACL |
| `ip arp inspection validate src-mac dst-mac ip` | Extra header checks |

## Storm control and RA guard

| Command | Purpose |
|---|---|
| `storm-control broadcast level 20.00` | Cap broadcast at 20% |
| `storm-control action trap` / `shutdown` | Action when exceeded |
| `ipv6 nd raguard policy HOSTS` + `device-role host` | RA guard policy |
| `ipv6 nd raguard attach-policy HOSTS` | (interface) apply it |

## Verification

| Command | Shows |
|---|---|
| `show port-security` | Summary of all secure ports |
| `show port-security interface fa0/5` | Status, MACs, violations |
| `show port-security address` | Secure MAC table |
| `show interfaces status err-disabled` | Ports disabled and the reason |
| `show ip dhcp snooping` | VLANs, trusted ports, rate limits, option 82 |
| `show ip dhcp snooping binding` | MAC/IP/VLAN/port bindings |
| `show ip arp inspection` | DAI status per VLAN |
| `show ip arp inspection statistics vlan 10` | Forwarded, dropped, ACL permits |
| `show storm-control broadcast` | Storm control levels |
| `show logging` | Security logs |
| `show mac address-table address <mac>` | Find the port of a device |
