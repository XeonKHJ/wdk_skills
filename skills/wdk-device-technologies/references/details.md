# 主要设备技术逐页参考

用于 USB、网络、存储、文件系统、音频、图形、HID、PCI、传感器和 SPB 的模型选择与验证入口。以下只归纳已读取的官方索引或概览，不代表专项目录已逐页完成。

## USB

- USB 是支持热插拔和多设备类的可扩展总线；Windows提供主机控制器、集线器、设备和应用栈。使用官方 USB 规范、Microsoft USB 支持文档和 USB-IF 认证要求。
- 外设功能驱动优先考虑内置类驱动、WinUSB 或自定义 KMDF/UMDF 客户端；复合设备应区分 Usbccgp 的父设备对象与每个函数的 PDO。
- 主机控制器驱动只有在开发指定控制器或自定义传输时才使用 UCX 客户端；非扩展控制器常由微软主机栈支持，不应自行替代。
- 函数控制器和设备端实现使用 UFX；Type-C 使用 UcmCx；双角色使用 UrsCx；虚拟/仿真设备使用 UdeCx。
- WinUSB 适合符合 Windows desktop/自定义应用通信需求的设备；真正的通用客户端需核对配置、接口、端点、传输、取消、序列化及复合设备规则。
- 测试时使用 MUTT/SuperMUTT、USB 设备栈跟踪和 USB 专项 HLK；覆盖枚举、配置选择、端点暂停、重置、意外移除、节能和合格的 Type-C/USB4 场景。

官方入口：[USB 总览](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/)、[USB client development](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/getting-started-with-usb-client-driver-development)、[USB host](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/developing-windows-drivers-for-usb-host-controllers)、[USB function](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/developing-windows-drivers-for-usb-function-controllers)、[USB Type-C](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/developing-windows-drivers-for-usb-type-c-connectors)、[supported classes](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/supported-usb-classes)

## 网络与 NetAdapterCx

- 网络驱动通常涉及协议、过滤和 miniport/网络适配器等栈位置；不要把普通设备栈对象和协议绑定等同。
- 新的 NIC 客户端可以使用 NetAdapterCx；它是 Windows 10 2004 起包含的 KMDF 类扩展，Windows 11 24H2 起提供 UMDF 版本。它保留 WDF 能力并在后台处理 NDIS 交互。
- 迁移旧 NDIS 6.x miniport 时逐项映射对象生命周期、配置、send/receive、RSS、power、INF 和调试，不直接照搬原始 NDIS callback。
- 网络包传输、接收、RSS、power、WDF 退出、对象生命周期和 INF 安装属于高风险并发及资源边界；逐项核对 NDIS 与 WDF 等价接口。
- Mobile Broadband 使用 MBBCx，Wi-Fi 使用 WiFiCx；只有在对应系统版本支持时选择特定类扩展。

官方入口：[NetAdapterCx](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/)、[porting NDIS](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/porting-ndis-miniport-drivers-to-netadaptercx)、[network data](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/transferring-network-data)、[power](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/configuring-power-management)、[network overview](/windows-hardware/drivers/network)

## 存储和文件系统

- 存储栈通常由 class、port、miniport 和 filter 组成；设备厂商多数只需为适配器实现 StorPort miniport，除非确实需要新的 storage class 或 silo/DSM。
- StorPort 提供常见存储端口能力，miniport 提供设备/适配器特定逻辑；不要用普通轮询、队列和 DMA 假设替代 StorPort 的角色、同步及缓冲区契约。
- 存储过滤、crash dump、silo、虚拟 miniport、CD-ROM、tape、changer 和 offloaded data transfer 有各自独立约束。
- 新文件系统几乎不需要自行开发；新 filter 一般使用 minifilter/Filter Manager 模型。充分理解重入、文件名、缓存、预写、取消、卸载、事务及卷装载/卸载。
- minifilter 的 Pre/Post callback、instance、volume、context、FLT_FILTERUNLOAD_CALLBACK 和 stream/listener 生命周期必须明确；不要在系统线程里假定任意用户进程上下文。

