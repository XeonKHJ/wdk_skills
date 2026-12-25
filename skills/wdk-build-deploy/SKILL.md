---
name: wdk-build-deploy
description: 构建和交付 Windows 驱动；用于 WDK 环境、INF、驱动包、设备安装、签名、发布和更新。
---

# 构建、安装与发布

## 确定目标与构建

1. 记录目标 Windows 版本、处理器架构、驱动模型、框架最低版本、设备硬件 ID 和分发渠道。按微软支持矩阵安装匹配的 Visual Studio、SDK 和 WDK；需要可复现环境时评估 Enterprise WDK 或官方提供的其他安装方式。
2. 选择适用于目标系统的项目配置和平台，区分 Debug/Release、x64/Arm64 等构建产物；确认目标版本所需 DDI 可用，不因本机编译成功就假定旧系统可加载。
3. 把源代码、工具链版本、构建参数、生成的二进制、PDB、INF、目录文件和测试结果关联到可追溯的构建。使用 WDK 自带验证工具检查项目和 INF，依据目标版本确认工具是否仍受支持。

## 驱动包与安装

- 明确 INF 的设备匹配、制造商/模型、架构和操作系统限定、服务安装、文件复制、接口注册和版本信息；设备匹配不应比实际支持的硬件更宽泛。
- 区分驱动包暂存到 Driver Store、设备匹配与选择、设备安装及驱动加载；已暂存或命令成功不代表目标设备实际选中了该包。检查设备状态、安装日志和所选驱动版本。
- 检查 INF 引用的文件和实际包内容一致，按目标系统生成目录文件；包签名覆盖的内容更改后需要重新生成并签名。
- 遵循适用的 DCH 原则和驱动包隔离要求，避免依赖任意安装路径、全局注册表状态或不受支持的安装程序。类驱动、过滤驱动和扩展 INF 的适用规则可能不同。
- 在隔离的测试机器上验证全新安装、升级、同版本重装、卸载、回滚、设备重新枚举及断电/重启后的状态。事先准备恢复方式；不要在生产机器上试验未经验证的内核驱动。

## 签名与发布

将开发测试签名和面向公众发布的签名流程分开：测试机配置不等于生产部署要求。依据目标 Windows 版本、架构、驱动类型和分发方式核实当前硬件中心提交、认证/测试与签名规则。保护签名密钥，不将证书私钥、密码或真实凭据提交到仓库或日志。

发布前检查包的签名和完整性、目标机设备匹配、安装/卸载日志、设备功能、PnP/电源循环及必要的 HLK 测试。采用分阶段部署与监控，保留回滚方案，并记录已知限制；涉及调试或验证时同时使用 `wdk-debug-test`。

## 逐页参考

工具链、Windows Driver/DCH、包隔离、INF、设备匹配、测试签名、发布签名、部署和发布流程详见 [构建生命周期与发布参考](references/lifecycle.md)。

设备识别、INF/Catalog/Driver Store、rank、base/extension 和卸载详见 [INF 与安装参考](references/installation.md)。

UEFI、ESRT/CHID、固件包、Secure Boot、ACPI/D3cold 和 GPIO 平台要求详见 [Bringup 与固件参考](references/bringup-firmware.md)。

Partner Center 提交、签名、shipping label、CHID、extension INF 和 gradual rollout 详见 [Hardware Dashboard 参考](references/dashboard.md)。

WDK 与 Windows 版本变化、NuGet、WiFiCx、SDUC、ICE、UMDF和KASAN 等新能力详见 [版本变化参考](references/releases.md)。

DQI 的 Architecture/Trust/Lifecycle/Quality measures 四支柱详见 [Driver Quality Initiative 参考](references/quality-initiative.md)。

## 官方深入资料

- [获取 WDK](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk)、[构建驱动](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/building-a-driver)
- [创建设备驱动包](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/creating-a-driver-package)、[设备与驱动安装](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/)
- [DCH 设计原则](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/dch-principles-best-practices)、[驱动包隔离](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/driver-isolation)
- [测试签名](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/signing-a-driver-during-development-and-testing)、[公开发布签名](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/signing-a-driver-for-public-release)、[硬件开发人员中心](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/)
- [安全部署](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/safe-deployment-best-practices-for-drivers)、[分发驱动包](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/distributing-a-driver-package)
