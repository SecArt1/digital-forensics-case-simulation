# Virtual Machine Creation Log

**Document Version:** 1.0  
**Date Started:** October 10, 2025  
**Date Completed:** October 12, 2025  
**Created By:** Lab Administrator

---

## VM Creation Overview

**Total VMs to Create:** 3 (Security Onion, Malware VM, REmnux)  
**Hypervisor Platform:** Hyper-V on Windows 11  
**Storage Location:** C:\ProgramData\Microsoft\Windows\Virtual Hard Disks\

**Lab Purpose:** Digital Forensics Investigation Lab with Network Monitoring and Malware Analysis Capabilities

---

## VM 1: Security Onion (Forensic Workstation / Network Monitor)

### Basic Configuration

**VM Name:** Security Onion  
**Creation Date:** October 11, 2025  
**Purpose:** Network Security Monitoring, IDS/IPS, Traffic Analysis, Forensic Workstation

**Generation:** 1 (BIOS)  
**Firmware Type:** BIOS  
**Secure Boot:** ☐ Enabled  ☑ Disabled

**Screenshot:** `screenshots/lab-setup/security-onion-creation-20251011.png`

---

### Resource Allocation

**Virtual Processors:**
- vCPU Count: 4
- Reserved: N/A
- Limit: N/A

**Memory:**
- Startup RAM: 16 GB
- Minimum RAM: 16 GB
- Maximum RAM: 16 GB
- Dynamic Memory: ☐ Enabled  ☑ Disabled

**Storage:**
- Disk 1 (System): 120 GB (Security Onion OS and applications)
- Disk Format: VHDX
- Disk Type: Dynamic

**Creation Command (Hyper-V):**
```powershell
# Security Onion was created from ISO installation
# VM configured with 4 vCPUs and 16GB RAM
```

**Screenshot:** `screenshots/lab-setup/security-onion-resources-20251011.png`

---

### Network Configuration

**Network Adapter 1 (Management):**
- Connected to: ForensicsLab-Management
- Virtual Switch: ForensicsLab-Management (Internal)
- MAC Address: Dynamic
- Port Mirroring: Destination
- IP Address: 10.10.1.10/24
- Gateway: 10.10.1.1
- DNS: 8.8.8.8, 8.8.4.4
- Purpose: Web UI access, SSH, updates

**Network Adapter 2 (Monitor):**
- Connected to: ForensicsLab-Analysis  
- Virtual Switch: ForensicsLab-Analysis (Internal)
- MAC Address: Dynamic
- Port Mirroring: Destination
- IP Address: NO IP (bond0 - passive monitoring)
- Gateway: NONE
- DNS: NONE
- Purpose: Network traffic capture and analysis

**Add Network Adapter Command:**
```powershell
Add-VMNetworkAdapter -VMName "Security Onion" -SwitchName "ForensicsLab-Analysis"

# Enable port mirroring (destination)
Get-VMNetworkAdapter -VMName "Security Onion" | Where-Object {$_.SwitchName -eq "ForensicsLab-Analysis"} | Set-VMNetworkAdapter -PortMirroring Destination
```

**Screenshot:** `screenshots/lab-setup/security-onion-network-20251011.png`

---

### Operating System Installation

**OS Details:**
- Operating System: Security Onion 2.4.160
- Version: 2.4.160 Desktop Edition
- Edition: Standalone
- Architecture: 64-bit (x86_64)

**Installation Media:**
- ISO File: securityonion-2.4.160-desktop-amd64.iso
- ISO Location: Mounted via DVD drive
- ISO Hash (SHA-256): (verified from official source)

**Installation Steps:**
1. Boot from Security Onion ISO
2. Install graphical desktop edition
3. Configure as Standalone installation
4. Set hostname: securityonion
5. DNS domain: lab.local
6. Configure static IP: 10.10.1.10/24
7. Enable SSH access
8. Configure monitoring interface (bond0)
9. Install all components: Elasticsearch, Kibana, Suricata, Zeek, Logstash

**Components Installed:**
- ✅ Elasticsearch (log storage)
- ✅ Kibana (web visualization)
- ✅ Suricata (IDS/IPS)
- ✅ Zeek (network analysis)
- ✅ Logstash (log processing)
- ✅ Wazuh (optional host-based detection)

**Screenshot:** `screenshots/lab-setup/security-onion-os-install-20251011.png`

---

### Post-Installation Configuration

**Computer Name:** securityonion  
**Administrator Account:** onion  
**Web UI Admin:** <your-admin-email>  
**Time Zone:** Configured during install  
**System Updates:** Applied during installation

