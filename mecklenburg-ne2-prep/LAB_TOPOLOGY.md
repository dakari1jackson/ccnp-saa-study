# Lab topology notes (Catalyst Center sandbox)

**Status as of:** Dec 17, 2026 ~12:15 AM ET  
**Purpose:** Working notes for a later picture diagram / portfolio map.  
**Sandbox:** DevNet on-demand Catalyst Center (+ ISE + CML available)

---

## Logical architecture (draft)

```text
                    Cisco Catalyst Center (controller)
                    administrator / lab session
                              |
         Design intent: hierarchy, network settings, profiles, templates
                              |
                              v
        Global
          └── Lab-Area
                └── Lab_Building
                      └── Floor-1  <── Network Profile: Lab_Switch_Profile
                                      └── Template: Lab_Banner_NTP
                                          (project: Lab_Campus)
                              |
              +---------------+---------------+
              |               |               |
            sw1             sw2             sw3
         (assigned)      (assigned)      (assigned)
         Managed         Managed         Managed
              |               |               |
              +------ CDP/LLDP topology ------+
                      (Cat Center Tools > Topology)

            sw4 ──────────────────────────────► UNASSIGNED
                                               (not on Floor-1 topology)

        ISE (same sandbox — TBD link in diagram)
        CML (same sandbox — add C9300 / services later)
```

---

## Site hierarchy

| Level | Name |
|-------|------|
| Global | Global |
| Area | `Lab-Area` |
| Building | `Lab_Building` |
| Floor | `Floor-1` |

---

## Devices (Inventory)

| Device | Role in lab | Site | Notes |
|--------|-------------|------|-------|
| **sw1** | `10.10.20.175` | Floor-1 | Template provision **SUCCESS** (after non-interactive CLI). Topology health 10. |
| **sw2** | — | Floor-1 | Earlier resync/Unidentified; later synced. Topology health 10. |
| **sw3** | — | Floor-1 | Topology health 10. |
| **sw4** | — | **Unassigned** | Left unassigned on purpose to show contrast. |

**Platform family (SWIM):** Cisco Catalyst 9000 UADP 8-port **virtual** switches  
**Image observed:** ~17.12.x (single image in repo — SWIM upgrade deferred until CML C9300)

---

## Catalyst Center objects created

| Object | Name | Notes |
|--------|------|------|
| Template project | `Lab_Campus` | |
| CLI template | `Lab_Banner_NTP` | Jinja; device type = Cat 9000 **virtual** |
| Working CLI pushed | `snmp-server location …` (and/or single-line banner) | Multi-line `banner motd` **failed** (interactive SSH expect) |
| Network Profile | `Lab_Switch_Profile` (Switching) | Template attached → site → Provision |
| Topology view | Tools → Topology @ Floor-1 | sw1—sw2—sw3 linked |

### Important review fact

```text
Template → Network Profile → Site → Provision Device
```

See also: `CAT_CENTER_TEMPLATE_PROFILE.md`

---

## Topology screenshot (user-captured)

- Cat Center **Tools → Topology**
- Filter: Floor-1
- Shows sw1, sw2, sw3 with Device Health 10
- Keep local screenshot for portfolio; add path here when filed:
  - `assets/` *(add filename later)*

---

## Planned additions (not done yet)

- [ ] ISE URL + AAA server IPs on diagram  
- [ ] Cat Center ↔ ISE integration (pxGrid / RADIUS NADs)  
- [ ] CML: C9300 (or similar) for real SWIM upgrade  
- [ ] DHCP / DNS / client / AP if topology supports  
- [ ] OSPF / BGP on CML routers  
- [ ] Final picture diagram (Draw.io / export) — **later**

---

## Interview soundbites from this lab

1. Built site hierarchy and assigned access switches to a floor.  
2. Left one switch unassigned to show Assurance/topology scope differences.  
3. Day-N template via **network profile**, not Inventory “deploy template.”  
4. Interactive banner failed; non-interactive CLI provision succeeded.  
5. Topology view proves CDP/LLDP discovery and site health.  
