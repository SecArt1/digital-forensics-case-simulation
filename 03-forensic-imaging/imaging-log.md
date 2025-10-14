# Forensic Imaging Log

**Case Number:** CASE-2025-___________  
**Evidence Number:** CASE-2025-___-EV-___  
**Imaging Date:** _______________________  
**Examiner:** _______________________

---

## Pre-Imaging Information

### Source Device Details

**Device Type:** [ ] Hard Drive [ ] SSD [ ] USB Drive [ ] SD Card [ ] Mobile Device [ ] Other: _______

**Make:** _______________________  
**Model:** _______________________  
**Serial Number:** _______________________  
**Capacity:** _______________________  
**Interface:** [ ] SATA [ ] IDE [ ] USB [ ] NVMe [ ] Other: _______

**Physical Condition:**
- [ ] Excellent
- [ ] Good  
- [ ] Fair
- [ ] Poor
- [ ] Damaged

**Condition Notes:** _______________________

### Write Protection

**Write Blocker Used:** [ ] Yes [ ] No

**Write Blocker Details:**
- **Make/Model:** _______________________
- **Serial Number:** _______________________
- **Verification Test:** [ ] Passed [ ] Failed

**Screenshot:** `screenshots/week2/write-blocker-test-[timestamp].png`

---

## Imaging Workstation

### Hardware Configuration

**Computer Name:** _______________________  
**OS:** _______________________  
**CPU:** _______________________  
**RAM:** _______________________  
**Storage:** _______________________

### Software Used

**Imaging Software:** [ ] FTK Imager [ ] dd [ ] Arsenal Image Mounter [ ] Other: _______

**Version:** _______________________  
**License:** _______________________

**Screenshot:** `screenshots/week2/imaging-software-version-[timestamp].png`

---

## Imaging Process

### Imaging Configuration

**Image Type:** [ ] Physical/RAW [ ] Logical

**Image Format:** [ ] E01 (EnCase) [ ] DD (RAW) [ ] AFF [ ] Other: _______

**Compression:** [ ] None [ ] Fast [ ] Good [ ] Best  
**Encryption:** [ ] Yes [ ] No

**Segment Size:** _______________________  
**Block Size:** _______________________

### Imaging Parameters

**Start Date/Time:** _______________________  
**End Date/Time:** _______________________  
**Total Duration:** _______________________

**Screenshot:** `screenshots/week2/imaging-start-[timestamp].png`

---

## Source Device Information

### Device Geometry

**Total Sectors:** _______________________  
**Sector Size:** _______________________  
**Total Capacity (Bytes):** _______________________  
**Total Capacity (GB):** _______________________

**Partition Information:**

| Partition # | Type | Start Sector | Size | File System | Status |
|-------------|------|--------------|------|-------------|--------|
| __________ | ____ | ____________ | ____ | ___________ | ______ |
| __________ | ____ | ____________ | ____ | ___________ | ______ |
| __________ | ____ | ____________ | ____ | ___________ | ______ |
| __________ | ____ | ____________ | ____ | ___________ | ______ |

**Screenshot:** `screenshots/week2/partition-layout-[timestamp].png`

---

## Destination Information

### Image File Details

**Destination Path:** _______________________  
**Image File Name:** _______________________  
**Case Number (in metadata):** _______________________  
**Evidence Number (in metadata):** _______________________  
**Examiner Name (in metadata):** _______________________  
**Notes (in metadata):** _______________________

### Storage Media

**Destination Media:** [ ] Internal Drive [ ] External Drive [ ] Network Storage [ ] Other: _______

**Media Make/Model:** _______________________  
**Media Serial Number:** _______________________  
**Available Space (before):** _______________________  
**Available Space (after):** _______________________

---

## Hash Verification

### Source Device Hashes

**MD5:** _______________________  
**SHA-1:** _______________________  
**SHA-256:** _______________________

**Calculated by:** _______________________  
**Date/Time:** _______________________

### Image File Hashes

