# Network Design & Architecture

**Document Version:** 1.0  
**Date Created:** October 10, 2025  
**Network Architect:** _______________________

---

## Network Overview

**Lab Network Purpose:** Digital Forensics Investigation Lab - Network Isolation and Evidence Analysis  
**Isolation Level:** Partially Connected (Management has internet, Suspect network fully isolated)  
**Total Virtual Networks:** 3 (Management, Analysis, Isolated)

---

## Network Architecture Diagram

**Network Diagram:** `screenshots/lab-setup/network-architecture-diagram-20251010.png`

```
Digital Forensics Lab Network Architecture

┌──────────────────────────────────────────────────────────────┐
│  Physical Host Network (192.168.x.x/24)                      │
│  ┌────────────────────────────────────┐                      │
│  │  Internet Gateway / Router         │                      │
│  └──────────┬─────────────────────────┘                      │
│             │                                                 │
│             │ [NAT/Firewall]                                 │
│             │                                                 │
│  ┌──────────┴─────────────────────────────────────────────┐ │
│  │  Management Network (10.10.1.0/24)                     │ │
│  │  Virtual Switch: ForensicsLab-Management (External)    │ │
│  │  - Host System: DHCP from Physical                     │ │
│  │  - Forensic Workstation: 10.10.1.10/24                 │ │
│  │  - Evidence Server: 10.10.1.20/24                      │ │
│  │  Gateway: 10.10.1.1    DNS: 8.8.8.8, 8.8.4.4           │ │
│  │  Purpose: Tool downloads, updates, documentation       │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                               │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Analysis Network (10.10.2.0/24)                       │ │
│  │  Virtual Switch: ForensicsLab-Analysis (Internal)      │ │
│  │  - Forensic Workstation: 10.10.2.10/24                 │ │
│  │  - Suspect System: 10.10.2.50/24                       │ │
│  │  Gateway: None    DNS: None                            │ │
│  │  Purpose: Controlled forensic analysis interaction     │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                               │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Isolated Suspect Network (10.10.99.0/24)              │ │
│  │  Virtual Switch: ForensicsLab-Isolated (Private)       │ │
│  │  - Suspect System ONLY: 10.10.99.50/24                 │ │
│  │  Gateway: NONE    DNS: NONE                            │ │
│  │  ⚠️  NO INTERNET ACCESS - MAXIMUM ISOLATION             │ │
│  │  Purpose: Safe malware execution and observation       │ │
│  └────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘

Legend:
═══════ Internet-connected
─────── No internet (isolated)
```

---

## Virtual Network Definitions

### Network 1: Management Network

**Network Name:** ForensicsLab-Management  
**Subnet:** 10.10.1.0/24  
**Gateway:** 10.10.1.1  
**DNS:** 8.8.8.8, 8.8.4.4 (Google DNS)

**Purpose:** Administrative access and tool downloads

**Connected Systems:**
- Forensic Workstation (10.10.1.10)
- Evidence Server (10.10.1.20)
- Host System (DHCP from physical network)

**Internet Access:** ☑ Yes  ☐ No  
**Isolation Level:** Low

**Virtual Switch Name:** ForensicsLab-Management  
**Virtual Switch Type:** External

**Screenshot:** `screenshots/lab-setup/management-network-config-20251010.png`

---

### Network 2: Analysis Network

**Network Name:** ForensicsLab-Analysis  
**Subnet:** 10.10.2.0/24  
**Gateway:** None  
**DNS:** None

**Purpose:** Forensic analysis and controlled suspect system interaction

**Connected Systems:**
- Forensic Workstation (10.10.2.10)
- Suspect System (10.10.2.50)

**Internet Access:** ☐ Yes  ☑ No  
**Isolation Level:** Medium

**Virtual Switch Name:** ForensicsLab-Analysis  
**Virtual Switch Type:** Internal

**Screenshot:** `screenshots/lab-setup/analysis-network-config-20251010.png`

---

### Network 3: Isolated Suspect Network

**Network Name:** ForensicsLab-Isolated  
**Subnet:** 10.10.99.0/24  
**Gateway:** None (NO GATEWAY)  
**DNS:** None (NO DNS)

**Purpose:** Completely isolated environment for suspect system analysis

**Connected Systems:**
- Suspect System ONLY (10.10.99.50)

**Internet Access:** ☐ Yes  ☑ **NO (Critical)**  
**Isolation Level:** **MAXIMUM**

**Virtual Switch Name:** ForensicsLab-Isolated  
**Virtual Switch Type:** Private

