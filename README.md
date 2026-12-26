# 🔍 Digital Forensics Case Simulation & Laboratory

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status: Active](https://img.shields.io/badge/Status-Active-success.svg)]()
[![Lab: Operational](https://img.shields.io/badge/Lab-Operational-brightgreen.svg)]()

> **A comprehensive digital forensics laboratory environment and case documentation framework for hands-on cybersecurity education and investigation training.**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Evidence](#evidence)
- [Investigation Log](#investigation-log)
- [Project Structure](#project-structure)
- [Lab Environment](#lab-environment)
- [Getting Started](#getting-started)
- [Documentation Framework](#documentation-framework)
- [Forensic Workflow](#forensic-workflow)
- [Tools & Technologies](#tools--technologies)
- [Use Cases](#use-cases)
- [Contributing](#contributing)
- [Known Limitations](#known-limitations)
- [License](#license)

---

<a id="overview"></a>

## 🎯 Overview

This project provides a **complete digital forensics laboratory environment** and **structured case documentation framework** designed for:

- **Cybersecurity Education**: Hands-on learning of digital forensics methodologies
- **Incident Response Training**: Simulated security incident investigations
- **Malware Analysis**: Isolated environment for analyzing malicious software
- **Network Forensics**: Traffic capture and analysis using Security Onion
- **Documentation Practice**: Professional forensic reporting and chain of custody management

> 📌 **Where it stands:** the lab is built and tested. The case files in folders `01` to `06` and `chain-of-custody` are blank templates, ready for the first full investigation.

### Key Features

✅ **Fully Isolated Lab Environment** - Hyper-V-based virtual lab with network segmentation  
✅ **Network Security Monitoring** - Security Onion with IDS/IPS capabilities  
✅ **Malware Analysis Environment** - Isolated Windows VM for safe malware execution  
✅ **Linux Analysis Workstation** - REmnux with 200+ forensic tools  
✅ **Comprehensive Documentation** - Templates for every phase of forensic investigation  
✅ **Evidence Management** - Chain of custody and evidence tracking workflows  
✅ **Snapshot Management** - Lab reset capability for repeatable exercises

---

<a id="evidence"></a>

## 🔎 Evidence

What the lab does today, and where to check it:

| Claim | Result | Proof |
|-------|--------|-------|
| Networks are segmented | Separate management, analysis and isolated switches | [Switch list](screenshots/lab-setup/vswitch-verification-20251010.png) |
| Target has no internet | Ping test blocked, local network reachable | [VM log](00-lab-setup-instructions/vm-creation-log.md) |
| Target traffic is captured | 16 events from 10.10.2.50 in Security Onion | [VM log](00-lab-setup-instructions/vm-creation-log.md) |
| Zeek is logging | `zeek.conn` and `zeek.dns` records | [VM log](00-lab-setup-instructions/vm-creation-log.md) |
| Lab can be reset | Baseline snapshot for every VM | [VM log](00-lab-setup-instructions/vm-creation-log.md) |

![Hyper-V switches for the lab](screenshots/lab-setup/vswitch-verification-20251010.png)

---

<a id="investigation-log"></a>

## 🕵️ Investigation Log

Each investigation will follow the same path: **attack → traffic → detection → verdict → ATT&CK mapping → fix**.

| # | Scenario | ATT&CK | Status |
|---|----------|--------|--------|
| 001 | Network scan of the Windows VM | [T1046](https://attack.mitre.org/techniques/T1046/) | 🔜 Planned |
| 002 | RDP password guessing | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | 🔜 Planned |
| 003 | Beacon-like DNS traffic | [T1071.004](https://attack.mitre.org/techniques/T1071/004/) | 🔜 Planned |

---

<a id="project-structure"></a>

## 🏗️ Project Structure

```
digital-forensics-case-simulation/
│
├── 📁 00-lab-setup-instructions/          # Laboratory Setup & Configuration
│   ├── README.md                          # Master setup guide (14-phase process)
│   ├── LAB-QUICK-REFERENCE.md            # Quick reference for daily operations
│   ├── lab-requirements.md               # Hardware & software prerequisites
│   ├── network-design.md                 # Complete network architecture
│   ├── vm-creation-log.md                # Detailed VM configuration log
│   └── forensic-tools-installation.md    # Tool installation procedures
│
├── 📁 01-incident-response/               # Initial Incident Documentation
│   └── incident-report.md                # Initial incident report template
│
├── 📁 02-evidence-collection/             # Evidence Acquisition Phase
│   └── evidence-inventory.md             # Complete evidence catalog
│
├── 📁 03-forensic-imaging/                # Forensic Imaging Phase
│   └── imaging-log.md                    # Detailed imaging documentation
│
├── 📁 05-analysis/                        # Forensic Analysis Phase
│   ├── file-system-analysis.md           # File system examination
│   └── timeline-analysis.md              # Timeline reconstruction
│
├── 📁 06-final-report/                    # Final Reporting Phase
│   └── executive-summary.md              # Executive-level summary
│
├── 📁 chain-of-custody/                   # Evidence Custody Management
│   └── custody-forms.md                  # Chain of custody templates
│
├── 📁 screenshots/                        # Visual Documentation
│   └── lab-setup/                        # Lab configuration screenshots
│
├── PROJECT-INDEX.md                       # Quick reference index & checklist
└── README.md                              # This file
```

---

<a id="lab-environment"></a>

## 🧪 Lab Environment

### Architecture Overview

The lab consists of **three virtual machines** on **three isolated networks**:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Host Computer (Windows 11)                     │
│                                                                           │
│  ┌────────────────────┐  ┌────────────────────┐  ┌────────────────────┐│
│  │  Security Onion    │  │    Malware VM      │  │      REmnux        ││
│  │  ─────────────     │  │  ─────────────     │  │  ─────────────     ││
│  │  • Network Monitor │  │  • Windows 11 Pro  │  │  • Ubuntu-based    ││
│  │  • IDS/IPS         │  │  • Isolated        │  │  • 200+ Tools      ││
│  │  • 16GB RAM        │  │  • No Internet     │  │  • 200GB Evidence  ││
│  │  • 4 vCPU          │  │  • 8GB RAM         │  │  • 8GB RAM         ││
│  └────────┬───────────┘  └────────┬───────────┘  └────────┬───────────┘│
│           │                       │                       │              │
│  ┌────────┴────────┐     ┌───────┴────────┐     ┌────────┴───────────┐│
│  │  Management     │     │   Analysis     │     │    Management      ││
│  │  10.10.1.0/24   │     │  10.10.2.0/24  │     │    10.10.1.0/24    ││
│  │  (Internet via  │     │  (Isolated)    │     │  (Internet via NAT)││
│  │      NAT)       │     │                │     │                    ││
│  └─────────────────┘     └────────────────┘     └────────────────────┘│
│                                  │                                      │
│                          ┌───────┴────────┐                            │
│                          │   Isolated     │                            │
│                          │ 10.10.99.0/24  │                            │
│                          │ (Maximum       │                            │
│                          │  Isolation)    │                            │
│                          └────────────────┘                            │
└─────────────────────────────────────────────────────────────────────────┘
```

### Virtual Machines

#### 1. **Security Onion** (Network Security Monitor)
- **OS**: Security Onion 2.4.160 Desktop
- **Purpose**: Network monitoring, IDS/IPS, traffic analysis
- **Resources**: 4 vCPU, 16GB RAM, 120GB Storage
- **Network**: Management (10.10.1.10), Monitoring (bond0 - passive)
- **Components**: Elasticsearch, Kibana, Suricata, Zeek, Logstash, Wazuh
- **Access**: Web UI (https://10.10.1.10), SSH (onion@10.10.1.10)

#### 2. **Malware VM** (Isolated Analysis Environment)
- **OS**: Windows 11 Pro 22H2
- **Purpose**: Malware analysis, simulated compromised system
- **Resources**: 4 vCPU, 8GB RAM, 80GB Storage
- **Network**: Analysis (10.10.2.50), Isolated (10.10.99.50)
- **Internet**: ❌ NO (intentionally blocked for safety)
- **Monitoring**: All traffic captured by Security Onion via port mirroring

#### 3. **REmnux** (Linux Analysis Workstation)
- **OS**: REmnux v7 (Ubuntu 20.04 base)
- **Purpose**: Linux malware analysis, evidence storage
- **Resources**: 4 vCPU, 8GB RAM, 100GB System + 200GB Evidence
- **Network**: Management (10.10.1.20)
- **Internet**: ✅ YES (for tool updates)
- **Tools**: Volatility, YARA, radare2, NetworkMiner, Wireshark, and 200+ more

### Network Segmentation

| Network | Subnet | Purpose | Internet | Security Level |
|---------|--------|---------|----------|----------------|
| **Management** | 10.10.1.0/24 | VM management, updates, monitoring | ✅ YES (NAT) | Standard |
| **Analysis** | 10.10.2.0/24 | Isolated analysis environment | ❌ NO | High Isolation |
| **Isolated** | 10.10.99.0/24 | Maximum isolation for dangerous malware | ❌ NO | Maximum Isolation |

### Port Mirroring Configuration

Security Onion **captures all traffic** from the Malware VM using Hyper-V port mirroring:
- **Destination**: Security Onion (Analysis network adapter)
- **Source**: Malware VM (Analysis network adapter)
- **Status**: ✅ Verified on October 12, 2025: 16 events captured from 10.10.2.50, with Zeek connection and DNS logs

---

<a id="getting-started"></a>

## 🚀 Getting Started

### Prerequisites

**Hardware Requirements:**
- CPU: 8+ cores (12+ recommended)
- RAM: 32GB minimum (64GB recommended)
- Storage: 500GB+ available space
- Virtualization: Intel VT-x or AMD-V enabled in BIOS

**Software Requirements:**
- Windows 10/11 Professional (for Hyper-V)
- Hyper-V enabled
- PowerShell 5.1 or later
- Git (for version control)

### Quick Start Guide

#### 1. **Clone the Repository**

```bash
git clone git@github.com:SecArt1/digital-forensics-case-simulation.git
cd digital-forensics-case-simulation
```

#### 2. **Set Up the Lab Environment**

Follow the comprehensive setup guide in the `00-lab-setup-instructions/` folder:

```powershell
# Navigate to lab setup instructions
cd 00-lab-setup-instructions

# Follow README.md for 14-phase setup process
# Start with: lab-requirements.md
# Then: network-design.md
# Then: vm-creation-log.md
```

**📖 Essential Reading:**
- [`README.md`](00-lab-setup-instructions/README.md) - Master setup guide
- [`LAB-QUICK-REFERENCE.md`](00-lab-setup-instructions/LAB-QUICK-REFERENCE.md) - Quick reference for operations
- [`network-design.md`](00-lab-setup-instructions/network-design.md) - Network configuration details

#### 3. **Start the Lab**

```powershell
# Start all VMs
Start-VM -Name "Security Onion"
Start-VM -Name "Malware VM"
Start-VM -Name "REmnux"

# Verify lab status
Get-VM | Where-Object {$_.Name -match "Security Onion|Malware VM|REmnux"}
```

#### 4. **Access Security Onion**

```
Web UI: https://10.10.1.10
SSH: ssh onion@10.10.1.10
```

#### 5. **Begin Your Investigation**

Start with Phase 1: Incident Response
```
01-incident-response/incident-report.md
```

---

<a id="documentation-framework"></a>

## 📚 Documentation Framework

This project provides a **comprehensive documentation framework** following industry-standard forensic methodologies.

### Investigation Phases

#### **Phase 1: Incident Response** (Week 1)
- Initial incident discovery and reporting
- Preliminary assessment
- Incident scope determination
- Evidence identification

**Documents:**
- `01-incident-response/incident-report.md`

---

#### **Phase 2: Evidence Collection** (Week 1)
- Physical evidence acquisition
- Digital evidence collection
- Chain of custody initiation
- Evidence inventory creation

**Documents:**
- `02-evidence-collection/evidence-inventory.md`
- `chain-of-custody/custody-forms.md`

---

#### **Phase 3: Forensic Imaging** (Week 2)
- Write blocker verification
- Forensic image creation (E01/DD format)
- Hash calculation and verification (MD5, SHA-256)
- Imaging log documentation

**Documents:**
- `03-forensic-imaging/imaging-log.md`

---

#### **Phase 4: Data Recovery** (Week 2)
- Deleted file recovery
- Unallocated space analysis
- File carving
- Recovery verification

**Documents:** not added yet

---

#### **Phase 5: Forensic Analysis** (Week 3)
- File system examination
- Registry analysis (Windows)
- Artifact extraction
- Timeline creation
- Network traffic analysis
- Memory forensics

**Documents:**
- `05-analysis/file-system-analysis.md`
- `05-analysis/timeline-analysis.md`

---

#### **Phase 6: Reporting & Testimony** (Week 4)
- Executive summary creation
- Technical report writing
- Expert testimony preparation
- Case closure documentation

**Documents:**
- `06-final-report/executive-summary.md`

---

<a id="forensic-workflow"></a>

## 🔬 Forensic Workflow

### Standard Operating Procedure

```
1. INCIDENT RESPONSE
   ├── Receive incident notification
   ├── Document initial observations
   ├── Assess scope and impact
   └── Identify evidence sources
   
2. EVIDENCE COLLECTION
   ├── Photograph scene/system
   ├── Document system state
   ├── Collect volatile data
   ├── Secure physical evidence
   └── Initiate chain of custody
   
3. FORENSIC IMAGING
   ├── Verify write blocker
   ├── Create forensic image
   ├── Calculate hash values
   ├── Verify image integrity
   └── Document imaging process
   
4. DATA RECOVERY
   ├── Mount forensic image
   ├── Recover deleted files
   ├── Carve unallocated space
   ├── Extract artifacts
   └── Catalog recovered data
   
5. ANALYSIS
   ├── File system examination
   ├── Registry analysis
   ├── Timeline creation
   ├── Artifact correlation
   ├── Network traffic analysis
   └── Memory forensics
   
6. REPORTING
   ├── Compile findings
   ├── Create executive summary
   ├── Write technical report
   ├── Prepare testimony materials
   └── Close case documentation
```

---

<a id="tools--technologies"></a>

## 🛠️ Tools & Technologies

### Forensic Analysis Tools

| Category | Tool | Purpose | Lab Location |
|----------|------|---------|--------------|
| **Network Monitoring** | Security Onion | IDS/IPS, traffic analysis | Security Onion VM |
| **Network Analysis** | Wireshark | Packet capture and analysis | REmnux, Security Onion |
| **Network Forensics** | Zeek (Bro) | Network security monitoring | Security Onion |
| **Intrusion Detection** | Suricata | IDS/IPS | Security Onion |
| **Disk Imaging** | FTK Imager | Forensic disk imaging | Manual installation |
| **File Analysis** | Autopsy | File system analysis | Manual installation |
| **Memory Forensics** | Volatility | RAM analysis | REmnux |
| **Registry Analysis** | RegRipper | Windows Registry parsing | REmnux |
| **Malware Analysis** | YARA | Pattern matching | REmnux |
| **Reverse Engineering** | radare2 | Binary analysis | REmnux |
| **File Carving** | Scalpel/Foremost | Deleted file recovery | REmnux |
| **Timeline Analysis** | log2timeline/Plaso | Timeline creation | REmnux |

### Virtualization

- **Hypervisor**: Microsoft Hyper-V
- **Snapshot Management**: Hyper-V checkpoints for lab reset
- **Network Virtualization**: Internal and Private virtual switches

### Documentation Tools

- **Markdown**: All documentation in plain text format
- **Git**: Version control for documentation
- **PowerShell**: Lab automation and management scripts

---

<a id="use-cases"></a>

## 💡 Use Cases

### 1. **Educational Training**
- Learn digital forensics methodologies
- Practice evidence handling procedures
- Understand chain of custody requirements
- Develop technical reporting skills

### 2. **Incident Response Simulation**
- Simulate security incident scenarios
- Practice containment and analysis
- Develop incident response playbooks
- Test response procedures

### 3. **Malware Analysis**
- Safely execute malware samples
- Analyze malicious behavior
- Extract indicators of compromise (IOCs)
- Understand attack techniques

### 4. **Network Forensics**
- Capture and analyze network traffic
- Detect suspicious network activity
- Investigate network-based attacks
- Correlate network and host evidence

### 5. **Certification Preparation**
- GCFE (GIAC Certified Forensic Examiner)
- GCFA (GIAC Certified Forensic Analyst)
- EnCE (EnCase Certified Examiner)
- CHFI (Computer Hacking Forensic Investigator)

---

## 📊 Lab Management

### Snapshot Strategy

All VMs have baseline snapshots for easy lab reset:

```powershell
# List all snapshots
Get-VMSnapshot -VMName "*" | Format-Table VMName, Name, CreationTime

# Restore all VMs to baseline
Get-VMSnapshot -VMName "Security Onion" -Name "Baseline-Configured-20251012" | Restore-VMSnapshot -Confirm:$false
Get-VMSnapshot -VMName "Malware VM" -Name "Baseline-Configured-20251012" | Restore-VMSnapshot -Confirm:$false
Get-VMSnapshot -VMName "REmnux" -Name "Baseline-Configured-20251012" | Restore-VMSnapshot -Confirm:$false
```

### Health Checks

```powershell
# Verify all VMs are running
Get-VM | Where-Object {$_.Name -match "Security Onion|Malware VM|REmnux"}

# Check network configuration
Get-VMNetworkAdapter -VMName "Security Onion" | Format-Table VMName, SwitchName, IPAddresses

# Verify port mirroring
Get-VMNetworkAdapter -VMName "Security Onion" | Select-Object VMName, PortMirroringMode
Get-VMNetworkAdapter -VMName "Malware VM" | Select-Object VMName, PortMirroringMode
```

---

## 🎓 Learning Path

### Beginner (Week 1-2)
1. Set up the lab environment
2. Learn basic forensic concepts
3. Practice evidence collection
4. Create forensic images
5. Verify hash values

### Intermediate (Week 3-4)
1. File system analysis
2. Windows Registry examination
3. Timeline creation
4. Network traffic analysis
5. Technical report writing

### Advanced (Week 5+)
1. Memory forensics
2. Malware analysis
3. Anti-forensics detection
4. Complex timeline correlation
5. Expert testimony preparation

---

<a id="contributing"></a>

## 🤝 Contributing

Contributions are welcome! This project can be improved in many ways:

### How to Contribute

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/new-scenario`
3. **Make your changes**
4. **Commit**: `git commit -m "Add new incident scenario"`
5. **Push**: `git push origin feature/new-scenario`
6. **Create a Pull Request**

### Contribution Ideas

- 📝 Additional case scenarios
- 🛠️ Tool installation scripts
- 📊 Analysis templates
- 🎓 Training exercises
- 📚 Documentation improvements
- 🐛 Bug fixes
- ✨ Feature enhancements

---

## 📖 Additional Resources

### Standards & Guidelines
- **NIST SP 800-86**: Guide to Integrating Forensic Techniques into Incident Response
- **ISO/IEC 27037:2012**: Guidelines for identification, collection, acquisition and preservation
- **RFC 3227**: Guidelines for Evidence Collection and Archiving

### Recommended Reading
- "File System Forensic Analysis" by Brian Carrier
- "The Art of Memory Forensics" by Michael Hale Ligh et al.
- "Practical Malware Analysis" by Michael Sikorski and Andrew Honig
- "Network Forensics" by Sherri Davidoff and Jonathan Ham

### Online Resources
- [SANS Digital Forensics & Incident Response](https://www.sans.org/cyber-security-courses/digital-forensics/)
- [Autopsy Documentation](https://sleuthkit.org/autopsy/docs/)
- [Security Onion Documentation](https://docs.securityonion.net/)

---

## 🔒 Security & Legal Considerations

### ⚠️ Important Warnings

1. **Malware Handling**: This lab is designed for **controlled malware analysis**. The Malware VM has NO internet access by design. Never connect it to the internet.

2. **Evidence Integrity**: Always use write blockers when working with original evidence. Never modify original evidence.

3. **Legal Compliance**: Only analyze systems and data you have explicit permission to investigate. Unauthorized access is illegal.

4. **Data Privacy**: Handle sensitive data according to applicable privacy laws (GDPR, HIPAA, etc.).

5. **Chain of Custody**: Maintain proper chain of custody documentation for any evidence that may be used in legal proceedings.

---

<a id="known-limitations"></a>

## 🚧 Known Limitations

- No full investigation has been run yet, so the case files are still templates.
- Some screenshots named in the VM log were not saved to this repository.
- The lab covers one Windows target, so it can't show movement between machines.
- This is a home lab, not a production SOC.

---

<a id="license"></a>

## 📄 License

This project is licensed under the [**MIT License**](https://opensource.org/licenses/MIT).

```
MIT License

Copyright (c) 2025 Mohamed Elawady

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files...
```

---

## 👥 Authors & Acknowledgments

**Project Creator**: [Mohamed Elawady](https://github.com/SecArt1)  
**Lab Setup Date**: October 10-12, 2025  
**Last Updated**: December 26, 2026

### Acknowledgments

- **Security Onion** team for the comprehensive NIDS platform
- **REmnux** project for the malware analysis toolkit
- **The SANS Institute** for digital forensics training resources
- **The Sleuth Kit** and **Autopsy** teams for open-source forensic tools
- The **digital forensics community** for sharing knowledge and best practices

---

## 📞 Support & Contact

### Getting Help

- **Documentation Issues**: Open an issue on GitHub
- **Lab Setup Problems**: Check `00-lab-setup-instructions/LAB-QUICK-REFERENCE.md`
- **Troubleshooting**: See troubleshooting section in lab documentation

### Project Links

- **GitHub Repository**: [https://github.com/SecArt1/digital-forensics-case-simulation](https://github.com/SecArt1/digital-forensics-case-simulation)
- **Issues**: Report bugs or request features via GitHub Issues

---

## 🎯 Project Status

**Current Status**: ✅ **Lab built and tested**, first investigation not started

- [x] Lab environment configured
- [x] Virtual machines deployed
- [x] Network segmentation implemented
- [x] Security Onion monitoring active
- [x] Port mirroring verified
- [x] Documentation framework created
- [x] Snapshot baselines established
- [x] Initial GitHub commit completed

### Roadmap

- [ ] Run an attack on the Windows VM and find it in Security Onion
- [ ] Complete the case files with real findings
- [ ] Additional incident scenarios
- [ ] Automated lab setup scripts
- [ ] Docker/Vagrant deployment options
- [ ] Pre-configured malware samples (safe)
- [ ] Video tutorials
- [ ] Interactive exercises
- [ ] Certification exam prep materials

---

## 📝 Version History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0.1 | Dec 26, 2026 | Corrected file lists and project status | Mohamed Elawady |
| 1.0.0 | Oct 14, 2025 | Initial release with complete lab setup and documentation framework | Mohamed Elawady |
| 0.9.0 | Oct 12, 2025 | Lab environment fully configured and tested | Mohamed Elawady |
| 0.5.0 | Oct 10, 2025 | Project structure and templates created | Mohamed Elawady |

---

<div align="center">

**⭐ Star this repository if you find it useful! ⭐**

**🔍 Happy Investigating! 🔍**

---

Made with ❤️ for the Digital Forensics Community

</div>
