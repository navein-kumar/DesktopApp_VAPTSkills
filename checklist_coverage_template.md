# Desktop App VAPT - Checklist Coverage Mapping Template

**Application:** `<AppName>`
**Version:** `<Version>`
**Test Date:** `<Date>`
**Tester:** `<Name>`

**Legend:**
- COVERED = Finding exists with PoC
- PARTIAL = Partially tested, needs more work
- NOT COVERED = Not yet tested
- N/A = Not applicable

---

## Coverage Summary

| Category | Total | Covered | Partial | Not Covered | N/A |
|---|---|---|---|---|---|
| Information Gathering | 6 | | | | |
| GUI Testing | 8 | | | | |
| File Testing | 19 | | | | |
| Registry Testing | 4 | | | | |
| Memory Testing | 8 | | | | |
| Traffic Testing | 2 | | | | |
| Common Vulnerabilities | 9 | | | | |
| **TOTAL** | **60** | | | | |

---

## Information Gathering

| # | Test Area | OWASP Ref | Status | Finding Ref |
|---|---|---|---|---|
| 1 | Application Architecture Analysis | DA1-01 | | |
| 2 | Technologies Identification | DA1-02 | | |
| 3 | Network Communication Analysis | DA7-01 | | |
| 4 | Application Process & Behavior | DA1-03/04 | | |
| 5 | Entry Points Identification | DA1-05 | | |
| 6 | Security Mechanism Analysis | DA2/DA5-01 | | |

## GUI Testing

| # | Test Area | OWASP Ref | Status | Finding Ref |
|---|---|---|---|---|
| 7 | Hidden Form Object & Disabled Functionalities | DA5-01/02 | | |
| 8 | Masked Password Exposure | DA3-01 | | |
| 9 | Sensitive Information in GUI | DA3-02 | | |
| 10 | Access Control & Injection | DA1/DA5-01 | | |
| 11 | GUI Control Bypass | DA5-03 | | |
| 12 | Improper Error Handling | DA6-01 | | |
| 13 | Weak Input Sanitization | DA1-06 | | |
| 14 | Privilege Escalation | DA5-04 | | |
| 15 | Payment Manipulation | DA5-05 | | |

## File Testing

| # | Test Area | OWASP Ref | Status | Finding Ref |
|---|---|---|---|---|
| 16 | File & Folder Permissions | DA6-02 | | |
| 17 | Code Signing Verification | DA8-01/02 | | |
| 18 | Sensitive Data in Files & Config | DA3-03/04 | | |
| 19 | Hardcoded Encryption Data | DA4-01 | | |
| 20 | Clear Text Storage | DA3-05 | | |
| 21 | Side-Channel Data Leakage | DA3-06 | | |
| 22 | Unreliable Logging | DA10-01 | | |
| 23 | Framework Backdooring | DA8-03 | | |
| 24 | DLL Preloading/Hijacking | DA8-04 | | |
| 25 | Race Condition Check | DA8-05 | | |
| 26 | File & Content Replacement | DA8-06 | | |
| 27 | Client-Side Protection Bypass | DA8-07 | | |
| 28 | Exported Functions Analysis | DA8-08 | | |
| 29 | Unauthenticated Exported Functions | DA2-01/02 | | |
| 30 | Source Code Recovery (Decompile) | DA8-09 | | |
| 31 | Application Rebuild & Patch | DA8-10 | | |
| 32 | Decryption & Deobfuscation | DA4-02 | | |
| 33 | Lack of Obfuscation | DA8-11 | | |
| 34 | Disassemble & Reassemble | DA8-12 | | |

## Registry Testing

| # | Test Area | OWASP Ref | Status | Finding Ref |
|---|---|---|---|---|
| 35 | Registry Key Read & Write Access | DA6-03/04 | | |
| 36 | Sensitive Info in Registry | DA3-07 | | |
| 37 | Registry Manipulation | DA6-05 | | |
| 38 | Auth & Authz Bypass via Registry | DA2-03/DA5-06 | | |

## Memory Testing

| # | Test Area | OWASP Ref | Status | Finding Ref |
|---|---|---|---|---|
| 39 | Sensitive Data in Memory | DA3-08 | | |
| 40 | Memory Manipulation | DA8-13 | | |
| 41 | Auth & Authz Bypass via Memory | DA2-04/DA5-07 | | |
| 42 | Dump File Analysis | DA3-09 | | |
| 43 | Process Replacement | DA8-14 | | |
| 44 | Assembly Modification in Memory | DA8-15 | | |
| 45 | Application Debugging | DA8-16 | | |
| 46 | Dangerous Functions Identification | DA8-17 | | |

## Traffic Testing

| # | Test Area | OWASP Ref | Status | Finding Ref |
|---|---|---|---|---|
| 47 | Network Traffic Flow Analysis | DA7-04 | | |
| 48 | Sensitive Data in Transit | DA7-05 | | |

## Common Vulnerabilities

| # | Test Area | OWASP Ref | Status | Finding Ref |
|---|---|---|---|---|
| 49 | Decompilation & Reverse Engineering | DA8-18/19 | | |
| 50 | OWASP Web Top 10 Testing | DA1-07 | | |
| 51 | OWASP API Top 10 Testing | DA1-08 | | |
| 52 | DLL Hijacking | DA8-20 | | |
| 53 | Signature Verification | DA8-21 | | |
| 54 | Binary Analysis | DA8-22 | | |
| 55 | Business Logic Errors | DA5-08 | | |
| 56 | TCP/UDP Attack Testing | DA7-06 | | |
| 57 | Automated Vulnerability Scanning | DA9-01 | | |

---

## Gap Analysis

### Items Requiring Dynamic Testing
<!-- List items that need runtime testing -->

### Next Steps
<!-- Prioritized list of remaining test activities -->
