# 主要设备技术逐页参考

用于 USB、网络、存储、文件系统、音频、图形、HID、PCI、传感器和 SPB 的模型选择与验证入口。以下只归纳已读取的官方索引或概览，不代表专项目录已逐页完成。

## USB

- USB 是支持热插拔和多设备类的可扩展总线；Windows提供主机控制器、集线器、设备和应用栈。使用官方 USB 规范、Microsoft USB 支持文档和 USB-IF 认证要求。
- 外设功能驱动优先考虑内置类驱动、WinUSB 或自定义 KMDF/UMDF 客户端；复合设备应区分 Usbccgp 的父设备对象与每个函数的 PDO。
- 主机控制器驱动只有在开发指定控制器或自定义传输时才使用 UCX 客户端；非扩展控制器常由微软主机栈支持，不应自行替代。
- 函数控制器和设备端实现使用 UFX；Type-C 使用 UcmCx；双角色使用 UrsCx；虚拟/仿真设备使用 UdeCx。
- WinUSB 适合符合 Windows desktop/自定义应用通信需求的设备；真正的通用客户端需核对配置、接口、端点、传输、取消、序列化及复合设备规则。
- 测试时使用 MUTT/SuperMUTT、USB 设备栈跟踪和 USB 专项 HLK；覆盖枚举、配置选择、端点暂停、重置、意外移除、节能和合格的 Type-C/USB4 场景。
- 模型选择按 inbox class → WinUSB → UMDF → KMDF 的方向评估。单个应用且不使用 isochronous endpoints 时 WinUSB 常可避免自定义客户端；多应用或端点需求时核对 UMDF/客户端能力。使用官方 FX2 等样本时只作为架构起点，替换所有设备、GUID、IOCTL 和名称。

官方入口：[USB 总览](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/)、[USB client development](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/getting-started-with-usb-client-driver-development)、[USB host](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/developing-windows-drivers-for-usb-host-controllers)、[USB function](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/developing-windows-drivers-for-usb-function-controllers)、[USB Type-C](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/developing-windows-drivers-for-usb-type-c-connectors)、[supported classes](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/supported-usb-classes)

## 网络与 NetAdapterCx

- 网络驱动通常涉及协议、过滤和 miniport/网络适配器等栈位置；不要把普通设备栈对象和协议绑定等同。
- 新的 NIC 客户端可以使用 NetAdapterCx；它是 Windows 10 2004 起包含的 KMDF 类扩展，Windows 11 24H2 起提供 UMDF 版本。它保留 WDF 能力并在后台处理 NDIS 交互。
- 迁移旧 NDIS 6.x miniport 时逐项映射对象生命周期、配置、send/receive、RSS、power、INF 和调试，不直接照搬原始 NDIS callback。
- 网络包传输、接收、RSS、power、WDF 退出、对象生命周期和 INF 安装属于高风险并发及资源边界；逐项核对 NDIS 与 WDF 等价接口。
- Mobile Broadband 使用 MBBCx，Wi-Fi 使用 WiFiCx；只有在对应系统版本支持时选择特定类扩展。
- NDIS 常见角色分为 miniport、protocol、filter 和 intermediate；NetAdapterCx 不替代对 NDIS 数据、绑定和 inbox NDIS 协议的理解。网络虚拟适配器等样本可能要求特定 UMDF/构建脚本，不能照搬普通 solution build。
- NetAdapterCx client 创建项目需设置 Network Adapter class extension link，并选择 major/minor version；生产端应包含 `ntddk.h`、`wdf.h`、`netadaptercx.h`并核对当前版本。UMDF NetAdapterCx 不支持所有 KMDF DMA/client-buffer 功能，不能假定接口完全相同。

官方入口：[NetAdapterCx](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/)、[porting NDIS](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/porting-ndis-miniport-drivers-to-netadaptercx)、[network data](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/transferring-network-data)、[power](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/configuring-power-management)、[network overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/)

## 存储和文件系统