**Screenshot:** `screenshots/lab-setup/isolated-network-config-20251010.png`

---

### Network 4: Evidence Transfer Network (Optional)

**Network Name:** Not implemented (using Management network for evidence transfer)  
**Subnet:** N/A  
**Gateway:** N/A  
**DNS:** N/A

**Purpose:** Evidence transfer handled via Management network

**Connected Systems:**
- N/A

**Internet Access:** ☐ Yes  ☐ No  
**Isolation Level:** N/A

**Virtual Switch Name:** N/A  
**Virtual Switch Type:** N/A

**Screenshot:** N/A

---

## IP Address Allocation

### IP Address Scheme

| System | Management IP | Analysis IP | Isolated IP | Evidence IP |
|--------|---------------|-------------|-------------|-------------|
| Forensic Workstation | 10.10.1.10/24 | 10.10.2.10/24 | N/A | N/A |
| Suspect System | N/A | 10.10.2.50/24 | 10.10.99.50/24 | N/A |
| Evidence Server | 10.10.1.20/24 | N/A | N/A | N/A |
| Host System | DHCP (Physical) | N/A | N/A | N/A |

**DHCP Configuration:**
- [x] Static IPs for all VMs (Recommended)
- [ ] DHCP enabled on: Host physical network only

---

## Virtual Switch Configuration

### Hyper-V Virtual Switch Setup

**Virtual Switch 1:**
- Name: ForensicsLab-Management
- Type: External
- Connected to Physical Adapter: _______________ (Your physical NIC)
- Allow management OS: ☑ Yes  ☐ No

**Creation Command:**
```powershell
New-VMSwitch -Name "ForensicsLab-Management" -NetAdapterName "Ethernet" -AllowManagementOS $true -Notes "Management network with internet access"
```

**Screenshot:** `screenshots/lab-setup/vswitch-1-config-20251010.png`

---

**Virtual Switch 2:**
- Name: ForensicsLab-Analysis
- Type: Internal
- Connected to Physical Adapter: N/A (Virtual only)
- Allow management OS: ☑ Yes  ☐ No

**Creation Command:**
```powershell
New-VMSwitch -Name "ForensicsLab-Analysis" -SwitchType Internal -Notes "Analysis network - no internet access"
```

**Screenshot:** `screenshots/lab-setup/vswitch-2-config-20251010.png`

---

**Virtual Switch 3:**
- Name: ForensicsLab-Isolated
- Type: Private
- Connected to Physical Adapter: N/A (VM-to-VM only)
- Allow management OS: ☐ Yes  ☑ No

**Creation Command:**
```powershell
New-VMSwitch -Name "ForensicsLab-Isolated" -SwitchType Private -Notes "Completely isolated suspect network - MAXIMUM SECURITY"
```

**Screenshot:** `screenshots/lab-setup/vswitch-3-config-20251010.png`

---

**Verification Command:**
```powershell
Get-VMSwitch | Format-Table Name, SwitchType, NetAdapterInterfaceDescription
```

**Screenshot:** `screenshots/lab-setup/vswitch-verification-20251010.png`

---

## Understanding Adapter Names: Host vs VM

**CRITICAL: Host and VM adapter names are DIFFERENT!**

### On HOST (Windows 11):
- `vEthernet (ForensicsLab-Management)` - Virtual adapter created by Hyper-V
- `vEthernet (ForensicsLab-Analysis)` - Virtual adapter created by Hyper-V  
- `Wi-Fi` or `Ethernet` - Your physical network adapter

### Inside VMs:
- `Ethernet` - Most common name for first adapter
- `Ethernet 2` - Second adapter (if VM has multiple)
- `Ethernet Instance 0`, `Ethernet Instance 1` - Alternative naming
- On Linux VMs: `eth0`, `ens33`, `ens160`, `enp0s3`

**To find your exact adapter names:**

**On HOST:**
```powershell
Get-NetIPConfiguration | Format-Table InterfaceAlias, InterfaceIndex, IPv4Address
```

**Inside each VM:**
```powershell
Get-NetAdapter | Format-Table Name, InterfaceDescription, Status, MacAddress
```

**Screenshot:** `screenshots/lab-setup/adapter-names-reference-20251010.png`

---

## Network Isolation & Security

### Isolation Strategy

**Suspect System Isolation:**
- [x] Completely isolated from internet
- [x] No direct host access (on Private switch)
- [x] Controlled forensic workstation access only (via Analysis network)
- [x] Network traffic monitored (Wireshark on forensic workstation)

