# 设备技术目录

以下按微软驱动文档目录组织，具体模型、可用性和支持版本以各链接为准。同一项目应组合多个入口；例如 USB 音频设备同时需要 USB 和音频资料。

## 总线、平台与输入

| 领域 | 关注点 | 官方入口 |
| --- | --- | --- |
| USB | 枚举、端点、传输和电源 | [USB](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/) |
| PCI | 资源、中断、DMA 和设备电源 | [PCI](https://learn.microsoft.com/en-us/windows-hardware/drivers/pci/) |
| ACPI | 固件枚举、资源和设备方法 | [ACPI](https://learn.microsoft.com/en-us/windows-hardware/drivers/acpi/) |
| GPIO | 引脚、中断和控制器 | [GPIO](https://learn.microsoft.com/en-us/windows-hardware/drivers/gpio/) |
| SPB | 低速外围总线和连接资源 | [SPB](https://learn.microsoft.com/en-us/windows-hardware/drivers/spb/) |
| SD | SD 总线与设备 | [SD](https://learn.microsoft.com/en-us/windows-hardware/drivers/sd/) |
| 串口 | 串行设备与控制 | [Serial ports](https://learn.microsoft.com/en-us/windows-hardware/drivers/serports/) |
| 并口 | 并行端口和设备 | [Parallel ports](https://learn.microsoft.com/en-us/windows-hardware/drivers/parports/) |
| PCMCIA | PC Card 总线与设备 | [PCMCIA](https://learn.microsoft.com/en-us/windows-hardware/drivers/pcmcia/) |
| IEEE | IEEE 设备相关驱动 | [IEEE](https://learn.microsoft.com/en-us/windows-hardware/drivers/ieee/) |
| HID | 报告描述符、输入输出报告 | [HID](https://learn.microsoft.com/en-us/windows-hardware/drivers/hid/) |
| 硬件通知 | 平台按钮和通知 | [Hardware notifications](https://learn.microsoft.com/en-us/windows-hardware/drivers/gpiobtn/) |
| 多功能设备 | 复合功能及子设备 | [Multifunction](https://learn.microsoft.com/en-us/windows-hardware/drivers/multifunction/) |
| PWM/I3C/USB NCM | 平台接口或新类驱动方向；当前以官方目录与 DQI 为准 | [Driver Quality Initiative](https://learn.microsoft.com/en-us/windows-hardware/drivers/driver-quality-initiative) |

## 数据、媒体与网络

| 领域 | 关注点 | 官方入口 |
| --- | --- | --- |
| 文件系统 | 文件系统、minifilter 和过滤管理器 | [File systems](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/) |
| 存储 | 存储设备栈和小型端口 | [Storage](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/) |
| 网络 | 网络驱动、协议和过滤模型 | [Network](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/) |
| 蓝牙 | 蓝牙设备和协议栈 | [Bluetooth](https://learn.microsoft.com/en-us/windows-hardware/drivers/bluetooth/) |
| NetAdapterCx | 网络适配器类扩展 | [NetAdapterCx](https://learn.microsoft.com/en-us/windows-hardware/drivers/netcx/) |
| 移动宽带 | 移动宽带设备和适配器 | [Mobile broadband](https://learn.microsoft.com/en-us/windows-hardware/drivers/mobilebroadband/) |
| 音频 | 音频设备栈和流 | [Audio](https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/) |
| 图形 | 显示、图形驱动模型和呈现 | [Display](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/) |
| 流媒体 | 媒体流与设备 | [Streaming](https://learn.microsoft.com/en-us/windows-hardware/drivers/stream/) |
| 成像 | 图像采集设备 | [Imaging](https://learn.microsoft.com/en-us/windows-hardware/drivers/image/) |
| 打印 | 打印设备和驱动 | [Print](https://learn.microsoft.com/en-us/windows-hardware/drivers/print/) |
| 3D 打印 | 3D 打印设备 | [3D printing](https://learn.microsoft.com/en-us/windows-hardware/drivers/3dprint/) |
| 便携设备 | 便携设备接口与驱动 | [Portable devices](https://learn.microsoft.com/en-us/windows-hardware/drivers/portable/) |

## 其他设备与系统

| 领域 | 关注点 | 官方入口 |
| --- | --- | --- |
| 电池 | 电池与电源状态 | [Battery](https://learn.microsoft.com/en-us/windows-hardware/drivers/battery/) |
| 电源计量 | 电源计量设备 | [Power meter](https://learn.microsoft.com/en-us/windows-hardware/drivers/powermeter/) |
| 生物识别 | 设备和生物识别栈 | [Biometric](https://learn.microsoft.com/en-us/windows-hardware/drivers/biometric/) |
| GNSS | 定位设备 | [GNSS](https://learn.microsoft.com/en-us/windows-hardware/drivers/gnss/) |
| NFC | 近场通信 | [NFC](https://learn.microsoft.com/en-us/windows-hardware/drivers/nfc/) |
| 传感器 | 传感器数据和电源 | [Sensors](https://learn.microsoft.com/en-us/windows-hardware/drivers/sensors/) |
| 智能卡 | 读卡器及卡接口 | [Smart card](https://learn.microsoft.com/en-us/windows-hardware/drivers/smartcard/) |
| 销售终端 | POS 设备 | [Point of Service](https://learn.microsoft.com/en-us/windows-hardware/drivers/pos/) |
| 组件固件更新 | 组件固件更新协议 | [CFU](https://learn.microsoft.com/en-us/windows-hardware/drivers/cfu/) |
| 存储固件更新 | 存储设备固件更新 | [SFU](https://learn.microsoft.com/en-us/windows-hardware/drivers/sfu/) |
| 硬件错误 | 硬件错误报告架构 | [WHEA](https://learn.microsoft.com/en-us/windows-hardware/drivers/whea/) |
| Trusted Execution Environment | TEE/TrEE 平台与 DDI | [TrEE DDI index](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_treedrv) |
| 设备应用 | 与设备配套的应用 | [Device apps](https://learn.microsoft.com/en-us/windows-hardware/drivers/devapps/)、[Partner apps](https://learn.microsoft.com/en-us/windows-hardware/drivers/partnerapps/) |

还应按需参考 [设备技术总览](https://learn.microsoft.com/en-us/windows-hardware/drivers/device-and-driver-technologies)、[设备启动指南](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/) 和 [官方示例](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/)；该目录不是对各版本支持范围的保证。