**IP Configuration:**
- Management IP: 10.10.1.10
- Subnet Mask: 255.255.255.0
- Default Gateway: 10.10.1.1
- DNS Servers: 8.8.8.8, 8.8.4.4
- Monitor Interface: bond0 (NO IP - passive mode)

**Integration Services:**
- ✅ Guest Services
- ✅ Heartbeat  
- ✅ Key-Value Pair Exchange
- ✅ Shutdown
- ✅ Time Synchronization
- ✅ VSS (Volume Shadow Copy)

**SSH Access:**
- SSH Enabled: ✅ Yes
- Allowed Networks: 10.10.1.0/24
- Access Method: `ssh onion@10.10.1.10`

**Web Interface:**
- URL: https://10.10.1.10
- Login: <your-admin-email>
- Allowed Networks: 10.10.1.0/24

**Screenshot:** `screenshots/lab-setup/security-onion-post-config-20251012.png`

---

### Baseline Snapshot

**Snapshot Name:** Baseline-Configured-20251012  
**Snapshot Date:** October 12, 2025  
**Snapshot Description:** Security Onion fully configured with SSH, web UI, and monitoring active

**Create Snapshot Command:**
```powershell
Checkpoint-VM -Name "Security Onion" -SnapshotName "Baseline-Configured-20251012"
```

**Screenshot:** `screenshots/lab-setup/security-onion-snapshot-20251012.png`

---

## VM 2: Suspect/Target System (Malware Analysis VM)

### Basic Configuration

**VM Name:** Malware VM  
**Creation Date:** October 10, 2025 (repurposed)  
**Purpose:** Isolated malware analysis and testing environment, simulated compromised system

**Generation:** 1 (Gen 1)  
**Firmware Type:** BIOS  
**Secure Boot:** ☐ Enabled  ☑ Disabled

**Screenshot:** `screenshots/lab-setup/malware-vm-creation-20251010.png`

---

### Resource Allocation

**Virtual Processors:**
- vCPU Count: 4
- Reserved: N/A
- Limit: N/A

**Memory:**
- Startup RAM: 8 GB
- Minimum RAM: 8 GB
- Maximum RAM: 8 GB
- Dynamic Memory: ☐ Enabled  ☑ Disabled

**Storage:**
- Disk 1 (System): 80 GB
- Disk Format: VHDX
- Disk Type: Dynamic

**Creation Command (Hyper-V):**
```powershell
# VM was repurposed from existing Malware VM
# Reconfigured network adapters for forensics lab
Set-VMProcessor -VMName "Malware VM" -Count 4
Set-VMMemory -VMName "Malware VM" -StartupBytes 8GB -DynamicMemoryEnabled $false
```

**Screenshot:** `screenshots/lab-setup/malware-vm-resources-20251012.png`

---

### Network Configuration

**Network Adapter 1 (Analysis Network):**
- Connected to: ForensicsLab-Analysis (Isolated Network)
- Virtual Switch: ForensicsLab-Analysis (Internal)
- MAC Address: Dynamic
- Port Mirroring: Source
- **CRITICAL:** NO INTERNET ACCESS

**Network Adapter 2 (Maximum Isolation):**
- Connected to: ForensicsLab-Isolated (Maximum Isolation)
- Virtual Switch: ForensicsLab-Isolated (Private)
- MAC Address: Dynamic
- **CRITICAL:** NO INTERNET ACCESS

**Network Configuration Commands:**
```powershell
# Removed default adapter (had internet access)
Remove-VMNetworkAdapter -VMName "Malware VM" -Name "Network Adapter"

# Added Analysis network adapter (monitored by Security Onion)
Add-VMNetworkAdapter -VMName "Malware VM" -SwitchName "ForensicsLab-Analysis" -Name "Analysis"

# Added Isolated network adapter (completely isolated)
Add-VMNetworkAdapter -VMName "Malware VM" -SwitchName "ForensicsLab-Isolated" -Name "Isolated"

# Configure port mirroring - this VM is the SOURCE
Get-VMNetworkAdapter -VMName "Malware VM" -Name "Analysis" | Set-VMNetworkAdapter -PortMirroring Source
```

**Screenshot:** `screenshots/lab-setup/malware-vm-network-20251012.png`

---

### Operating System Installation

**OS Details:**
- Operating System: Windows 11 Pro
- Version: 22H2
- Edition: Pro
- Architecture: 64-bit (x86_64)

**Installation Media:**
- ISO File: Windows 11 Enterprise ISO
- ISO Location: Mounted via DVD drive
- ISO Hash (SHA-256): (verified from official Microsoft source)

