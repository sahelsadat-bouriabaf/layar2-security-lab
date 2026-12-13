# Ticket 05 - Users receive strange 192.168.66.x addresses

| Field | Value |
|---|---|
| Reported by | User of PC-B |
| Symptom | "My PC has address 192.168.66.23 and no internet" |
| Priority | High (possible attack) |
| Root cause | A rogue DHCP server is active, and DHCP snooping is enabled globally but not on VLAN 10 |
| Status | Resolved, rogue device removed |

## 1. Check the client

```
C:\PC-B> ipconfig /all
   IPv4 Address. . . : 192.168.66.23
   Default Gateway . : 192.168.66.1
   DHCP Server . . . : 192.168.66.1
```

Our scope is 192.168.10.0/24 with gateway 192.168.10.1. The address came from an **unknown DHCP server**, 192.168.66.1, which also made itself the gateway. All of PC-B's traffic would flow through that device: a man-in-the-middle setup.

## 2. Is DHCP snooping active?

```
SW1# show running-config | include dhcp snooping
ip dhcp snooping

SW1# show ip dhcp snooping
Switch DHCP snooping is enabled
DHCP snooping is configured on following VLANs:
none
```

Snooping is switched on globally, but **no VLAN is protected**. Without a VLAN, nothing is inspected, and the rogue server's OFFERs are forwarded like normal traffic.

## 3. Find the rogue server

```
SW1# show mac address-table address 00ba.d0ff.e700
Vlan    Mac Address       Type        Ports
  10    00ba.d0ff.e700    DYNAMIC     Fa0/7
```

The DHCP server MAC from the client's capture is on **Fa0/7**.

## 4. Fix

```
SW1# configure terminal
SW1(config)# ip dhcp snooping vlan 10
SW1(config)# interface fa0/7
SW1(config-if)# shutdown
SW1(config-if)# description DISABLED - rogue DHCP server found, see ticket 05
SW1(config-if)# end
```

The rogue device was removed and reported to security. The port stays shut down until the investigation is closed.

## 5. Verify

```
SW1# show ip dhcp snooping
DHCP snooping is configured on following VLANs:
10

C:\PC-B> ipconfig /release
C:\PC-B> ipconfig /renew
   IPv4 Address. . . : 192.168.10.101
   Default Gateway . : 192.168.10.1
```

Test with the rogue server reconnected (port re-enabled briefly in the lab):

```
%DHCP_SNOOPING-5-DHCP_SNOOPING_UNTRUSTED_PORT: DHCP_SNOOPING drop message on untrusted port, message type: DHCPOFFER, MAC sa: 00ba.d0ff.e700
```

## Lesson

`ip dhcp snooping` on its own does nothing. **`ip dhcp snooping vlan <id>`** is what turns protection on. Always confirm with `show ip dhcp snooping` that the VLAN is listed. A client with an unexpected subnet and gateway is a classic sign of a rogue DHCP server.
