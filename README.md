# Desktop Application VAPT Skills for Claude Code

Reusable Claude Code skills, checklists, and methodology for performing **OWASP-aligned Vulnerability Assessment and Penetration Testing (VAPT)** on Windows desktop applications.

## What's Included

```
DesktopApp_VAPTSkills/
├── README.md                              # This file
├── CLAUDE.md                              # Auto-loaded instructions for Claude Code
├── desktop_app_checklist_60.csv           # 60-item OWASP desktop app test checklist
├── checklist_coverage_template.md         # Template for mapping findings to checklist
└── .claude/
    └── memory/
        ├── MEMORY.md                      # Memory index
        └── reference_desktop_vapt_methodology.md  # Full methodology with tools & commands
```

## Quick Start

### 1. Clone into your project folder

```bash
git clone https://github.com/navein-kumar/DesktopApp_VAPTSkills.git <your-app-name>_vapt
cd <your-app-name>_vapt
```

### 2. Copy your target app installer (MSI/EXE) into the folder

```bash
cp /path/to/YourApp.msi .
```

### 3. Install the target application and login

Install the app, complete first-run setup so local storage/config files are populated.

### 4. Open Claude Code and start testing

```bash
claude
```

Claude Code auto-reads `CLAUDE.md` and the memory files. Just tell it:

```
Perform static VAPT on <AppName>.exe installed at <path>
```

Claude will:
- Identify the tech stack (.NET, Electron, Qt, etc.)
- Run through the 60-point OWASP checklist
- Generate findings with proof-of-concept evidence
- Map coverage against the checklist

### 5. Track your findings

Claude creates a findings report (`<AppName>_VAPT_Findings.md`) and a coverage mapping automatically.

## Supported Application Types

| Framework | Detection | Key Analysis Areas |
|---|---|---|
| **.NET / .NET MAUI** | `.dll` with IL metadata | dnSpy decompile, string extraction, DPAPI tokens |
| **Electron** | `resources/app.asar` | asar extract, Node.js source, chromium flags |
| **Qt / C++** | Native PE, Qt DLLs | Ghidra/IDA, string dump, symbol analysis |
| **Java / JavaFX** | `.jar` files, JRE bundled | JD-GUI decompile, manifest inspection |
| **Python (PyInstaller)** | `_internal/` folder | pyinstxtractor, uncompyle6 |

## 60-Point Checklist Categories

| Category | Tests | Type |
|---|---|---|
| Information Gathering | 6 | Static |
| GUI Testing | 8 | Dynamic |
| File Testing | 19 | Static |
| Registry Testing | 4 | Mixed |
| Memory Testing | 8 | Dynamic |
| Traffic Testing | 2 | Dynamic |
| Common Vulnerabilities | 9 | Mixed |

## Key Tools Needed

### Static Analysis (Claude Code can run these)
- PowerShell (`Get-AuthenticodeSignature`, `Get-FileHash`, string extraction)
- `icacls` (file permission analysis)
- `reg query` (registry inspection)
- `sqlite3` (local database inspection)
- `strings` / `findstr` (binary string extraction)

### Dynamic Analysis (Manual / Separate tools)
- **Process Monitor** - Runtime file/registry/network activity
- **Wireshark / Burp Suite** - Network traffic interception
- **x64dbg / dnSpy** - Debugging and memory inspection
- **Cheat Engine** - Memory manipulation
- **procdump** - Process memory dump

## Customization

### Add your own test cases
Edit `desktop_app_checklist_60.csv` to add app-specific test cases.

### Update CLAUDE.md for your app
Replace the placeholder values in `CLAUDE.md` with your target application details after initial discovery.

## License

For authorized security testing only. Use responsibly.
