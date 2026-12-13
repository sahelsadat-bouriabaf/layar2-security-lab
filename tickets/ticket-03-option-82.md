# Ticket 03 - Uplink is trusted, but clients still get no address

| Field | Value |
|---|---|
| Reported by | All users |
| Symptom | "Still 169.254.x.x", even after the uplink was trusted |
| Priority | High |
| Root cause | SW1 inserts DHCP option 82; R1 (an IOS DHCP server, not a relay) drops requests with option 82 and no relay address |
| Status | Resolved and verified |

## 1. Confirm the switch is not dropping anything

```
SW1# show ip dhcp snooping
Switch DHCP snooping is enabled
DHCP snooping is configured on following VLANs:
10
Insertion of option 82 is enabled
...
GigabitEthernet0/1         yes        no              unlimited
```

The uplink is trusted and there are no "drop message" logs. The DISCOVER leaves SW1, so the problem is further upstream.

## 2. Look at the DHCP server

```
R1# show ip dhcp binding
(no bindings)

R1# debug ip dhcp server packet
DHCPD: inconsistent relay information.
DHCPD: relay information option exists, but giaddr is zero.
R1# undebug all
```

Note the line **"Insertion of option 82 is enabled"**. By default, a snooping switch adds option 82 (relay agent information) to client requests. When a device adds option 82, the DHCP server expects it to be a relay, with a relay address (giaddr) set. A switch isn't a relay, so giaddr is 0.0.0.0. The Cisco IOS DHCP server treats this as inconsistent and **silently drops the request**.

## 3. Fix (two possible options)

**Option A: stop inserting option 82 on the switch** (chosen, because it changes only the device where the problem was introduced):

```
SW1# configure terminal
SW1(config)# no ip dhcp snooping information option
SW1(config)# end
```

**Option B: make the router accept it:**

```
R1(config)# ip dhcp relay information trust-all
```

## 4. Verify

```
SW1# show ip dhcp snooping | include option 82
Insertion of option 82 is disabled

C:\PC-B> ipconfig /renew
   IPv4 Address. . . : 192.168.10.101

R1# show ip dhcp binding
192.168.10.101   0100.500f.1122.01   ...   Automatic
```

## Lesson

When troubleshooting DHCP, check **both** ends. The switch can be correct and the server can still reject the request. This option 82 behaviour comes up all the time when DHCP snooping is enabled in front of a router acting as DHCP server.
