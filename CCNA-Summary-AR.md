# ملخص دورة CCNA (200-301)

> ملخص مراجعة سريع لمحتوى الدورة، مرتب حسب المواضيع. الأوامر بالإنجليزي كما تُكتب على أجهزة Cisco.

---

## 1) أساسيات الشبكات و IPv4

- **السيرفرات**: Web (صفحات المواقع)، Mail (البريد)، FTP (مشاركة الملفات بصلاحيات)، Database، DNS (يحوّل اسم النطاق إلى IP).
- **IPv4**: عنوان منطقي طوله 32 بت، مقسوم إلى 4 أقسام (Octets) كل قسم 8 بت وقيمته من 0 إلى 255.
- **أنواع الإرسال**: Unicast (لجهاز واحد) – Multicast (لمجموعة) – Broadcast (للكل).

| Class | أول Octet | Default Mask | ملاحظة |
|---|---|---|---|
| A | 1–126 | 255.0.0.0 | N.H.H.H |
| B | 128–191 | 255.255.0.0 | N.N.H.H |
| C | 192–223 | 255.255.255.0 | N.N.N.H |
| D | 224–239 | — | Multicast |
| E | 240–255 | — | للأبحاث |

- **العناوين الخاصة (Private)**: `10.0.0.0/8` – `172.16.0.0/12` – `192.168.0.0/16`.
- **Loopback**: `127.0.0.1` لاختبار كرت الشبكة. **APIPA**: `169.254.0.0/16` يأخذه الجهاز لنفسه إذا ما لقى DHCP.
- في أي شبكة: **Network Address** (أول عنوان، كل بتات الـHost = 0) – **Broadcast** (آخر عنوان، كل البتات = 1) – وبينهم **Valid Hosts**.
- **Subnet Mask**: البتات 1 = جزء الشبكة، البتات 0 = جزء الأجهزة.

## 2) السويتش (Layer 2)

- يربط الأجهزة داخل نفس الـLAN ويشتغل بـ **MAC Address** ويبني **MAC Address Table**.
- كل منفذ = Collision Domain مستقل، وكل المنافذ = Broadcast Domain واحد (بدون VLANs).
- إذا كان الـMAC الوجهة موجود بالجدول → Unicast للمنفذ الصحيح، وإذا مو موجود → Flood لكل المنافذ ما عدا اللي جاء منه.
- **MAC**: 48 بت بالـHex، أول 24 بت هي **OUI** (رقم الشركة المصنعة).
- **ARP**: يجيب الـMAC من الـIP.
- **الكيابل**: Straight (أجهزة مختلفة: PC↔Switch، Switch↔Router) – Crossover (أجهزة متشابهة: Switch↔Switch، PC↔PC، Router↔Router) – Rollover/Console (للإعداد من الكمبيوتر).
- **الذاكرة**: ROM (فحص الهاردوير والإقلاع) – RAM (`running-config`) – NVRAM (`startup-config`) – Flash (نظام IOS).
- **أوضاع CLI**: User `>` → Privileged `#` → Global Config `(config)#`.
- أهم الأوامر: `hostname`، `enable secret`، `line console 0` / `line vty`، `service password-encryption`، `copy running-config startup-config`، `show mac address-table`.

## 3) الـVLAN والـTrunk

- **VLAN** تقسم السويتش إلى أكثر من Broadcast Domain → أمان أعلى، Broadcast أقل، إدارة وحل مشاكل أسهل، وQoS أفضل.
- **Normal Range** 1–1005 (تنحفظ في `vlan.dat`)، **Extended** 1006–4094. VLAN 1 و 1002–1005 ما تنحذف.
- **الأنواع**: Default (VLAN 1) – Data – Voice (للتلفون IP، الكمبيوتر untagged والتلفون tagged) – Management (للدخول على السويتش، الأفضل لا تكون VLAN 1) – Native (الترافيك غير الموسوم على الـTrunk، الأفضل غير VLAN 1).
- **Access Port**: ينتمي لـVLAN واحدة. **Trunk Port**: يحمل عدة VLANs باستخدام **802.1Q**.
- **DTP** يتفاوض على نوع المنفذ: `dynamic auto` (الافتراضي، ينتظر) – `dynamic desirable` (يبادر) – `trunk` – `access` – `nonegotiate` (يقفل DTP).

## 4) EtherChannel

- يجمع من 2 إلى 8 كيابل في رابط منطقي واحد → سرعة أعلى + Redundancy، والـSTP يشوفه كمنفذ واحد.
- **PAgP** (Cisco): `desirable` / `auto`. **LACP** (IEEE 802.3ad): `active` / `passive`.
- شروط: نفس البروتوكول، نفس السرعة والـDuplex، نفس الـVLAN أو كلهم Trunk.

## 5) PoE و CDP/LLDP

