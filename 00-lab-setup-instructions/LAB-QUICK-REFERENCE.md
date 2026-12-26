# Digital Forensics Lab - Quick Reference Guide

**Lab Setup Date:** October 10-12, 2025  
**Lab Status:** ✅ Fully Operational  
**Last Updated:** October 12, 2025

---

## 🖥️ Virtual Machines

### Security Onion (Network Monitor & IDS)

| **Property** | **Value** |
|--------------|-----------|
| **VM Name** | Security Onion |
| **Operating System** | Security Onion 2.4.160 Desktop (Oracle Linux base) |
| **Purpose** | Network monitoring, IDS/IPS, traffic analysis, forensic workstation |
| **vCPU** | 4 |
| **RAM** | 16 GB |
| **Storage** | 120 GB |
| **Management IP** | 10.10.1.10/24 |
| **Monitoring Interface** | bond0 (NO IP - passive monitoring) |
| **Web UI** | https://10.10.1.10 |
| **SSH Access** | `ssh onion@10.10.1.10` |
| **Web Login** | <your-admin-email> |
| **Snapshot** | Baseline-Configured-20251012 |

**Key Components:**
- Elasticsearch (log storage)
- Kibana (web visualization)
- Suricata (IDS/IPS)
- Zeek (network analysis)
- Logstash (log processing)
- Wazuh (optional host-based detection)

---

### Malware VM (Isolated Analysis Environment)

| **Property** | **Value** |
|--------------|-----------|
| **VM Name** | Malware VM |
| **Operating System** | Windows 11 Pro 22H2 |
| **Purpose** | Isolated malware analysis, simulated compromised system |
| **vCPU** | 4 |
| **RAM** | 8 GB |
| **Storage** | 80 GB |
| **Analysis Network IP** | 10.10.2.50/24 |
| **Isolated Network IP** | 10.10.99.50/24 |
| **Internet Access** | ❌ NO (intentionally blocked) |
| **Snapshot** | Baseline-Configured-20251012 |

**Network Configuration:**
- **Adapter 1 (Analysis):** ForensicsLab-Analysis (10.10.2.50) - NO gateway, NO DNS
- **Adapter 2 (Isolated):** ForensicsLab-Isolated (10.10.99.50) - NO gateway, NO DNS
- **Port Mirroring:** Source (traffic monitored by Security Onion)

**⚠️ CRITICAL:** This VM has NO internet access by design. Do not add gateway or DNS.

---

### REmnux (Linux Analysis & Evidence Storage)

| **Property** | **Value** |
|--------------|-----------|
| **VM Name** | REmnux |
| **Operating System** | REmnux v7 (Ubuntu 20.04 base) |
| **Purpose** | Linux-based malware analysis, evidence storage |
| **vCPU** | 4 |
| **RAM** | 8 GB |
| **System Storage** | 100 GB |
| **Evidence Storage** | 200 GB (secondary disk) |
| **Management IP** | 10.10.1.20/24 |
| **Internet Access** | ✅ YES (for tool updates) |
| **Snapshot** | Baseline-Configured-20251012 |

**Network Configuration:**
- **Adapter 1 (Management):** ForensicsLab-Management (10.10.1.20)
- **Gateway:** 10.10.1.1
- **DNS:** 8.8.8.8, 8.8.4.4

**Pre-installed Tools:**
- Volatility, YARA, radare2, NetworkMiner, Wireshark, PDF analysis tools, and more

---

## 🌐 Network Architecture

### Virtual Switches

| **Switch Name** | **Type** | **Subnet** | **Purpose** | **Internet** |
|-----------------|----------|------------|-------------|--------------|
| ForensicsLab-Management | Internal | 10.10.1.0/24 | Management, updates, monitoring | ✅ YES (via NAT) |
| ForensicsLab-Analysis | Internal | 10.10.2.0/24 | Isolated analysis environment | ❌ NO |
| ForensicsLab-Isolated | Private | 10.10.99.0/24 | Maximum isolation | ❌ NO |

### IP Addressing Scheme