- 存储栈通常由 class、port、miniport 和 filter 组成；设备厂商多数只需为适配器实现 StorPort miniport，除非确实需要新的 storage class 或 silo/DSM。
- StorPort 提供常见存储端口能力，miniport 提供设备/适配器特定逻辑；不要用普通轮询、队列和 DMA 假设替代 StorPort 的角色、同步及缓冲区契约。
- 存储过滤、crash dump、silo、虚拟 miniport、CD-ROM、tape、changer 和 offloaded data transfer 有各自独立约束。
- 新文件系统几乎不需要自行开发；新 filter 一般使用 minifilter/Filter Manager 模型。充分理解重入、文件名、缓存、预写、取消、卸载、事务及卷装载/卸载。
- minifilter 的 Pre/Post callback、instance、volume、context、FLT_FILTERUNLOAD_CALLBACK 和 stream/listener 生命周期必须明确；不要在系统线程里假定任意用户进程上下文。
- 储存适配器通常写 StorPort miniport，不编写新的 storage class；过滤或 crash dump、Silo/DSM 和 storage virtual miniport 的资源和卸载规则独立核对。
- StorPort miniport roadmap 包括 architecture、capabilities、StorPort-to-miniport interface、StorPort-to-class SRB、virtual miniport、SCSI port porting、build/test/debug、package 和 signing。开发前先核对目标层，不以普通 KMDF queue 替代 StorPort SRB。

官方入口：[Storage overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/)、[StorPort](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/storport-driver-overview)、[Storage filter](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/storage-filter-drivers)、[File systems](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/)、[Minifilter concepts](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/filter-manager-concepts)

## 音频和图形

- WDM audio 由端口/miniport/类栓提供结构；音频适配器通常实现 miniport，微软提供通用端口和类支持。
- 音频模型要求明确流格式、缓冲区、时钟、pin、节点、设备接口、power、格式协商、设备不可用和热插拔；不能用普通读写请求假设替代 PortCls/KS 契约。
- Windows audio architecture、APO、audio miniport、audio processing 和版本差异分别属于不同边界；软件效果和驱动必须按所在位置选择 SDK/DDI。
- Display/graphics 使用 WDDM；compute accelerator 使用 MCDM，后者是 WDDM 2.0+ 的子集。XDDM 仅为旧 Windows 2000 到 Vista/7 兼容，不作为新驱动目标。
- 图形问题常涉及设备虚拟化、DMA、地址映射、TDR、present、显示模式、节能和进程上下文；测试真正的 GPU 状态与时序，不只测试用户态 API。
- ACX 是基于 KMDF 的新音频类扩展，支持适合的现代音频和流模型；Legacy PortCls 仍是 WDM 路径。ACX 与 PortCls 的回调、stream format、clock、pin 和卸载路径不能混用。

官方入口：[Audio overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/)、[WDM audio basics](https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/wdm-audio-architecture--basic-concepts)、[Audio miniport](https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/audio-miniport-drivers)、[Display and graphics](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/)、[WDDM](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/windows-vista-display-driver-model-design-guide)、[MCDM](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/mcdm)

## HID

- HID 是 USB 和多种传输总线下的报告描述符模型；报告、usage、usage page 和 top-level collection 定义设备可见语义。
- 三类报告：Input 从设备到应用；Output 从应用到设备；Feature 用于手动读写配置。每个 top-level collection 可含这些报告的组合。
- HID 客户端不能假定所有设备都由通用驱动直接管理；先检查系统 HID class、HID over I²C/USB/SPI 等传输及 vendor transport。
- 自定义 HID minidriver 或传输只处理描述符和传输；不要绕过报告长度、usage 和设备接口验证自行解释任意字节流。
- 测试报告长度、descriptor 变化、热插拔、电源、重复 usage、arrays/变量字段和低延迟数据丢失；HID sensor 和位置对敏感数据应核对用户隐私设置。
- HID over I²C/SPI/USB 等传输应尽量复用 inbox transport；只有供应商或虚拟设备需要自定义 transport 时再实现 transport minidriver。

官方入口：[HID overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/)、[HID Architecture](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/hid-architecture)、[HID API](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/hid-api)、[HID clients](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/hid-clients)、[HID usages](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/hid-usages)

## 打印和成像

- 新打印方案优先评估 Microsoft inbox IPP 类驱动和 Print Support App；不应假定第三方 GDI/v3/v4 驱动在后续 Windows 版本仍可长期更新。Print Support App 处理现代设备 UX 和部分 vendor capability，但不能替代设备协议和打印 spooler 的安全边界。
- print ticket、bidi、autoconfiguration、printer extension、rendering、isolation 和 spooler 组件各有独立职责；按照打印方案的兼容性、队列、部署和认证路径细分。
- 现代仍图像扫描使用 WIA/minidriver 模型；流式 camera 或 webcam 应同时核对 stream/AVStream 和设备媒体栈。`IWiaMiniDrv`、device item tree、properties、events 和 filter 都需要按实际设备实现。

