# Forensic Tools Installation Guide

**Document Version:** 1.0  
**Date Started:** _______________________  
**Installed By:** _______________________  
**Target System:** Forensic Workstation VM

---

## Installation Overview

**Total Tools to Install:** _______________  
**Installation Method:** _______________ (Manual / Scripted / Package Manager)  
**Installation Directory:** _______________

---

## Pre-Installation Checklist

- [ ] Forensic workstation VM fully updated
- [ ] Baseline snapshot created
- [ ] Internet connectivity verified
- [ ] Sufficient storage space available
- [ ] Administrator privileges available
- [ ] Installation media downloaded and verified

---

## Tool Category 1: Disk Imaging & Acquisition

### FTK Imager

**Version:** _______________  
**Download Source:** https://accessdata.com/product-download  
**File Name:** _______________  
**SHA-256 Hash:** _______________

**Installation Steps:**
1. Download installer: _______________
2. Verify hash: _______________
3. Run installer: _______________
4. Accept license: _______________
5. Choose installation path: _______________
6. Complete installation: _______________

**Installation Path:** _______________  
**Installation Date:** _______________  
**Installation Time:** _______________

**Verification:**
```powershell
# Check installation
Test-Path "C:\Program Files\AccessData\FTK Imager\FTK Imager.exe"
```

**Screenshot:** `screenshots/lab-setup/ftk-imager-install-[date].png`

**Test Run:**
- [ ] Application launches successfully
- [ ] Can create E01 image
- [ ] Can mount evidence files

---

### Arsenal Image Mounter

**Version:** _______________  
**Download Source:** https://arsenalrecon.com/  
**File Name:** _______________  
**SHA-256 Hash:** _______________

**Installation Steps:**
1. Download installer: _______________
2. Verify hash: _______________
3. Run installer as Administrator: _______________
4. Install driver components: _______________
5. Reboot if required: _______________

**Installation Path:** _______________  
**Installation Date:** _______________

**Screenshot:** `screenshots/lab-setup/arsenal-image-mounter-install-[date].png`

**Test Run:**
- [ ] Application launches
- [ ] Can mount forensic images read-only
- [ ] Write-blocking verified

---

## Tool Category 2: Forensic Analysis Suites

### Autopsy

**Version:** _______________  
**Download Source:** https://www.autopsy.com/download/  
**File Name:** _______________  
**SHA-256 Hash:** _______________

**Prerequisites:**
- [ ] Java Runtime Environment (JRE) installed
- [ ] PostgreSQL (if multi-user) installed

**Installation Steps:**
1. Install Java JRE: _______________
2. Download Autopsy installer: _______________
3. Verify hash: _______________
4. Run installer: _______________
5. Configure case directory: _______________
6. Install Sleuth Kit: _______________

**Installation Path:** _______________  
**Case Storage Path:** _______________  
**Installation Date:** _______________

**Configuration:**
- Case directory: _______________
- Temp directory: _______________
- Log directory: _______________

**Screenshot:** `screenshots/lab-setup/autopsy-install-[date].png`

**Test Run:**
- [ ] Application launches
- [ ] Can create new case
- [ ] All modules load correctly
- [ ] Can add data source

---

### X-Ways Forensics (If Licensed)

**Version:** _______________  
**License Key:** _______________ (Keep secure!)  
**Download Source:** _______________  
**File Name:** _______________

**Installation Steps:**
1. Download installer: _______________
2. Extract files: _______________
3. Run as Administrator: _______________
4. Enter license key: _______________
5. Configure viewer components: _______________

**Installation Path:** _______________  
**Installation Date:** _______________

**Screenshot:** `screenshots/lab-setup/xways-install-[date].png`

---

## Tool Category 3: Memory Analysis

### Volatility Framework

**Version:** _______________ (Volatility 3 recommended)  
**Download Source:** https://github.com/volatilityfoundation/volatility3  
**Installation Method:** _______________ (Git Clone / Standalone)

**Prerequisites:**
- [ ] Python 3.8+ installed
- [ ] pip installed

