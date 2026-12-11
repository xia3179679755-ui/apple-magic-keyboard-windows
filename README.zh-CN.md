# Apple 妙控键盘与妙控鼠标 Windows 驱动

[English](README.md) - **简体中文**

[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-blue)](https://github.com/xia3179679755-ui/apple-magic-keyboard-windows)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?logo=powershell&logoColor=white)](https://github.com/xia3179679755-ui/apple-magic-keyboard-windows)
[![Drivers](https://img.shields.io/badge/%E9%A9%B1%E5%8A%A8-Apple%20%E7%AD%BE%E5%90%8D-999999?logo=apple&logoColor=white)](https://github.com/xia3179679755-ui/apple-magic-keyboard-windows)

适用于 **Windows 10/11** 的离线驱动安装包：为 Apple 妙控键盘 2/3 和妙控鼠标 2 安装 Apple 官方签名驱动，并提供可选的 Command↔Ctrl 键位映射层。仓库克隆后**全程离线**，安装前自动校验固定 SHA-256 与 Apple Inc. 数字签名。

## 支持的设备

| 设备 | 硬件 ID |
| --- | --- |
| Apple 妙控键盘 2/3 | `VID_05AC&PID_0267` |
| Apple 妙控鼠标 2 | `VID_05AC&PID_0269` |

## 功能特性

- 🎹 **键盘驱动**：安装 Apple 妙控键盘 2/3 驱动，启用完整功能键与媒体键
- 🖱️ **鼠标驱动**：安装 Apple 妙控鼠标 2 驱动，启用原生触控滚动
- 🔒 **安全校验**：安装前逐文件校验固定 SHA-256 哈希与 Apple Inc. Authenticode 签名，任一不符立即中止
- 📴 **完全离线**：驱动安装包随仓库分发，克隆后不需要任何网络下载
- ⌨️ **可选键位映射**：AutoHotkey v2 脚本把 Apple 底排键映射为 Windows 快捷键习惯（见下文）
- 🚫 **不越界**：不安装 PowerToys、不改注册表、不关闭安全启动、不启用测试签名模式、不重映射鼠标前进/后退手势

## 环境要求

- Windows 10 或 Windows 11
- PowerShell 5.1 及以上（系统自带）
- **管理员权限**（驱动安装脚本需要；可选键位映射脚本不需要）
- 可选键位映射需额外安装 [AutoHotkey v2](https://www.autohotkey.com/)

## 快速开始

### 1. 获取仓库

```powershell
git clone https://github.com/xia3179679755-ui/apple-magic-keyboard-windows.git
cd apple-magic-keyboard-windows
```

> 也可在页面右上角 **Code → Download ZIP** 下载并解压，效果相同（驱动文件随仓库分发）。

### 2. 验证驱动文件（可选但建议）

在**管理员** PowerShell 中运行：

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Install-AppleMagicWindows.ps1 -VerifyOnly
```

此模式只做 SHA-256 与签名校验，不运行任何安装器、不改动系统。

### 3. 安装驱动

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Install-AppleMagicWindows.ps1
```

安装脚本会依次：检测已连接设备 → 校验驱动文件 → 运行 Apple 安装器 → 执行 `pnputil /scan-devices` 重新扫描设备。

常用变体：

```powershell
# 仅安装键盘驱动
powershell.exe -ExecutionPolicy Bypass -File .\Install-AppleMagicWindows.ps1 -SkipMouseDriver

# 仅安装鼠标驱动
powershell.exe -ExecutionPolicy Bypass -File .\Install-AppleMagicWindows.ps1 -SkipKeyboardDriver
```

安装完成后**重新连接设备**（拔插一次蓝牙/USB）；若功能键或触控滚动仍未生效，重启 Windows。

### 脚本参数一览

| 脚本 | 参数 | 说明 |
| --- | --- | --- |
| `Install-AppleMagicWindows.ps1` | `-VerifyOnly` | 只验证校验和与签名，不安装 |
| | `-SkipKeyboardDriver` | 跳过键盘驱动 |
| | `-SkipMouseDriver` | 跳过鼠标驱动 |
| `Install-AppleMagicKeyboardMapping.ps1` | *(无参数)* | 安装映射开机自启并立即启用 |
| | `-Remove` | 移除映射的开机自启 |

## 可选：妙控键盘键位映射

安装驱动后，可以选装 AutoHotkey v2 映射层，让 Apple 键盘底排更符合 Windows 快捷键习惯：

| Apple 键帽 | Windows 行为 |
| --- | --- |
| Command | Ctrl |
| Control | Win |
| Option | Alt（保持不变） |

这样可以直接使用 `Command+C`、`Command+V`、`Command+Z`、`Command+Tab` 等常用快捷键。

**安装**（普通 PowerShell，无需管理员）：

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Install-AppleMagicKeyboardMapping.ps1
```

脚本会在当前用户的 Startup 文件夹创建快捷方式（开机自启）并立即启动映射。

**移除**：

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Install-AppleMagicKeyboardMapping.ps1 -Remove
```

或在 AutoHotkey 托盘菜单中退出脚本，即可临时恢复默认布局。

> ⚠️ **注意两点**
> 1. Windows 普通键盘钩子不能可靠区分物理键盘设备，映射启用期间会影响其他连接的 Windows 键盘。
> 2. `Fn` 键由键盘硬件处理，AutoHotkey 无法单独识别它；功能键和媒体键行为仍由 Apple 驱动决定。

## 用了哪些语言，为什么用

| 语言 | 负责什么 | 为什么用它 |
|---|---|---|
| **PowerShell** | 安装器：设备检测、SHA-256 与 Authenticode 校验、调用 Apple 官方安装器、`pnputil` 重扫、可选映射的安装与卸载。 | Windows 在每个受支持版本上自带 PowerShell 5.1，脚本不需要额外安装任何东西。它原生具备本任务恰好需要的 API —— `Get-FileHash`、`Get-AuthenticodeSignature`、`pnputil` —— 无需封装库。`Set-StrictMode` 配合 `$ErrorActionPreference = 'Stop'` 会把任何校验失败变成硬中止，这正是驱动安装器必须做到的。 |
| **AutoHotkey v2** | 可选键位映射层：Command→Ctrl、Control→Win、Option→Alt。 | 映射需要底层键盘钩子与逐键拦截，PowerShell 做不到。AutoHotkey 是为此而生的最小、最通用工具，单个 `.ahk` 文件读一遍就能审计完。它作为独立可选项发布，驱动安装本身因此保持零依赖。 |
| **Markdown** | 本文档。 | 安装流程涉及校验和验证与签名信任，读者必须严格照做。纯 Markdown 在任何地方都能渲染，也能干净地做 diff。 |

### 为什么不用编译型辅助程序

用 C 或 C# 写辅助程序要额外构建、还要有自己的签名，别人才敢信。以纯文本发布的脚本可以在以管理员权限运行之前被逐行阅读 —— 这就是关键所在。

---

## 目录结构

```text
apple-magic-keyboard-windows/
├── Install-AppleMagicWindows.ps1          # 驱动安装脚本（需管理员）
├── Install-AppleMagicKeyboardMapping.ps1 # 可选键位映射安装/卸载脚本
├── drivers/
│   ├── magickeyboard2_AppleKeyboardInstaller64.exe   # Apple 键盘驱动安装器
│   └── magicmouse2_AppleWirelessMouse64.exe          # Apple 鼠标驱动安装器
└── mapping/
    └── AppleMagicKeyboard.ahk            # AutoHotkey v2 映射脚本
```

## 开发者与智能体指引

- 两个安装脚本均使用 `Set-StrictMode -Version Latest` 与 `$ErrorActionPreference = 'Stop'`，任何校验失败会直接抛出异常终止，可放心在自动化流水线中调用并依赖退出码。
- 驱动文件的期望 SHA-256 固化在 `Install-AppleMagicWindows.ps1` 的 `$Components` 数组中。**若更换驱动二进制，必须同步更新该表。**
- 键位映射通过 Startup 快捷方式（`WScript.Shell` COM 对象）实现自启，不写注册表；卸载逻辑在脚本的 `-Remove` 分支中。
- 校验逻辑参考：`Get-FileHash`（SHA-256）+ `Get-AuthenticodeSignature`（要求签名者匹配 `Apple Inc\.`）。

## 安全说明

- 仓库中的驱动文件由 **Apple Inc. 签名**，但驱动二进制本身不是开源软件，所有权和许可条款归 Apple 所有。
- 脚本不会关闭安全启动、不会启用测试签名模式、也不会安装任何未签名驱动。
- 建议始终先运行 `-VerifyOnly` 确认校验通过后再安装。

## 常见问题

| 问题 | 解决方法 |
| --- | --- |
| 安装后功能键/触控滚动不生效 | 拔插设备重新连接；仍不行则重启 Windows |
| 脚本提示设备未检测到 | 警告不阻断安装——驱动会装好等待设备下次连接 |
| 映射影响了其他键盘 | 这是 Windows 键盘钩子的已知限制，见上文注意事项；可退出 AutoHotkey 脚本临时恢复 |
| 两个驱动都被 `-Skip` | 脚本会报错退出（无事可做），去掉任一 Skip 参数 |

---

本项目仅分发 Apple 官方驱动与安装辅助脚本，驱动版权归 Apple Inc. 所有。

## 许可

[MIT](LICENSE) © 2026 Lily Sterling