- **PoE**: الكيبل ينقل البيانات والكهرباء معاً (كاميرات، تلفونات IP، Access Points).
  - 802.3af (PoE) = 15.4W – 802.3at (PoE+) = 25.5W – Cisco UPoE = 60W.
- **CDP** (Cisco) و **LLDP** (IEEE 802.1AB): يعرّفونك على الأجهزة المتصلة مباشرة. `show cdp neighbors detail`.

## 6) Spanning Tree Protocol (STP)

- يمنع الـLoops لما يكون فيه أكثر من مسار بين السويتشات (802.1D).
- **Bridge ID** = Priority (افتراضي 32768) + VLAN ID + MAC. أقل BID يصير **Root Bridge**.
- كل Non-Root له **Root Port** واحد (أقل Cost للـRoot). كل رابط له **Designated Port** (Forwarding)، والباقي **Blocking**.
- **Cost**: 10Mbps=100، 100Mbps=19، 1Gbps=4، 10Gbps=2.
- **الحالات**: Blocking (20s) → Listening (15s) → Learning (15s) → Forwarding = تقريباً 50 ثانية.
- **RSTP** (802.1w) أسرع بكثير. **PVST+** = Root لكل VLAN.
- **PortFast**: المنفذ يدخل Forwarding فوراً (للأجهزة الطرفية فقط). **BPDU Guard**: يقفل المنفذ (err-disabled) إذا وصله BPDU.

## 7) الراوتر والـRouting

- يربط شبكات مختلفة (Layer 3) ويعتمد على **Routing Table**. إذا الوجهة مو موجودة بالجدول → يرمي الباكيت.
- **Static Routing**: يدوي، مناسب للشبكات الصغيرة، AD = 1.
  - `ip route <network> <mask> <next-hop | exit-interface>`
- **Default Route**: `ip route 0.0.0.0 0.0.0.0 <next-hop>` (للإنترنت أو أي وجهة غير معروفة).
- **Floating Static Route**: Static بـAD أعلى (مثلاً 200) يشتغل كـBackup لما المسار الأساسي يطيح.
- **Password Recovery**: تغيير الـregister إلى `0x2142` من ROMMON لتجاهل الـstartup-config، ثم ترجيعه `0x2102`.

### Administrative Distance (كل ما قل = أوثق)

| المصدر | AD |
|---|---|
| Connected | 0 |
| Static | 1 |
| eBGP | 20 |
| EIGRP (internal) | 90 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| EIGRP (external) | 170 |
| iBGP | 200 |

## 8) Subnetting

- تقسيم شبكة كبيرة إلى شبكات أصغر لتقليل هدر العناوين. FLSM (نفس الحجم) أو VLSM (أحجام مختلفة).
- **الخطوات**: حدد عدد بتات الـHosts المطلوبة → الباقي للشبكة → احسب الـMask الجديد → احسب **Block Size** (256 − آخر Octet بالـMask) → اكتب النطاقات.
- **مثال**: `192.168.1.0/26` → Mask `255.255.255.192` → Block = 64 → الشبكات: .0، .64، .128، .192 وكل شبكة فيها 62 جهاز.
- عدد الأجهزة = 2^(بتات الـHost) − 2.
- **Wildcard Mask** = 255.255.255.255 − Subnet Mask (يُستخدم في OSPF و ACL).

## 9) IPv6

- 128 بت بالـHex، 8 مجموعات × 16 بت، مفصولة بـ `:`. عادةً أول 64 بت = Prefix وآخر 64 بت = Interface ID.
- **الاختصار**: احذف الأصفار البادئة، واستبدل مجموعة أصفار متتالية بـ `::` (مرة وحدة فقط).
- **الأنواع**: Global Unicast (`2000::/3`، مثل الـPublic) – Link-Local (`FE80::/10`، ما يتوجه خارج الرابط) – Unique Local (`FC00::/7`، مثل الـPrivate؛ القديم Site-Local `FEC0::/10` ملغي) – Loopback `::1` – Multicast `FF00::/8` (ما فيه Broadcast في IPv6) – Anycast (لأقرب جهاز).
- **EUI-64**: يولّد الـInterface ID من الـMAC (يدخل `FFFE` في النص ويقلب البت السابع).
- لازم `ipv6 unicast-routing` على الراوتر عشان يوجّه IPv6.

## 10) Dynamic Routing و OSPF