**Installation Steps:**

**Method 1: Git Clone**
```powershell
cd C:\Tools
git clone https://github.com/volatilityfoundation/volatility3.git
cd volatility3
pip install -r requirements.txt
```

**Method 2: Standalone**
```powershell
# Download standalone executable
# Extract to C:\Tools\Volatility3
```

**Installation Path:** _______________  
**Python Version:** _______________  
**Installation Date:** _______________

**Verification:**
```powershell
python vol.py --help
# Or
vol.exe --help
```

**Screenshot:** `screenshots/lab-setup/volatility-install-[date].png`

**Test Run:**
- [ ] Can list plugins
- [ ] Can analyze sample memory dump
- [ ] All required dependencies installed

---

### Rekall (Optional)

**Version:** _______________  
**Download Source:** https://github.com/google/rekall  
**Installation Method:** pip

**Installation Steps:**
```powershell
pip install rekall
```

**Installation Date:** _______________

**Verification:**
```powershell
rekall --version
```

---

## Tool Category 4: Registry Analysis

### RegRipper

**Version:** _______________  
**Download Source:** https://github.com/keydet89/RegRipper3.0  
**File Name:** _______________

**Prerequisites:**
- [ ] Perl installed (Strawberry Perl recommended)

**Installation Steps:**
1. Install Strawberry Perl: _______________
2. Download RegRipper: _______________
3. Extract to C:\Tools\RegRipper: _______________
4. Verify plugins directory: _______________

**Installation Path:** _______________  
**Perl Version:** _______________  
**Installation Date:** _______________

**Screenshot:** `screenshots/lab-setup/regripper-install-[date].png`

**Test Run:**
```powershell
perl rip.pl -h
```

- [ ] Can run successfully
- [ ] Plugins load correctly

---

### Registry Explorer (Eric Zimmerman Tools)

**Version:** _______________  
**Download Source:** https://ericzimmerman.github.io/  
**File Name:** _______________

**Installation Steps:**
1. Download Registry Explorer: _______________
2. Extract to C:\Tools\EricZimmermanTools: _______________
3. Download .NET Runtime (if needed): _______________

**Installation Path:** _______________  
**Installation Date:** _______________

**Screenshot:** `screenshots/lab-setup/registry-explorer-install-[date].png`

**Test Run:**
- [ ] Application launches
- [ ] Can load registry hives
- [ ] Can search and bookmark

---

## Tool Category 5: Network Analysis

### Wireshark

**Version:** _______________  
**Download Source:** https://www.wireshark.org/download.html  
**File Name:** _______________  
**SHA-256 Hash:** _______________

**Installation Steps:**
1. Download installer: _______________
2. Verify hash: _______________
3. Run installer: _______________
4. Install WinPcap/Npcap: _______________
5. Complete installation: _______________

**Installation Path:** _______________  
**Capture Driver:** _______________ (Npcap / WinPcap)  
**Installation Date:** _______________

**Screenshot:** `screenshots/lab-setup/wireshark-install-[date].png`

**Test Run:**
- [ ] Application launches
- [ ] Can capture on local interface
- [ ] Can read PCAP files

---

### NetworkMiner

**Version:** _______________ (Free / Professional)  
**Download Source:** https://www.netresec.com/?page=NetworkMiner  
**File Name:** _______________

**Prerequisites:**
- [ ] .NET Framework installed

**Installation Steps:**
1. Download ZIP file: _______________
2. Extract to C:\Tools\NetworkMiner: _______________
3. Run NetworkMiner.exe: _______________

**Installation Path:** _______________  
**Installation Date:** _______________

**Screenshot:** `screenshots/lab-setup/networkminer-install-[date].png`

**Test Run:**
- [ ] Application launches
- [ ] Can parse PCAP files
- [ ] Can extract files from traffic

---

## Tool Category 6: File Analysis

### HxD Hex Editor

**Version:** _______________  
**Download Source:** https://mh-nexus.de/en/hxd/  
**File Name:** _______________