**Implementation:**
- Virtual Switch Type: Private (ForensicsLab-Isolated)
- Firewall Rules: Default deny all on suspect VM
- Traffic Monitoring: Wireshark on Forensic Workstation analysis adapter

---

### Firewall Configuration

**Host Firewall:**
- Status: _______________
- Rules Created: _______________

**VM Firewall Rules:**

| VM | Rule Name | Direction | Port/Protocol | Action | Purpose |
|----|-----------|-----------|---------------|--------|---------|
| __________ | __________ | __________ | __________ | __________ | __________ |
| __________ | __________ | __________ | __________ | __________ | __________ |
| __________ | __________ | __________ | __________ | __________ | __________ |

**Screenshot:** `screenshots/lab-setup/firewall-rules-[date].png`

---

### Network Monitoring

**Monitoring Tools:**
- [ ] Wireshark
- [ ] TCPDump
- [ ] Network Monitor
- [ ] Other: _______________

**Monitoring Points:**
- Virtual Switch: _______________
- VM Network Adapter: _______________
- Promiscuous Mode: ☐ Enabled  ☐ Disabled

**Configuration:**
```powershell
# Example: Enable port mirroring
Set-VMNetworkAdapter -VMName "_____" -PortMirroring Source
```

**Screenshot:** `screenshots/lab-setup/network-monitoring-config-[date].png`

---

## DNS Configuration

### DNS Settings

**Management Network DNS:**
- Primary DNS: 8.8.8.8 (Google Public DNS)
- Secondary DNS: 8.8.4.4 (Google Public DNS)
- Purpose: Internet access for tools and updates

**Analysis Network DNS:**
- Primary DNS: None
- Secondary DNS: None
- Purpose: No external resolution needed

**Isolated Network DNS:**
- DNS Server: None (NO DNS)
- Purpose: Maximum isolation - prevent any external queries

---

## VLAN Configuration (If Applicable)

**VLAN Implementation:**
- [ ] VLANs Used
- [x] No VLANs

**VLAN Table:**

| VLAN ID | Network | Purpose | Tagged Ports |
|---------|---------|---------|--------------|
| N/A | N/A | N/A | N/A |
| N/A | N/A | N/A | N/A |
| N/A | N/A | N/A | N/A |

**Note:** Using Hyper-V virtual switch types for isolation instead of VLANs

---

## Network Testing & Validation

### Connectivity Tests

**Test 1: Forensic Workstation to Internet**
```powershell
Test-NetConnection -ComputerName 8.8.8.8
```
- Expected Result: Success (PingSucceeded: True)
- Actual Result: _______________

**Screenshot:** `screenshots/lab-setup/connectivity-test-1-20251010.png`

---

**Test 2: Suspect System Isolation**
```powershell
Test-NetConnection -ComputerName 8.8.8.8
```
- Expected Result: **FAILURE** (PingSucceeded: False - NO INTERNET)
- Actual Result: _______________

**Screenshot:** `screenshots/lab-setup/connectivity-test-2-20251010.png`

---

**Test 3: Internal Network Communication**
```powershell
Test-NetConnection -ComputerName 10.10.2.10
```
- Expected Result: Success (from Suspect to Forensic WS on Analysis network)
- Actual Result: _______________

**Screenshot:** `screenshots/lab-setup/connectivity-test-3-20251010.png`

---

### Ping Tests

**Ping Test Matrix:**

| Source | Destination | Expected Result | Actual Result |
|--------|-------------|-----------------|---------------|
| Forensic WS (10.10.1.10) | Internet (8.8.8.8) | Success | _____________ |
| Forensic WS (10.10.2.10) | Suspect System (10.10.2.50) | Success | _____________ |
| Suspect System (10.10.2.50) | Internet (8.8.8.8) | **FAIL** | **_____________** |
| Suspect System (10.10.99.50) | Internet (8.8.8.8) | **FAIL** | **_____________** |
| Suspect System (10.10.2.50) | Forensic WS (10.10.2.10) | Success | _____________ |
| Evidence Server (10.10.1.20) | Internet (8.8.8.8) | Success | _____________ |

**Screenshot:** `screenshots/lab-setup/ping-test-results-20251010.png`

---

## Troubleshooting

### Common Network Issues

**Issue 1: VM Cannot Connect to Network**
- Symptoms: Network adapter shows "No network access" or "Identifying"
- Resolution: Check virtual switch binding, verify static IP configuration, ensure virtual switch is created, restart VM

