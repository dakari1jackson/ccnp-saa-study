# Catalyst Center + ISE lab portfolio

Hands-on lab notes for a campus NAC workflow. This is lab work, not production.  
Sandbox credentials are omitted on purpose.

## Goal

Show the path a campus engineer actually uses:

1. Build the Catalyst Center site hierarchy  
2. Assign switches and leave one unassigned  
3. Point site AAA at ISE  
4. Confirm Catalyst Center registers the switches in ISE  
5. Provision RADIUS to the switches  
6. Authenticate, authorize privilege, and read Live Logs  
7. Add a client and a printer, then test 802.1X / certificates and MAB  

## What this proves

- Catalyst Center design intent is site-scoped  
- ISE is the RADIUS policy server  
- Shared secret authenticates the switch; user credentials authenticate the person  
- Live Logs are the first place to read a failure  
- System Certificates are ISE’s identity; Trusted Certificates are the CAs ISE accepts  
- MAB uses the MAC and Process Host Lookup  
- Privilege 15 comes from the authorization result, not from a successful login alone  

## Topology

```text
Catalyst Center
    |
    +-- site AAA --> ISE
    |
    +-- Floor-1
          sw1  sw2  sw3
          sw4 unassigned / stopped to free CML memory

CML
  ext-conn-0
    sandbox-switch0
      sw1 -- sw2
      sw1 -- sw3 -- sw4
      sw2 -- sw4
  laptop1 --> sw2   (added for 802.1X / cert test)
```

## Steps completed

### 1. Fresh sandbox
- Catalyst Center, ISE, and CML came up clean  
- Four switches in inventory, unassigned  
- No site hierarchy yet  
- ISE Network Devices empty until AAA was saved  

### 2. Site hierarchy
- Created `Lab-Area` → `Lab_Building` → `Floor-1`  
- Assigned three switches to Floor-1  
- Left one switch unassigned  

### 3. AAA to ISE
- Design → Network Settings → AAA  
- RADIUS server = ISE  
- After save, ISE Network Devices showed the assigned switches  
- sw2 and sw3 used management IPs  
- sw1 registered as loopback `10.1.1.1`  

### 4. Provision
- Provisioned the assigned switches  
- Result: success  
- Switches began sending RADIUS to ISE  

### 5. Live Logs
- Background probes used username `INVALID` and failed with subject not found  
- That proved the switch could reach ISE  
- A real login first failed because ISE received `INVALID`, not the typed username  
- After the ISE user existed, authentication passed  
- Login alone did not grant enable  

### 6. Privilege
- Created authorization profile with `shell:priv-lvl=15`  
- Applied it on the allow rule  
- New SSH session reached enable mode  

### 7. Certificates and policy
- System Certificate on `ise01` is self-signed  
- Used By includes EAP Authentication  
- Trusted Certificates hold the CA list ISE uses for client certs  
- Authentication policy: MAB → Internal Endpoints; Dot1X → All_User_ID_Stores; Default caught device logins  
- Process Host Lookup is required for MAB  

### 8. CML client
- CML had only switches, no laptop or printer  
- Stopped sw4 to free memory  
- Added laptop1  
- Connected it by right-clicking the node → Add Link → sw2  

## Screenshots to keep

Capture these without passwords visible:

1. Catalyst Center hierarchy  
2. Inventory with assigned vs unassigned switch  
3. ISE Network Devices after AAA save  
4. Live Logs failure, then Access-Accept  
5. System Certificates, EAP Authentication  
6. Authentication Policy: MAB / Dot1X / Default  
7. CML topology with laptop1 linked to sw2  

## Still to do

- [ ] Confirm laptop1 link and sw2 port  
- [ ] Configure 802.1X on that access port  
- [ ] Run a client auth and read Live Logs  
- [ ] Force a certificate failure and document the Live Logs reason  
- [ ] Add a printer endpoint and prove MAB  
- [ ] Catalyst Center topology and assurance view  
- [ ] Final diagram for the portfolio  

## Interview lines

- “Catalyst Center pushes site devices into ISE when AAA is saved. Provision is what puts RADIUS on the switch.”  
- “Live Logs first. Read the failure reason. Do not guess.”  
- “A successful login is not enable. Authorization has to return privilege 15.”  
- “Same port works for a known laptop, so I look at the client certificate and Live Logs.”  
- “A printer that cannot do 802.1X uses MAB. ISE must allow Process Host Lookup.”  
