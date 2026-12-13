# Layer 2 security concepts

Most attacks inside a LAN start at the **access layer**: someone plugs a device into a wall socket. The edge firewall never sees this traffic, so protection has to live on the access switch ports.

## Port security

Limits which and how many MAC addresses may use a port.

- Works only on ports in a fixed mode (`switchport mode access`), not dynamic ports.
- Default: maximum **1** MAC, violation mode **shutdown**.
- **Sticky** learning: the switch learns the first MACs dynamically and writes them into the running-config.

| Violation mode | Drops traffic | Logs / SNMP | Increments counter | Shuts port |
|---|---|---|---|---|
| protect | Yes | No | No | No |
| restrict | Yes | Yes | Yes | No |
| shutdown (default) | Yes | Yes | Yes | Yes (err-disabled) |

Recovery from err-disabled: remove the cause, then `shutdown` → `no shutdown`, or configure `errdisable recovery`.

## DHCP snooping

Stops **rogue DHCP servers** (an attacker handing out their own IP as the gateway).

- Ports are **untrusted** by default. DHCP **server** messages (OFFER, ACK) arriving on untrusted ports are dropped.
- Only ports towards the real DHCP server are **trusted** (usually the uplink).
- Rate limiting on user ports stops DHCP starvation (exhausting the pool).
- Builds the **binding table**: MAC, IP, lease, VLAN, port. DAI uses it.
- Must be enabled **globally and per VLAN** (ticket 05).
- Option 82: by default the switch inserts relay information. An IOS router acting directly as the DHCP server drops such requests (ticket 03).

## Dynamic ARP Inspection (DAI)

Stops **ARP spoofing/poisoning**: an attacker claims to be the gateway's IP with their own MAC so traffic flows through them (man-in-the-middle).

- Checks ARP messages on **untrusted** ports against the DHCP snooping binding table and drops mismatches.
- Needs DHCP snooping. Hosts with **static IPs** need an ARP ACL (ticket 04).
- Trust the uplink (the router's ARPs have no binding).
- Optional `ip arp inspection validate src-mac dst-mac ip` adds header consistency checks.

## Storm control

Limits broadcast, multicast or unknown-unicast traffic on a port to a percentage of bandwidth (or pps/bps). It protects the network from storms caused by loops or faulty NICs. The action is drop (default), `trap` (SNMP alert) or `shutdown`.

## RA guard (IPv6)

IPv6 hosts trust **Router Advertisements** to learn their gateway. A rogue RA can make hosts use an attacker as their gateway. RA guard with `device-role host` drops RAs arriving on host-facing ports.

## Attack and defence summary

| Attack | Defence |
|---|---|
| MAC flooding, unauthorised devices | Port security |
| Rogue DHCP server, DHCP starvation | DHCP snooping (+ rate limit) |
| ARP spoofing / man-in-the-middle | Dynamic ARP Inspection |
| Broadcast storms | Storm control |
| Rogue IPv6 router | RA guard |
| Rogue switch / STP manipulation | BPDU guard, root guard |
