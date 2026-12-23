# 内核模式架构与可靠性：逐页蒸馏

用于 WDM、IRP、内核内存、对象、中断/DPC、同步、PnP/电源及可靠性审查。本文只归纳已读取的官方页面；完整目录仍需继续逐页覆盖。源提交以 MicrosoftDocs/windows-driver-docs 当前公开快照为依据，具体 Git blob 仅作为阅读版本标识。

## 总体设计目标

- **可移植**：内核驱动应尽量以 C 编写，使用 WDK 头文件、公开支持例程、宏、常量和类型，隔离平台依赖，不依赖编译器实现细节或状态型 C runtime。内核模式不能假定可移植地调用用户模式 `Rtl*` 例程。
- **可配置**：设备资源由 PnP 动态分配，驱动不得硬编码 I/O 端口、中断、DMA 或内存资源，也不能假定设备栈上下方唯一组合。PnP 总线和管理器维护设备资源能力及已分配资源。
- **始终可抢占和可中断**：线程可被更高优先级线程抢占；ISR 可被更高 IRQL 中断。IRQL 是运行约束，不是普通线程优先级。高 IRQL 下只保留关键操作，ISR 应保存状态并尽快排队 DPC。
- **多处理器安全**：SMP 上不能假定只有一个处理器访问共享数据或设备寄存器。共享状态、设备寄存器和队列必须按合适的锁、IRQL 与原子操作保护。
- **对象式**：使用支持例程操作系统对象，不直接访问不透明结构；用公开接口保持版本和实现变化下的兼容性。
- **IRP 驱动的异步 I/O**：I/O manager 创建和路由 IRP；同一请求可跨多个驱动。每个设备栈位置都有自己的 I/O stack location；IRP 可被驱动跨调度、排队或重新使用。

入口：[内核架构设计指南](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/)、[设计目标](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/design-goals-for-kernel-mode-drivers)、[可靠内核驱动](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/creating-reliable-kernel-mode-drivers)

## Windows 组件和对象

- I/O manager 负责应用与设备接口间通信并路由 IRP；PnP manager 负责设备识别、资源和栈构建；Power manager 负责系统及设备状态；Memory manager 负责虚拟/物理内存和池。
- 驱动、设备和系统硬件由对象表示。常见对象包括文件对象、设备对象、驱动对象；对象与句柄的生命周期和引用规则由定义对象的组件管理。
- 不透明对象不得直接读取内部成员，只通过公开支持例程操作。持有句柄时应验证句柄有效、可访问及对象类型；内核栈、设备扩展、池和对象生命周期不要混为一体。
- 对象生命周期、引用和卸载不允许依赖全局假设。所有异步回调、工作项和下层 I/O 都可能继续运行时，不能直接释放设备上下文或对象。

来源：[Windows Components](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/overview-of-windows-components)、[Object-Based](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/object-based)、[Managing Kernel Objects](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/managing-kernel-objects)、[Reliable Drivers](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/creating-reliable-kernel-mode-drivers)

## IRQL、抢占和同步

从低到高常见约束可概括为：

| 层次 | 常见运行环境 | 设计约束 |
| --- | --- | --- |
| PASSIVE_LEVEL | 普通线程、可分页例程 | 可等待、可执行普通内存分配和可分页操作；具体 DDI 仍须核对。 |
| APC_LEVEL | APC 上下文 | 不能假定任意等待允许；按具体例程约束核对。 |
| DISPATCH_LEVEL | 调度器、DPC | 不等待信号对象；不得访问分页代码/数据或使用不允许该 IRQL 的例程。 |
| DIRQL | 设备中断 | ISR 必须短小；保存状态并尽快排队 DPC；不等待、不做长计算、不访问可分页内容。 |

