# Ticket 01 - Desk 5 network port is dead

| Field | Value |
|---|---|
| Reported by | Users of PC-A1 and PC-A2 (desk 5) |
| Symptom | "Both our PCs lost the network right after a visitor plugged a laptop into our hub" |
| Priority | Medium |
| Root cause | Port security violation on Fa0/5 (third MAC, max 2) → port err-disabled |
| Status | Resolved and verified |

## 1. Check the port status

```
SW1# show interfaces status err-disabled
Port      Name                 Status       Reason
Fa0/5     Desk 5 - PC-A1 + PC  err-disabled psecure-violation
```

The switch log explains it:

```
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 00de.adbe.ef01 on port FastEthernet0/5.
%PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/5, putting Fa0/5 in err-disable state
```

## 2. Check the port security details

```
SW1# show port-security interface fa0/5
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
Maximum MAC Addresses      : 2
Total MAC Addresses        : 2
Sticky MAC Addresses       : 2
Last Source Address:Vlan   : 00de.adbe.ef01:10
Security Violation Count   : 1
```

The port allows 2 MAC addresses, learned with sticky (PC-A1 and PC-A2). A third MAC (00de.adbe.ef01, the visitor's laptop) appeared, and with violation mode **shutdown** the whole port was disabled. That's why both legitimate PCs lost the network too.

## 3. Fix

First remove the cause: the visitor's laptop is unplugged from the hub. Then bounce the port:

```
SW1# configure terminal
SW1(config)# interface fa0/5
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
SW1(config-if)# end
```

If the laptop were still connected, the port would go err-disabled again on its first frame.

## 4. Verify

```
SW1# show port-security interface fa0/5
Port Status                : Secure-up
Security Violation Count   : 1

C:\PC-A1> ping 192.168.10.1  -> replies
```

## Possible improvements (discussed with the team)

| Option | Effect |
|---|---|
| `switchport port-security violation restrict` | Drops and logs the unknown MAC, but keeps the port up for the allowed PCs |
| `errdisable recovery cause psecure-violation` + `interval 300` | Port comes back automatically after 5 minutes |
| Remove the hub, give each PC its own port | Cleaner design |

## Lesson

`shutdown` is the most secure violation mode but also the most disruptive. Recovering an err-disabled port is always: **remove the cause → `shutdown` → `no shutdown` → verify**.
