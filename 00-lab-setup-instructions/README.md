# Lab Setup Instructions

**Project:** Digital Forensics Investigation Lab  
**Setup Date:** _______________________  
**Lab Administrator:** _______________________  
**Version:** 1.0

---

## Overview

This folder contains complete documentation for setting up the digital forensics investigation lab environment. Follow these instructions in order to build a functional, isolated lab environment for conducting forensic investigations.

---

## Setup Sequence

Follow these documents in order:

### Phase 1: Planning & Prerequisites
1. **lab-requirements.md** - Hardware and software requirements
2. **network-design.md** - Network architecture and isolation planning

### Phase 2: Infrastructure Setup
3. **hypervisor-setup.md** - Hyper-V/VMware/VirtualBox installation and configuration
4. **network-configuration.md** - Virtual switches, VLANs, and network isolation
5. **storage-configuration.md** - Storage setup for evidence and VMs

### Phase 3: Virtual Machine Creation
6. **vm-creation-log.md** - Detailed VM creation documentation
7. **forensic-workstation-setup.md** - Forensic analysis workstation configuration
8. **suspect-system-setup.md** - Target/suspect system creation
9. **evidence-server-setup.md** - Evidence storage server setup

### Phase 4: Tool Installation
10. **forensic-tools-installation.md** - Installation of forensic software and tools
11. **tool-verification.md** - Tool testing and validation

### Phase 5: Validation & Documentation
12. **lab-validation-checklist.md** - Complete validation of lab setup
13. **troubleshooting-log.md** - Issues encountered and resolutions
14. **lab-architecture-diagram.md** - Final network and system diagrams

---

## Quick Reference

### Lab Components Checklist

- [ ] Hypervisor installed and configured
- [ ] Virtual networks created and isolated
- [ ] Forensic workstation VM operational
- [ ] Suspect/target system VM created
- [ ] Evidence storage configured
- [ ] Network monitoring tools installed
- [ ] Forensic tools installed and verified
- [ ] Baseline snapshots created
- [ ] Documentation complete

### Critical Safety Measures

⚠️ **Network Isolation**
- Ensure suspect VMs are on isolated networks
- Prevent accidental internet connectivity from suspect systems
- Document all network connections

⚠️ **Evidence Integrity**
- Use write blockers for evidence drives
- Create forensic images before analysis
- Document all hash values

⚠️ **Snapshots & Backups**
- Create baseline snapshots before any analysis
- Document snapshot naming conventions
- Regular backup of evidence and documentation

---

## Lab Environment Details

**Host System:**
- OS: _______________________
- RAM: _______________________
- Storage: _______________________
- Processor: _______________________

**Hypervisor:**
- Platform: _______________________
- Version: _______________________

**Virtual Machines:**
1. Forensic Workstation: _______________________
2. Suspect System: _______________________
3. Evidence Server: _______________________
4. Other: _______________________

---

## Network Architecture Summary

**Virtual Networks:**
- Management Network: _______________________
- Analysis Network: _______________________
- Isolated Suspect Network: _______________________
- Evidence Transfer Network: _______________________

**IP Addressing Scheme:**
_[Document your IP addressing plan]_

---

## Screenshot Organization

Save all setup screenshots in:
`screenshots/lab-setup/`

Naming convention:
- `phase1-[component]-[description]-[date].png`
- `phase2-[component]-[description]-[date].png`
- etc.

---

## Support Resources

**Official Documentation:**
- Hyper-V: https://docs.microsoft.com/virtualization/
- SANS FOR508: https://www.sans.org/cyber-security-courses/advanced-incident-response-threat-hunting-training/
- NIST Computer Forensics Guide: https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-86.pdf

**Community Resources:**
- r/computerforensics
- Digital Forensics Discord
- SANS Reading Room

---

## Version History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | __________ | Initial lab setup | __________ |
| | | | |

---

**Document Owner:** _______________________  
**Last Updated:** _______________________  
**Review Date:** _______________________
