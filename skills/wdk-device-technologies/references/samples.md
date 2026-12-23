# Windows 驱动官方样本目录

官方样本位于 [Microsoft/Windows-driver-samples](https://github.com/Microsoft/Windows-driver-samples) 和 Microsoft Samples portal。样本用于说明框架、回调和构建模式；转生产前必须遵循《[示例到生产驱动](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/from-sample-code-to-production-driver)》替换身份、GUID、文件名、IOCTL、资源和 INF。

## 通用

| 样本方向 | 典型用途 |
| --- | --- |
| KMDF/UMDF Echo、Toaster | 顺序队列、I/O、device add、INF、安装和框架生命周期的起点。 |
| IOCTL | 对 METHOD_BUFFERED、IN_DIRECT、OUT_DIRECT、NEITHER 的传输和安全边界对比。 |
| Cancel Safe IRP Queue | 手动 IRP 取消竞态和 cancel-safe queue。 |
| Hardware Event | kernel-to-user hardware event 通知和定时器 DPC。 |
| PCI/PLX9x5x | PCI device discovery、interrupt、资源和 WDF 分发。 |
| System DMA | V3 system DMA、scatter/gather 和缓存一致性。 |
| DCHU package toolkit | Universal/DCH/extension/package/组件模式。 |
| ObCallback/RegFltr/Trace | 安全回调、registry filter、ETW/WPP 和控制流。 |

官方入口：[General samples](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/general-driver-samples)

## 音频、媒体和图形

| 样本方向 | 典型用途 |
| --- | --- |
| SYSVAD | 多设备虚拟 WDM audio driver、格式、音频设备和流的起点。 |
| AvsCamera/Avshws/Avssamp | AVStream pin/filter-centric capture、模拟格式、帧率和音频。 |
| Driver MFT/Device Transform | Windows camera app 和 Media Foundation 的 user-mode transform。 |
| KMDOD | WDDM display-only miniport 和显示 DDI 最小实现。 |

官方入口：[Audio](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/audio-driver-samples)、[AVStream](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/avstream-driver-samples)、[Video](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/video-driver-samples)

## 文件系统和存储

| 样本方向 | 典型用途 |
| --- | --- |
| CDFS/FastFat | 文件系统实现参考；不应直接复制为新的自定义文件系统而不评估必要性。 |
| NullFilter/PassThrough/Scanner/SwapBuffer/Minispy | Filter Manager/minifilter 注册、callback、上下文、缓冲区交换和监控。 |
| StorAHCI/LSI_U3 | StorPort miniport、回调、队列和适配器特定逻辑。 |
| Disk/ClassPnP/MPIO DSM | storage class、系统库、MPIO vendor DSM 和多路径。 |

官方入口：[File systems](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/file-system-driver-samples)、[Storage](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/storage-driver-samples)

## USB、HID、网络和传感器

| 样本方向 | 典型用途 |
| --- | --- |
| OSR FX2 KMDF/UMDF2 | USB bulk/interrupt transfer、function/filter、设备元数据和电源。 |
| KMDF bus driver/Usbsamp | USB bus/function、full/high/SuperSpeed endpoint 和 composite concepts。 |
| UCM/UcmTcpci/UcmUcsi | USB Type-C port controller 和 UCSI/ACPI/UcmCx。 |
| HIDUSBFX2/vhidmini2/HID filter | HID 映射、minidriver、filter 和 report/feature IOCTL。 |
| NDIS filter/protocol/miniport/MUX/WFP/WSK | 网络角色、binding、协议、过滤、虚拟设备和 Windows Filtering Platform。 |
| NetAdapterCx virtual adapter | 现代 NIC/WDF/NDIS 与 RSS/power/data path。 |
| Sensor Activity/ADXL345/Custom/Fusion/Pedometer | UMDF 2 Sensor class extension、sensor property、report 和 virtual device。 |

官方入口：[USB](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/universal-serial-bus--usb--driver-samples)、[HID](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/human-interface-devices--hid--driver-samples)、[Network](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/networking-driver-samples)、[Sensor](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/sensor-driver-samples)

## GPIO、串口、SPB 和系统

| 样本方向 | 典型用途 |
| --- | --- |
| GPIO controller/peripheral | GpioClx controller callbacks、ActiveBoth/debounce 和 peripheral GPIO I/O。 |
| Serial/SerCx2 | serial controller、port config、peripheral and ring buffer I/O。 |
| SPB SkeletonI2C/Skeleton/other | SPB controller/peripheral and I²C/SPI resource hub. |
| PoFx/Thermal/SD | low power、temperature、secure digital 和设备验证。 |

官方入口：[GPIO](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/general-purpose-input-output--gpio--driver-samples)、[Serial](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/serial-driver-samples)、[SPB](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/simple-peripheral-bus--spb--driver-samples)、[Tools](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/driver-tools-samples)

## 转生产清单

- 替换 GUID、device interface、symbolic link、pool tag、IOCTL、PNP/Hardware ID、service name、device description、resource strings 和文件名。
- 检查所有输入/输出长度、取消、PnP/power、资源释放、remove lock、interrupt/DMA 和并发。
- 验证 package DCH/universal/isolated、INF、catalog、signing、HVCI、Verifier、WPP、DVL/HLK。
- 样本可能只支持特定 OS/架构/硬件；README 和 build script 一样需要逐项核对。
- KasanDemo/DV-FailDriver 等故意包含 bug 或 verifier violation，只用于测试工具行为，不可作为生产模板。
- ACX、NetAdapterCx、Indirect Display、Sensor 和 StorAHCI 等样本可能依赖特定框架版本、build.cmd、子模块或 board ASL；先核对 README 和 build 命令。
- SysVAD 模拟了虚拟音频设备，KMDOD 不支持 sleep 且可能用于特定 display-only 场景；不能直接按它的功能完整性判断生产质量。
