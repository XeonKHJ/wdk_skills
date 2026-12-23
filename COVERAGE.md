# WDK 文档蒸馏覆盖状态

本文件记录仓库目前对 Microsoft Learn WDK 文档的实际覆盖，不把目录链接或目录映射等同于逐页阅读。状态会随后续批次更新。

## 状态定义

- **已核实概念**：已读取至少一组相关官方正文，并已记录源页面和边界条件。
- **目录已核对**：已核对官方 `toc.yml` 的结构或入口，但未逐页蒸馏。
- **未开始**：尚未核对该分区的官方正文。

## 顶层分区

| 分区 | 状态 | 当前结果 |
| --- | --- | --- |
| [入门与驱动概念](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/) | 已核实概念 | 已蒸馏选题、用户/内核模式、虚拟地址、设备树、栈、模型、版本和示例转生产页面。 |
| [Windows Driver Frameworks](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/) | 已核实概念 | 已蒸馏设备创建、PnP/电源、资源准备、队列、请求所有权和取消等页面。 |
| [内核模式驱动架构](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/) | 已核实概念 | 已蒸馏设计目标、内存、IRP、I/O、PnP/电源、中断/DPC、同步和可靠性页面的核心约束。 |
| [构建、测试和部署](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/) | 已核实概念 | 已核对生命周期目录并蒸馏工具链、DCH、包隔离、INF、签名、测试部署、发布和回滚。 |
| [设备与驱动安装](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/) | 已核实概念 | 已核对安装目录并蒸馏设备识别、rank/DriverVer、Driver Store、Universal INF 和安全安装概览。 |
| [驱动安全](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/) | 已核实概念 | 已蒸馏威胁模型、设备 ACL/命名空间、IOCTL/缓冲区、特权接口和 HVCI/BinSkim。 |
| [调试工具](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/) | 已核实概念 | 已蒸馏 host/target、符号、转储、Bug Check、Verifier、CodeQL、WPP、DVL、TAEF、WDTF 和 HLK 路径。 |
| [调试器命令](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/) | 目录已核对 | 尚需逐页归纳命令语义、适用内核/用户模式和典型输出。 |
| [开发和验证工具](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/) | 已核实概念 | 已核对目录并提供静态/动态验证、跟踪、TAEF 和 WDTF 流程概览。 |
| [设备启动与固件](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/) | 目录已核对 | 包括固件安全、UEFI、固件更新、ACPI、SMBIOS 和 SoC 平台指南，仍待逐页蒸馏。 |
| [硬件合作伙伴中心](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/) | 目录已核对 | 包括提交、签名、发布标签、飞行、报告、驱动度量和仪表板 API，仍待逐页蒸馏。 |
| [设备和驱动技术](https://learn.microsoft.com/en-us/windows-hardware/drivers/device-and-driver-technologies) | 已核实概念 | 已核对顶层目录并蒸馏 USB、网络/NetAdapterCx、存储/IFS、音频、图形、HID、PCI、传感器、SPB、打印、成像和固件的入口与模型。 |
| [DDI/API 参考](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/) | 已核实概念 | 已建立命名空间入口、页面核查规则和证据模板；未穷举任何框架或内核 API 页面。 |
| [Windows 驱动示例](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/) | 目录已核对 | 已核对示例类别；未逐个审查示例及其源代码。 |

## 主要设备技术状态

| 技术 | 状态 |
| --- | --- |
| 3D 打印、ACPI、GPIO、SPB、PCI、USB、串口、SD、IEEE、PCMCIA | 目录入口已建立，尚未逐页蒸馏。 |
| 音频、图形/显示、流媒体、摄像/成像、打印、WIA、便携设备 | 目录入口已建立，尚未逐页蒸馏。 |
| 文件系统、存储、网络、NetAdapterCx、移动宽带、蓝牙、NFC | 目录入口已建立，尚未逐页蒸馏。 |
| HID、传感器、GNSS、电池、智能卡、POS、生物识别、硬件通知 | 目录入口已建立，尚未逐页蒸馏。 |
| 固件更新、CFU、SFU、WHEA、TrEE、ACPI 平台固件 | 目录入口已建立，尚需分批逐页蒸馏。 |

## 下一批优先级

1. 补足内核模式的 PnP、DMA、中断/DPC、同步、对象生命周期、排队和取消的逐页细节。
2. 补足 WDF 对象、框架锁、DMA、中断、同步和 UMDF/KMDF 差异。
3. 补足开发生命周期和设备安装中的 INF、DCH、包隔离、签名、证书和发布规则。
4. 补足调试器命令、Bug Check、转储、符号、跟踪和验证工具。
5. 按技术逐页补足 USB、网络、存储、文件系统、音频、图形、HID、传感器和平台固件。
6. 建立 WDK API/DDI 的可检索索引，但不把 API 列表本身当成逐页验证。

参考文件会标注已读源页、Git blob 或提交 SHA（若可核实）以及已知遗漏；带版本约束的内容在最新官方页面变化时应重新核对。
