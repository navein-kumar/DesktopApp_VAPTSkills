# Desktop Application - VAPT Project

## Purpose
Authorized Vulnerability Assessment and Penetration Testing (VAPT) of a desktop application following OWASP Desktop Application Security guidelines.

## Testing Approach
1. **Install** the target MSI/EXE and login to populate local data
2. **Discover** tech stack, install paths, data paths, dependencies
3. **Run** the 60-point checklist from `desktop_app_checklist_60.csv`
4. **Document** findings with PoC in `<AppName>_VAPT_Findings.md`
5. **Map** coverage in `checklist_coverage_template.md`

## First Steps (Auto-Discovery)
When starting a new assessment, Claude should automatically:

### 1. Locate the application
```powershell
# Find install location
Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*' |
  Where-Object { $_.DisplayName -like '*<AppName>*' } |
  Select-Object DisplayName, InstallLocation

# Check common paths
ls "$env:LOCALAPPDATA\<AppName>"
ls "$env:APPDATA\<AppName>"
ls "C:\Program Files\<AppName>"
ls "C:\Program Files (x86)\<AppName>"
```

### 2. Identify tech stack
```powershell
# Check file types in install dir
Get-ChildItem '<InstallPath>' -Recurse | Group-Object Extension | Sort-Object Count -Descending

# .NET detection
[System.Reflection.AssemblyName]::GetAssemblyName('<path>\app.dll')

# PE header
dumpbin /headers '<path>\app.exe'

# Electron detection
Test-Path '<InstallPath>\resources\app.asar'

# String extraction
strings '<path>\app.exe' | Select-String -Pattern 'http|api|token|key|password|secret' | Select-Object -First 50
```

### 3. Check binary security
```powershell
# Code signing
Get-AuthenticodeSignature '<path>\*.exe'
Get-AuthenticodeSignature '<path>\*.dll'

# File permissions
icacls '<InstallPath>'
```

### 4. Find local data stores
```powershell
# SQLite databases
Get-ChildItem "$env:LOCALAPPDATA\<AppName>" -Recurse -Filter '*.db'
Get-ChildItem "$env:APPDATA\<AppName>" -Recurse -Filter '*.db'

# Config/JSON files
Get-ChildItem "$env:APPDATA\<AppName>" -Recurse -Include '*.json','*.xml','*.config','*.ini'

# Log files
Get-ChildItem "$env:APPDATA\<AppName>" -Recurse -Filter '*.log'

# Registry
reg query "HKCU\Software\<AppName>" /s
reg query "HKCU\Software\Classes\<AppName>" /s
```

## Reporting Format
Each vulnerability must include:
- **V.No** - Sequential number
- **Vulnerability Name** - Clear, descriptive title
- **Severity** - Critical / High / Medium / Low / Informational
- **OWASP Category** - Mapped to OWASP DA reference
- **CVSS Score** - Numeric score
- **Description** - What the vulnerability is
- **Proof of Concept** - Commands, file paths, outputs proving the issue
- **Impact** - What an attacker can achieve
- **Remediation** - How to fix it

## Severity Classification
| Severity | CVSS | Examples |
|---|---|---|
| Critical | 9.0-10.0 | Plaintext credentials, unsigned binaries with admin access, RCE |
| High | 7.0-8.9 | Hardcoded secrets, no RE protection, insecure updates, session theft |
| Medium | 4.0-6.9 | Info disclosure, missing headers, verbose logging, weak permissions |
| Low | 0.1-3.9 | Minor info leaks, browser data exposure, cosmetic security issues |

## File Structure
```
<project>/
├── CLAUDE.md                          # This file
├── <AppName>.msi                      # Installer under test
├── <AppName>_VAPT_Findings.md         # Findings report (generated)
├── desktop_app_checklist_60.csv       # 60-item test checklist
└── checklist_coverage_template.md     # Coverage mapping (generated)
```