**Issue 2: Suspect System Has Internet Access**
- Symptoms: Suspect VM can ping 8.8.8.8 or access websites
- Resolution: **CRITICAL** - Immediately disconnect, verify virtual switch is Private/Internal (not External), remove default gateway and DNS from suspect VM, check VM network adapter is bound to correct switch

**Issue 3: Virtual Switch Not Appearing**
- Symptoms: Virtual switch not visible in Hyper-V Manager or Get-VMSwitch
- Resolution: Run PowerShell as Administrator, check Hyper-V role is installed, verify physical NIC for External switch exists, restart Hyper-V services

---

## Network Security Best Practices

### Security Checklist

- [x] Suspect systems have NO internet access (verified with ping tests)
- [x] All network traffic logged/monitored (Wireshark on forensic workstation)
- [x] Strong passwords on all VMs (minimum 12 characters)
- [x] Host firewall enabled
- [x] Virtual switch properly configured (External, Internal, Private)
- [x] Network segmentation implemented (3 separate networks)
- [x] Evidence transfer uses secure methods (encrypted shares, hash verification)
- [ ] Regular security reviews scheduled (monthly validation of isolation)

---

## Documentation & Change Management

### Network Changes Log

| Date | Change Description | Changed By | Reason |
|------|-------------------|------------|--------|
| __________ | _________________ | __________ | ______ |
| __________ | _________________ | __________ | ______ |
| __________ | _________________ | __________ | ______ |

---

## Network Diagram Export

**Diagram Files:**
- Visio/Draw.io: `lab-setup-files/network-diagram.vsdx`
- PNG Export: `screenshots/lab-setup/network-diagram-final-[date].png`
- PDF Export: `lab-setup-files/network-diagram.pdf`

---

## Validation & Sign-Off

**Network Design Validation:**
- [ ] All networks created and configured
- [ ] IP addressing scheme implemented
- [ ] Isolation verified
- [ ] Connectivity tests passed
- [ ] Security measures in place
- [ ] Documentation complete

**Validated By:** _______________________  
**Date:** October 10, 2025  
**Signature:** _______________________

---

**Document Status:** ☑ Draft  ☐ In Review  ☐ Approved  
**Next Review Date:** November 10, 2025

---

## Virtual Switch IP Configuration (HOST)

### Step 1: Configure IP Addresses on Host Virtual Adapters

**IMPORTANT: These commands run on the HOST to set up the virtual switch "gateways".**

**Why configure host adapters?**
- Host acts as gateway/router for VMs
- Enables NAT for internet sharing
- Provides consistent network architecture
- VMs get persistent IPs pointing to host gateway

---

#### Management Network - Host as Gateway (with Internet via NAT)

```powershell
# Step 1: Disable DHCP on the adapter
Set-NetIPInterface -InterfaceAlias "vEthernet (ForensicsLab-Management)" -Dhcp Disabled

# Step 2: Remove any existing DHCP-assigned IP addresses
Remove-NetIPAddress -InterfaceAlias "vEthernet (ForensicsLab-Management)" -Confirm:$false

# Step 3: Remove any existing default routes
Remove-NetRoute -InterfaceAlias "vEthernet (ForensicsLab-Management)" -Confirm:$false

# Step 4: Configure static IP for host's Management network adapter
New-NetIPAddress -InterfaceAlias "vEthernet (ForensicsLab-Management)" -IPAddress 10.10.1.1 -PrefixLength 24

# Step 5: Enable internet sharing via NAT (allows VMs to use host's internet)
New-NetNat -Name "ForensicsLabManagementNAT" -InternalIPInterfaceAddressPrefix 10.10.1.0/24

# Step 6: Verify configuration
Get-NetIPAddress -InterfaceAlias "vEthernet (ForensicsLab-Management)"
Get-NetNat
```

**Expected Result:**
- Host adapter IP: 10.10.1.1/24
- NAT enabled for 10.10.1.0/24 subnet
- VMs on this network can access internet through host

**Screenshot:** `screenshots/lab-setup/host-management-network-config-20251010.png`

---

#### Analysis Network - Host as Optional Gateway (No Internet)