**Installation Steps:**
1. Download installer: _______________
2. Run installer: _______________
3. Complete setup: _______________

**Installation Path:** _______________  
**Installation Date:** _______________

**Screenshot:** `screenshots/lab-setup/hxd-install-[date].png`

---

### ExifTool

**Version:** _______________  
**Download Source:** https://exiftool.org/  
**File Name:** _______________

**Installation Steps:**
1. Download Windows Executable: _______________
2. Rename to exiftool.exe: _______________
3. Place in C:\Tools\ExifTool: _______________
4. Add to PATH (optional): _______________

**Installation Path:** _______________  
**Installation Date:** _______________

**Verification:**
```powershell
exiftool -ver
```

**Screenshot:** `screenshots/lab-setup/exiftool-install-[date].png`

---

## Tool Category 7: Timeline Analysis

### Plaso (log2timeline)

**Version:** _______________  
**Download Source:** https://github.com/log2timeline/plaso  
**Installation Method:** pip

**Installation Steps:**
```powershell
pip install plaso
```

**Installation Date:** _______________

**Verification:**
```powershell
log2timeline.py --version
psort.py --version
```

**Screenshot:** `screenshots/lab-setup/plaso-install-[date].png`

---

## Tool Category 8: Hashing & Verification

### HashCalc

**Version:** _______________  
**Download Source:** _______________  
**File Name:** _______________

**Installation Steps:**
1. Download: _______________
2. Extract/Install: _______________

**Installation Path:** _______________  
**Installation Date:** _______________

---

### md5deep / hashdeep

**Version:** _______________  
**Download Source:** https://github.com/jessek/hashdeep  
**File Name:** _______________

**Installation Steps:**
1. Download Windows binaries: _______________
2. Extract to C:\Tools\hashdeep: _______________
3. Add to PATH: _______________

**Installation Path:** _______________  
**Installation Date:** _______________

**Verification:**
```powershell
hashdeep -v
md5deep -v
```

**Screenshot:** `screenshots/lab-setup/hashdeep-install-[date].png`

---

## Tool Category 9: Utilities

### 7-Zip

**Version:** _______________  
**Download Source:** https://www.7-zip.org/  
**File Name:** _______________

**Installation Steps:**
1. Download installer: _______________
2. Run installer: _______________

**Installation Date:** _______________

---

### Notepad++

**Version:** _______________  
**Download Source:** https://notepad-plus-plus.org/  
**File Name:** _______________

**Installation Steps:**
1. Download installer: _______________
2. Run installer: _______________

**Installation Date:** _______________

---

### Python 3

**Version:** _______________  
**Download Source:** https://www.python.org/downloads/  
**File Name:** _______________

**Installation Steps:**
1. Download installer: _______________
2. Run installer: _______________
3. **CHECK:** Add Python to PATH
4. Install pip: _______________

**Installation Path:** _______________  
**Installation Date:** _______________

**Verification:**
```powershell
python --version
pip --version
```

**Screenshot:** `screenshots/lab-setup/python-install-[date].png`

---

## Tool Category 10: Sysinternals Suite

**Version:** _______________  
**Download Source:** https://docs.microsoft.com/sysinternals/  
**Download Method:** _______________ (Web / Windows Store)

**Installation Steps:**

**Method 1: Direct Download**
```powershell
# Download entire suite
# Extract to C:\Tools\Sysinternals
```

**Method 2: Live Access**
```powershell
# Access from \\live.sysinternals.com\tools
net use S: \\live.sysinternals.com\tools
```

**Installation Path:** _______________  
**Installation Date:** _______________

**Key Tools Verified:**
- [ ] Process Explorer
- [ ] Process Monitor
- [ ] Autoruns
- [ ] TCPView
- [ ] Strings
- [ ] PsExec

**Screenshot:** `screenshots/lab-setup/sysinternals-install-[date].png`

---

## Installation Summary

### Tools Installed

