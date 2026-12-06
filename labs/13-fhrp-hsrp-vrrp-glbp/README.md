# Lab 13 – First Hop Redundancy (HSRP, VRRP, GLBP)

**Topics:** Virtual gateway IP, priority, preemption, active/standby, failover
**Tool:** Cisco Packet Tracer for HSRP. VRRP and GLBP may not be available in Packet Tracer – use GNS3, EVE-NG or Cisco CML for Parts B & C.

## Topology
```
                    [ ISP / R3 ]  (optional upstream, Lo0 8.8.8.8)
                     /        \
                G0/1/          \G0/1
                [ R1 ]        [ R2 ]
                G0/0 \        / G0/0
                      [ SW1 ]
                     /       \
                   PC1       PC2
     LAN 192.168.1.0/24 – Virtual gateway 192.168.1.254
```
| Device | Interface | IP |
|---|---|---|
| R1 | G0/0 | 192.168.1.1/24 |
| R2 | G0/0 | 192.168.1.2/24 |
| Virtual GW | — | 192.168.1.254 |
| PC1 / PC2 | NIC | 192.168.1.10 / .11, **GW 192.168.1.254** |

## Part A – HSRP
**R1 (Active)**
```
interface g0/0
 ip address 192.168.1.1 255.255.255.0
 standby version 2
 standby 1 ip 192.168.1.254
 standby 1 priority 150
 standby 1 preempt
 no shutdown
```
**R2 (Standby)**
```
interface g0/0
 ip address 192.168.1.2 255.255.255.0
 standby version 2
 standby 1 ip 192.168.1.254
 standby 1 priority 130
 standby 1 preempt
 no shutdown
```
Verify: `show standby brief` → R1 **Active**, R2 **Standby**.

**Failover test:** `ping -t 192.168.1.254` from PC1, then `shutdown` R1 G0/0 → R2 becomes Active after a few lost replies. `no shutdown` → R1 takes over again because of `preempt`.

## Part B – VRRP (replace the standby commands)
```
R1:  interface g0/0
      vrrp 1 ip 192.168.1.254
      vrrp 1 priority 150
R2:  interface g0/0
      vrrp 1 ip 192.168.1.254
      vrrp 1 priority 130
```
VRRP preempts by default. Verify: `show vrrp brief` → R1 **Master**.

## Part C – GLBP (load balancing)
```
R1:  interface g0/0
      glbp 1 ip 192.168.1.254
      glbp 1 priority 150
      glbp 1 preempt
      glbp 1 load-balancing round-robin
R2:  interface g0/0
      glbp 1 ip 192.168.1.254
      glbp 1 priority 130
      glbp 1 load-balancing round-robin
```
Verify: `show glbp brief` → R1 is **AVG**, both routers are **AVF**s. Run `arp -a` on PC1 and PC2 – they receive different virtual MACs for 192.168.1.254.

## Comparison
| | HSRP | VRRP | GLBP |
|---|---|---|---|
| Standard | Cisco | IEEE/IETF | Cisco |
| Roles | Active / Standby | Master / Backup | AVG / AVF |
| Load balancing | No (per group) | No (per group) | Yes |
| Preempt default | Off | On | Off |

## Files
- `lab13.pkt` (HSRP), `lab13-gns3/` (VRRP/GLBP if used), `screenshots/`