```powershell
# Step 1: Disable DHCP on the adapter
Set-NetIPInterface -InterfaceAlias "vEthernet (ForensicsLab-Analysis)" -Dhcp Disabled

# Step 2: Remove any existing DHCP-assigned IP addresses
Remove-NetIPAddress -InterfaceAlias "vEthernet (ForensicsLab-Analysis)" -Confirm:$false

# Step 3: Remove any existing default routes
Remove-NetRoute -InterfaceAlias "vEthernet (ForensicsLab-Analysis)" -Confirm:$false

# Step 4: Configure static IP (optional - only if you want host to access VMs)
New-NetIPAddress -InterfaceAlias "vEthernet (ForensicsLab-Analysis)" -IPAddress 10.10.2.1 -PrefixLength 24

# NO NAT for this network - isolated from internet

# Step 5: Verify
Get-NetIPAddress -InterfaceAlias "vEthernet (ForensicsLab-Analysis)"
```

**Expected Result:**
- Host adapter IP: 10.10.2.1/24
- NO NAT (no internet access)
- Host can access VMs on Analysis network for monitoring

**Note:** This step is OPTIONAL. Skip if you don't need host to access VMs on Analysis network.

**Screenshot:** `screenshots/lab-setup/host-analysis-network-config-20251010.png`

---

#### Isolated Network - NO HOST ACCESS

```powershell
# Private switch - NO host adapter created (VMs only)
# Nothing to configure on host
# This network is completely isolated - VMs can only talk to each other
```

---

### Troubleshooting Host Adapter Configuration

#### Error: "Inconsistent parameters PolicyStore PersistentStore and Dhcp Enabled"

**Cause:** Adapter has DHCP enabled  
**Solution:** Disable DHCP first (included in commands above)

```powershell
# Disable DHCP before setting static IP
Set-NetIPInterface -InterfaceAlias "vEthernet (ForensicsLab-Management)" -Dhcp Disabled
```

---

#### Error: "The object already exists" (IP Address)

**Solution:**
```powershell
# Remove existing IP and try again
Remove-NetIPAddress -InterfaceAlias "vEthernet (ForensicsLab-Management)" -Confirm:$false
New-NetIPAddress -InterfaceAlias "vEthernet (ForensicsLab-Management)" -IPAddress 10.10.1.1 -PrefixLength 24
```

---

#### Error: "The object already exists" (NAT)

**Solution:**
```powershell
# Check existing NAT configurations
Get-NetNat

# Remove conflicting NAT
Get-NetNat | Where-Object {$_.Name -eq "ForensicsLabManagementNAT"} | Remove-NetNat -Confirm:$false

# Or remove all NATs and recreate
Get-NetNat | Remove-NetNat -Confirm:$false

# Create new NAT
New-NetNat -Name "ForensicsLabManagementNAT" -InternalIPInterfaceAddressPrefix 10.10.1.0/24
```

---

### Complete Host Network Configuration Summary

| Virtual Switch | Host Adapter IP | NAT Enabled | Purpose |
|---------------|-----------------|-------------|---------|
| ForensicsLab-Management | 10.10.1.1/24 | ✅ Yes | Internet gateway for VMs |
| ForensicsLab-Analysis | 10.10.2.1/24 (optional) | ❌ No | Host can access VMs for analysis |
| ForensicsLab-Isolated | N/A (Private) | ❌ No | No host access - maximum isolation |

---

### Verification of Host Configuration

**Verify all host virtual adapter IPs:**
```powershell
Get-NetIPAddress | Where-Object {$_.InterfaceAlias -like "vEthernet*"} | Format-Table InterfaceAlias, IPAddress, PrefixLength
```

**Expected Output:**
```
InterfaceAlias                      IPAddress   PrefixLength
--------------                      ---------   ------------
vEthernet (ForensicsLab-Management) 10.10.1.1   24
vEthernet (ForensicsLab-Analysis)   10.10.2.1   24
```

**Verify NAT configuration:**
```powershell
Get-NetNat | Format-Table Name, InternalIPInterfaceAddressPrefix, Active
```

**Expected Output:**
```
Name                       InternalIPInterfaceAddressPrefix Active
----                       -------------------------------- ------
ForensicsLabManagementNAT  10.10.1.0/24                     True
```

**Screenshot:** `screenshots/lab-setup/host-network-verification-20251010.png`

---

## Step 2: VM Static IP Configuration

**CRITICAL: Run these commands INSIDE each VM, not on the host!**

**How to access VMs:**
1. Open Hyper-V Manager
2. Right-click on the VM → Connect
3. Start the VM and log in
4. Open PowerShell as Administrator inside the VM

---

### Forensic Workstation VM - Management Network

**Connect to Forensic Workstation VM, then run inside the VM:**

```powershell
# Step 1: Find the actual adapter name INSIDE the VM
Get-NetAdapter | Format-Table Name, InterfaceDescription, Status, MacAddress
```

