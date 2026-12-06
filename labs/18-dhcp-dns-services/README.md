# Lab 18 – Router as DHCP Server, DHCP Relay & DNS

**Topics:** DHCP pool, excluded addresses, DORA, `ip helper-address`, DNS server & local host names
**Tool:** Cisco Packet Tracer (two 2911 routers, Server-PT for DNS)

## Topology
```
 LAN-A 192.168.1.0/24                                  LAN-B 192.168.2.0/24
 PC1, PC2, DNS-Srv(.2) ─SW─ G0/0 [ R1 ] G0/1 ── 10.0.0.0/30 ── G0/1 [ R2 ] G0/0 ─SW─ PC3, PC4
                            .1   (DHCP server)    .1        .2         .1 (relay)
```

## Part A – DHCP server on R1 (for LAN-A)
```
hostname R1
interface g0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
 exit
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp pool LAN-A
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 192.168.1.2
 domain-name ccnalab.local
 lease 7
 exit
```
Set PC1/PC2 to DHCP → they get 192.168.1.11+ ✅.

## Part B – DHCP relay for LAN-B
R1 also serves LAN-B. Add a second pool on R1 and routing between the routers:
```
R1(config)# ip dhcp excluded-address 192.168.2.1 192.168.2.10
R1(config)# ip dhcp pool LAN-B
R1(dhcp-config)#  network 192.168.2.0 255.255.255.0
R1(dhcp-config)#  default-router 192.168.2.1
R1(dhcp-config)#  dns-server 192.168.1.2
R1(dhcp-config)#  exit
R1(config)# ip route 192.168.2.0 255.255.255.0 10.0.0.2
```
**R2**
```
hostname R2
interface g0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
interface g0/0
 ip address 192.168.2.1 255.255.255.0
 ip helper-address 10.0.0.1
 no shutdown
 exit
ip route 192.168.1.0 255.255.255.0 10.0.0.1
```
DHCP Discover is a broadcast, so routers drop it – `ip helper-address` turns it into a unicast toward R1. PC3/PC4 get 192.168.2.11+ ✅.

## Part C – DNS
**Option 1 (Packet Tracer):** DNS-Srv 192.168.1.2 → Services → DNS → On. Add A records:
`r1.ccnalab.local → 192.168.1.1`, `web.ccnalab.local → 192.168.1.2` (turn HTTP on too).
From any PC: `ping r1.ccnalab.local` and browse `http://web.ccnalab.local` ✅.

**Option 2 (real IOS / GNS3) – router as DNS:**
```
R1(config)# ip dns server
R1(config)# ip domain-lookup
R1(config)# ip name-server 8.8.8.8 8.8.4.4
R1(config)# ip host pc1 192.168.1.11
R1(config)# ip host web 192.168.1.2
```

## Verification
```
show ip dhcp binding
show ip dhcp pool
show ip dhcp conflict
show ip dhcp server statistics
ipconfig /all          (on PCs)
nslookup web.ccnalab.local
```
Use Simulation mode with the DHCP filter to watch **Discover → Offer → Request → Ack**.

## Files
- `lab18.pkt`, `screenshots/`