| **Device** | **Management (10.10.1.0/24)** | **Analysis (10.10.2.0/24)** | **Isolated (10.10.99.0/24)** |
|------------|-------------------------------|----------------------------|------------------------------|
| **Host (Gateway)** | 10.10.1.1 | 10.10.2.1 | 10.10.99.1 |
| **Security Onion** | 10.10.1.10 (eth0) | bond0 (monitoring) | - |
| **Malware VM** | - | 10.10.2.50 | 10.10.99.50 |
| **REmnux** | 10.10.1.20 | - | - |

### NAT Configuration

```powershell
# Management network has internet access via NAT
# NAT Name: ForensicsLabManagementNAT
# Internal Prefix: 10.10.1.0/24
# Gateway: 10.10.1.1
```

### Port Mirroring

- **Destination:** Security Onion (ForensicsLab-Analysis adapter)
- **Source:** Malware VM (ForensicsLab-Analysis adapter)
- **Status:** ✅ Active (verified with traffic capture)

---

## 🔌 Access Methods

### From Host Computer

**Security Onion Web UI:**
```
URL: https://10.10.1.10
Login: <your-admin-email>
```

**Security Onion SSH:**
```powershell
ssh onion@10.10.1.10
```

**REmnux SSH (if SSH enabled):**
```powershell
ssh analyst@10.10.1.20
```

**Malware VM:**
- Access via Hyper-V console (no network access from host)

---

## 📸 Snapshot Management

### Current Baseline Snapshots

All VMs have a baseline snapshot created on **October 12, 2025**:

```powershell
# List all snapshots
Get-VMSnapshot -VMName "*" | Format-Table VMName, Name, CreationTime

# Restore to baseline (example for Security Onion)
Restore-VMSnapshot -VMName "Security Onion" -Name "Baseline-Configured-20251012" -Confirm:$false

# Restore all VMs to baseline
Get-VMSnapshot -VMName "Security Onion" -Name "Baseline-Configured-20251012" | Restore-VMSnapshot -Confirm:$false
Get-VMSnapshot -VMName "Malware VM" -Name "Baseline-Configured-20251012" | Restore-VMSnapshot -Confirm:$false
Get-VMSnapshot -VMName "REmnux" -Name "Baseline-Configured-20251012" | Restore-VMSnapshot -Confirm:$false
```

**⚠️ Important:** After restoring snapshots, all changes since the snapshot will be lost. Use this to reset the lab to a clean state.

---

## ✅ Lab Verification Checklist

### Quick Health Check

```powershell
# Check if all VMs are running
Get-VM | Where-Object {$_.Name -match "Security Onion|Malware VM|REmnux"} | Format-Table Name, State

# Verify network adapters
Get-VMNetworkAdapter -VMName "Security Onion" | Format-Table VMName, SwitchName, IPAddresses
Get-VMNetworkAdapter -VMName "Malware VM" | Format-Table VMName, SwitchName, IPAddresses
Get-VMNetworkAdapter -VMName "REmnux" | Format-Table VMName, SwitchName, IPAddresses

# Verify port mirroring
Get-VMNetworkAdapter -VMName "Security Onion" | Select-Object VMName, SwitchName, PortMirroringMode
Get-VMNetworkAdapter -VMName "Malware VM" | Select-Object VMName, SwitchName, PortMirroringMode
```

### Security Onion Checks

1. **Web UI:** https://10.10.1.10 (should load)
2. **SSH:** `ssh onion@10.10.1.10` (should connect)
3. **Services:** Check dashboard for active services
4. **Traffic Capture:** Verify events from 10.10.2.50 (Malware VM)

### Malware VM Checks

1. **Internet Test:** `ping 8.8.8.8` (should FAIL)
2. **Local Network Test:** `ping 10.10.2.1` (should SUCCEED)
3. **IP Configuration:** Verify NO gateway, NO DNS
4. **Adapter Count:** Should have 2 network adapters

### REmnux Checks

1. **Internet Test:** `ping 8.8.8.8` (should SUCCEED)
2. **Management Network:** `ping 10.10.1.1` (should SUCCEED)
3. **Evidence Disk:** Verify 200GB disk mounted

---

## 🚀 Common Tasks

### Start All Lab VMs

```powershell
Start-VM -Name "Security Onion"
Start-VM -Name "Malware VM"
Start-VM -Name "REmnux"
```

### Stop All Lab VMs

```powershell
Stop-VM -Name "Security Onion"
Stop-VM -Name "Malware VM"
Stop-VM -Name "REmnux"
```