- 系统调度线程和较高 IRQL 的中断都可能抢占同一代码；不能假定一次 I/O 在同一线程上下文完成。
- 最高级或最高级附近的驱动调度例程可能在请求线程上下文运行，但中低级及最低级驱动通常在任意线程上下文执行。
- dispatcher object 等待只能由合适的线程上下文、IRQL 和同步 I/O 路径使用；异步读写调度例程一般不能等待。
- spin lock 用于短临界区和至少 DISPATCH_LEVEL 或 DIRQL；持锁时间应极短，不调用可分页代码、异常、阻塞例程或可能死锁的其他锁。
- 普通锁、互斥、信号量、ERESOURCE 和 spin lock 不能混用；按作用域、上下文、等待能力和 IRQL 选择。持锁范围结束前不得调用可能递归或阻塞的上层接口。

来源：[Always Preemptible and Interruptible](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/always-preemptible-and-always-interruptible)、[Multiprocessor Safe](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/multiprocessor-safe)、[Kernel Dispatcher Objects](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/introduction-to-kernel-dispatcher-objects)、[Spin Locks](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/introduction-to-spin-locks)

## 内存和缓冲区

- 虚拟地址可能连续但物理页面不连续；非当前进程的用户地址在任意进程上下文不可见且不可直接使用。
- 内核栈约为有限的三页级，不能以深递归或大局部结构依赖它；栈可能跨线程或可换出，DMA、DISPATCH_LEVEL 及以上或异步例程应避免依赖栈缓冲区。
- paged pool 和可分页代码只能在适用 IRQL/上下文访问；nonpaged pool 或内存常驻资源用于高 IRQL 或不可等待路径，但仍是有限资源。
- Windows 10 2004 及以后应迁移到 `ExAllocatePool2`/`ExAllocatePool3`；新接口默认零初始化分配。旧 `POOL_TYPE` 参数迁移为 `POOL_FLAGS`，配额和失败/提升行为要根据目标版本明确。Windows 10 之前需使用零初始化包装及正确初始化。
- 所有分配都要检查失败；池标签应唯一且不能与已知池标签冲突。I/O 缓冲分配应按设备需求、生命周期、缓存一致性、DMA 能力和碎片成本选择。
- 使用 MDL 描述用户或分页内存的物理布局时只直接访问公开允许的成员，使用公开宏和例程。MDL 由其关联者或所有者清理，不能重复解锁、释放或在上下文失效后直接解引用原地址。
- 缓冲 I/O、直接 I/O、neither I/O 的所有权、映射及长度规则不同；IOCTL 传输方式及缓冲区指针不是同一种契约。

来源：[Memory Management](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/managing-memory-for-drivers)、[Virtual Memory](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/overview-of-windows-memory-space)、[Pool Migration](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/updating-deprecated-exallocatepool-calls)、[Kernel Stack](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/using-the-kernel-stack)、[User Memory](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/accessing-user-space-memory)、[Using MDLs](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/using-mdls)

## IRP、I/O 和请求所有权

- I/O manager 创建或路由 IRP，每个参与驱动拥有相应 I/O stack location。固定头保存跨层状态和 I/O status block；每层的 stack location 保存 major/minor function、参数和完成上下文。
- 收到 IRP 时先用 `IoGetCurrentIrpStackLocation` 取得本层参数并验证类型、长度、输入输出和状态。每个驱动都要提供其链路所需的 major dispatch routine，否则会断链。
- 转发原 IRP 时用 `IoSkipCurrentIrpStackLocation` 或 `IoCopyCurrentIrpStackLocationToNext` 设置下层，不直接复制 stack location。创建新 IRP 时按完成契约初始化下层 stack location。
- 转发前按需要设置 IoCompletion；收到异步完成时不得假定当前线程或进程上下文。返回 STATUS_PENDING 后应只有完成、取消或清理路径可以释放已占有资源。
- 完成前确认请求确实已处理，不能为了结束流程而用 STATUS_SUCCESS 隐藏不支持或未执行的操作。IoCompleteRequest 后 I/O manager 会反向调用上层的 IoCompletion 例程，并最终通知原始请求者。
- Cancel 路由、队列、清理和 close 之间要区分：cleanup 表示句柄关闭后、请求仍可未完成；close 表示请求全部完成或取消后到达。取消可运行于异步上下文；最多停留为取消未完成时由 I/O manager按超时策略处理。
- 取消、完成、取消例程、DPC 和工作项不能同时完成同一 IRP。使用同步机制或 cancel-safe queue，使唯一所有者可完成或取消请求。

