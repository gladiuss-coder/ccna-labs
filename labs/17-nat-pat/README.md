# Lab 17 – NAT: Static, Dynamic & PAT (Overload)

**Topics:** Inside/outside, inside local/global, NAT pool, PAT, default route to ISP
**Tool:** Cisco Packet Tracer (two 2911 routers, Server-PT)

## Topology
```
 PC1 172.16.0.10 ┐                                                    Web server
 PC2 172.16.0.11 ┼─SW─ G0/0 [ COMPANY ] G0/1 ── 1.1.1.0/29 ── G0/1 [ ISP ] G0/0 ── 8.8.8.8
 Srv 172.16.0.100┘      172.16.0.1   inside   .2   outside   .1      8.8.8.1
```
Public block from the ISP: **1.1.1.0/29** → usable 1.1.1.1–1.1.1.6 (ISP .1, COMPANY .2, free .3–.6).

## Base configuration
**ISP** (knows nothing about 172.16.0.0 – just like the real Internet)
```
hostname ISP
interface g0/0
 ip address 8.8.8.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 1.1.1.1 255.255.255.248
 no shutdown
 exit
```
**COMPANY**
```
hostname COMPANY
interface g0/0
 ip address 172.16.0.1 255.255.255.0
 ip nat inside
 no shutdown
interface g0/1
 ip address 1.1.1.2 255.255.255.248
 ip nat outside
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 1.1.1.1
```
Before NAT: PC1 → 8.8.8.8 fails (ISP has no route back to 172.16.0.0) ❌.

## Part A – Static NAT (publish the internal server)
```
COMPANY(config)# ip nat inside source static 172.16.0.100 1.1.1.3
```
Test: from the 8.8.8.8 server, ping / browse **1.1.1.3** → reaches 172.16.0.100 ✅.

## Part B – Dynamic NAT with a pool
```
COMPANY(config)# access-list 1 permit 172.16.0.0 0.0.0.255
COMPANY(config)# ip nat pool PUBLIC 1.1.1.4 1.1.1.6 netmask 255.255.255.248
COMPANY(config)# ip nat inside source list 1 pool PUBLIC
```
Test: PC1 and PC2 ping 8.8.8.8 ✅ → each gets its own public address. Only 3 inside hosts can go out at once.

## Part C – PAT / Overload (everyone shares the interface IP)
Remove Part B first:
```
COMPANY(config)# no ip nat inside source list 1 pool PUBLIC
COMPANY(config)# no ip nat pool PUBLIC
COMPANY(config)# ip nat inside source list 1 interface g0/1 overload
```
Test: all PCs ping / browse 8.8.8.8 ✅ – translations share 1.1.1.2 with different port numbers.
> Variation: `ip nat inside source list 1 pool PUBLIC overload` = PAT using a pool.

## Verification
```
show ip nat translations
show ip nat statistics
clear ip nat translation *
debug ip nat        (turn off with: undebug all)
```

| Term | Example |
|---|---|
| Inside local | 172.16.0.10 |
| Inside global | 1.1.1.2:1025 |
| Outside global | 8.8.8.8 |

## Files
- `lab17.pkt`, `screenshots/`