### Reset Lab to Baseline

```powershell
# Stop all VMs first
Stop-VM -Name "Security Onion", "Malware VM", "REmnux" -Force

# Restore snapshots
Get-VMSnapshot -VMName "Security Onion" -Name "Baseline-Configured-20251012" | Restore-VMSnapshot -Confirm:$false
Get-VMSnapshot -VMName "Malware VM" -Name "Baseline-Configured-20251012" | Restore-VMSnapshot -Confirm:$false
Get-VMSnapshot -VMName "REmnux" -Name "Baseline-Configured-20251012" | Restore-VMSnapshot -Confirm:$false

# Start all VMs
Start-VM -Name "Security Onion", "Malware VM", "REmnux"
```

### Create New Snapshot (Before Analysis)

```powershell
# Create snapshots before running analysis
Checkpoint-VM -Name "Malware VM" -SnapshotName "Before-Analysis-$(Get-Date -Format 'yyyyMMdd-HHmm')"
Checkpoint-VM -Name "Security Onion" -SnapshotName "Before-Analysis-$(Get-Date -Format 'yyyyMMdd-HHmm')"
```

---

## 🛠️ Troubleshooting

### Security Onion Not Capturing Traffic

```powershell
# Verify port mirroring configuration
Get-VMNetworkAdapter -VMName "Security Onion" | Where-Object {$_.SwitchName -eq "ForensicsLab-Analysis"} | Select-Object PortMirroringMode
# Should show: Destination

Get-VMNetworkAdapter -VMName "Malware VM" | Where-Object {$_.SwitchName -eq "ForensicsLab-Analysis"} | Select-Object PortMirroringMode
# Should show: Source

# Re-enable port mirroring if needed
Get-VMNetworkAdapter -VMName "Security Onion" | Where-Object {$_.SwitchName -eq "ForensicsLab-Analysis"} | Set-VMNetworkAdapter -PortMirroring Destination
Get-VMNetworkAdapter -VMName "Malware VM" | Where-Object {$_.SwitchName -eq "ForensicsLab-Analysis"} | Set-VMNetworkAdapter -PortMirroring Source
```

### Malware VM Has Internet Access (Should Not)

```powershell
# Verify network adapters
Get-VMNetworkAdapter -VMName "Malware VM"

# Remove any adapter connected to Management network
Remove-VMNetworkAdapter -VMName "Malware VM" -Name "Management"

# Verify IP configuration inside Malware VM
# Gateway and DNS should be BLANK
```

### REmnux Cannot Reach Internet

```powershell
# Verify adapter is on Management network
Get-VMNetworkAdapter -VMName "REmnux"

# Should show: ForensicsLab-Management

# Inside REmnux VM, verify:
# Gateway: 10.10.1.1
# DNS: 8.8.8.8
```

---

## 📚 Related Documentation

- **Full Setup Instructions:** [README.md](README.md)
- **Network Design:** [network-design.md](network-design.md)
- **VM Creation Log:** [vm-creation-log.md](vm-creation-log.md)
- **Lab Requirements:** [lab-requirements.md](lab-requirements.md)
- **Forensic Tools Installation:** [forensic-tools-installation.md](forensic-tools-installation.md)

---

## 📝 Notes

- **Internet Access Summary:**
  - ✅ Management Network (10.10.1.0/24): Has internet via NAT
  - ❌ Analysis Network (10.10.2.0/24): Isolated, NO internet
  - ❌ Isolated Network (10.10.99.0/24): Maximum isolation, NO internet

- **Security Onion Monitoring:**
  - Actively captures all traffic on ForensicsLab-Analysis network
  - Monitor traffic from Malware VM via port mirroring
  - Access logs and alerts through web UI at https://10.10.1.10

- **Snapshot Best Practices:**
  - Always create snapshot before malware analysis
  - Restore to baseline after each analysis session
  - Document snapshot names and dates

- **Lab Reset Workflow:**
  1. Stop all VMs
  2. Restore baseline snapshots
  3. Start all VMs
  4. Verify Security Onion services are running
  5. Verify network connectivity

---

**Lab Status:** ✅ Fully Operational  
**Last Verified:** October 12, 2025  
**Contact:** Lab Administrator
