# WDK DDI/API 逐页索引与核查规则

DDI（Device Driver Interface）文档是构建和运行期契约，不是普通概念页；每个 DDI 都必须核对版本、目标、IRQL、上下文、缓冲区所有权和框架差异。

## 页面中必须核对的字段

1. **最低支持**：客户端、服务器、WDF/框架版本及目标平台；头文件存在不代表运行时或旧系统支持。
2. **Header 和 Library**：源文件应包含正确头文件并链接正确库；只复制示例签名但未匹配链接库可能构建失败或运行时解析失败。
3. **IRQL**：调用例程的最小/最大、返回前后及回调环境；不得以某个 sample 的调用位置推断。
4. **线程和进程上下文**：是否要求 arbitrary thread、caller context、current process 或 system context。
5. **输入输出/缓冲区所有权**：传入指针是否可读、可写、异步、必须 probe/lock、是否可在调用返回后失效。
6. **同步和生命周期**：对象是否需 reference、parent、deletion callback 或 cancellation/unload rundown。
7. **错误状态和失败恢复**：是否允许 NULL、STATUS_PENDING、STATUS_CANCELLED、资源不足、invalid parameter；每条状态都应对应资源清理。

## 命名空间入口

| 类别 | 官方入口 |
| --- | --- |
| WDM 内核及通用驱动支持例程 | [Kernel/DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_kernel) |
| WDF/KMDF/UMDF 框架 | [WDF DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_wdf) |
| USB | [USB DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_usbref) |
| 网络/NDIS | [Network DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_netvista) |
| Storage/StorPort | [Storage DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_storage) |
| File systems/minifilter | [IFS DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_ifsk) |
| Audio | [Audio DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_audio) |
| Display/graphics | [Display DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_display) |
| HID | [HID DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_hid) |
| PCI | [PCI DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_pci) |
| Sensors | [Sensors DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_sensors) |
| SPB | [SPB DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_spb) |
| GPIO | [GPIO/GpioClx technology index](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_gpio) |
| ACPI/bringup | [ACPI DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_acpi) |
| 完整 DDI 根目录 | [Windows Driver API Reference](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/) |

## 实际命名空间补充

- **Kernel**：`_kernel` 映射到 `wdm`、`ntddk`、`ntifs` 等；同一个符号可能由别名或封装函数实现，不应只按函数名推断。
- **WDF**：`_wdf` 映射到 `wdfdriver`、`wdfdevice`、`wdfio`、`wdfrequest`、`wdfusb`、`wdfchildlist`、`wdfpdo` 等；旧 UMDF 1 使用独立 `wudfddi`，不是 UMDF 2 的别名。
- **USB**：`_usbref` 之外，UCX/EMULATION/UFX/UCM/URS 分别使用 `ucx*`、`udecx*`、`ufx*`、`ucm*`、`urs*` 等命名空间；USB WDF 客户端还会使用 `wdfusb`。
- **Network**：NetAdapterCx 共享 `_netvista` 技术索引，实际页面分布在 `netadapter`、`netpacketqueue`、`netrxqueue`、`nettxqueue` 等 header；NDIS 页面使用 `ndis`。
- **Storage**：`_storage` 映射到 `storport`、`srb`、`scsi`、`ntddstor`、`ata`、`ufs` 等；协议和端口页面不能互相替代。
- **IFS**：`_ifsk` 映射到 `fltkernel`、`ntifs` 和共享 kernel headers；minifilter 回调与普通文件系统 I/O callback 不是同一 DDI 命名。
- **Audio**：`_audio` 包含 legacy `portcls`/`hdaudio` 和 ACX `acxdevice`/`acxcircuit`/`acxdriver` 等；不能从 PortCls DDI 推断 ACX callback。
- **Display**：`_display` 包含 `dispmprt`、`d3dkmddi`、`d3dkmdt` 和 `iddcx`；WDDM miniport callback 与 indirect display 或 user-mode display 有不同资源所有权。
- **HID**：`_hid` 包含 `hidport`、`hidclass`、`hidpi`、`hidspicx`、`vhf` 等；传输和 HID class callback 都可能由同一设备模型组合。
- **PCI**：`_pci` 页面可能映射到 `wdm`/`ntddk` 而不是独立 PCI header；配置空间应查 Bus Interface/IRP_MN_QUERY_INTERFACE，而不是假定 PCI header 总有一一对应符号。
- **Sensors**：`_sensors` 映射到 `sensorscx`、`sensorsclassextension`、`sensorsdriversutils` 等。
- **SPB**：控制器使用 `spbcx`，外围设备和 ACPI resource 使用 `spb`/`reshub` 等；同一设备栈的不同层应查对应 namespace。
- **GPIO 架构纠正**：DDI repository 的 pinned technology index 是 `_gpio`，下面再映射 `gpio.h`/`gpioclx.h` 等；仓库中没有直接证据证明 `_gpioclx` 是独立 technology index。
- **Smartcard 双索引**：`_smartcard` 和 `_smartcrd` 是需要区分的目录；不要静默合并。前者有单独 config/index，后者可能来自另一套头或旧概念，不以相同命名假定完全相同。
- **剩余 technology indexes**：`_gpio`、`_gpiobtn`、`_serports`、`_uart`、`_sd`、`_ieee`、`_parports`、`_pcmcia`、`_battery`、`_biometric`、`_bltooth`、`_gnss`、`_nfpdrivers`、`_pos`、`_powermeter`、`_smartcard`、`_smartcrd`、`_whea`、`_wpd_dk`、`_image`、`_print`、`_stream`、`_treedrv`、`_debugger`、`_devinst`、`_devtest`、`_dtf`、`_taef` 仍需逐页补充；每个都应建立 header 映射和 exact page 清单。

