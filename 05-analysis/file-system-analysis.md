# File System Analysis Report

**Case Number:** CASE-2025-___________  
**Evidence Number:** CASE-2025-___-EV-___  
**Analysis Date:** _______________________  
**Examiner:** _______________________

---

## Executive Summary

**Image Analyzed:** _______________________  
**File System Type:** [ ] NTFS [ ] FAT32 [ ] exFAT [ ] EXT4 [ ] HFS+ [ ] APFS [ ] Other: _______  
**Total Capacity:** _______________________  
**Used Space:** _______________________  
**Free Space:** _______________________

**Key Findings:**
1. _______________________
2. _______________________
3. _______________________

---

## File System Structure

### Volume Information

**Volume Name:** _______________________  
**Volume Serial Number:** _______________________  
**File System Version:** _______________________  
**Cluster Size:** _______________________  
**Total Clusters:** _______________________

**Screenshot:** `screenshots/week3/volume-information-[timestamp].png`

### Partition Analysis

**Partition Table Type:** [ ] MBR [ ] GPT

| Partition | Type | Start | Size | File System | Boot | Status |
|-----------|------|-------|------|-------------|------|--------|
| _________ | ____ | _____ | ____ | ___________ | ____ | ______ |
| _________ | ____ | _____ | ____ | ___________ | ____ | ______ |
| _________ | ____ | _____ | ____ | ___________ | ____ | ______ |

**Screenshot:** `screenshots/week3/partition-table-[timestamp].png`

---

## Deleted Files Analysis

### Deleted Files Recovery

**Total Deleted Files:** _______________________  
**Recoverable Files:** _______________________  
**Partially Recoverable:** _______________________  
**Overwritten Files:** _______________________

**Screenshot:** `screenshots/week3/deleted-files-overview-[timestamp].png`

### Significant Deleted Files

| File Name | Size | Deleted Date/Time | Location | Recoverability | Significance |
|-----------|------|-------------------|----------|----------------|--------------|
| _________ | ____ | _________________ | ________ | ______________ | ____________ |
| _________ | ____ | _________________ | ________ | ______________ | ____________ |
| _________ | ____ | _________________ | ________ | ______________ | ____________ |
| _________ | ____ | _________________ | ________ | ______________ | ____________ |

**Screenshot:** `screenshots/week3/significant-deleted-files-[timestamp].png`

---

## File Metadata Analysis

### Timestamp Analysis

**Key Timestamp Discrepancies:**

| File Path | Created | Modified | Accessed | Anomaly |
|-----------|---------|----------|----------|---------|
| _________ | _______ | ________ | ________ | _______ |
| _________ | _______ | ________ | ________ | _______ |
| _________ | _______ | ________ | ________ | _______ |

**Screenshot:** `screenshots/week3/timestamp-analysis-[timestamp].png`

### File Attributes

**Hidden Files Found:** _______________________  
**System Files Found:** _______________________  
**Encrypted Files Found:** _______________________  
**Compressed Files Found:** _______________________

**Notable Attributes:**
_[Describe unusual file attributes]_

---

## Directory Structure Analysis

### User Profile Analysis

**User Accounts Identified:**

| Username | Profile Path | Last Login | Profile Size | Status |
|----------|-------------|-----------|--------------|--------|
| ________ | ___________ | _________ | ____________ | ______ |
| ________ | ___________ | _________ | ____________ | ______ |
| ________ | ___________ | _________ | ____________ | ______ |

**Screenshot:** `screenshots/week3/user-profiles-[timestamp].png`

### Application Data

**Applications Installed:**

| Application | Version | Install Date | Last Used | Data Location |
|-------------|---------|--------------|-----------|---------------|
| ___________ | _______ | ____________ | _________ | _____________ |
| ___________ | _______ | ____________ | _________ | _____________ |
| ___________ | _______ | ____________ | _________ | _____________ |

---

## File Carving Results

### Carved Files

**Total Files Carved:** _______________________  
**File Types Recovered:** _______________________

| File Type | Count | Total Size | Location |
|-----------|-------|------------|----------|
| _________ | _____ | __________ | ________ |
| _________ | _____ | __________ | ________ |
| _________ | _____ | __________ | ________ |

**Screenshot:** `screenshots/week3/file-carving-results-[timestamp].png`

### Significant Carved Evidence

**Evidence Description:**
_[Describe important carved files]_

**Screenshot:** `screenshots/week3/carved-evidence-[timestamp].png`

