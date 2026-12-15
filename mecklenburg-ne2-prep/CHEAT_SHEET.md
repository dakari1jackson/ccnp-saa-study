# Technical cheat sheet

## Cisco ISE

- Personas: **PAN** (admin), **PSN** (policy), **MnT** (monitoring/logs)
- 802.1X: supplicant → authenticator (switch/WLC) → authentication server (ISE)
- EAP: PEAP (user/pass), EAP-TLS (certs, strongest), EAP-FAST
- **MAB** for non-supplicant devices; often fallback
- Policy sets: authentication, then authorization
- Results: VLAN, dACL, SGT; **CoA** changes access mid-session
- Profiling, posture, guest, pxGrid
- TACACS+ = device admin; RADIUS = network access

### Failed-auth troubleshooting

1. ISE **Live Logs** — read failure reason  
2. Common causes: bad credentials, cert trust/expiry, no policy match, AD join/connectivity, clock/NTP  
3. Switch: `show authentication sessions interface X details`, `show aaa servers`  
4. NAD entry, RADIUS shared secret, PSN reachability  

## Catalyst Center

- Discovery / inventory, site hierarchy, network settings  
- PnP (Day-0), templates (Day-N), SWIM (images)  
- Assurance (health, client/AP/app)  
- Policy + fabric; integrates with ISE (pxGrid)  

## SD-Access *(what the JD means by software-defined enterprise network)*

- Roles: control plane node (LISP), border, edge, fabric WLC  
- Data plane **VXLAN**; control plane **LISP**; underlay IS-IS/OSPF  
- Virtual networks (~VRFs), SGTs (micro-segmentation), anycast gateway  
- Value: segmentation, policy follows user, simpler ops  

### SD-WAN *(overview only — not named in JD)*

vManage / vSmart / vBond / edge routers; overlay across transports. Honest: haven't deployed it.

## Voice

- Voice VLAN, CDP/LLDP-MED, PoE  
- QoS: voice **EF (46)**, signaling **CS3**, video **AF41**; trust boundary at edge  
- Targets: delay <~150 ms one-way, jitter <~30 ms, loss <~1%  
- G.711 vs G.729; SIP vs SCCP; DHCP option **150**  
- CUCM basics; SRST; CUBE  
- Phone won't register: DHCP, option 150, TFTP, VLAN, CUCM reachability  
- One-way audio: routing, NAT, firewall  

## OSPF

- States: Down → Init → 2-Way → ExStart → Exchange → Loading → Full  
- Stuck ExStart/Exchange: usually **MTU mismatch**  
- Neighbor fails: area, hello/dead, auth, subnet, network type  
- DR/BDR; LSA 1/2/3/5; stub/NSSA; ABR vs ASBR; cost from bandwidth  

## BGP

- eBGP between ASes; iBGP within (mesh or RR)  
- Path selection: Weight → Local Pref → Locally originated → AS-path → Origin → MED → eBGP>iBGP → IGP metric  
- Where: ISP edge, WAN/MPLS, DC  

## Also ready

STP/RSTP/PVST+, EtherChannel, HSRP, redistribution/filter basics. Structured troubleshooting: define problem → OSI layers → one change at a time → document.
