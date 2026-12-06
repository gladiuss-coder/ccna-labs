# Lab 16 – Access Control Lists (Standard, Extended, Named)

**Topics:** Numbered & named ACLs, wildcard masks, ACL placement, implicit deny, VTY protection
**Tool:** Cisco Packet Tracer (two 2911 routers)

## Topology
```
 PC1 172.16.0.2 ┐                                   ┌ PC3 172.16.1.2
 PC2 172.16.0.3 ┴─SW─ G0/0 [ R1 ] G0/1 ── 23.0.0.0/30 ── G0/1 [ R2 ] G0/0 ─SW─┘
                     172.16.0.1   .1               .2      172.16.1.1
```

## Base configuration (OSPF so everything can ping)
**R1**
```
hostname R1
interface g0/0
 ip address 172.16.0.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 23.0.0.1 255.255.255.252
 no shutdown
 exit
router ospf 1
 router-id 1.1.1.1
 network 172.16.0.0 0.0.0.255 area 0
 network 23.0.0.0 0.0.0.3 area 0
 exit
```
**R2**
```
hostname R2
enable secret class123
interface g0/0
 ip address 172.16.1.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 23.0.0.2 255.255.255.252
 no shutdown
 exit
router ospf 1
 router-id 2.2.2.2
 network 172.16.1.0 0.0.0.255 area 0
 network 23.0.0.0 0.0.0.3 area 0
 exit
line vty 0 4
 password telnet123
 login
 exit
```
Check: every PC pings every PC, and PC1/PC2 can `telnet 23.0.0.2`.

> Do each part on its own: remove the previous part's ACL (`no ip access-group ...` on the interface) before starting the next one.

## Part A – Standard numbered ACL
**Goal:** PC1 must not reach the 172.16.1.0/24 LAN. Standard ACL → place it **close to the destination** (R2 G0/0 out).
```
R2(config)# access-list 10 deny host 172.16.0.2
R2(config)# access-list 10 permit any
R2(config)# interface g0/0
R2(config-if)# ip access-group 10 out
```
Test: PC1 → PC3 ❌ · PC2 → PC3 ✅. Then remove it: `no ip access-group 10 out` and `no access-list 10`.

## Part B – Standard named ACL
```
R2(config)# ip access-list standard BLOCK-PC1
R2(config-std-nacl)# 10 deny host 172.16.0.2
R2(config-std-nacl)# 20 permit any
R2(config-std-nacl)# exit
R2(config)# interface g0/0
R2(config-if)# ip access-group BLOCK-PC1 out
```
Edit it without retyping – allow PC1 again by deleting line 10:
```
R2(config)# ip access-list standard BLOCK-PC1
R2(config-std-nacl)# no 10
```

## Part C – Extended numbered ACL
**Goal:** PC1 can't Telnet to R2, everything else allowed. Extended ACL → place it **close to the source** (R1 G0/0 in).
```
R1(config)# access-list 110 deny tcp host 172.16.0.2 host 23.0.0.2 eq telnet
R1(config)# access-list 110 deny tcp host 172.16.0.2 host 172.16.1.1 eq telnet
R1(config)# access-list 110 permit ip any any
R1(config)# interface g0/0
R1(config-if)# ip access-group 110 in
```
Test: PC1 `telnet 23.0.0.2` ❌, PC1 ping 23.0.0.2 ✅, PC2 telnet ✅.

## Part D – Extended named ACL (web only to a server)
Add a Server-PT 172.16.1.10 on R2's LAN with HTTP on. Allow PC2 only HTTP/HTTPS to it, block PC2 ping to it:
```
R1(config)# ip access-list extended PC2-WEB-ONLY
R1(config-ext-nacl)# 10 permit tcp host 172.16.0.3 host 172.16.1.10 eq 80
R1(config-ext-nacl)# 20 permit tcp host 172.16.0.3 host 172.16.1.10 eq 443
R1(config-ext-nacl)# 30 deny ip host 172.16.0.3 host 172.16.1.10
R1(config-ext-nacl)# 40 permit ip any any
R1(config-ext-nacl)# exit
R1(config)# interface g0/0
R1(config-if)# no ip access-group 110 in
R1(config-if)# ip access-group PC2-WEB-ONLY in
```
Test from PC2: web browser `http://172.16.1.10` ✅, ping 172.16.1.10 ❌.

## Part E – Protect VTY lines (only the admin PC may Telnet/SSH)
```
R2(config)# access-list 5 permit host 172.16.0.3
R2(config)# line vty 0 4
R2(config-line)# access-class 5 in
```

## Verification
```
show access-lists              (watch the match counters)
show ip access-lists
show ip interface g0/0         (which ACL is applied, and direction)
show running-config | section access
```

## Rules to remember
- Top-down, first match wins, **implicit deny any** at the end.
- One ACL per interface, per direction, per protocol.
- Standard: 1–99, 1300–1999 · Extended: 100–199, 2000–2699.

## Files
- `lab16.pkt`, `screenshots/`
