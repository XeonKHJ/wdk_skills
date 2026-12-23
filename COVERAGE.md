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
| [调试器命令](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/) | 已核实概念 | 已蒸馏 stack/context、!process/!thread、!drvobj/!devstack/!irp、WDFKD、pool、PnP/power 和常见 bugcheck 参数。 |
| [开发和验证工具](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/) | 已核实概念 | 已核对目录并提供静态/动态验证、跟踪、TAEF 和 WDTF 流程概览。 |
| [设备启动与固件](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/) | 已核实概念 | 已蒸馏 UEFI Secure Boot、ESRT/CHID、UpdateCapsule、ACPI表、D3cold、GPIO/SPB 和固件恢复要求。 |
| [WDK 版本变化与 Release Notes](https://learn.microsoft.com/en-us/windows-hardware/drivers/what-s-new-in-driver-development) | 已核实概念 | 已核对最新工具链、WiFiCx、SDUC、StorPort/NVMe ICE、UMDF、KASAN、CodeQL 和内核接口变化。 |
| [UWP/设备配套应用与 HSA](https://learn.microsoft.com/en-us/windows-hardware/drivers/devapps/) | 已核实概念 | 已蒸馏 device app、HSA custom capability/SCCD、Print Support App 和自动安装入口。 |
| [Partner 应用与系统设置](https://learn.microsoft.com/en-us/windows-hardware/drivers/partnerapps/) | 已核实概念 | 已核对 partner setting app、restricted/special capabilities、background/OEM trigger 和 mobile broadband/Wi-Fi Direct入口。 |
| [硬件合作伙伴中心](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/) | 已核实概念 | 已核对提交、签名、发布标签、CHID、extension INF、gradual rollout 和测试分发；API 逐端点仍待补充。 |
| [设备和驱动技术](https://learn.microsoft.com/en-us/windows-hardware/drivers/device-and-driver-technologies) | 已核实概念 | 已核对顶层目录并蒸馏 USB、网络/NetAdapterCx、存储/IFS、音频、图形、HID、PCI、传感器、SPB、打印、成像和固件的入口与模型。 |
| [Driver Quality Initiative](https://learn.microsoft.com/en-us/windows-hardware/drivers/driver-quality-initiative) | 已核实概念 | 已确认 Architecture、Trust、Lifecycle、Quality measures 四个支柱；具体技术和指标仍需逐页蒸馏。 |
| [DDI/API 参考](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/) | 已核实概念 | 已建立命名空间入口、页面核查规则和证据模板；未穷举任何框架或内核 API 页面。 |
| [Windows 驱动示例](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/) | 已核实概念 | 已建立通用、音频、存储、文件系统、HID、网络、USB、图形、传感器、GPIO 和工具样本索引；未逐个审查源代码。 |

## 主要设备技术状态

| 技术 | 状态 |
| --- | --- |
| USB、PCI、SPB、GPIO、HID、传感器、网络/NetAdapterCx | 已建立主要模型和 DDI入口，专项回调与详细页仍待逐页补完。 |
| 存储、文件系统、音频、图形/显示、流媒体、打印、成像、便携设备 | 已建立详细入口和模型选择，未逐页穷举专用回调与 DDI。 |
| 3D 打印、ACPI、SD、串口、智能卡、蓝牙、NFC、GNSS、POS、生物识别、电池 | 已建立入口及主要模型，仍需逐页补强安全、版本和测试细节。 |
| 固件更新、CFU、SFU、WHEA、TrEE、ACPI 平台固件、热管理 | 已建立安全和发布要求入口，仍需逐页补系统表、payload、状态和恢复细节。 |
| 驱动质量、硬件通知、多功能设备、电源计量、PWM/I3C/USB NCM | DQI 与目录入口已登记，缺少逐页回调、接口、测试和 DDI证据。 |

## 下一批优先级

1. 补足内核模式的 PnP、DMA、中断/DPC、同步、对象生命周期、排队和取消的逐页细节。
2. 补足 WDF 对象、框架锁、DMA、中断、同步和 UMDF/KMDF 差异。
3. 补足开发生命周期和设备安装中的 INF、DCH、包隔离、签名、证书和发布规则。
4. 补足调试器命令、Bug Check、转储、符号、跟踪和验证工具。
5. 按技术逐页补足 USB、网络、存储、文件系统、音频、图形、HID、传感器和平台固件。
6. 建立 WDK API/DDI 的可检索索引，但不把 API 列表本身当成逐页验证。
7. 补足打印、成像、设备配套应用、partner app 和每个新 WDK/Windows release 的变化清单。

参考文件会标注已读源页、Git blob 或提交 SHA（若可核实）以及已知遗漏；带版本约束的内容在最新官方页面变化时应重新核对。