官方入口：[Print overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/print/)、[Print Support App](https://learn.microsoft.com/en-us/windows-hardware/drivers/devapps/print-support-app-design-guide)、[Imaging overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/image/)

- v4 printer uses XPS filter pipeline, GPD/PPD/Bidi, manifest and PrintConfig; v3 XPSDrv separates conversion/render/configuration modules. Unidrv minidriver uses GPD feature/command constraints.
- WIA uses modern item trees and stream transfer, backed by user-mode mini/USB/microdriver; STI is legacy foundation and not a replacement. Scan feeder and duplex settings need complete/partial/empty-paper and front/back child items.
- WSD scanning may use inbox WIA WSD Scan; WSD Challenger is deprecated. Custom scanner INF should handle SOAP job ID/token, 60-second retrieval and WS-Scan/eSCL.

## 固件更新

- CFU 是组件固件更新协议；实现包括 Host/Device 分工、HID 或其他传输、完整性和失败恢复。虚拟 HID 模拟可用于开发和验证，但不能替代真实断电和恢复测试。
- SFU 用于特定存储固件更新场景；更新包和驱动必须遵循设备兼容性和安全要求。Microsoft StorFwUpdate 不替代固件镜像签名、解密或厂商验证；payload 的认证由相应链路负责。
- 通用设备固件可通过 Windows UEFI/firmware update package 流程发布；system firmware 使用平台 ESRT/UpdateCapsule 或受系统固件约束的路径，不与普通设备二进制包混为一个模型。
- 固件更新必须验证版本、区域、兼容性、签名、回滚、重试上限、断电恢复和 WHEA/heartbeat；部分场景会触发 BitLocker/secure boot 或用户体验限制。

官方入口：[CFU](https://learn.microsoft.com/en-us/windows-hardware/drivers/cfu/)、[SFU](https://learn.microsoft.com/en-us/windows-hardware/drivers/sfu/)、[Firmware updates](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/firmware-update)、[Windows UEFI firmware update platform](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/windows-uefi-firmware-update-platform)

## 其他专项

### 3D 打印、ACPI、蓝牙和电池

- 3D print 上层为 slicer/render 过滤或应用，下层按 USB/设备协议；内置 MS3DPrint 用于标准 G-code 类设备，WSD 等旧样本不可直接替代现代驱动。
- vendor ACPI function driver 可以扩展 Acpi.sys；operation-region handler 在 start 后注册，在 stop 前取消；control-method evaluation 包含同步和异步 IOCTL。
- battery 使用 Microsoft battery class driver 与 vendor miniclass driver 配对，miniclass 注册 callback 并处理电池状态通知。
- Bluetooth profile driver 通常是 WDM；通过 Bluetooth Request Block 构建请求，低功耗 GATT 有单独应用和 profile API。测试时使用 HLK/Bluetooth Test Platform。

来源：[3D print](https://learn.microsoft.com/en-us/windows-hardware/drivers/3dprint/)、[ACPI](https://learn.microsoft.com/en-us/windows-hardware/drivers/acpi/)、[Battery](https://learn.microsoft.com/en-us/windows-hardware/drivers/battery/)、[Bluetooth](https://learn.microsoft.com/en-us/windows-hardware/drivers/bluetooth/)

### 生物识别、GNSS、NFC 和 POS

- biometric 推荐 UMDF WBDI；capture、initialization、cancel 和 IOCTL sequence 与 USB I/O target 一起设计，测试时考虑抗欺骗、数据保护和设备隔离。
- GNSS 是 UMDF 2 function driver，通常禁止 IHV filter；驱动负责 start/get-fix/stop session、位置质量和数据回报。
- NFC 使用 NFC class extension；client 负责 transport-specific I/O，class extension 负责固定协议；安全、tag 轮询和传输取消都必须覆盖。
- POS barcode/Magnetic Stripe 等可使用 UMDF 2 universal sample；软件 scanner 可无硬件测试，但不能替代真实 POS/条码/支付设备验证。

来源：[Biometric](https://learn.microsoft.com/en-us/windows-hardware/drivers/biometric/)、[GNSS](https://learn.microsoft.com/en-us/windows-hardware/drivers/gnss/)、[NFC](https://learn.microsoft.com/en-us/windows-hardware/drivers/nfc/)、[POS](https://learn.microsoft.com/en-us/windows-hardware/drivers/pos/)

### SD、智能卡、串口、流媒体和便携设备

- SD driver 要区分 inbox storage stack 和 vendor-only card function；通过 SD bus interface open/initialize/close，并在 remove 时 dereference interface。
- smartcard reader 是 WDM reader/miniclass pair；reader 初始化 Smartcard、处理 Device Control；card-specific minidriver DLL 独立实现 card protocol。
- SerCx2 是 modern serial controller framework，peripheral 可用 UMDF/KMDF，new controller 应优先 SerCx2。
- streaming custom camera/avstream 需要 pin/media format、clock、DMA、capture和power；通用 UVC camera 尽量使用 inbox USB video class driver。
- portable device/WPD 可使用 WPD class drivers；unique protocol 才考虑 UMDF。WpdInfo/WpdMon/WpdDeviceInspector 用于调试。

来源：[SD](https://learn.microsoft.com/en-us/windows-hardware/drivers/sd/)、[Smartcard](https://learn.microsoft.com/en-us/windows-hardware/drivers/smartcard/)、[Serial](https://learn.microsoft.com/en-us/windows-hardware/drivers/serports/)、[Streaming](https://learn.microsoft.com/en-us/windows-hardware/drivers/stream/)、[Portable Devices](https://learn.microsoft.com/en-us/windows-hardware/drivers/portable/)

### WHEA、热管理和传统 WDM

- WHEA PSHED plug-in 是 WDM；registration uses `PshedRegisterPlugin`；V1 cannot deregister in the OS session, V2 can. `!whea`/`!errrec`用于分析 hardware error record。
- thermal device 由 kernel thermal management interface 控制；查询 `GUID_THERMAL_COOLING_INTERFACE`，实现 active/passive cooling callback，注意 temperature hysteresis 和 device removal。
- 传统 WDM 功能驱动、过滤驱动、总线驱动需要完整的 DriverEntry/AddDevice/dispatch/unload；新设备优先遵循 technology/UMDF/KMDF model，不把 WDM 当作默认起点。

来源：[WHEA](https://learn.microsoft.com/en-us/windows-hardware/drivers/whea/)、[Thermal](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/thermal-management)、[WDM](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/types-of-wdm-drivers)

## PCI、传感器和 SPB

### PCI/PCIe

- PCIe 功能包括 MSI/MSI-X、SR-IOV、Resizable BAR、Atomic Operations、ATS/PRI、LTR、OBFF 和 ARI 等，支持最小 Windows 版本由功能决定。
- 配置空间、segment、device BAR、resource order、interrupt 和 power 有独立访问约束；不要假定物理地址可直接解引用或任意寄存器偏移可读写。
- Start-Device IRP 中的资源顺序、配置空间、I/O resource usage reduction 和电源管理必须按总线分配结果实现。

来源：[PCI programming guide](https://learn.microsoft.com/en-us/windows-hardware/drivers/pci/)、[PCI power](https://learn.microsoft.com/en-us/windows-hardware/drivers/pci/pci-power-management-and-device-drivers)、[configuration space](https://learn.microsoft.com/en-us/windows-hardware/drivers/pci/accessing-pci-device-configuration-space)

### 传感器

- 传感器和位置平台按 category/type 组织数据；单个硬件可包含多个传感器，类别/类型由 GUID 表示。位置数据也可能来自 GPS、IP、tower 或 Wi-Fi 等逻辑或软件传感器。
- 传感器通常以 UMDF/WPD 模型实现，并使用类扩展减少 boilerplate。Sensor API 和 Location API 是不同的应用接口层，位置需遵循用户隐私和控制面设置。
- 流数据、权限、缓存、报告频率、状态变化和用户位置共享是安全及可靠性边界；不要把传感器 raw data 没验证就暴露给任意应用。

来源：[Sensor overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/sensors/)、[Sensor DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_sensors/)

### SPB 与平台固件

- SPB 包括 I²C、SPI 等低速串行总线；控制器驱动管理总线，外围设备驱动管理设备。
- SPB 不是通用 PnP 枚举总线，Windows 8 及以后通过 ACPI 固件枚举外围设备并提供 connection ID、clock/address 等资源及连接。
- SPB 连接的 peripheral 通常不是 memory-mapped；通过 SPB I/O 请求访问设备寄存器。外设中断在 SPB 外的独立硬件路径触发，ISR 因同步访问 SPB 设备而应按相关 DDI 在 PASSIVE_LEVEL 工作。
- 控制器类扩展是 SPBCx；外围设备实现使用其接口和 I/O 序列；不要把普通设备中断与 SPB 访问假定为同一队列或 IRQL。

来源：[SPB overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/spb/)、[SPB controller](https://learn.microsoft.com/en-us/windows-hardware/drivers/spb/spb-controller-drivers)、[SPB peripheral](https://learn.microsoft.com/en-us/windows-hardware/drivers/spb/spb-peripheral-device-drivers)、[SPB interrupts](https://learn.microsoft.com/en-us/windows-hardware/drivers/spb/interrupts-from-spb-connected-peripheral-devices)
