# WDF 对象、同步、定时器和 UMDF：逐页蒸馏

用于框架对象生命周期、自动同步、等待/自旋锁、中断锁、定时器、工作项和 UMDF 2 选型。只归纳已核对页面；DMA、I/O target、中断和版本细节继续由后续批次补充。

## 框架对象

- WDF 是面向对象接口；驱动不直接访问对象结构，通过句柄调用方法和读取上下文。
- 所有对象都有 reference count、context space、deletion callback 和 parent。创建时引用计数通常为 1；引用计数降到零才能删除。
- 驱动相关数据应放在对象 context space，不放在跨对象全局变量中。父对象删除时 framework 会尝试删除子对象，`WdfObjectAttributes.ParentObject` 可覆盖默认父对象。
- context cleanup 与 destroy 分工：cleanup 回调可 balance 之前由驱动增加的 WdfObjectReference；destroy 在引用计数降到零后调用；任一回调负责释放对象创建时取得的资源。
- 多数对象不能由句柄简单 dereference 达到删除；deletion 仍需对象类型允许的 `WdfObjectDelete`。有些 framework-owned 对象禁止驱动删除，具体见对应 DDI。
- framework 在传递对象前会增加引用，驱动使用结束时递减内部引用；只有需要延长对象生命周期时才手动 `WdfObjectReference`，并在 cleanup 中成对 dereference。
- context space 默认零初始化；对象删除时清理单独分配的资源应放在 cleanup/destroy callback，而不是把 resource lifetime 放进任意 work item 或全局变量。

来源：[Introduction to Framework Objects](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/introduction-to-framework-objects)、[Framework Object Life Cycle](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/framework-object-life-cycle)、[Summary of Framework Objects](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/summary-of-framework-objects)

## 自动同步和框架锁

- I/O callback 可以启用 automatic synchronization；作用域可按设备、队列或 none，执行级别可为 passive 或 dispatch。它只对同一 IRQL/执行级别的 callback 生效，不能替代跨层、下层 I/O target 和 arbitrary thread 的显式设计。
- 设备级或队列级 synchronization 是便利机制，不是把所有共享状态统一锁住的万能方案。修改 SynchronizationScope/ExecutionLevel 前先画出 callback 关系及重入路径。
- `WdfObjectAcquireLock/ReleaseLock` 取得 callback synchronization lock，可在 passive code 与 dispatch callback 间同步，但不能把它用于不支持的 callback 类型。
- wait lock 用于 PASSIVE_LEVEL 数据；spin lock 用于 <= DISPATCH_LEVEL 数据。持有 spin lock 时不可访问分页代码、等待、递归或调用可能 deadlock 的外部例程。
- DIRQL interrupt 对应框架 interrupt lock 是 spin lock；passive-level interrupt 对应 wait lock。锁持有期间 IRQL 由 framework/lock API 管理，释放后恢复原 IRQL。
- 不用交错或部分锁；持锁时调用 I/O target、完成、队列转发或可能触发 callback 的接口容易引发 recursion/deadlock。
- 驱动默认 `WdfSynchronizationScopeNone`；不要假定 I/O callback 已自动串行。只有明确适合的对象/queue 才开启 automatic serialization。
- `AutomaticSerialization` 可覆盖 timer/DPC/interrupt/work item callback，但不能等同于 ISR 或 completion routine 的同步；completion 的竞争仍需 unmark/mark 和正常取消所有权检查。

来源：[Using Automatic Synchronization](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/using-automatic-synchronization)、[Using Framework Locks](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/using-framework-locks)、[Framework Locks DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/_wdf/)

## 定时器

- `WdfTimerCreate` 创建定时器并绑定一个 EvtTimerFunc 和周期；需要传入 due time 后才开始，非周期定时器到期后可重新 start。
- timer parent 被删除时 framework 停止 timer 并删除对象；非周期和周期定时器都应明确停止、剩余回调和 parent 生命周期。
- KMDF 1.9 以前 timer callback 是 DPC；KMDF 1.9 及以后可设置 passive timer，它作为 work item 在 PASSIVE_LEVEL运行，不能设为周期 timer。
- UMDF 2.0 timer callback 在用户模式 thread pool；UMDF 定时器始终按 passive/user-mode 线程执行。
- no-wake timer 不唤醒低功耗系统；可用于非关键周期操作，KMDF 1.13 和 UMDF 2.0 起支持。
- high-resolution timer 只在 KMDF 1.13 起支持，可在 1 毫秒级别要求时使用；高精度会增加电源和系统调度成本。
- standard timer 精度受 system clock tick granularity；不要把任意定时器结果当成硬实时保证。

来源：[Using Timers](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/using-timers)、[Timer DDI](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdftimer/)

## 工作项

- work item 把耗时、不适合 interrupt/high-IRQL 代码的任务交给 system worker 或 framework work item callback。
- 不能重复排队同一个已排队或已运行的 work item；不能假定每次 queue 都执行一次。队列 flood 可能形成 DOS 或资源压力。
- work item callback 到 object deletion 前必须完成；flush/cancel 时使用对应框架接口等待或停止后再删除 parent。
- work item 用于 short-duration/passive-level tasks；阻塞、无期限等待、轮询或会占用大量工作线程的操作应重新设计。
- timer 的 DPC 代码应只做必要 work item schedule，长时间逻辑放进 work item 或专用线程。

来源：[Using Work Items](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/using-workitems)、[Framework Work Items](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/using-workitems)