## 查找流程

1. 从官方概念页确定符号的所属组件或框架，再进入对应 namespace。
2. 搜索符号的 `nf-`（function）、`nc-`（callback）、`ns-`（structure）或 `ne-`（enumeration）页面，不把回调、结构、枚举和函数混成同一契约。
3. 核对函数是否只受 `NTDDI_*`/OS version 限制、是否受 KMDF/UMDF 版本限制、是否仅支持特定架构或 target platform。
4. 核对其是否为可观测状态、同步调用、异步调用或 send-and-forget；无法从函数名称推断所有权。
5. 记录调用位置、前置状态、IRQL、参数和失败处理到设计说明，避免以后只凭符号列表维护。

## 常见命名陷阱

- **Zw/Nt**：区分用户句柄、内核句柄、PreviousMode、异常和 reparse 条款；不要把任意 user handle 传给 kernel API。
- **Wdf**：共享方法和仅 KMDF/UMDF 方法可能同名或结构字段不同，必须核对 FrameworkVersion 和目标。
- **旧类库和新类扩展**：StorPort、NDIS、USB、Audio、SPB 等都有旧端口/新类扩展和兼容路；不要把旧回调直接复制到新模型。
- **同步和异步版本**：`Send`、`Complete`、`Forward`、`Mark`、`Unmark` 等可能在不同所有权状态下工作。
- **结构兼容性**：只初始化文档要求的长度/版本字段即可吗；每个结构是否有 SizeOf、Version 或 reserved 成员必须核对。

## 精确页面的解读规则

- 页面文件前缀区分函数 `nf-`、callback `nc-`、structure `ns-`、enumeration `ne-`、interface/IOCTL 等其他前缀；前缀只提示文档类型，不替代 API 契约。
- `req.header` 和 `req.include-header` 可以不同；按两个字段分别核对定义/包含。
- DDI 页面可能把 IRQL 留空；空值不表示任意 IRQL，例如 `StorPortInitialize` 的 IRQL metadata 可为空，但调用位置和调用上下文仍由具体概念页约束。
- 条件规则应逐项核对。例如缓冲区或传输例程可能在某些参数下允许 DISPATCH_LEVEL，在另一组参数下要求更低 IRQL。
- function 可以有别名或封装名，例如 `IoCreateDeviceSecure` 的实现名可能是 `WdmlibIoCreateDeviceSecure`；从别名和 header 同时验证。

## 源索引策略

在仓库中建立索引时：

1. 固定 conceptual 和 DDI 两个仓库提交；枚举完整 Git tree，不只依赖 GitHub 目录分页。
2. 解析每个 `_*/config.json` 和 `index.md`，保留 technology-to-header 的多对多关系和共享头。
3. 按 repository、commit、path、UID、api_name、关键字、title、description、header/IRQL/library/target/remarks 建索引。
4. 同时索引概念目录、include、redirect 和 cross-link；header index 不保证列出全部精确页面。
5. 标记源码名称与别名、URL 重定向、revision 后缀及当前版本冲突；不可静默统一有歧义的页面。

## 覆盖状态

本索引建立 DDI 命名空间入口和核查方法，尚未逐页穷举任何 API。新代码应对每个真实符号生成 `DDI evidence`：

```text
symbol:
source page:
target OS:
framework:
header:
library:
IRQL/context:
buffer ownership:
failure states:
verified by:
```