官方入口：[Storage overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/)、[StorPort](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/storport-driver-overview)、[Storage filter](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/storage-filter-drivers)、[File systems](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/)、[Minifilter concepts](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/filter-manager-concepts)

## 音频和图形

- WDM audio 由端口/miniport/类栓提供结构；音频适配器通常实现 miniport，微软提供通用端口和类支持。
- 音频模型要求明确流格式、缓冲区、时钟、pin、节点、设备接口、power、格式协商、设备不可用和热插拔；不能用普通读写请求假设替代 PortCls/KS 契约。
- Windows audio architecture、APO、audio miniport、audio processing 和版本差异分别属于不同边界；软件效果和驱动必须按所在位置选择 SDK/DDI。
- Display/graphics 使用 WDDM；compute accelerator 使用 MCDM，后者是 WDDM 2.0+ 的子集。XDDM 仅为旧 Windows 2000 到 Vista/7 兼容，不作为新驱动目标。
- 图形问题常涉及设备虚拟化、DMA、地址映射、TDR、present、显示模式、节能和进程上下文；测试真正的 GPU 状态与时序，不只测试用户态 API。

官方入口：[Audio overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/)、[WDM audio basics](https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/wdm-audio-architecture--basic-concepts)、[Audio miniport](https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/audio-miniport-drivers)、[Display and graphics](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/)、[WDDM](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/windows-vista-display-driver-model-design-guide)、[MCDM](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/mcdm)

## HID

- HID 是 USB 和多种传输总线下的报告描述符模型；报告、usage、usage page 和 top-level collection 定义设备可见语义。
- 三类报告：Input 从设备到应用；Output 从应用到设备；Feature 用于手动读写配置。每个 top-level collection 可含这些报告的组合。
- HID 客户端不能假定所有设备都由通用驱动直接管理；先检查系统 HID class、HID over I²C/USB/SPI 等传输及 vendor transport。
- 自定义 HID minidriver 或传输只处理描述符和传输；不要绕过报告长度、usage 和设备接口验证自行解释任意字节流。
- 测试报告长度、descriptor 变化、热插拔、电源、重复 usage、arrays/变量字段和低延迟数据丢失；HID sensor 和位置对敏感数据应核对用户隐私设置。

官方入口：[HID overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/)、[HID Architecture](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/hid-architecture)、[HID API](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/hid-api)、[HID clients](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/hid-clients)、[HID usages](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/hid-usages)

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

来源：[Sensor overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/sensors/)、[Sensor DDI](/windows-hardware/drivers/ddi/_sensors/)

### SPB 与平台固件

- SPB 包括 I²C、SPI 等低速串行总线；控制器驱动管理总线，外围设备驱动管理设备。
- SPB 不是通用 PnP 枚举总线，Windows 8 及以后通过 ACPI 固件枚举外围设备并提供 connection ID、clock/address 等资源及连接。
- SPB 连接的 peripheral 通常不是 memory-mapped；通过 SPB I/O 请求访问设备寄存器。外设中断在 SPB 外的独立硬件路径触发，ISR 因同步访问 SPB 设备而应按相关 DDI 在 PASSIVE_LEVEL 工作。
- 控制器类扩展是 SPBCx；外围设备实现使用其接口和 I/O 序列；不要把普通设备中断与 SPB 访问假定为同一队列或 IRQL。

来源：[SPB overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/spb/)、[SPB controller](https://learn.microsoft.com/en-us/windows-hardware/drivers/spb/spb-controller-drivers)、[SPB peripheral](https://learn.microsoft.com/en-us/windows-hardware/drivers/spb/spb-peripheral-device-drivers)、[SPB interrupts](https://learn.microsoft.com/en-us/windows-hardware/drivers/spb/interrupts-from-spb-connected-peripheral-devices)