## UMDF 2 与 KMDF

- UMDF 1 已不适合作为新驱动；新驱动应使用 UMDF 2 或其他明确适合的现代模型。
- UMDF 2 使用 C，方法、参数、结构在共享功能上与 KMDF 命名一致；共享功能可通过 target platform 和条件宏在两种框架之间编译。
- 小部分方法、callback 和结构成员只属于 KMDF 或 UMDF；必须逐项查阅 DDI。不要把“版本相同”视为所有 UMDF/KMDF API 都等价。
- UMDF 2 运行于用户模式主机进程，隔离性和崩溃影响比 KMDF 更可控，但设备 I/O、共享内存、进程退出和 host 复活仍需生命周期处理。
- 选择 UMDF 时核对设备技术支持、需要的内核接口、驱动主机、部署和认证要求；选择原因应在交付文档中说明。
- pooled UMDF host 是共享地址空间；driver host 的 PnP/power/cancel 等关键请求有默认约 60 秒超时，超时后 host 可终止并尝试重启设备。回调应报告进度并避免永久阻塞。
- UMDF 的 buffer method 是 preference；effective method 可因 request 和缓冲区而变化。UMDF 不能直接使用 METHOD_NEITHER，只有在参数可安全转换时才启用转换，且仍需维护进程上下文和生命周期。

## 电源策略所有权

- 每个设备只允许一个 power policy owner；默认 function driver 是 owner，无 function/raw PDO 时通常 bus driver owner。
- owner 决定 D1/D2/D3 等 device state，并由 framework 在 system sleep/wake 时向 bus 发出请求；设备驱动不直接绕过 framework 修改状态。
- owner 同时管理 S0 idle、device wake 和 system wake；支持时注册 power policy callbacks。
- 转移 ownership 时，默认 owner 调用 `WdfDeviceInitSetPowerPolicyOwnership(FALSE)`，新 owner 调用 TRUE；不是只切换回调或队列。
- 位于 power policy owner 上方的队列通常不应使用 power-managed queue，否则请求无法到达 owner 唤醒设备。

## DMA、中断和 I/O target

- DMA 支持只适用于 KMDF，不是所有框架都具有相同能力。为设备创建 DMA enabler，并按传输对齐、最大长度和分割限制初始化 transaction。
- 一个 DMA transaction 可以包含多个硬件 transfer；每次 transfer 调用适当的 `WdfDmaTransactionDmaCompleted*`。`FALSE` 表示仍需继续 transfer，`TRUE` 表示最后 transfer 已完成；仍需检查完成状态再 complete transaction/request。
- ISR 应捕获 volatile 状态并排队 DPC；PASSIVE_LEVEL work 使用 work item。设备中断共享状态时用 WdfInterruptSynchronize/interrupt lock，不只依赖自动 queue synchronization。
- 中断对象为每个设备支持的 interrupt/vector/MSI message 创建一次；通常在 `EvtDriverDeviceAdd` 创建，也可在 `EvtDevicePrepareHardware` 创建。`WdfInterruptCreate` 配置 `EvtInterruptEnable/Disable/Isr/Dpc/WorkItem`。
- 非 SoC 驱动通常使用 DIRQL interrupt；framework 1.11+在 Windows 8+可使用 passive-level interrupt，UMDF 中包括 level/edge/MSI 等受框架支持的类型。不要把旧 passive ISR/MSI 限制泛化到新 UMDF。
- interrupt 由 framework 自动随 parent 删除，驱动不得提前调用 `WdfObjectDelete`。interrupt parent 可为 device/queue，启用 parent automatic serialization 时同步 DPC/work item 与父对象回调。
- 资源重平衡可能改变 interrupt set；不能假定每次都获得全部请求的 MSI 数量，最坏情况下要能使用单个 line-based interrupt。
- 被动级 interrupt 必须在完成请求前释放 interrupt lock；automatic serialization 下不要从 interrupt DPC/work item 发起同步 I/O。arbitrary thread 上可 TryToAcquireLock，失败时 defer。
- I/O target 分为本地和远程；local target 用 `WdfDeviceGetIoTarget` 获取，remote target 需创建/打开并在 remove/close/reopen 时处理状态。
- 异步 WdfRequestSend 时设置格式、completion routine、发送并检查失败状态；synchronous send 只能在适用 IRQL/超时环境使用。

## 多版本和可用性检查

- 为旧 OS 运行的新版 WDF 驯动需要设置 Minimum Required 和 Target Version，并确保 `_NT_TARGET_VERSION` 和框架版本组合合理。
- 调用新 DDI/结构前使用 `WDF_IS_FUNCTION_AVAILABLE`、`WDF_IS_STRUCTURE_AVAILABLE` 和 `WDF_IS_FIELD_AVAILABLE` 等检查；缺少检查可能导致宿主崩溃、bugcheck 或 memory corruption。
- 只支持系统调用或结构存在不代表所有目标设备都支持；还要核对 OS/框架版本、头文件、IRQL、缓冲区和回调契约。

来源：[Getting Started with UMDF 2](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/getting-started-with-umdf-version-2)、[UMDF Version History](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/umdf-version-history)、[Comparing UMDF 2 and KMDF](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/comparing-umdf-2-0-functionality-to-kmdf)

## 待覆盖

后续应补 WDF DMA、interrupt、I/O target、power policy owner、object ownership、UMDF host 退出和具体 DDI IRQL/框架版本。不要把本文件视为完整 WDF API 清单。