- **IGP** داخل الـAS (RIP, EIGRP, OSPF, IS-IS) و **EGP** بين الـAS (BGP).
- Distance Vector (RIP – Hop count) / Link State (OSPF – Cost حسب السرعة) / Advanced DV (EIGRP).
- **OSPF**: Open Standard، Link-State، AD = 110، Hello كل 10 ثواني و Dead 40 ثانية، Multicast `224.0.0.5` (كل الراوترات) و `224.0.0.6` (DR/BDR).
- عشان يصيرون Neighbors لازم يتطابق: Area ID، الـSubnet/Mask، Hello/Dead timers، Network type، Authentication.
- ثلاث جداول: Neighbor – Database (LSDB) – Routing.
- **Areas**: Area 0 = Backbone، وكل المناطق الثانية لازم تتصل فيها. أنواع الراوترات: Internal، Backbone، **ABR** (بين مناطق)، **ASBR** (يربط مع بروتوكول ثاني).
- **DR/BDR** تنتخب في شبكات Broadcast (Ethernet) حسب أعلى Priority ثم أعلى Router-ID. في Point-to-Point ما فيه انتخاب.
- **Router-ID**: يدوي ← أعلى Loopback ← أعلى IP على منفذ فعلي.
```
router ospf 1
 router-id 1.1.1.1
 network 192.168.1.0 0.0.0.255 area 0
```

## 11) FHRP (Gateway Redundancy)

- **HSRP** (Cisco): Active/Standby، IP و MAC وهمي، Priority افتراضي 100 (الأعلى يكسب)، `preempt` عشان يرجع Active. Multicast `224.0.0.2` (v1) / `224.0.0.102` (v2).
- **VRRP** (Standard): Master/Backup، Multicast `224.0.0.18`.
- **GLBP** (Cisco): Redundancy + **Load Balancing**؛ AVG يرد على الـARP و AVFs يوجّهون الترافيك (Round-robin / Weighted / Host-dependent).

## 12) أساسيات الأمن

- **CIA Triad**: Confidentiality (السرية) – Integrity (سلامة البيانات) – Availability (التوفر).
- المصطلحات: Asset – Vulnerability (ثغرة) – Exploit (طريقة استغلال) – Threat (تهديد) – Attack – Risk – Countermeasure.
- **الهجمات**: Passive (تجسس) و Active. أمثلة: DoS/DDoS، Sniffing، MITM، IP/ARP/DNS Spoofing، Password guessing، Social engineering.
- **Firewall**: يفلتر ويتابع من بدأ الاتصال (Stateful). **Zones**: Inside – Outside – **DMZ** (للسيرفرات اللي يوصلها الإنترنت). **NGFW** يضيف Application control و IPS.
- **AAA**: Authentication – Authorization – Accounting. **TACACS+** (Cisco، TCP 49، يشفر الباكيت كامل) و **RADIUS** (Standard، UDP 1812/1813، يشفر كلمة المرور فقط).
- **Password Policy**: تعقيد، تاريخ كلمات المرور، أقصى/أدنى عمر، قفل الحساب بعد محاولات فاشلة، تشفير التخزين.
- **VPN**: Confidentiality، Authentication، Integrity، Anti-replay. أنواعه: **Site-to-Site** (بين فروع، IPsec) و **Remote Access** (موظف من البيت).

## 13) أمن الطبقة الثانية (Layer 2 Security)

- **MAC Flooding**: المهاجم يعبي جدول الـMAC عشان السويتش يصير يرسل لكل المنافذ. الحل: **Port Security**.
- **Port Security**: يحدد عدد وأي MACs مسموح فيها على المنفذ.
  - Violation: `shutdown` (الافتراضي، err-disabled) – `restrict` (يرمي ويسجل) – `protect` (يرمي بصمت).
  - `sticky` يتعلم الـMAC تلقائياً ويحفظه في الـrunning-config.
- **DHCP Spoofing**: سيرفر DHCP مزيف يعطي نفسه Gateway. الحل: **DHCP Snooping** (المنافذ Untrusted افتراضياً، تعلّم منفذ السيرفر الحقيقي Trusted).
- **DHCP (DORA)**: Discover → Offer → Request → Ack. السيرفر UDP 67 والعميل UDP 68.
- **ARP Spoofing**: الحل **Dynamic ARP Inspection (DAI)** – يقارن الـARP بجدول DHCP Snooping Binding.

## 14) Access Control Lists (ACL)

- قواعد Permit/Deny تُقرأ من فوق لتحت، وأول تطابق يُطبق، وفي الآخر **Implicit deny any** (لازم Permit واحد على الأقل).
- **Standard** (1–99، 1300–1999): يفلتر حسب **Source IP** فقط → حطه **أقرب للوجهة**.
- **Extended** (100–199، 2000–2699): Source + Destination + Protocol + Port → حطه **أقرب للمصدر**.
- **Named ACL**: باسم بدل رقم، وتقدر تعدل وتحذف أسطر بالأرقام التسلسلية.
- التطبيق: `ip access-group <ACL> in|out` على المنفذ.

## 15) WAN

