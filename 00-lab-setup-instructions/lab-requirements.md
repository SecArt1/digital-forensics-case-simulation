# Lab Requirements & Prerequisites

**Document Version:** 1.0  
**Date Created:** October 10, 2025  
**Created By:** _______________________

---

## Hardware Requirements

### Minimum Host System Specifications

**Processor:**
- Cores: _______________ (Recommended: 6+ cores)
- Architecture: x64
- Virtualization Support: _______________ (Intel VT-x / AMD-V)
- **Verification:** `systeminfo | findstr /C:"Virtualization"`

**Memory (RAM):**
- Minimum: 16 GB
- Recommended: 32 GB or more
- Current System: _______________ GB
- **Verification Screenshot:** `screenshots/lab-setup/system-ram-specs-20251010.png`

**Storage:**
- System Drive: _______________ GB available
- Evidence Storage: _______________ GB available (500GB+ recommended)
- VM Storage: _______________ GB available (1TB+ recommended)
- **Storage Type:** _______________ (SSD recommended for performance)

**Network:**
- Network Adapter: _______________
- Speed: _______________
- Additional NICs (if applicable): None

---

## Software Requirements

### Operating System (Host)

**Host OS:**
- Name: _______________
- Version: _______________
- Build: _______________
- Architecture: 64-bit
- License: _______________ (Pro/Enterprise required for Hyper-V)

**Screenshot:** `screenshots/lab-setup/host-os-version-20251010.png`

---

### Hypervisor Platform

**Selected Hypervisor:**
- [x] Hyper-V (Windows Pro/Enterprise)
- [ ] VMware Workstation Pro
- [ ] VirtualBox
- [ ] Other: _______________

**Version:** _______________  
**License:** Included with Windows Pro/Enterprise  
**Download Source:** Built-in Windows Feature

**Hypervisor Requirements Met:**
- [ ] Virtualization enabled in BIOS
- [ ] Sufficient RAM for multiple VMs
- [ ] Nested virtualization support (if needed)

**Verification Command:**
```powershell
# For Hyper-V on Windows
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V
```

**Screenshot:** `screenshots/lab-setup/hypervisor-verification-20251010.png`

---

## Virtual Machine Specifications

### Forensic Workstation VM

**Operating System:**
- OS: Windows 10 Pro (64-bit)
- Version: _______________
- ISO Source: _______________
- License: _______________

**Allocated Resources:**
- vCPUs: 8
- RAM: 16 GB
- Storage: 250 GB
- Network Adapters: 2 (Management + Analysis)

---

### Suspect/Target System VM

**Operating System:**
- OS: Windows 10 Pro (64-bit)
- Version: _______________
- ISO Source: _______________
- License: _______________

**Allocated Resources:**
- vCPUs: 4
- RAM: 8 GB
- Storage: 80 GB
- Network Adapters: 2 (Analysis + Isolated)

**Purpose:** Simulated compromised system for forensic analysis

---

### Evidence Server VM (Optional)

**Operating System:**
- OS: Ubuntu Server 22.04 LTS
- Version: 22.04.3
- ISO Source: https://ubuntu.com/download/server

**Allocated Resources:**
- vCPUs: 2
- RAM: 8 GB
- Storage: 500 GB
- Network Adapters: 1 (Management/Evidence Transfer)

**Purpose:** Centralized evidence storage and management

---

## Software & Tools Required

### Forensic Analysis Tools

**Disk Imaging & Analysis:**
- [ ] FTK Imager - Version: _______________
- [ ] Autopsy - Version: _______________
- [ ] Arsenal Image Mounter - Version: _______________
- [ ] X-Ways Forensics (if licensed) - Version: N/A

**Memory Analysis:**
- [ ] Volatility Framework - Version: _______________
- [ ] Rekall - Version: N/A (Optional)
- [ ] Magnet RAM Capture - Version: _______________

**File Analysis:**
- [ ] HxD Hex Editor - Version: _______________
- [ ] 010 Editor (if licensed) - Version: N/A
- [ ] ExifTool - Version: _______________

**Registry Analysis:**
- [ ] RegRipper - Version: _______________
- [ ] Registry Explorer (Eric Zimmerman) - Version: _______________

**Network Analysis:**
- [ ] Wireshark - Version: _______________
- [ ] NetworkMiner - Version: _______________
- [ ] TCPView - Version: _______________

**Timeline Analysis:**
- [ ] Plaso/log2timeline - Version: _______________
- [ ] Timesketch - Version: N/A (Optional)

**Malware Analysis (Optional):**
- [ ] PEStudio - Version: _______________
- [ ] Process Hacker - Version: _______________
- [ ] Sysinternals Suite - Version: _______________

