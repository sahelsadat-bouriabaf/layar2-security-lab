# Ticket 02 - Nobody gets an IP address after DHCP snooping was enabled

| Field | Value |
|---|---|
| Reported by | All users |
| Symptom | "PCs show 169.254.x.x since this morning's security change" |
| Priority | High |
| Root cause | The uplink to the real DHCP server (Gi0/1) is not trusted |
| Status | Resolved and verified |

## 1. Check the client

```
C:\PC-B> ipconfig /renew
   IPv4 Address. . . : 169.254.77.12
```

APIPA: no DHCP reply arrived.

## 2. Check the switch logs

```
%DHCP_SNOOPING-5-DHCP_SNOOPING_UNTRUSTED_PORT: DHCP_SNOOPING drop message on untrusted port, message type: DHCPOFFER, MAC sa: 0060.47a1.1001
```

The dropped OFFER comes from MAC 0060.47a1.1001, which is **R1, the real DHCP server**.

## 3. Check the trust settings

```
SW1# show ip dhcp snooping
Switch DHCP snooping is enabled
DHCP snooping is configured on following VLANs:
10
Insertion of option 82 is disabled
Interface                  Trusted    Allow option    Rate limit (pps)
-----------------------    -------    ------------    ----------------
FastEthernet0/1            no         no              10
...
GigabitEthernet0/1         no         no              unlimited
```

With snooping enabled, **every port is untrusted by default**, including the uplink. Server messages (OFFER, ACK) on untrusted ports are dropped, so the real server's replies never reach the users.

## 4. Fix

```
SW1# configure terminal
SW1(config)# interface gi0/1
SW1(config-if)# ip dhcp snooping trust
SW1(config-if)# end
```

## 5. Verify

```
C:\PC-B> ipconfig /renew
   IPv4 Address. . . : 192.168.10.101
   Default Gateway . : 192.168.10.1

SW1# show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
0050.0f11.2201      192.168.10.101   86400       dhcp-snooping  10    FastEthernet0/10
```

## Lesson

Enabling DHCP snooping is two steps: switch it on, **then trust the path to the real server**. Skip the second step and the switch blocks the good server along with the rogue ones.