**Installation Steps:**
1. VM was pre-existing (repurposed)
2. Operating system already installed
3. Reconfigured network adapters for lab
4. Removed internet access
5. Integration Services already enabled

**Screenshot:** `screenshots/lab-setup/malware-vm-os-install-20251010.png`

---

### Post-Installation Configuration

**Computer Name:** MalwareAnalysis  
**Administrator Account:** Administrator  
**User Accounts Created:** Administrator (default)  
**Time Zone:** Configured

**IP Configuration (Adapter 1 - Analysis):**
- IP Address: 10.10.2.50
- Subnet Mask: 255.255.255.0
- Default Gateway: NONE (intentionally blank for isolation)
- DNS Servers: NONE (intentionally blank for isolation)

**IP Configuration (Adapter 2 - Isolated):**
- IP Address: 10.10.99.50
- Subnet Mask: 255.255.255.0
- Default Gateway: NONE (intentionally blank for isolation)
- DNS Servers: NONE (intentionally blank for isolation)

**Internet Connectivity Test:**
- Expected: **FAILURE**
- Actual: **FAILURE (verified October 12, 2025)**
- Test Command: `ping 8.8.8.8` - Request timed out
- Local Network Test: `ping 10.10.2.1` - SUCCESS (can reach host)

**Security Onion Monitoring Verification:**
- Traffic from 10.10.2.50 captured: **SUCCESS**
- Events logged: 16 events detected
- Log types: zeek.conn, zeek.dns
- Port mirroring working: **CONFIRMED**

**Integration Services:**
- ☑ Guest Services
- ☑ Heartbeat
- ☑ Key-Value Pair Exchange
- ☑ Shutdown
- ☑ Time Synchronization
- ☐ VSS (Volume Shadow Copy)

**Screenshot:** `screenshots/lab-setup/malware-vm-post-config-20251012.png`

---

### Scenario Preparation (Optional)

**Scenario Purpose:** Malware analysis and network traffic investigation

**Artifacts to Plant:**
- ☐ User files: Test files for malware execution
- ☐ Malware samples: Controlled malware for analysis
- ☐ Registry modifications: Persistence mechanisms
- ☐ Event log entries: Simulated attack traces
- ☐ Network artifacts: Captured traffic samples
- ☐ Browser history: Simulated web-based threats

**Scenario Documentation:** `lab-setup-files/malware-analysis-scenarios.md`

**Screenshot:** `screenshots/lab-setup/malware-vm-scenario-20251012.png`

---

### Baseline Snapshot

**Snapshot Name:** Baseline-Configured-20251012  
**Snapshot Date:** October 12, 2025  
**Snapshot Description:** Clean isolated Windows 11 VM with dual network adapters, NO internet access, ready for malware analysis

**Create Snapshot Command:**
```powershell
Checkpoint-VM -Name "Malware VM" -SnapshotName "Baseline-Configured-20251012"
```

**Screenshot:** `screenshots/lab-setup/malware-vm-snapshot-20251012.png`
Checkpoint-VM -Name "_______________" -SnapshotName "_______________"
```

---

### Compromised State Snapshot

**Snapshot Name:** _______________  
**Snapshot Date:** _______________  
**Snapshot Description:** Suspect system with artifacts planted

**Create Snapshot Command:**
```powershell
Checkpoint-VM -Name "_______________" -SnapshotName "_______________"
```

**Screenshot:** `screenshots/lab-setup/suspect-vm-snapshots-[date].png`

---

## VM 3: Evidence Server / Analysis Workstation (REmnux)

### Basic Configuration

**VM Name:** REmnux  
**Creation Date:** October 10, 2025 (repurposed)  
**Purpose:** Linux-based malware analysis and centralized evidence storage

**Generation:** 1 (Gen 1)  
**Firmware Type:** BIOS  
**Secure Boot:** ☐ Enabled  ☑ Disabled

**Screenshot:** `screenshots/lab-setup/remnux-creation-20251010.png`

---

### Resource Allocation

**Virtual Processors:**
- vCPU Count: 4

**Memory:**
- Startup RAM: 8 GB
- Minimum RAM: 8 GB
- Maximum RAM: 8 GB
- Dynamic Memory: ☐ Enabled  ☑ Disabled

**Storage:**
- Disk 1 (System): 100 GB (REmnux OS and tools)
- Disk 2 (Evidence Storage): 200 GB (Forensic evidence and analysis artifacts)
- Disk Format: VHDX
- Disk Type: Dynamic

**Creation Command (Hyper-V):**
```powershell
# VM was repurposed from existing REmnux VM
Set-VMProcessor -VMName "REmnux" -Count 4
Set-VMMemory -VMName "REmnux" -StartupBytes 8GB -DynamicMemoryEnabled $false