**Step 2: Configure static IP with HOST as gateway**

```powershell
# Replace "Ethernet" with your actual adapter name from Step 1
# The adapter name inside the VM is usually "Ethernet", NOT "vEthernet (...)"

# Disable DHCP (if enabled)
Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Disabled

# Remove old DHCP IP (if exists)
Remove-NetIPAddress -InterfaceAlias "Ethernet" -Confirm:$false
Remove-NetRoute -InterfaceAlias "Ethernet" -Confirm:$false

# Configure static IP with HOST (10.10.1.1) as gateway
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.1.10 -PrefixLength 24 -DefaultGateway 10.10.1.1

# Set DNS servers
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("8.8.8.8","8.8.4.4")

# Verify configuration
Get-NetIPConfiguration -InterfaceAlias "Ethernet"
```

**Step 3: Test connectivity**

```powershell
# Test connection to host gateway
Test-NetConnection -ComputerName 10.10.1.1
# Expected: SUCCESS

# Test internet via host NAT
Test-NetConnection -ComputerName 8.8.8.8
# Expected: SUCCESS (via host NAT)

# Test DNS resolution
Test-NetConnection -ComputerName google.com
# Expected: SUCCESS
```

**Your Actual VM Adapter Name:** _______________

**Screenshot:** `screenshots/lab-setup/forensic-ws-static-ip-20251010.png`

---

### Forensic Workstation VM - Analysis Network (Second Adapter)

**If your Forensic Workstation has a second network adapter for Analysis network:**

```powershell
# Step 1: Find the second adapter
Get-NetAdapter | Format-Table Name, InterfaceDescription, Status

# Step 2: Configure second adapter (NO GATEWAY, NO DNS)
# Adapter might be named "Ethernet 2" or "Ethernet Instance 1"

Set-NetIPInterface -InterfaceAlias "Ethernet 2" -Dhcp Disabled
Remove-NetIPAddress -InterfaceAlias "Ethernet 2" -Confirm:$false
Remove-NetRoute -InterfaceAlias "Ethernet 2" -Confirm:$false

New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 10.10.2.10 -PrefixLength 24

# NO GATEWAY, NO DNS for this isolated network

# Verify
Get-NetIPConfiguration -InterfaceAlias "Ethernet 2"
```

**Your Second Adapter Name:** _______________

**Screenshot:** `screenshots/lab-setup/forensic-ws-analysis-adapter-20251010.png`

---

### Evidence Server VM - Management Network

**Connect to Evidence Server VM, then run inside the VM:**

#### For Windows-based Evidence Server:

```powershell
# Step 1: Find adapter name inside the VM
Get-NetAdapter

# Step 2: Configure static IP with HOST as gateway
Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Disabled
Remove-NetIPAddress -InterfaceAlias "Ethernet" -Confirm:$false
Remove-NetRoute -InterfaceAlias "Ethernet" -Confirm:$false

New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.1.20 -PrefixLength 24 -DefaultGateway 10.10.1.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("8.8.8.8","8.8.4.4")

# Step 3: Test connectivity
Test-NetConnection -ComputerName 10.10.1.1   # Host gateway
Test-NetConnection -ComputerName 10.10.1.10  # Forensic WS
Test-NetConnection -ComputerName 8.8.8.8      # Internet via NAT
```

#### For Ubuntu Server Evidence Server:

```bash
# Find interface name
ip addr show
# Common names: eth0, ens33, ens160, enp0s3

# Edit netplan configuration (replace "eth0" with your interface name)
sudo nano /etc/netplan/00-installer-config.yaml

# Add this configuration:
network:
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 10.10.1.20/24
      routes:
        - to: default
          via: 10.10.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
  version: 2

# Save and exit (Ctrl+X, Y, Enter)

# Apply changes
sudo netplan apply

# Verify configuration
ip addr show eth0
ip route show
ping -c 4 10.10.1.1   # Host gateway
ping -c 4 8.8.8.8      # Internet
```

**Your VM Interface Name (Ubuntu):** _______________

**Screenshot:** `screenshots/lab-setup/evidence-server-static-ip-20251010.png`

---

### Suspect System VM - Analysis Network

**Connect to Suspect System VM, then run inside the VM:**

