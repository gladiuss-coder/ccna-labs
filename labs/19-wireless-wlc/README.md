# Lab 19 – Wireless LAN with a Controller (WLC + Lightweight AP)

**Topics:** WLC GUI setup, lightweight APs (CAPWAP), SSID, WPA2-PSK/AES, DHCP for wireless clients
**Tool:** Cisco Packet Tracer (WLC-2504, LAP-PT / 3702i, 2911 router, 2960 switch, laptop/smartphone)

## Topology
```
            [ R1 – gateway + DHCP ]
                    | G0/0 192.168.10.1
                 [ SW1 ]
          Fa0/1 /   |   \ Fa0/3
  [ WLC 192.168.10.2 ] |  [ Admin PC ]
                    Fa0/2
                  [ LAP ]  ))) SSID: CCNA-LAB
                           Laptop / Phone
```
| Device | IP |
|---|---|
| R1 G0/0 | 192.168.10.1/24 |
| WLC management | 192.168.10.2/24 |
| Admin PC | 192.168.10.5/24 (static) |
| LAP & clients | DHCP from R1 |

## Step 1 – Router & DHCP
```
hostname R1
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp pool WLAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 option 43 hex f104.c0a8.0a02
 exit
```
> Option 43 tells the AP where the WLC is (f1 = type, 04 = length, c0a8.0a02 = 192.168.10.2). In a flat lab the AP usually finds the WLC by broadcast anyway.

## Step 2 – Initial WLC setup (GUI wizard)
1. Connect the Admin PC, browse to the WLC address (`http://192.168.10.2` after you set it in Config → Management, or `192.168.1.1` on the service port).
2. Create the admin account (e.g. `admin` / `Admin@123`).
3. System name `WLC1`, country, NTP; **Management IP 192.168.10.2/24, gateway 192.168.10.1, VLAN 0 (untagged)**.
4. Create the WLAN: SSID **CCNA-LAB**, security **WPA2 Personal**, AES, passphrase of 8+ characters (18+ recommended).
5. Apply → reboot the WLC.

## Step 3 – Join the access point
Power the LAP (power adapter in the Physical tab), connect it to Fa0/2. It gets a DHCP address, builds a **CAPWAP** tunnel to the WLC and downloads the SSID. Check the WLC GUI → **Monitor → Access Points**.

## Step 4 – Connect clients
Laptop: replace the wired NIC with a wireless module (Physical tab) → Desktop → PC Wireless → connect to **CCNA-LAB** with the passphrase. It should get 192.168.10.21+.

## Verification
- WLC GUI: Monitor → Clients shows the laptop.
- Laptop `ipconfig` shows a DHCP address; ping 192.168.10.1 ✅.
- R1: `show ip dhcp binding` lists the AP and the wireless clients.

## Security notes
- Avoid Open, WEP and WPA/TKIP.
- Enterprise networks should use **WPA2/WPA3-Enterprise (802.1X + RADIUS)**; PSK is for small sites.

## Files
- `lab19.pkt`, `screenshots/`
