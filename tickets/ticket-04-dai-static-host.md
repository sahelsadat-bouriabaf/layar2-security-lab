# Ticket 04 - Printer unreachable after Dynamic ARP Inspection was enabled

| Field | Value |
|---|---|
| Reported by | Office users |
| Symptom | "Nobody can print since the security update; the PCs themselves work fine" |
| Priority | Medium |
| Root cause | The printer uses a static IP, so it has no DHCP snooping binding and DAI drops its ARP replies |
| Status | Resolved and verified |

## 1. Confirm the symptom

```
C:\PC-B> ping 192.168.10.50
Request timed out.
C:\PC-B> ping 192.168.10.1
Reply from 192.168.10.1   (gateway works)
```

Only the printer is affected.

## 2. Check the switch logs

```
%SW_DAI-4-DHCP_SNOOPING_DENY: 1 Invalid ARPs (Res) on Fa0/15, vlan 10.([0011.2233.4450/192.168.10.50/0050.0f11.2201/192.168.10.101])
```

DAI drops the printer's ARP **reply** on Fa0/15.

## 3. Check the binding table

```
SW1# show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
0050.0f11.2201      192.168.10.101   86400       dhcp-snooping  10    FastEthernet0/10
...
(no entry for 192.168.10.50)
```

DAI checks every ARP on untrusted ports against the **DHCP snooping binding table**. The printer was configured with a static IP and never used DHCP, so it has no binding. Its ARP messages look like spoofing and are dropped.

## 4. Fix: an ARP ACL exception for static hosts

```
SW1# configure terminal
SW1(config)# arp access-list STATIC-HOSTS
SW1(config-arp-nacl)# permit ip host 192.168.10.50 mac host 0011.2233.4450
SW1(config-arp-nacl)# exit
SW1(config)# ip arp inspection filter STATIC-HOSTS vlan 10
SW1(config)# end
```

I chose this over trusting Fa0/15. Trusting the port would accept **any** ARP from it. The ACL accepts only this exact IP + MAC pair.

## 5. Verify

```
C:\PC-B> ping 192.168.10.50
Reply from 192.168.10.50: bytes=32 time=1ms

SW1# show ip arp inspection statistics vlan 10
 Vlan      Forwarded        Dropped     DHCP Drops      ACL Drops
   10             61              9              9              0
 Vlan   DHCP Permits    ACL Permits
   10             48              4
```

"ACL Permits" increases: the printer's ARPs are now allowed by the ARP ACL.

## Lesson

DAI depends on DHCP snooping. Every device with a **static IP** (printers, servers, cameras) needs an ARP ACL entry, or it disappears from the network the moment DAI is enabled. Before enabling DAI, make a list of static hosts.