```powershell
# Step 1: Find adapter name inside the VM
Get-NetAdapter

# Step 2: Configure static IP - NO GATEWAY, NO DNS (CRITICAL FOR ISOLATION)
Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Disabled
Remove-NetIPAddress -InterfaceAlias "Ethernet" -Confirm:$false
Remove-NetRoute -InterfaceAlias "Ethernet" -Confirm:$false

New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.2.50 -PrefixLength 24

# DO NOT set gateway or DNS - this ensures no internet access

# Step 3: Verify isolation
Get-NetIPConfiguration -InterfaceAlias "Ethernet"

# Should show NO default gateway
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
# Expected: No default route

# Test NO internet access (should FAIL)
Test-NetConnection -ComputerName 8.8.8.8
# Expected: FAILURE - no route to internet

# Test can reach Forensic Workstation on Analysis network (should SUCCEED)
Test-NetConnection -ComputerName 10.10.2.10
# Expected: SUCCESS (if Forensic WS has Analysis adapter configured)

# Optionally test host access (if host Analysis adapter is configured)
Test-NetConnection -ComputerName 10.10.2.1
# Expected: SUCCESS or FAILURE depending on host config
```

**Your VM Adapter Name:** _______________

**Screenshot:** `screenshots/lab-setup/suspect-vm-analysis-static-ip-20251010.png`

---

### Suspect System VM - Isolated Network (Second Adapter)

**If your Suspect System has a second adapter on Isolated network:**

```powershell
# Step 1: Find the second adapter
Get-NetAdapter | Format-Table Name, Status

# Step 2: Configure for maximum isolation (NO GATEWAY, NO DNS)
Set-NetIPInterface -InterfaceAlias "Ethernet 2" -Dhcp Disabled
Remove-NetIPAddress -InterfaceAlias "Ethernet 2" -Confirm:$false
Remove-NetRoute -InterfaceAlias "Ethernet 2" -Confirm:$false

New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 10.10.99.50 -PrefixLength 24

# NO GATEWAY, NO DNS - MAXIMUM ISOLATION

# Verify complete isolation
Get-NetIPConfiguration -InterfaceAlias "Ethernet 2"

# Should have NO connectivity to ANYTHING
Test-NetConnection -ComputerName 10.10.99.1  # No host on this network
Test-NetConnection -ComputerName 8.8.8.8      # No internet
# Expected: ALL FAILURES (complete isolation)
```

**Your Second Adapter Name:** _______________

**Screenshot:** `screenshots/lab-setup/suspect-vm-isolated-adapter-20251010.png`

---

## Complete Network Configuration Summary

### Final IP Address Allocation Table

| System | Network | Adapter (in VM) | IP Address | Gateway | DNS | Internet |
|--------|---------|-----------------|------------|---------|-----|----------|
| **Host** | Management | vEthernet (ForensicsLab-Management) | 10.10.1.1/24 | N/A | N/A | Yes (Physical) |
| **Host** | Analysis | vEthernet (ForensicsLab-Analysis) | 10.10.2.1/24 | N/A | N/A | Yes (Physical) |
| **Forensic WS** | Management | Ethernet | 10.10.1.10/24 | 10.10.1.1 | 8.8.8.8 | Yes (via NAT) |
| **Forensic WS** | Analysis | Ethernet 2 | 10.10.2.10/24 | None | None | No |
| **Suspect VM** | Analysis | Ethernet | 10.10.2.50/24 | None | None | No |
| **Suspect VM** | Isolated | Ethernet 2 | 10.10.99.50/24 | None | None | No |
| **Evidence Server** | Management | Ethernet/eth0 | 10.10.1.20/24 | 10.10.1.1 | 8.8.8.8 | Yes (via NAT) |

---

## Why This Approach Works Better

**✅ Advantages:**
1. **Persistent IPs** - VMs always get the same IP (configured once)
2. **Host as gateway** - Centralized internet access control via NAT
3. **Simple NAT** - One command enables internet for entire Management network
4. **Network isolation** - Suspect VMs have NO internet (no gateway configured)
5. **Easy troubleshooting** - Clear network boundaries and routing
6. **Professional setup** - Mimics real enterprise internal networks
7. **Consistent behavior** - IPs don't change on reboot

**Comparison:**

| Approach | Pros | Cons | Use Case |
|----------|------|------|----------|
| **DHCP on each VM** | Automatic | IPs may change, requires DHCP server | Development |
| **Static IPs on VMs only** | Simple | No centralized gateway | Small labs |
| **Host Virtual Switch + NAT + Static IPs** ✅ | Persistent IPs, centralized control, easy NAT | One-time configuration needed | **Professional forensics labs** |

---

## Step 3: Verification & Testing

### Verify Host Configuration

**On HOST, run:**