---

### Supporting Software

**Utilities:**
- [ ] 7-Zip - Version: _______________
- [ ] Notepad++ - Version: _______________
- [ ] VS Code - Version: _______________
- [ ] Python 3.x - Version: _______________

**Hashing Tools:**
- [ ] HashCalc - Version: _______________
- [ ] md5deep / hashdeep - Version: _______________

**Screenshot Tools:**
- [ ] Greenshot / Snagit - Version: _______________
- [ ] Windows Snipping Tool - Built-in

---

## Network Requirements

### Internet Connectivity

**Host System:**
- Connection Type: _______________
- Speed: _______________
- Reliability: Stable connection required

**Purpose:**
- Tool downloads
- Documentation research
- OSINT (if applicable)
- **Note:** Suspect VMs should NEVER have direct internet access

---

### Network Isolation Requirements

- [x] Ability to create isolated virtual networks
- [x] Network traffic monitoring capability
- [ ] VLAN support (if using physical network) - Not required
- [x] Firewall rules configured

---

## Licensing & Legal Requirements

### Software Licenses

**Commercial Software:**
- Hypervisor License: Included with Windows Pro
- Windows Licenses: _______________
- Forensic Tool Licenses: Using free/open-source tools

**Educational/Trial Versions:**
- Student/Academic Licenses: _______________
- Trial Software Expiration: N/A (using free tools)

---

### Legal Compliance

**Authorization:**
- [x] Authorized to create forensic lab environment (Educational/Training)
- [x] All software properly licensed
- [x] Compliance with organizational policies
- [x] Understanding of evidence handling laws

**Data Protection:**
- [x] No real sensitive data used without authorization
- [x] Proper data sanitization procedures in place
- [x] Compliance with privacy regulations (GDPR, etc.)

---

## Skills & Knowledge Prerequisites

### Required Knowledge

**Technical Skills:**
- [x] Basic networking concepts (IP addressing, subnetting)
- [x] Virtualization fundamentals
- [x] Windows/Linux command line proficiency
- [x] File system understanding (NTFS, ext4)

**Forensic Knowledge:**
- [x] Evidence handling principles
- [x] Chain of custody procedures
- [x] Basic forensic methodology
- [x] Documentation best practices

---

## Pre-Setup Checklist

### Before Beginning Lab Setup

- [ ] All hardware requirements verified
- [ ] Sufficient storage space available
- [ ] All required software downloaded
- [ ] Licenses obtained/verified
- [ ] Virtualization enabled in BIOS
- [ ] Backup of host system created
- [ ] Documentation templates ready
- [ ] Screenshot storage location created

---

## Risk Assessment

### Potential Risks & Mitigations

**Risk 1: Insufficient Resources**
- Impact: Poor VM performance, analysis delays
- Mitigation: Monitor resource usage, allocate dynamic memory, close unnecessary applications

**Risk 2: Network Isolation Failure**
- Impact: Suspect VM gains internet access, potential malware spread
- Mitigation: Use Private/Internal virtual switches only, test isolation regularly, no gateway/DNS on isolated network

**Risk 3: Data Loss**
- Impact: Loss of evidence, incomplete analysis
- Mitigation: Regular snapshots, backup evidence files, document everything, use write-blockers

**Risk 4: Malware Escape**
- Impact: Host system compromise, data theft
- Mitigation: Network isolation, snapshots before analysis, antivirus on host, never execute unknown binaries on host

---

## Budget Considerations

### Estimated Costs

| Item | Cost | Source | Notes |
|------|------|--------|-------|
| Hypervisor License | $0 | Windows Pro | Included with OS |
| OS Licenses | $_______ | Microsoft/Academic | Required for VMs |
| Forensic Tools | $0 | Open Source | Using free tools |
| Hardware Upgrades | $_______ | Varies | If needed |
| **Total** | **$_______** | | |

---

## Additional Resources

**Documentation:**
- Hypervisor documentation: https://docs.microsoft.com/virtualization/
- Forensic tool guides: https://www.autopsy.com/support/, https://volatility3.readthedocs.io/
- Community forums: r/computerforensics, SANS Reading Room

---

## Verification & Sign-Off

**Requirements Review:**
- [ ] All requirements documented
- [ ] Resources available
- [ ] Licenses verified
- [ ] Ready to proceed with setup

**Reviewed By:** _______________________  
**Date:** October 10, 2025  
**Signature:** _______________________

---

**Document Status:** ☑ Draft  ☐ In Review  ☐ Approved  
**Next Review Date:** November 10, 2025