# Evidence storage disk already attached (200GB)
# Additional evidence disk can be added if needed:
# New-VHD -Path "C:\ProgramData\Microsoft\Windows\Virtual Hard Disks\REmnux-Evidence.vhdx" -SizeBytes 200GB -Dynamic
# Add-VMHardDiskDrive -VMName "REmnux" -Path "C:\ProgramData\Microsoft\Windows\Virtual Hard Disks\REmnux-Evidence.vhdx"
```

**Screenshot:** `screenshots/lab-setup/remnux-resources-20251012.png`

---

### Network Configuration

**Network Adapter 1:**
- Connected to: ForensicsLab-Management (Management Network)
- Virtual Switch: ForensicsLab-Management (Internal)
- MAC Address: Dynamic
- Internet Access: ☑ Yes (via NAT)

**IP Configuration:**
- IP Address: 10.10.1.20
- Subnet Mask: 255.255.255.0
- Default Gateway: 10.10.1.1
- DNS Servers: 8.8.8.8, 8.8.4.4

**Screenshot:** `screenshots/lab-setup/remnux-network-20251012.png`

---

### Operating System Installation

**OS Details:**
- Operating System: REmnux (Ubuntu-based Linux distribution)
- Version: REmnux v7 (Ubuntu 20.04 base)
- Architecture: 64-bit (x86_64)

**Installation Media:**
- ISO File: remnux-v7.iso (or pre-existing installation)
- ISO Hash (SHA-256): (verified from official REmnux source)

**Pre-installed Tools:**
- Volatility Framework (memory analysis)
- YARA (malware pattern matching)
- radare2 (reverse engineering)
- NetworkMiner (network forensics)
- PDF analysis tools
- JavaScript deobfuscation tools
- Wireshark (network traffic analysis)
- Many other malware analysis and reverse engineering tools

**Screenshot:** `screenshots/lab-setup/remnux-os-install-20251010.png`

---

### Evidence Storage Configuration

**Storage Mount Point:** /mnt/evidence (or /evidence)  
**File System:** ext4  
**Permissions:** 755 (readable by forensic user, writable by root)  
**Encryption:** ☐ Enabled  ☑ Disabled (can be enabled for production)

**Shared Folder Setup:**
- Share Name: forensic-evidence
- Path: /mnt/evidence
- Access Control: Read/Write for forensic analysis
- Protocol: NFS or Samba (for cross-platform access)

**Evidence Disk Mount:**
```bash
# Mount the 200GB evidence disk (if not auto-mounted)
sudo mkdir -p /mnt/evidence
sudo mount /dev/sdb1 /mnt/evidence

