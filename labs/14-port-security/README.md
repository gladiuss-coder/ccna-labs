# Lab 14 – Switch Port Security

**Topics:** MAC flooding defense, static & sticky MACs, maximum MACs, violation modes, err-disabled recovery
**Tool:** Cisco Packet Tracer (2960 switch)

## Topology
```
 PC1 ── Fa0/1 ┐
 PC2 ── Fa0/2 ├─[ SW1 ]
 PC3 ── Fa0/3 ┘
 Attacker laptop (used to replace a PC during tests)
```
All devices in 192.168.1.0/24 (PC1 .1, PC2 .2, PC3 .3, Attacker .100).

## Configuration – SW1
```
enable
configure terminal
hostname SW1

! Fa0/1 – static MAC, default violation = shutdown
interface fa0/1
 switchport mode access
 switchport port-security
 switchport port-security mac-address <PC1-MAC>
 exit

! Fa0/2 – learn automatically (sticky), 1 MAC, restrict
interface fa0/2
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 exit

! Fa0/3 – 2 MACs allowed, protect
interface fa0/3
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address <PC3-MAC>
 switchport port-security violation protect
 exit

! Shut every unused port – best practice
interface range fa0/4-24
 shutdown
 exit
end
```
> Get each PC's MAC from Desktop → Command Prompt → `ipconfig /all`. Port security only works on **access** (or trunk) ports, not dynamic ones – that is why `switchport mode access` comes first.

## Tests
| Test | Action | Expected result |
|---|---|---|
| 1 | Ping between all PCs | Works; `show port-security address` lists the MACs (Fa0/2 learned as sticky) |
| 2 | Replace PC1 with the Attacker on Fa0/1, ping | Fa0/1 → **err-disabled**, link light goes red |
| 3 | Replace PC2 with the Attacker on Fa0/2, ping | Traffic dropped, **violation counter increases**, port stays up |
| 4 | Add the Attacker as a 3rd device on Fa0/3 (through a hub) | Traffic silently dropped, counter **does not** increase |

## Recover the err-disabled port
```
interface fa0/1
 shutdown
 no shutdown
```
Optional automatic recovery:
```
errdisable recovery cause psecure-violation
errdisable recovery interval 60
```

## Verification
```
show port-security
show port-security interface fa0/1
show port-security address
show interfaces status err-disabled
show running-config | include sticky
```

## Files
- `lab14.pkt`, `screenshots/`