常见 major function 包括 create、close、cleanup、read、write、device control、internal device control、PnP、power、shutdown、system control 和 file system control；具体参数、状态和最低支持条件由各页面与 DDI 定义。

来源：[I/O Model](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/overview-of-the-windows-i-o-model)、[IRP Major Functions](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/irp-major-function-codes)、[Passing IRPs](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/passing-irps-down-the-driver-stack)、[Completing IRPs](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/completing-irps)、[Canceling IRPs](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/canceling-irps)

## IOCTL 与用户缓冲区

- IOCTL 在应用和驱动或驱动栈内部通过 IRP_MJ_DEVICE_CONTROL / IRP_MJ_INTERNAL_DEVICE_CONTROL 传递。私有 IOCTL 仍是公开安全边界的一部分，不能仅凭未公开就忽略验证。
- 定义新私有或公开 DeviceType 的 IOCTL 时设置合法的 FunctionCode 和 RequiredAccess；不使用完整 32 位值之外的部分匹配，也不允许任意内核地址读写。
- IRP stack 的输入/输出长度是最基本的边界：检查 SystemBuffer、input length、output length，以及 direct I/O/MDL 映射是否成功；对用户模式返回前清零驱动分配的输出缓冲区。
- METHOD_BUFFERED、METHOD_IN_DIRECT、METHOD_OUT_DIRECT 和 METHOD_NEITHER 的地址、长度、访问、进程上下文和完成生命周期不同。neither I/O 需要特别处理探测、异常和进程上下文。
- 可使用 `IoValidateDeviceIoControlAccess` 在 DDI允许时进行比静态 RequiredAccess 更严格的动态检查，但不能把它当成长度或类型验证替代品。

来源：[I/O Control Codes](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/introduction-to-i-o-control-codes)、[Security Issues for IOCTL](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/security-issues-for-i-o-control-codes)、[可靠驱动指南](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/creating-reliable-kernel-mode-drivers)

## PnP、资源和电源

- PnP manager 和总线协调设备枚举、资源请求/分配及重新分配；驱动不得自行对现代 PnP 设备硬编码资源，必须处理资源通知、停止、移除和重启。
- PnP 入口和 PnP minor IRP 必须齐全；资源重新分配可能重复调用准备/释放或以栈下到上重新分配资源。设备重置、意外移除、禁用、重枚举和卸载要有独立状态。
- Power manager 维护系统和设备功耗状态。系统从睡眠恢复到工作状态与设备进入 D0 是不同操作；D0 工作状态下硬件必须可访问，低功耗下不得假定寄存器可读写。
- 设备准备硬件、进入 D0、离开 D0 和释放硬件应分工：硬件资源取得/映射放在 prepare/release，D0 进入/退出放在每次电源循环所需操作。资源可被再次分配时不得把软件资源放进硬件准备回调。
- 长时间等待、I/O 或无效电源策略会导致 9F 等故障；实现空闲策略、停止空闲和恢复空闲时必须检查状态及失败，避免引用/请求泄漏。

来源：[PnP Introduction](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/introduction-to-plug-and-play)、[Power Introduction](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/introduction-to-power-management)、[Surface 最佳实践](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/surface-team-driver-development-best-practices)

## 中断、DPC 和 DMA

