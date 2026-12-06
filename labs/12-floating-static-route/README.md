# Lab 12 – Floating Static Route (Backup Path)

**Topics:** Administrative distance, OSPF primary path, static backup with AD 200, failover
**Tool:** Cisco Packet Tracer (three 2911 routers)

## Topology
```
   LAN1 10.1.1.0/24                      LAN2 10.2.2.0/24
        |G0/0                                 |G0/0
     [ R1 ] G0/1 ──── 192.168.12.0/24 ──── G0/1 [ R2 ]
      G0/2 \           (primary: OSPF)         / G0/2
            \                                 /
   192.168.13.0/24                    192.168.23.0/24
              \                             /
            G0/1 [ R3 ] G0/2 ──────────────'
                 (backup path: static only)
```

## Addressing
| Device | Interface | IP |
|---|---|---|
| R1 | G0/0 | 10.1.1.1/24 |
| R1 | G0/1 | 192.168.12.1/24 |
| R1 | G0/2 | 192.168.13.1/24 |
| R2 | G0/0 | 10.2.2.1/24 |
| R2 | G0/1 | 192.168.12.2/24 |
| R2 | G0/2 | 192.168.23.2/24 |
| R3 | G0/1 | 192.168.13.3/24 |
| R3 | G0/2 | 192.168.23.3/24 |
| PC1 | NIC | 10.1.1.10/24 GW 10.1.1.1 |
| PC2 | NIC | 10.2.2.10/24 GW 10.2.2.1 |

## R1
```
hostname R1
interface g0/0
 ip address 10.1.1.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 192.168.12.1 255.255.255.0
 no shutdown
interface g0/2
 ip address 192.168.13.1 255.255.255.0
 no shutdown
 exit
router ospf 1
 router-id 1.1.1.1
 network 10.1.1.0 0.0.0.255 area 0
 network 192.168.12.0 0.0.0.255 area 0
 exit
! backup – AD 200 is worse than OSPF (110)
ip route 10.2.2.0 255.255.255.0 192.168.13.3 200
```

## R2
```
hostname R2
interface g0/0
 ip address 10.2.2.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 192.168.12.2 255.255.255.0
 no shutdown
interface g0/2
 ip address 192.168.23.2 255.255.255.0
 no shutdown
 exit
router ospf 1
 router-id 2.2.2.2
 network 10.2.2.0 0.0.0.255 area 0
 network 192.168.12.0 0.0.0.255 area 0
 exit
ip route 10.1.1.0 255.255.255.0 192.168.23.3 200
```

## R3 (transit router, static only)
```
hostname R3
interface g0/1
 ip address 192.168.13.3 255.255.255.0
 no shutdown
interface g0/2
 ip address 192.168.23.3 255.255.255.0
 no shutdown
 exit
ip route 10.1.1.0 255.255.255.0 192.168.13.1
ip route 10.2.2.0 255.255.255.0 192.168.23.2
```

## Test
1. `show ip route 10.2.2.0` on R1 → learned via **O** [110/2] through 192.168.12.2. The static route is **not** in the table.
2. `tracert 10.2.2.10` from PC1 → path R1 → R2.
3. Shut the primary link: on R1 `interface g0/1` → `shutdown`.
4. `show ip route` on R1 → now **S 10.2.2.0 [200/0] via 192.168.13.3**.
5. `tracert` again → path R1 → R3 → R2. Ping still works ✅
6. `no shutdown` → OSPF returns and the static route "floats" away again.

## Files
- `lab12.pkt`, `screenshots/`
