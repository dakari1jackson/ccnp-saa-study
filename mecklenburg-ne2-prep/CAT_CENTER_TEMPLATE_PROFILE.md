# Catalyst Center — Template → Profile → Provision (review fact)

**Why this matters:** In many Catalyst Center versions you will **not** see “Deploy template” under Inventory. Day-N CLI templates use the **network profile** model.

## The correct flow

```text
CLI Template (Template Hub / Jinja or Velocity)
        ↓
Attach to Network Profile (Switching)
        ↓
Assign Network Profile to Site (Building / Floor)
        ↓
Provision → Inventory → select device → Actions → Provision
        ↓
Preview (if offered) → Deploy
```

## Interview one-liner

> “Templates get attached to a network profile, the profile is assigned to a site, then provisioning applies that intent to the switches.”

## Lab names we used

| Object | Name |
|--------|------|
| Project | `Lab_Campus` |
| Template | `Lab_Banner_NTP` |
| Device type | Cisco Catalyst 9000 Series **Virtual** Switches |
| Network Profile | `Lab_Switch_Profile` (Switching) |
| Site | `Lab-Area` → `Lab-Building` → `Floor-1` |
| First deploy target | SW1 (Managed + assigned) |

## What not to confuse

| Type | Use |
|------|-----|
| **Regular / Day-N CLI** (Jinja or Velocity) | Ongoing config (banner, NTP, etc.) via profile + provision |
| **Onboarding** | Day-0 PnP claim only |

## Related JD mapping

- Design / configure / implement campus with Catalyst Center  
- Plan upgrades & changes with minimal disruption (preview → controlled provision)  
- Documentation of intent (template + profile + site)  

## Sandbox note (Dec 2026 lab)

- SWIM upgrade deferred: virtual UADP 8-port family had only one image; revisit SWIM when CML **C9300** (or similar) is discovered into Cat Center.  
- Assurance stays thin until devices are site-assigned and telemetry/collection is healthy.  
- Unidentified / resync failures → check reachability + credentials first.  
