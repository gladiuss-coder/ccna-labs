# Lab 04 – Remote Management: Telnet vs SSH

**Topics:** VTY lines, management SVI, local user database, RSA keys, SSHv2
**Tool:** Cisco Packet Tracer (2911 router, 2960 switch, PC)

## Objective
Enable Telnet on a switch, then replace it with secure SSHv2 on a router, and compare the two.

## Topology
```
 PC1 ── Fa0/1 [ SW1 ] Gi0/1 ── G0/0 [ R1 ]
```

## Addressing
| Device | Interface | IP |
|---|---|---|
| R1 | G0/0 | 192.168.1.1/24 |
| SW1 | VLAN 1 | 192.168.1.2/24 |
| PC1 | NIC | 192.168.1.10/24, GW 192.168.1.1 |

## Part A – Telnet on SW1
```
enable
configure terminal
hostname SW1
enable secret class123
line vty 0 4
 password telnet123
 login
 transport input telnet
 exit
interface vlan 1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.1.1
end
```
From PC1 Command Prompt: `telnet 192.168.1.2`

## Part B – SSH on R1
```
enable
configure terminal
hostname R1
interface g0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
ip domain-name ccnalab.local
username admin secret Admin@123
enable secret class123
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3
line vty 0 4
 login local
 transport input ssh
 exit
end
copy running-config startup-config
```
> Use `modulus 2048` on real equipment. 1024 is the minimum for SSHv2.

From PC1: `ssh -l admin 192.168.1.1`

## Verification
```
show ip ssh
show ssh
show users
show running-config | section line vty
```
- `telnet 192.168.1.1` to R1 now fails (only SSH allowed) ✅
- Optional: in Simulation mode, capture a Telnet packet and an SSH packet and compare – Telnet shows the password in clear text, SSH is encrypted.

## Files
- `lab04.pkt`, `screenshots/`
