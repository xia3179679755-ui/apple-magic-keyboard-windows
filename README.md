# Apple Magic Keyboard & Magic Mouse drivers for Windows

[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-blue)](https://github.com/xia3179679755-ui/apple-magic-keyboard-windows)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?logo=powershell&logoColor=white)](https://github.com/xia3179679755-ui/apple-magic-keyboard-windows)
[![Drivers](https://img.shields.io/badge/drivers-Apple%20signed-999999?logo=apple&logoColor=white)](https://github.com/xia3179679755-ui/apple-magic-keyboard-windows)

**English** · [简体中文](README.zh-CN.md)

An offline driver installer for **Windows 10/11**: it installs the official Apple-signed drivers for Magic Keyboard 2/3 and Magic Mouse 2, plus an optional Command↔Ctrl remapping layer. After cloning the repository the whole process runs **offline**, and every installer is verified against a pinned SHA-256 and an Apple Inc. digital signature before it runs.

## Supported devices

| Device | Hardware ID |
| --- | --- |
| Apple Magic Keyboard 2/3 | `VID_05AC&PID_0267` |
| Apple Magic Mouse 2 | `VID_05AC&PID_0269` |

## Features

- 🎹 **Keyboard driver**: installs the Magic Keyboard 2/3 driver, enabling full function and media keys
- 🖱️ **Mouse driver**: installs the Magic Mouse 2 driver, enabling native touch scrolling
- 🔒 **Integrity checks**: every file is checked against a pinned SHA-256 and an Apple Inc. Authenticode signature; any mismatch aborts immediately
- 📴 **Fully offline**: driver installers ship inside the repository — cloning is all the network you need
- ⌨️ **Optional remapping**: an AutoHotkey v2 script maps Apple bottom-row keys to Windows habits (see below)
- 🚫 **No overreach**: no PowerToys, no registry edits, no disabling Secure Boot, no test-signing mode, no remapping of mouse back/forward gestures

## Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (ships with Windows)
- **Administrator rights** (needed by the driver script; the optional remapping script does not need them)
- [AutoHotkey v2](https://www.autohotkey.com/) if you want the remapping layer

## Quick start

### 1. Get the repository

```powershell
git clone https://github.com/xia3179679755-ui/apple-magic-keyboard-windows.git
cd apple-magic-keyboard-windows
```

> You can also use **Code → Download ZIP** in the top right of the repository page and extract it; the result is identical, since the drivers ship with the repository.

### 2. Verify the driver files (optional but recommended)

In an **administrator** PowerShell:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Install-AppleMagicWindows.ps1 -VerifyOnly
```

This mode only checks SHA-256 and signatures. It runs no installer and touches nothing.

### 3. Install the drivers

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Install-AppleMagicWindows.ps1
```

The script works in sequence: detect connected devices → verify driver files → run the Apple installer → run `pnputil /scan-devices` to rescan.

Common variants:

```powershell
# keyboard driver only
powershell.exe -ExecutionPolicy Bypass -File .\Install-AppleMagicWindows.ps1 -SkipMouseDriver

# mouse driver only
powershell.exe -ExecutionPolicy Bypass -File .\Install-AppleMagicWindows.ps1 -SkipKeyboardDriver
```

After installing, **reconnect the device** (unplug and replug Bluetooth/USB). If function keys or touch scrolling still do not work, restart Windows.

### Script parameters

| Script | Parameter | Meaning |
| --- | --- | --- |
| `Install-AppleMagicWindows.ps1` | `-VerifyOnly` | Verify checksums and signatures only, do not install |
| | `-SkipKeyboardDriver` | Skip the keyboard driver |
| | `-SkipMouseDriver` | Skip the mouse driver |
| `Install-AppleMagicKeyboardMapping.ps1` | *(none)* | Install the mapping as a startup entry and enable it immediately |
| | `-Remove` | Remove the mapping startup entry |

## Optional: Magic Keyboard key remapping

Once the drivers are installed you can add the AutoHotkey v2 layer so the Apple bottom row behaves like a Windows keyboard:

| Apple keycap | Windows behaviour |
| --- | --- |
| Command | Ctrl |
| Control | Win |
| Option | Alt (unchanged) |

That makes `Command+C`, `Command+V`, `Command+Z`, `Command+Tab` and friends work as expected.

**Install** (ordinary PowerShell, no administrator needed):

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Install-AppleMagicKeyboardMapping.ps1
```

The script creates a shortcut in the current user's Startup folder and launches the mapping immediately.

**Remove**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Install-AppleMagicKeyboardMapping.ps1 -Remove
```

Or exit the script from the AutoHotkey tray menu to restore the default layout temporarily.

> ⚠️ **Two caveats**
> 1. Ordinary Windows keyboard hooks cannot reliably distinguish physical keyboards, so while the mapping is active it also affects any other Windows keyboard you connect.
> 2. The `Fn` key is handled by the keyboard hardware. AutoHotkey cannot see it on its own; function and media key behaviour still depends on the Apple driver.

## Languages and why each one

| Language | What it owns | Why this language |
|---|---|---|
| **PowerShell** | The installers: device detection, SHA-256 and Authenticode verification, running Apple's own installers, `pnputil` rescan, and the optional remapping install/uninstall. | Windows ships PowerShell 5.1 on every supported system, so the scripts need nothing installed. It also exposes exactly the APIs this task requires — `Get-FileHash`, `Get-AuthenticodeSignature`, `pnputil` — natively, with no wrapper library. `Set-StrictMode` plus `$ErrorActionPreference = 'Stop'` turns any failed check into a hard stop, which is what a driver installer must do. |
| **AutoHotkey v2** | The optional key-remapping layer: Command→Ctrl, Control→Win, Option→Alt. | Remapping needs a low-level keyboard hook and per-key interception, which PowerShell cannot do. AutoHotkey is the smallest, most widely used tool for exactly this, and a single `.ahk` file is auditable in one read. It ships as a separate optional component so the driver install stays dependency-free. |
| **Markdown** | This documentation. | The install path involves checksum verification and signature trust; readers need to follow it exactly. Plain Markdown renders everywhere and diffs cleanly. |

### Why no compiled helper

A C or C# helper would need a build step and a signature of its own before anyone could trust it. Scripts that ship as plain text can be read line by line before being run with administrator rights — which is the point.

---

## Layout

```text
apple-magic-keyboard-windows/
├── Install-AppleMagicWindows.ps1          # driver installer (needs administrator)
├── Install-AppleMagicKeyboardMapping.ps1 # optional remapping install/uninstall
├── drivers/
│   ├── magickeyboard2_AppleKeyboardInstaller64.exe   # Apple keyboard driver installer
│   └── magicmouse2_AppleWirelessMouse64.exe          # Apple mouse driver installer
└── mapping/
    └── AppleMagicKeyboard.ahk            # AutoHotkey v2 mapping script
```

## Developer and agent notes

- Both installers use `Set-StrictMode -Version Latest` and `$ErrorActionPreference = 'Stop'`, so any failed check throws and halts. They are safe to call from automation pipelines and to trust by exit code.
- The expected SHA-256 of each driver lives in the `$Components` array of `Install-AppleMagicWindows.ps1`. **If you swap a driver binary you must update that table.**
- Remapping autostarts through a Startup shortcut (`WScript.Shell` COM object) rather than the registry; the uninstall path is the `-Remove` branch.
- Verification logic: `Get-FileHash` (SHA-256) plus `Get-AuthenticodeSignature` requiring the signer to match `Apple Inc\.`.

## Security notes

- The driver binaries in this repository are **signed by Apple Inc.**, but they are not open source. Ownership and licence terms belong to Apple.
- The scripts do not disable Secure Boot, do not enable test-signing mode, and do not install unsigned drivers.
- Run `-VerifyOnly` first and confirm it passes before installing.

## FAQ

| Problem | Fix |
| --- | --- |
| Function keys or touch scrolling do not work after install | Reconnect the device |
| Windows still lists a generic HID device | Run `pnputil /scan-devices` as administrator, then reconnect |
| Command still behaves as Command | The remapping layer is optional and separate — install `Install-AppleMagicKeyboardMapping.ps1` |
| Installer stops with a checksum error | The driver file was modified or partially downloaded; re-clone the repository |

## License

The scripts and documentation are MIT licensed. The driver binaries remain the property of Apple Inc. under their own terms.

[MIT](LICENSE) © 2026 Lily Sterling