- ISR 注册为 line-based 或 message-signaled interrupt；每次中断调用相应的 InterruptService 或 InterruptMessageService。ISR 只保存状态、确认中断和排队 DPC，不能长时间运行或执行阻塞操作。
- DPC 在较低 IRQL 于 ISR 后执行；DpcForIsr 与设备对象相关，自定义 DPC 可由系统对象或定时器触发。DPC、ISR 和工作项共享状态时要同步并防止重复排队及对象删除竞态。
- ISR 与 DPC/SynchCritSection 共享数据应使用适合 IRQL 的中断 spin lock；不要直接访问 DPC 结构内部。排队前清楚设备是否仍存在，取消或 rundown 前确认回调完成。
- DMA 分为总线主控、系统 DMA 和每技术定义的映射/公共缓冲区模型。先分配适当的适配器对象、映射寄存器或公共缓冲区，再验证物理/虚拟映射、缓存一致性和传输长度。
- DMA 或完成例程不得假定原始用户虚拟地址有效；按 MDL、系统地址、进程上下文和设备能力选择映射方式。设备停止、复位或移除时要停止未完成传输并回收资源。

来源：[Interrupts](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/introduction-to-interrupt-service-routines)、[DPC](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/introduction-to-dpc-objects)、[DMA Library](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/windows-kernel-mode-dma-library)、[Interrupt/DPC Guide](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/handling-interrupts)

## WDM 请求、完成和取消的精确约束

- 转发原 IRP 时，未设置 completion routine 可用 `IoSkipCurrentIrpStackLocation`；需要 completion 或转发已标记 pending 的 IRP 时用 `IoCopyCurrentIrpStackLocationToNext`。不要先 skip 后再设置会覆盖上层栈位置的 completion。
- 手动排队前先调用 `IoMarkIrpPending`，再暴露给其他线程；即使当前例程可以立即完成，也应返回 `STATUS_PENDING`。`IoCsqInsertIrp` 会自行标记 pending，并要求把队列上下文放在保留的 `DriverContext`。
- completion routine 至多运行于 `DISPATCH_LEVEL`，上下文必须为非分页；普通转发应传播 lower completion 的 `PendingReturned`。不要为 driver-created IRP 在其 completion 中再次标记 pending。
- 返回 `STATUS_MORE_PROCESSING_REQUIRED` 表示由该驱动保留或自行释放 IRP，并停止 completion unwind；保留后仍须按原所有权完成、取消或清理。
- 手写 cancel routine 在 cancel spin lock 环境中调用；先 release spin lock，再设置状态并在锁外完成。无法控制异步竞态时优先使用 cancel-safe queue。
- `IRP_MJ_CLEANUP` 在最后一个句柄关闭后到达，并可能早于 outstanding I/O 完成；应取消该 file object 的队列请求并释放进程映射。`IRP_MJ_CLOSE` 在 outstanding I/O 完成或取消后到达，并不保证在关闭进程上下文。

来源：[I/O Stack Locations](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/i-o-stack-locations)、[IoSkip/Copy](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-ioskipcurrentirpstacklocation)、[IoMarkIrpPending](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-iomarkirppending)、[Cancel-Safe Queues](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/cancel-safe-irp-queues)、[Cleanup](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/irp-mj-cleanup)、[Close](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/irp-mj-close)

## PnP 和移除的精确约束

- `AddDevice` 创建并附加 FDO/filter DO，初始化软件状态和 remove lock，注册接口并清除 `DO_DEVICE_INITIALIZING`；不要在 `START_DEVICE` 前访问硬件。无兴趣的过滤驱动可不附加设备对象并返回成功。
- `START_DEVICE` 在 `PASSIVE_LEVEL` 从下到上启动。raw resource 描述器用于设备编程，translated resource 描述器用于中断连接和 I/O 显式映射；每条成功启动和失败路径都要清理映射。
- 收到 `QUERY_STOP` 后不可重新开始依赖硬件的工作；拒绝时必须说明不能释放资源，接受后在后续 `STOP_DEVICE` 发生时停止 I/O。`CANCEL_STOP` 需恢复 started 状态并重新分发先前保留的请求。
- surprise removal 随时可能发生于 AddDevice 之后；禁止新 I/O、失败 outstanding 请求、禁用接口并释放硬件资源，但设备对象需要保留到 final remove。
- remove lock 要覆盖 I/O、timer、DPC 和回调引用。final remove 时先 forward IRP，再调用 `IoReleaseRemoveLockAndWait` 并等待；之后不得 reinit/remove lock 并获取新引用。