- **Leased Line**: خط مخصص Point-to-Point من شركة الاتصالات (Full-duplex، سرعة ثابتة).
- **Metro Ethernet**: WAN بتقنية Ethernet (E-Line, E-LAN, E-Tree).
- **MPLS**: شبكة مزود الخدمة تستخدم Labels، تدعم أنواع Access كثيرة و QoS.
- **Internet VPN**: DSL / Cable / 4G-5G / Fiber مع VPN فوقها.

## 16) NAT

- يحوّل IPs الخاصة إلى عامة.
  - **Static NAT**: Private واحد ↔ Public واحد (للسيرفرات).
  - **Dynamic NAT**: من Pool عناوين عامة.
  - **PAT / Overload**: كل الأجهزة تطلع بـIP عام واحد باختلاف الـPort (الأكثر استخداماً).
- لا تنسى `ip nat inside` و `ip nat outside` على المنافذ. التحقق: `show ip nat translations`.

## 17) خدمات IP: DNS, DHCP, NTP, Syslog, SNMP, SSH

- **DNS**: يحول الاسم إلى IP (UDP/TCP 53). الراوتر يقدر يكون DNS: `ip dns server`، `ip name-server`، `ip host`.
- **DHCP على الراوتر**: `ip dhcp excluded-address` ← `ip dhcp pool` ← `network` ← `default-router` ← `dns-server`.
- **NTP**: يزامن الوقت بين الأجهزة (مهم للـLogs) – UDP 123.
- **Syslog**: UDP 514، مستويات من 0 Emergency إلى 7 Debug.
- **SNMP**: Manager + Agent + MIB، Polling أو Traps. v1/v2c غير آمنة (Community strings واضحة)، **v3** فيه تشفير و Authentication.
- **SSH** بدل Telnet (Telnet غير مشفر، TCP 23؛ SSH مشفر TCP 22). الخطوات: hostname + domain name ← username ← RSA keys ← `ip ssh version 2` ← `transport input ssh` على الـvty.

## 18) QoS

- يعطي أولوية للترافيك الحساس (صوت وفيديو). الصوت يحتاج: Delay < 150ms، Jitter < 30ms، Loss < 1%.
- الأدوات: Classification & Marking (DSCP/CoS) – Queuing (مثل LLQ) – Policing و Shaping – Congestion avoidance (WRED).

## 19) الشبكات اللاسلكية (Wireless)

- معايير 802.11: a/b/g/n (Wi-Fi 4)/ac (Wi-Fi 5)/ax (Wi-Fi 6).
- **2.4GHz**: مدى أبعد لكن 3 قنوات بدون تداخل فقط (1، 6، 11). **5GHz**: قنوات أكثر وتداخل أقل.
- **المصطلحات**: SSID، BSS، ESS، IBSS (Ad-hoc).
- **المعماريات**: Autonomous AP – Lightweight AP + **WLC** (عبر نفق CAPWAP) – Cloud-based (Meraki).
- **الأمان**: لا تستخدم Open أو WEP أو TKIP. الأفضل **WPA2/WPA3** مع **AES (CCMP/GCMP)** و **802.1X (Enterprise)**، والـPSK فقط للبيوت والشركات الصغيرة.
- **WLC Setup**: معالج Web على `192.168.1.1` من منفذ الـService ← إنشاء Admin ← إعدادات النظام و Management IP ← إنشاء الـSSID والأمان ← Apply وإعادة تشغيل.

## 20) Data Center, Virtualization, Cloud

- **Data Center**: سيرفرات، تخزين، شبكات، تبريد وطاقة احتياطية، أمن فيزيائي. أهدافه: Availability، Scalability، Security.
- **التصميم**: Three-tier (Core / Distribution / Access) أو **Spine-Leaf** في الداتا سنتر الحديثة.
- **Virtualization**: **Hypervisor** Type 1 (Bare-metal مثل ESXi) و Type 2 (فوق نظام تشغيل مثل VirtualBox)، وكل VM لها vNIC و vSwitch.
- **Cloud**: خصائصه (On-demand، Broad access، Resource pooling، Elasticity، Measured service).
  - **الخدمات**: IaaS – PaaS – SaaS.
  - **النشر**: Public – Private – Hybrid – Community.

## 21) SDN و Automation

- **SDN** يفصل **Control Plane** (القرار) عن **Data Plane** (التوجيه)، مع **Management Plane**.
- **Controller** مركزي يتواصل مع الأجهزة عبر **Southbound API** (OpenFlow، NETCONF) ومع التطبيقات عبر **Northbound API** (REST).
- **Cisco DNA Center**: إدارة الشبكة كمؤسسة (Intent-based). **SD-Access** و **SD-WAN**.
- **Automation**: يقلل الأخطاء البشرية والوقت. أدوات: **Ansible** (Agentless، YAML، Push)، **Puppet** و **Chef** (Agent-based، Pull). صيغ البيانات: **JSON** و YAML و XML. REST API يستخدم CRUD: GET/POST/PUT/PATCH/DELETE.
