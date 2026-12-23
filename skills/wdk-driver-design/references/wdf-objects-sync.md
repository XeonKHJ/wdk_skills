# WDF 对象、同步、定时器和 UMDF：逐页蒸馏

用于框架对象生命周期、自动同步、等待/自旋锁、中断锁、定时器、工作项和 UMDF 2 选型。只归纳已核对页面；DMA、I/O target、中断和版本细节继续由后续批次补充。

## 框架对象

- WDF 是面向对象接口；驱动不直接访问对象结构，通过句柄调用方法和读取上下文。
- 所有对象都有 reference count、context space、deletion callback 和 parent。创建时引用计数通常为 1；引用计数降到零才能删除。
- 驱动相关数据应放在对象 context space，不放在跨对象全局变量中。父对象删除时 framework 会尝试删除子对象，`WdfObjectAttributes.ParentObject` 可覆盖默认父对象。
- context cleanup 与 destroy 分工：cleanup 回调可 balance 之前由驱动增加的 WdfObjectReference；destroy 在引用计数降到零后调用；任一回调负责释放对象创建时取得的资源。
- 多数对象不能由句柄简单 dereference 达到删除；deletion 仍需对象类型允许的 `WdfObjectDelete`。有些 framework-owned 对象禁止驱动删除，具体见对应 DDI。
- framework 在传递对象前会增加引用，驱动使用结束时递减内部引用；只有需要延长对象生命周期时才手动 `WdfObjectReference`，并在 cleanup 中成对 dereference。

来源：[Introduction to Framework Objects](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/introduction-to-framework-objects)、[Framework Object Life Cycle](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/framework-object-life-cycle)、[Summary of Framework Objects](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/summary-of-framework-objects)

## 自动同步和框架锁

- I/O callback 可以启用 automatic synchronization；作用域可按设备、队列或 none，执行级别可为 passive 或 dispatch。它只对同一 IRQL/执行级别的 callback 生效，不能替代跨层、下层 I/O target 和 arbitrary thread 的显式设计。
- 设备级或队列级 synchronization 是便利机制，不是把所有共享状态统一锁住的万能方案。修改 SynchronizationScope/ExecutionLevel 前先画出 callback 关系及重入路径。
- `WdfObjectAcquireLock/ReleaseLock` 取得 callback synchronization lock，可在 passive code 与 dispatch callback 间同步，但不能把它用于不支持的 callback 类型。
- wait lock 用于 PASSIVE_LEVEL 数据；spin lock 用于 <= DISPATCH_LEVEL 数据。持有 spin lock 时不可访问分页代码、等待、递归或调用可能 deadlock 的外部例程。
- DIRQL interrupt 对应框架 interrupt lock 是 spin lock；passive-level interrupt 对应 wait lock。锁持有期间 IRQL 由 framework/lock API 管理，释放后恢复原 IRQL。
- 不用交错或部分锁；持锁时调用 I/O target、完成、队列转发或可能触发 callback 的接口容易引发 recursion/deadlock。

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

来源：[Getting Started with UMDF 2](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/getting-started-with-umdf-version-2)、[UMDF Version History](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/umdf-version-history)、[Comparing UMDF 2 and KMDF](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/comparing-umdf-2-0-functionality-to-kmdf)

## 待覆盖

后续应补 WDF DMA、interrupt、I/O target、power policy owner、object ownership、UMDF host 退出和具体 DDI IRQL/框架版本。不要把本文件视为完整 WDF API 清单。
