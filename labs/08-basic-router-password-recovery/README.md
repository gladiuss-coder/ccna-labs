# Lab 08 – Basic Router Configuration & Password Recovery

**Topics:** Router CLI, interface IPs, securing access, configuration register, ROMMON
**Tool:** Cisco Packet Tracer (2911 router)

## Topology
```
 PC1 ── G0/0 [ R1 ] G0/1 ── PC2
```
| Device | Interface | IP | Gateway |
|---|---|---|---|
| R1 | G0/0 | 192.168.1.1/24 | — |
| R1 | G0/1 | 192.168.2.1/24 | — |
| PC1 | NIC | 192.168.1.10/24 | 192.168.1.1 |
| PC2 | NIC | 192.168.2.10/24 | 192.168.2.1 |

## Part A – Basic configuration
```
enable
configure terminal
hostname R1
no ip domain-lookup
enable secret class123
banner motd # Authorized access only! #
line console 0
 password cisco123
 login
 logging synchronous
 exit
line vty 0 4
 password cisco123
 login
 exit
service password-encryption

interface g0/0
 description LAN-1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
interface g0/1
 description LAN-2
 ip address 192.168.2.1 255.255.255.0
 no shutdown
 exit
end
copy running-config startup-config
```
Verify: `show ip interface brief`, `show ip route` (two **C** connected routes), `show interfaces g0/0`, `show history`. Ping PC1 → PC2 ✅.

## Part B – Password recovery (pretend you forgot `class123`)
1. Power-cycle R1 (Physical tab → power switch off/on).
2. While it boots, press **Ctrl+Break** (Ctrl+C in Packet Tracer) to enter ROMMON.
3. Bypass the startup-config:
   ```
   rommon 1 > confreg 0x2142
   rommon 2 > reset
   ```
4. Answer **no** to the initial configuration dialog.
5. Load the old config and replace the passwords:
   ```
   enable
   copy startup-config running-config
   configure terminal
   enable secret NewPass@1
   line console 0
    password NewCon@1
    login
    exit
   config-register 0x2102
   end
   copy running-config startup-config
   reload
   ```
6. Verify: `show version` → last line shows `Configuration register is 0x2102`. Log in with the new passwords.

> ⚠️ Always run `copy startup-config running-config` (not the other way round) at step 5, otherwise you wipe the saved configuration.

## Files
- `lab08.pkt`, `screenshots/`
