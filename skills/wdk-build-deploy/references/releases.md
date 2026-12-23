# WDK 与 Windows 版本变化：逐页蒸馏

用于记录 WDK 新版本、SDK/VS 配套、框架、网络、存储、音频、内核和安全能力变化。版本页可能发布后继续更新，实施前核对当前下载页与 release notes。

## 工具链变化

- WDK NuGet package 自 Windows 11 25H2 前后用于通过 NuGet 在 CI/CD 获取库、header、DLL、tools 和 metadata；仍需 SDK 依赖和匹配 build number 规则。
- WDK 可作为 VSIX/Visual Studio individual component；EWDK 提供 Build Tools、SDK 和 WDK 的完整构建环境。
- VS/WDK 组合随 release 变化，不要把旧 2022 工具链对所有新版 DDI 和平台强制使用。
- WDK 26H1 可针对特定 silicon/platform feature，只在确实需要时启用，不应把该功能当成通用最低要求。
- 最新 download page may point to 26H2 WDK 28000.3231/Visual Studio 2026；release notes may lag and not list every 26H2 change，release target must be independently checked.
- 24H2 dropped x86 kernel-driver development；25H2 removed KMDF 1.9/1.11/1.13 and UMDF 2.0 build support. Retain or upgrade framework target rather than assuming old WDK can build on every host.

来源：[What's New](https://learn.microsoft.com/en-us/windows-hardware/drivers/what-s-new-in-driver-development)、[WDK Release Notes](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdk-release-notes)、[下载 WDK](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk)

## 网络变化

- WiFiCx WPA3 Compatibility Mode、TLV parser 和 capability 变化会随 WDK 发布；WPA3 and enterprise network support 需要同时检查 OS、header/library、INX/INF 和 WiFiCx client。
- 25H2 添加 Wi-Fi 7 enterprise network capability；26H1 增加 WPA3 Compatibility Mode。
- PktMon NPIs 允许 kernel-mode driver 在支持的系统注册 network packet notification；没有 PktMon 时也需要安全运行。

来源：[25H2 Changes](https://learn.microsoft.com/en-us/windows-hardware/drivers/driver-changes-for-windows-11-version-25h2)、[26H1 What’s New](https://learn.microsoft.com/en-us/windows-hardware/drivers/what-s-new-in-driver-development)

## 存储变化

- SDUC 卡支持 2 TB-128 TB；native SD host controller 使用 SDBUS/SDSTOR and new `ntddsd.h` bus interface。
- StorPort 增加 inline-encryption key invalidation notification 和 NVMe ICE interface；controller reset 后必须重新建立/reprogram keys，不只更新 I/O status。
- Icekeymaninterface 增加 FIPS attestation 和 wrapped key validation；只有在硬件和目标 OS 支持时启用。
- Azure File Sync reparse tag 等服务端特性变化应按对应头和 OS 规则核对，不从 release notes 推断通用支持。

来源：[WDK Release Notes](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdk-release-notes)、[25H2 Changes](https://learn.microsoft.com/en-us/windows-hardware/drivers/driver-changes-for-windows-11-version-25h2)

## 音频变化

- SoundWire Device Class for Audio (SDCA) 支持 companion amp 和 multichannel capture；Bluetooth stereo render 和 bidirectional multichannel streaming随版本更新。
- 新 release 不应直接假定所有 inbox SDCA/BlueTooth/Audio header 可用于所有系统；核对 target OS、architecture、function status 和 linked library。

来源：[WDK Release Notes](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdk-release-notes)

## 内核、安全和验证变化

- `usermode_accessor.h` 提供内核读取/写入 user-mode virtual address 的专用 accessor；仍需遵守进程上下文、probe/lock 和 buffer ownership。
- Enclave access policy 更新后应使用 `EnclaveCopyIntoEnclave` 和 `EnclaveCopyOutOfEnclave`；不要把任意 user address copy 当作安全。
- KASAN 增加非法 memory access 检查；应与 Driver Verifier、CodeQL 和实时设备测试一起使用。
- Static Tools Logo 的 DVL 生成由 Visual Studio/CodeQL 重定向；DVL SARIF 可放置在其他目录并用 WDK DVL tool generate。
- UMDF WiFiCx 和 UMDF public header/library 增强；UMDF 不是所有 KMDF DDI 的替代品，需逐项比较。

来源：[WDK Release Notes](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdk-release-notes)、[KASAN](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/kasan)、[CodeQL](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/codeql-overview)、[User-mode Accessors](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/user-mode-accessors)

- 24H2 package changes include declarative COM registration using `DDInstall.COM`、`AddComServer` and `AddComClass` with `reg2inf.exe` conversion.
- legacy Device Metadata is deprecated and replacement INF-based container metadata starts in 24H2 updated KB; older systems install package but ignore metadata. PSA/identity may need different mechanism.
- 26H1 and later printer policy can require manual approval/justification for new third-party printer driver publishing.

## 使用新版本时的检查

1. 固定 target OS、SDK/WDK、VS、framework和architecture。
2. 更新每个新的 header/API 时核对 DDI target、IRQL、库和最小版本。
3. 对 WiFiCx、SDUC、ICE、audio、enclave、UMDF和其他领域运行对应技术测试。
4. 不仅看 release notes 中的“added”，还要核对 known issues、兼容性和实现差异。
