---
name: Desktop App VAPT Methodology Reference
description: Reusable 60-item OWASP desktop app pentest checklist with tool commands and approach for each test area
type: reference
---

## Desktop Application VAPT - 60 Test Case Methodology

This is the master checklist for desktop application penetration testing, aligned with OWASP Desktop Application Security (DA) guidelines.

### Test Categories & Approach

**1. Information Gathering (6 tests - Static)**
- DA1-01: Architecture analysis (2-tier/3-tier) → Check install files, DLLs, DB presence
- DA1-02: Technology identification → `strings`, PE header, .NET metadata, file extensions
- DA7-01: Network communication → `netstat`, Wireshark, proxy intercept
- DA1-03/04: Process & behavior → Process Monitor, Process Explorer
- DA1-05: Entry points → URL handlers, CLI args, IPC, named pipes
- DA2/DA5-01: Security mechanisms → Auth flow analysis, token storage review

**2. GUI Testing (8 tests - Dynamic)**
- DA5-01/02: Hidden form objects → Inspect WebView2 DOM, disabled buttons
- DA3-01: Masked password → Check password fields for masking
- DA3-02: Sensitive info in GUI → Screenshot analysis, visible tokens
- DA1/DA5-01: Access control & injection → Input fields, SQL/XSS in WebView
- DA5-03: GUI control bypass → Modify DOM, enable disabled controls
- DA6-01: Error handling → Trigger errors, check info leakage
- DA1-06: Input sanitization → Fuzz input fields, special characters
- DA5-04: Privilege escalation → Test role-based access bypass
- DA5-05: Payment manipulation → N/A unless payment exists

**3. File Testing (19 tests - Static)**
- DA6-02: File/folder permissions → `icacls`, ACL review
- DA8-01/02: Code signing → `Get-AuthenticodeSignature`, sigcheck
- DA3-03/04: Sensitive data in files → grep for passwords, tokens, keys in configs
- DA4-01: Hardcoded encryption → strings search for keys, IVs, salts
- DA3-05: Cleartext storage → Check JSON, XML, SQLite for plaintext secrets
- DA3-06: Side-channel leakage → Temp files, crash dumps, swap
- DA10-01: Logging review → Check log files for sensitive data
- DA8-03: Framework backdoors → Check for known vulnerable dependencies
- DA8-04: DLL hijacking → Missing DLL analysis, writable DLL paths
- DA8-05: Race conditions → File locking analysis
- DA8-06: File replacement → Check if binaries are integrity-verified
- DA8-07: Client-side protection → License checks, trial bypass
- DA8-08: Exported functions → `dumpbin /exports`, .NET reflection
- DA2-01/02: Unauthenticated functions → Public methods accessible without auth
- DA8-09: Source code recovery → dnSpy, ILSpy for .NET; Ghidra for native
- DA8-10: App rebuild & patch → Test if app can be modified and re-run
- DA4-02: Decryption/deobfuscation → Test if encryption/obfuscation is reversible
- DA8-11: Obfuscation check → Verify if code is obfuscated
- DA8-12: Disassemble/reassemble → Modify IL and reassemble

**4. Registry Testing (4 tests - Static/Dynamic)**
- DA6-03/04: Registry key access → `reg query`, permission analysis
- DA3-07: Sensitive info in registry → Search HKCU/HKLM for app secrets
- DA6-05: Registry manipulation → Modify keys, check app behavior
- DA2-03/DA5-06: Auth bypass via registry → Modify auth-related registry keys

**5. Memory Testing (8 tests - Dynamic)**
- DA3-08: Sensitive data in memory → Process dump, search for tokens
- DA8-13: Memory manipulation → Cheat Engine, memory patching
- DA2-04/DA5-07: Auth bypass via memory → Patch auth checks
- DA3-09: Dump file analysis → Analyze crash dumps for secrets
- DA8-14: Process replacement → Process hollowing check
- DA8-15: Assembly modification → In-memory IL patching
- DA8-16: Debugging → Anti-debug check, attach debugger
- DA8-17: Dangerous functions → Identify unsafe API calls

**6. Traffic Testing (2 tests - Dynamic)**
- DA7-04: Network flow analysis → Burp/Fiddler proxy, certificate check
- DA7-05: Sensitive data in transit → Check for plaintext credentials in traffic

**7. Common Vulnerabilities (9 tests - Mixed)**
- DA8-18/19: Decompilation & RE → Full decompile test
- DA1-07: OWASP Web Top 10 → Test WebView2 content for web vulns
- DA1-08: OWASP API Top 10 → Test backend API endpoints
- DA8-20: DLL hijacking → Plant test DLLs in search paths
- DA8-21: Signature verification → Verify all signed artifacts
- DA8-22: Binary analysis → PE analysis, security flags (ASLR/DEP/CFG)
- DA5-08: Business logic → Test workflow bypasses
- DA7-06: TCP/UDP attacks → Port scanning, protocol fuzzing
- DA9-01: Automated scanning → Nessus, Qualys, or similar

### Key Tools for Desktop App VAPT
- **Static**: strings, PE Explorer, dnSpy/ILSpy, sigcheck, icacls, PowerShell
- **Dynamic**: Process Monitor, Wireshark, Burp Suite, Cheat Engine, x64dbg
- **Automated**: Nessus, OpenVAS, dependency-check