来源：[AddDevice](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/adddevice-routines-in-function-or-filter-drivers)、[START_DEVICE](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/irp-mn-start-device)、[QUERY_STOP](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/irp-mn-query-stop-device)、[Surprise Removal](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/handling-an-irp-mn-surprise-removal-request)、[Remove Locks](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/using-remove-locks)

## 电源和等待的精确约束

- device `QUERY_POWER` 可能因唤醒能力或数据丢失等原因拒绝；成功后不要启动会阻止转换的工作。
- system set-power IRP 是系统状态通知，不能直接代替向 device policy owner 发出的 device set-power IRP。
- device power down 从上到下保存状态和停 I/O；device power up 从下到上 forward，再在 lower completion 后恢复上层状态。
- 在 `DispatchPower` 中不要等待由同一 power IRP completion 发出的事件；Vista 及以后用 `IoCallDriver`，`PoStartNextPowerIrp` 已无额外需求。
- `KeWaitForSingleObject` 的阻塞等待要求合适的线程上下文和 IRQL；不能依赖 `NT_SUCCESS` 来区分 timeout、alert 和 APC，需检查原始状态或零 timeout 特例。

来源：[Query Power](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/handling-irp-mn-query-power-for-device-power-states)、[Set Power](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/irp-mn-set-power)、[Power Up/Down](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/handling-device-power-up-irps)、[PoCallDriver](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/calling-iocalldriver-versus-calling-pocalldriver)、[KeWaitForSingleObject](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-kewaitforsingleobject)

## DMA、DPC 和对象生命周期补充

- `IoGetDmaAdapter` 取得适配器后需适配可用 map registers；不足时拆分传输。scatter/gather 的 AdapterListControl 运行于 `DISPATCH_LEVEL`，无论成功或失败都调用 PutScatterGatherList，之后再回收或刷新。
- 普通 DPC 最低约束是不分页、不等待、不长时间运行；用 worker thread 或 passive ISR 处理阻塞工作。典型 DPC 目标是 100 微秒级，超出时重新设计。
- Windows 8 及以后可用 passive-level ISR；为它指定 spin lock 会失败。threaded DPC 可运行于 passive 但仍遵循无阻塞约束。
- 对象生命周期要区分 handle 和 pointer reference；`ZwClose` 和 `ObDereferenceObject` 分别按 API 奏效时机 balance。临时对象可在 handle count 为零后无名，仍保留在已有 pointer reference 中。

来源：[DMA Scatter/Gather](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/using-scatter-gather-dma)、[DPC Guide](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/guidelines-for-writing-dpc-routines)、[Passive ISR](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/using-passive-level-interrupt-handling-routines)、[Object Lifecycle](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/life-cycle-of-an-object)

## WMI、跟踪和卸载

- 若需向用户模式提供测量或事件数据，可实现 WMI provider；KMDF 驱动和 WDM 驱动的接口及框架责任不同。处理 WMI IRP 时仍要遵循 PnP、I/O 状态、回调和卸载规则。
- WPP 和 ETW 应记录可操作状态、错误和性能，但不得记录密钥、完整敏感缓冲区或不必要的内核地址。DPC、ISR 和高频路径需控制日志开销。
- 卸载前停止或回收工作项、定时器、线程、异步 I/O、接口通知和下层引用；不能假定某个设备只会实例化一次或某个回调不会多次运行。
- PnP 驱动卸载例程只在可以安全释放时运行；每条资源取得路径都要有对应释放和失败清理路径。

来源：[WMI](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/implementing-wmi)、[可靠驱动审查清单](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/creating-reliable-kernel-mode-drivers)、[卸载例程](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/writing-an-unload-routine)