# Add to /etc/fstab for persistent mount
echo "/dev/sdb1 /mnt/evidence ext4 defaults 0 2" | sudo tee -a /etc/fstab
```

**Screenshot:** `screenshots/lab-setup/remnux-storage-20251012.png`

---

### Baseline Snapshot

**Snapshot Name:** Baseline-Configured-20251012  
**Snapshot Date:** October 12, 2025  
**Snapshot Description:** REmnux analysis workstation with 200GB evidence storage, network connectivity to management network

**Create Snapshot Command:**
```powershell
Checkpoint-VM -Name "REmnux" -SnapshotName "Baseline-Configured-20251012"
```

**Screenshot:** `screenshots/lab-setup/remnux-snapshot-20251012.png`

---

## VM Summary Table

| VM Name | Purpose | OS | vCPUs | RAM | Storage | Networks |
|---------|---------|----|----|-----|---------|----------|
| Security Onion | Network monitoring, IDS/IPS, Forensic workstation | Security Onion 2.4.160 Desktop | 4 | 16GB | 120GB | Management (10.10.1.10), Analysis (bond0) |
| Malware VM | Isolated malware analysis, simulated compromised system | Windows 11 Pro 22H2 | 4 | 8GB | 80GB | Analysis (10.10.2.50), Isolated (10.10.99.50) |
| REmnux | Linux malware analysis, evidence storage | REmnux v7 (Ubuntu 20.04) | 4 | 8GB | 100GB + 200GB | Management (10.10.1.20) |

---

## Snapshot Management

### Snapshot Naming Convention

Format: `[VM-Name]-[State]-[YYYYMMDD]`

Examples:
- `ForensicWS-CleanOS-20251010`
- `SuspectVM-Compromised-20251010`
- `SuspectVM-BeforeAnalysis-20251010`

---

### Snapshot Inventory

| VM | Snapshot Name | Date | Description | Size |
|----|---------------|------|-------------|------|
| Security Onion | Baseline-Configured-20251012 | Oct 12, 2025 | Fully configured with SSH, web UI, monitoring active | TBD |
| Malware VM | Baseline-Configured-20251012 | Oct 12, 2025 | Clean isolated Windows 11, dual networks, NO internet | TBD |
| REmnux | Baseline-Configured-20251012 | Oct 12, 2025 | REmnux with 200GB evidence storage, management network | TBD |

**List Snapshots Command:**
```powershell
Get-VMSnapshot -VMName "*" | Format-Table VMName, Name, CreationTime
```

**Actual Snapshot Verification:**
```powershell
# Verify all snapshots were created successfully
Get-VMSnapshot -VMName "Security Onion"
Get-VMSnapshot -VMName "Malware VM"
Get-VMSnapshot -VMName "REmnux"
```

**Screenshot:** `screenshots/lab-setup/all-vm-snapshots-20251012.png`

---

## Backup Strategy

### VM Backup Configuration

**Backup Location:** _______________  
**Backup Frequency:** _______________  
**Backup Tool:** _______________

**Export VM Command:**
```powershell
Export-VM -Name "_______________" -Path "_______________"
```

**Backup Schedule:**
- [ ] After initial setup
- [ ] Before major changes
- [ ] Weekly (if long-term lab)
- [ ] Before analysis begins

---

## Validation Checklist

### VM Creation Validation

**Forensic Workstation:**
- [ ] VM created successfully
- [ ] Resources allocated correctly
- [ ] OS installed and updated
- [ ] Network connectivity verified
- [ ] Integration services installed
- [ ] Baseline snapshot created

**Suspect System:**
- [ ] VM created successfully
- [ ] Resources allocated correctly
- [ ] OS installed
- [ ] Network isolation verified
- [ ] NO internet access confirmed
- [ ] Baseline snapshot created
- [ ] Compromised scenario ready (if applicable)

**Evidence Server:**
- [ ] VM created successfully
- [ ] Storage configured
- [ ] Network access configured
- [ ] Baseline snapshot created

---

## Troubleshooting Log

### Issues Encountered

**Issue 1:**
- Date: _______________
- Problem: _______________
- Solution: _______________
- Resolution Time: _______________

**Issue 2:**
- Date: _______________
- Problem: _______________
- Solution: _______________
- Resolution Time: _______________

---

## Final Verification

**All VMs Created:** ☑ Yes  ☐ No  
**All Snapshots Created:** ☑ Yes  ☐ No  
**Network Isolation Verified:** ☑ Yes  ☐ No  
**Documentation Complete:** ☑ Yes  ☐ No

### Verification Details

**Security Onion Verification:**
- ☑ VM created and configured
- ☑ Web UI accessible at https://10.10.1.10
- ☑ SSH access working (onion@10.10.1.10)
- ☑ Monitoring interface (bond0) capturing traffic
- ☑ Port mirroring configured as Destination
- ☑ Baseline snapshot created

**Malware VM Verification:**
- ☑ VM created and configured
- ☑ Dual network adapters configured (Analysis + Isolated)
- ☑ Internet access BLOCKED (verified with ping test)
- ☑ Local network access WORKING (can reach host 10.10.2.1)
- ☑ Port mirroring configured as Source
- ☑ Traffic being captured by Security Onion (16 events verified)
- ☑ Baseline snapshot created

**REmnux Verification:**
- ☑ VM created and configured
- ☑ Management network access WORKING (10.10.1.20)
- ☑ Internet access AVAILABLE (for tool updates)
- ☑ 200GB evidence disk attached
- ☑ Baseline snapshot created

**Lab Integration Tests:**
- ☑ Security Onion capturing Malware VM traffic
- ☑ Zeek logs generated (zeek.conn, zeek.dns)
- ☑ Source IP 10.10.2.50 detected in Security Onion dashboard
- ☑ Network isolation confirmed (Malware VM cannot reach internet)
- ☑ All VMs can be restored from baseline snapshots

**Validated By:** Lab Administrator  
**Date:** October 12, 2025  
**Verification Notes:** All lab components successfully configured and tested. Security Onion is actively monitoring network traffic from the isolated Malware VM. Port mirroring is working correctly. All baseline snapshots created for lab reset capability.

---

**Document Status:** ☐ Draft  ☐ In Review  ☑ Approved  
**Next Review Date:** As needed for lab updates
