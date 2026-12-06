# Lab 07 – Spanning Tree Protocol (STP / Rapid PVST+)

**Topics:** Root bridge election, root/designated/blocked ports, Rapid PVST+, PortFast, BPDU Guard
**Tool:** Cisco Packet Tracer (three 2960 switches)

## Topology (triangle = loop)
```
            [ SW1 ]
       Fa0/1 /    \ Fa0/2
      Fa0/1 /      \ Fa0/1
       [ SW2 ]──────[ SW3 ]
          Fa0/2  Fa0/2
          Fa0/3      Fa0/3
           |           |
          PC1         PC2
```
All ports in VLAN 1. PC1 192.168.1.1/24, PC2 192.168.1.2/24.

## Step 1 – Observe the default election
Before configuring, run on every switch:
```
show spanning-tree
```
Record which switch became root (lowest MAC wins because priorities are all 32768) and which port is blocking.

## Step 2 – Force SW1 to be root, SW2 secondary
**SW1**
```
configure terminal
spanning-tree vlan 1 priority 4096
```
(equivalent: `spanning-tree vlan 1 root primary`)

**SW2**
```
configure terminal
spanning-tree vlan 1 priority 8192
```

## Step 3 – Enable Rapid PVST+ (all switches)
```
spanning-tree mode rapid-pvst
```

## Step 4 – PortFast + BPDU Guard on access ports (SW2 & SW3)
```
interface fa0/3
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

## Verification
```
show spanning-tree
show spanning-tree vlan 1
show spanning-tree summary
show spanning-tree interface fa0/3 detail
```
Expected:
- SW1 says **"This bridge is the root"**, all its ports are Designated/Forwarding.
- The SW2–SW3 link has one port in **Altn/BLK** (on SW3, the higher bridge ID).

## Tests
1. Continuous ping PC1 → PC2 (`ping -t`), shut SW1 Fa0/2 → note how fast traffic recovers with Rapid PVST+ vs classic STP (~30–50 s).
2. Plug a new switch into SW3 Fa0/3 → port goes **err-disabled** (BPDU Guard). Recover with `shutdown` / `no shutdown`.

## Files
- `lab07.pkt`, `screenshots/`