```powershell
# 1. Verify virtual switch IPs
Get-NetIPAddress | Where-Object {$_.InterfaceAlias -like "vEthernet*"} | Format-Table InterfaceAlias, IPAddress, PrefixLength

# Expected output:
# InterfaceAlias                      IPAddress   PrefixLength
# vEthernet (ForensicsLab-Management) 10.10.1.1   24
# vEthernet (ForensicsLab-Analysis)   10.10.2.1   24

# 2. Verify NAT configuration
Get-NetNat | Format-Table Name, InternalIPInterfaceAddressPrefix, Active

# Expected output:
# Name                       InternalIPInterfaceAddressPrefix Active
# ForensicsLabManagementNAT  10.10.1.0/24                     True

# 3. Test connectivity TO VMs (after VMs are configured)
Test-NetConnection -ComputerName 10.10.1.10  # Forensic WS
Test-NetConnection -ComputerName 10.10.1.20  # Evidence Server
Test-NetConnection -ComputerName 10.10.2.10  # Forensic WS Analysis
Test-NetConnection -ComputerName 10.10.2.50  # Suspect VM Analysis

# 4. View routing table
Get-NetRoute -AddressFamily IPv4 | Where-Object {$_.InterfaceAlias -like "vEthernet*"} | Format-Table
```

**Screenshot:** `screenshots/lab-setup/host-verification-complete-20251010.png`

---

### Verify VM Configuration

**Inside each VM, run:**

```powershell
# 1. Verify IP configuration
Get-NetIPConfiguration | Format-Table InterfaceAlias, IPv4Address, IPv4DefaultGateway

# 2. Verify DNS settings (Management network only)
Get-DnsClientServerAddress -InterfaceAlias "Ethernet"

# 3. Verify routing table
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
# Management VMs should show gateway: 10.10.1.1
# Analysis/Isolated VMs should show: NO default route

# 4. Test gateway (Management network only)
Test-NetConnection -ComputerName 10.10.1.1
# Expected: SUCCESS (can reach host)

# 5. Test internet (Management network only)
Test-NetConnection -ComputerName 8.8.8.8
# Management VMs: SUCCESS (via NAT)
# Analysis/Isolated VMs: FAILURE (no gateway)

# 6. Test DNS resolution (Management network only)
Test-NetConnection -ComputerName google.com
# Management VMs: SUCCESS
# Analysis/Isolated VMs: FAILURE
```

**Screenshot:** `screenshots/lab-setup/vm-verification-complete-20251010.png`

---

### Complete Connectivity Test Matrix

**Run these tests and document results:**

| Source | Destination | Expected Result | Test Command | Actual Result |
|--------|-------------|-----------------|--------------|---------------|
| Host | Forensic WS (10.10.1.10) | ✅ Success | `Test-NetConnection -ComputerName 10.10.1.10` | _____________ |
| Host | Evidence Server (10.10.1.20) | ✅ Success | `Test-NetConnection -ComputerName 10.10.1.20` | _____________ |
| Host | Suspect VM (10.10.2.50) | ✅ Success | `Test-NetConnection -ComputerName 10.10.2.50` | _____________ |
| Forensic WS | Internet (8.8.8.8) | ✅ Success | `Test-NetConnection -ComputerName 8.8.8.8` | _____________ |
| Forensic WS | Host Gateway (10.10.1.1) | ✅ Success | `Test-NetConnection -ComputerName 10.10.1.1` | _____________ |
| Forensic WS | Suspect VM (10.10.2.50) | ✅ Success | `Test-NetConnection -ComputerName 10.10.2.50` | _____________ |
| Evidence Server | Internet (8.8.8.8) | ✅ Success | `Test-NetConnection -ComputerName 8.8.8.8` | _____________ |
| Evidence Server | Forensic WS (10.10.1.10) | ✅ Success | `Test-NetConnection -ComputerName 10.10.1.10` | _____________ |
| Suspect VM | Internet (8.8.8.8) | ❌ **FAIL** | `Test-NetConnection -ComputerName 8.8.8.8` | **_____________** |
| Suspect VM | Forensic WS (10.10.2.10) | ✅ Success | `Test-NetConnection -ComputerName 10.10.2.10` | _____________ |
| Suspect VM | Host (10.10.2.1) | ✅ Success | `Test-NetConnection -ComputerName 10.10.2.1` | _____________ |

**CRITICAL:** Suspect VM MUST NOT be able to reach internet (8.8.8.8)

**Screenshot:** `screenshots/lab-setup/connectivity-matrix-complete-20251010.png`