**MD5:** _______________________  
**SHA-1:** _______________________  
**SHA-256:** _______________________

**Calculated by:** _______________________  
**Date/Time:** _______________________

### Verification Result

**Hashes Match:** [ ] Yes [ ] No

**Verified by:**
- **Name:** _______________________
- **Signature:** _______________________
- **Date/Time:** _______________________

**Screenshot:** `screenshots/week2/hash-verification-[timestamp].png`

---

## Imaging Progress

### Progress Log

| Time | Sectors Imaged | % Complete | Read Errors | Notes |
|------|----------------|------------|-------------|-------|
| ____ | ______________ | __________ | ___________ | _____ |
| ____ | ______________ | __________ | ___________ | _____ |
| ____ | ______________ | __________ | ___________ | _____ |
| ____ | ______________ | __________ | ___________ | _____ |

**Screenshot:** `screenshots/week2/imaging-progress-[timestamp].png`

---

## Errors and Anomalies

### Read Errors

**Total Read Errors:** _______________________  
**Bad Sectors:** _______________________

**Error Details:**

| Sector Range | Error Type | Action Taken |
|--------------|-----------|--------------|
| ____________ | _________ | ____________ |
| ____________ | _________ | ____________ |
| ____________ | _________ | ____________ |

**Error Log Screenshot:** `screenshots/week2/imaging-errors-[timestamp].png`

### Anomalies Detected

**Anomalies:** [ ] Yes [ ] No

**Description:**
_[Describe any unusual findings during imaging]_

---

## Completion

### Image Verification

**Image Integrity Check:** [ ] Passed [ ] Failed

**Verification Method:** [ ] Hash Comparison [ ] Read Test [ ] Both

**Mounted Successfully:** [ ] Yes [ ] No

**Screenshot:** `screenshots/week2/image-mount-verification-[timestamp].png`

### File Information

**Number of Image Segments:** _______________________  
**Total Image Size:** _______________________  

**Image Segment Details:**

| Segment # | File Name | Size | Hash (MD5) |
|-----------|-----------|------|------------|
| _________ | _________ | ____ | __________ |
| _________ | _________ | ____ | __________ |
| _________ | _________ | ____ | __________ |

---

## Quality Assurance

### Peer Review

**Reviewed by:** _______________________  
**Review Date:** _______________________  
**Review Result:** [ ] Approved [ ] Requires Correction

**Reviewer Comments:**
_[Any comments or concerns]_

**Reviewer Signature:** _______________________

---

## Backup Information

### Image Backup

**Backup Created:** [ ] Yes [ ] No

**Backup Location:** _______________________  
**Backup Date/Time:** _______________________  
**Backup Verified:** [ ] Yes [ ] No

**Backup Hash (MD5):** _______________________

---

## Documentation

### Screenshots Captured

- [ ] Write blocker test
- [ ] Source device information
- [ ] Imaging software configuration
- [ ] Imaging start screen
- [ ] Imaging progress
- [ ] Imaging completion
- [ ] Hash verification
- [ ] Error log (if applicable)
- [ ] Image mount verification

**Total Screenshots:** _______________________  
**Screenshot Location:** `screenshots/week2/`

### Additional Documentation

**Documents Attached:**
- [ ] FTK Imager log file
- [ ] Hash calculation log
- [ ] Device photograph
- [ ] Other: _______________________

---

## Examiner Certification

I certify that the above information is true and accurate to the best of my knowledge. The imaging process was conducted in accordance with industry best practices and forensic standards.

**Examiner Name (Print):** _______________________  
**Examiner Signature:** _______________________  
**Date:** _______________________  
**Certification:** _______________________

---

## Supervisor Review

**Reviewed by:** _______________________  
**Title:** _______________________  
**Signature:** _______________________  
**Date:** _______________________

---

**Form Version:** IMG-2025-v1.0  
**Classification:** CONFIDENTIAL - FORENSIC EVIDENCE  
**Page ___ of ___**