| Tool Name | Version | Installation Path | Status | Date |
|-----------|---------|-------------------|--------|------|
| FTK Imager | _______ | ________________ | ______ | ____ |
| Arsenal Image Mounter | _______ | ________________ | ______ | ____ |
| Autopsy | _______ | ________________ | ______ | ____ |
| Volatility | _______ | ________________ | ______ | ____ |
| RegRipper | _______ | ________________ | ______ | ____ |
| Wireshark | _______ | ________________ | ______ | ____ |
| NetworkMiner | _______ | ________________ | ______ | ____ |
| HxD | _______ | ________________ | ______ | ____ |
| ExifTool | _______ | ________________ | ______ | ____ |
| Plaso | _______ | ________________ | ______ | ____ |
| HashDeep | _______ | ________________ | ______ | ____ |
| Python 3 | _______ | ________________ | ______ | ____ |
| Sysinternals | _______ | ________________ | ______ | ____ |

---

## Environment Configuration

### PATH Environment Variable

**Tools Added to PATH:**
```
C:\Tools\ExifTool
C:\Tools\hashdeep
C:\Tools\Volatility3
C:\Tools\Sysinternals
_______________
```

**Set PATH Command:**
```powershell
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\Tools\ExifTool", "Machine")
```

**Screenshot:** `screenshots/lab-setup/path-configuration-[date].png`

---

### Working Directories

**Evidence Directory:** _______________  
**Case Work Directory:** _______________  
**Output Directory:** _______________  
**Temporary Directory:** _______________

**Create Directories:**
```powershell
New-Item -Path "C:\Forensics\Evidence" -ItemType Directory
New-Item -Path "C:\Forensics\Cases" -ItemType Directory
New-Item -Path "C:\Forensics\Output" -ItemType Directory
New-Item -Path "C:\Forensics\Temp" -ItemType Directory
```

---

## Post-Installation Snapshot

**Snapshot Name:** ForensicWS-ToolsInstalled-[DATE]  
**Snapshot Date:** _______________  
**Snapshot Description:** All forensic tools installed and verified

**Create Snapshot:**
```powershell
Checkpoint-VM -Name "ForensicWorkstation" -SnapshotName "ToolsInstalled-20251010"
```

**Screenshot:** `screenshots/lab-setup/tools-installed-snapshot-[date].png`

---

## Validation & Testing

### Tool Functionality Tests

**Test 1: Disk Imaging**
- [ ] FTK Imager can create E01 image
- [ ] Arsenal Image Mounter can mount image read-only

**Test 2: Forensic Analysis**
- [ ] Autopsy can ingest disk image
- [ ] Can run keyword search

**Test 3: Memory Analysis**
- [ ] Volatility can list processes from memory dump
- [ ] Can extract artifacts

**Test 4: Registry Analysis**
- [ ] RegRipper can parse SYSTEM hive
- [ ] Registry Explorer can load and search hives

**Test 5: Network Analysis**
- [ ] Wireshark can capture traffic
- [ ] NetworkMiner can parse PCAP

---

## Troubleshooting Log

### Installation Issues

**Issue 1:**
- Tool: _______________
- Problem: _______________
- Solution: _______________
- Resolution Date: _______________

**Issue 2:**
- Tool: _______________
- Problem: _______________
- Solution: _______________
- Resolution Date: _______________

---

## Update Strategy

### Tool Update Schedule

**Update Frequency:** _______________ (Monthly / Quarterly / As Needed)  
**Update Responsibility:** _______________  
**Update Documentation:** _______________

**Pre-Update Steps:**
- [ ] Create VM snapshot
- [ ] Document current versions
- [ ] Test critical functionality

---

## Final Validation

**All Tools Installed:** ☐ Yes  ☐ No  
**All Tools Tested:** ☐ Yes  ☐ No  
**Environment Configured:** ☐ Yes  ☐ No  
**Snapshot Created:** ☐ Yes  ☐ No  
**Documentation Complete:** ☐ Yes  ☐ No

**Validated By:** _______________________  
**Date:** _______________________  
**Signature:** _______________________

---

**Document Status:** ☐ Draft  ☐ In Review  ☐ Approved  
**Next Review Date:** _______________________