---

## Slack Space Analysis

### Unallocated Space

**Total Unallocated Space:** _______________________  
**Analyzed Unallocated Space:** _______________________  
**Files in Slack Space:** _______________________

**Findings:**
_[Describe findings in slack space]_

---

## Artifacts Discovered

### Browser Artifacts

**Browsers Found:**
- [ ] Chrome
- [ ] Firefox
- [ ] Edge
- [ ] Internet Explorer
- [ ] Safari
- [ ] Other: _______________________

**URLs Visited:** _______________________  
**Downloads:** _______________________  
**Cookies:** _______________________  
**Cache Files:** _______________________

**Screenshot:** `screenshots/week3/browser-artifacts-[timestamp].png`

### Email Artifacts

**Email Clients Found:**
- [ ] Outlook
- [ ] Thunderbird
- [ ] Windows Mail
- [ ] Other: _______________________

**Total Emails:** _______________________  
**Deleted Emails:** _______________________  
**Attachments:** _______________________

**Screenshot:** `screenshots/week3/email-artifacts-[timestamp].png`

### Document Artifacts

**Document Types Found:**

| Type | Count | Notable Files |
|------|-------|---------------|
| PDF | _____ | _____________ |
| DOCX | _____ | _____________ |
| XLSX | _____ | _____________ |
| PPTX | _____ | _____________ |
| TXT | _____ | _____________ |

---

## Windows Artifacts

### Registry Analysis

**Registry Hives Analyzed:**
- [ ] SYSTEM
- [ ] SOFTWARE
- [ ] SAM
- [ ] SECURITY
- [ ] NTUSER.DAT

**Key Findings:**
_[Describe important registry findings]_

**Screenshot:** `screenshots/week3/registry-analysis-[timestamp].png`

### Event Logs

**Event Logs Analyzed:**
- [ ] Security
- [ ] System
- [ ] Application
- [ ] Setup

**Total Events:** _______________________  
**Security Events:** _______________________  
**Error Events:** _______________________  
**Warning Events:** _______________________

**Screenshot:** `screenshots/week3/event-logs-[timestamp].png`

### Prefetch Files

**Total Prefetch Files:** _______________________

**Applications Executed:**

| Application | Execution Count | Last Executed | Significance |
|-------------|----------------|---------------|--------------|
| ___________ | ______________ | _____________ | ____________ |
| ___________ | ______________ | _____________ | ____________ |
| ___________ | ______________ | _____________ | ____________ |

**Screenshot:** `screenshots/week3/prefetch-analysis-[timestamp].png`

### LNK Files

**Shortcut Files Found:** _______________________

**Recently Accessed:**

| Target File | Link File | Access Time | User |
|-------------|-----------|-------------|------|
| ___________ | _________ | ___________ | ____ |
| ___________ | _________ | ___________ | ____ |
| ___________ | _________ | ___________ | ____ |

---

## Evidence of Interest

### Suspicious Files

| File Path | Reason for Suspicion | Hash (MD5) | Analysis |
|-----------|---------------------|-----------|----------|
| _________ | ___________________ | _________ | ________ |
| _________ | ___________________ | _________ | ________ |
| _________ | ___________________ | _________ | ________ |

**Screenshot:** `screenshots/week3/suspicious-files-[timestamp].png`

### Encryption Evidence

**Encrypted Volumes:** [ ] Yes [ ] No  
**Encryption Type:** _______________________

**Password Protected Files:**
_[List password-protected files]_

---

## Examiner Notes

### Analysis Methodology

**Tools Used:**
1. _______________________
2. _______________________
3. _______________________

**Analysis Steps:**
1. _______________________
2. _______________________
3. _______________________

### Challenges Encountered

**Issues:**
_[Describe any analysis challenges]_

**Resolution:**
_[How issues were resolved]_

---

## Conclusions

### Summary of Findings

**Key Evidence:**
1. _______________________
2. _______________________
3. _______________________

**Supporting Evidence:**
1. _______________________
2. _______________________
3. _______________________

### Next Steps

- [ ] _______________________
- [ ] _______________________
- [ ] _______________________

---

## Examiner Certification

**Examiner Name (Print):** _______________________  
**Examiner Signature:** _______________________  
**Date:** _______________________  
**Certification:** _______________________

---

**Report Version:** FSA-2025-v1.0  
**Classification:** CONFIDENTIAL - FORENSIC ANALYSIS  
**Page ___ of ___**
