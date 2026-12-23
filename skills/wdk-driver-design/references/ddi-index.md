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
| GPIO | [GPIO/GpioClx DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_gpioclx) |
| ACPI/bringup | [ACPI DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_acpi) |
| 完整 DDI 根目录 | [Windows Driver API Reference](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/) |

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
