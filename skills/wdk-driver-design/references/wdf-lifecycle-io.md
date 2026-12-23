# WDF 设备生命周期与 I/O：逐页蒸馏

当任务涉及 WDF 设备创建、PnP/电源或请求处理时阅读。以下按源页面组织；仅覆盖列出的页面，不代表整个 WDF 或其 DDI 已完成。本文根据 MicrosoftDocs/windows-driver-docs 提交 [`c779498`](https://github.com/MicrosoftDocs/windows-driver-docs/tree/c779498a4d68206f49527dabb499ebb5b8e429f2/windows-driver-docs-pr/wdf) 中的页面整理；DDI 页面另属 [windows-driver-docs-ddi](https://github.com/MicrosoftDocs/windows-driver-docs-ddi)。最新 Learn 页面可能不同，使用前确认目标系统、KMDF/UMDF 版本、IRQL 和具体 DDI 契约。

## 设备创建和硬件资源

### [功能驱动创建设备对象](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/creating-device-objects-in-a-function-driver)

框架针对支持的设备实例调用 `EvtDriverDeviceAdd`；功能驱动使用传入的 `WDFDEVICE_INIT` 配置设备，然后调用 `WdfDeviceCreate`。设计时把每设备状态放到适当的设备上下文中，避免把多个实例的状态混为一体。

### [过滤驱动创建设备对象](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/creating-device-objects-in-a-filter-driver)

设备过滤驱动也在设备添加过程中创建设备对象，并通过 `WdfFdoInitSetFilter` 告知框架其过滤角色。对未处理请求的默认行为与功能驱动不同；具体转发和安装顺序仍须按设备类别及框架契约验证。

### [WDFDEVICE_INIT 的生命周期](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/wdfdevice_init)

区分框架传入的初始化结构和驱动通过 `WdfPdoInitAllocate` 或 `WdfControlDeviceInitAllocate` 分配的结构。对后者，初始化失败时按文档调用 `WdfDeviceInitFree`；成功调用 `WdfDeviceCreate` 后不得再释放该初始化结构。为每条失败路径记录谁负责清理。

### [功能驱动的 PnP 与电源](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/supporting-pnp-and-power-management-in-function-drivers)

按设备实际需要注册回调：`EvtDevicePrepareHardware` 处理分配给设备的资源，`EvtDeviceD0Entry` 完成每次进入工作状态所需的操作；`EvtDeviceD0Exit` 处理离开 D0，`EvtDeviceReleaseHardware` 释放准备硬件时取得的资源。不需要的回调不必为了形式而注册。

### [查找和映射硬件资源](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/finding-and-mapping-hardware-resources)

在准备硬件时检查系统分配的已转换资源描述符，按资源类型建立设备访问所需状态；KMDF 和 UMDF 2 的映射接口不同。与准备阶段建立的映射相对应，在释放硬件时解除映射；不要把设备休眠恢复和资源重新分配当成同一种事件。

## 状态变化和队列电源管理

### [设备插入的回调顺序](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/a-user-plugs-in-a-device)

在该页描述的 KMDF 插入场景中，功能/过滤驱动的启动总体从栈下方向上进行，包含硬件准备、进入 D0、中断启用、启动电源管理队列以及自管理 I/O 初始化等阶段。完整顺序和条件以原页为准；不要把该场景当成所有设备、失败路径及 UMDF 的通用序列。

### [设备返回工作状态](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/a-device-returns-to-its-working-state)

在文档所述低功耗恢复场景，D0 进入与队列恢复会再次发生，但不因此重新执行硬件准备。将一次资源分配期的状态与每次 D0 进入需要恢复的状态分开，避免遗漏恢复或重复映射。

### [PnP 资源重新分配](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/the-pnp-manager-redistributes-system-resources)

文档所述资源重新分配会先按栈从上到下暂停自管理 I/O、停止受电源管理的队列、禁用中断、退出 D0 并释放硬件；随后按栈从下到上重新准备并启动。实现必须允许准备/释放成对重复发生，不应缓存旧资源并在重分配后继续使用。

### [驱动访问硬件的时机](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/driver-access-to-hardware)

硬件可访问性取决于具体回调和事件：意外移除后不能继续假设设备存在；在 `EvtDeviceSurpriseRemoval` 和 `EvtDeviceReleaseHardware` 中不能访问硬件。查阅原页的回调表和 DDI 条件，不要仅凭设备对象仍存在就访问寄存器。

### [自管理 I/O](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/using-self-managed-i-o)

框架提供自管理 I/O 的初始化、暂停、刷新和清理等回调，使驱动管理不完全由普通队列控制的操作。区分暂停后可恢复的工作与必须取消和释放的工作；意外移除影响暂停与移除通知的先后，此后暂停回调不得再依赖硬件可访问。

### [I/O 队列的电源管理](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/power-management-for-i-o-queues)

- 电源管理队列只在设备 D0 时向驱动分发请求；因设备空闲而进入低功耗时，新请求可触发设备恢复。若系统不在 S0，框架等待设备返回 D0 后再分发。
- 非电源管理队列不以设备 D0 为分发条件，应仅对不需要访问不可用硬件的请求使用适当设计。
- 位于电源策略所有者上方的驱动不能使用电源管理队列：否则请求可能停在上层，无法到达电源策略所有者触发唤醒。选择队列前先确认自己在设备栈中的位置。

### [使用电源管理 I/O 队列](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/using-power-managed-i-o-queues)

设备离开 D0 时，驱动可能仍持有已分发请求；使用适当的 `EvtIoStop` 处理这些请求，避免长时间持有阻塞电源转换。先停止依赖硬件的操作，再依据具体请求状态完成、取消或按 [WdfRequestStopAcknowledge](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfrequest/nf-wdfrequest-wdfrequeststopacknowledge) 契约确认并决定重新入队或继续持有。

### [设备接口](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/using-device-interfaces)

设备启动前创建的接口通常在 PnP 启动时由框架自动启用；启动后创建的接口需显式启用。PnP 移除会禁用接口，但电源状态变化和资源重分配不等于接口状态变化；应用可见性与硬件当前是否在 D0 是两件事。

## 请求分发、所有权和完成

### [创建 I/O 队列](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/creating-i-o-queues)

使用 `WdfIoQueueCreate` 创建设备队列；默认队列接收未另行路由的请求，也可通过 `WdfDeviceConfigureRequestDispatching` 将特定请求类型路由到其他队列。没有适用队列时功能驱动的请求可能失败；声明为过滤驱动的处理行为不同，应按原页和目标模型核对。

### [I/O 分发方式](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/dispatching-methods-for-i-o-requests)

顺序分发限制的是**单个队列**中的分发，不是整个设备的全局互斥：多个顺序队列可并行，显式取出请求也可能改变预期。并行队列可同时向驱动交付多个请求；手动队列要求驱动显式取请求。根据设备并发能力和共享状态选择分发方式并设计同步。

### [管理 I/O 队列](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/managing-i-o-queues)

区分停止、清空和排空：停止暂停分发；清空停止新请求进入并取消排队请求；排空停止新请求进入但允许已排队请求完成。选用相应异步或同步操作前，确认回调、等待条件及是否能及时完成，避免在不合适的上下文中等待。

### [请求所有权](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/request-ownership)

请求排队期间框架拥有请求；交付驱动后驱动拥有它。驱动完成、重新入队、取消或转发后不再拥有请求，不能继续按原所有权访问；句柄值不变不代表所有权未变化。转发至目标后如通过完成通知再次收到请求，按该通知契约处理。

### [完成 I/O 请求](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/completing-i-o-requests)

为成功、失败、非法操作和取消路径明确请求的最终处理方，保证收到的请求不会被重复完成；需要报告传输字节数等信息时使用适当的完成接口。驱动自行创建的请求对象与收到的请求处理方式不同：按文档删除自建对象；成功的异步 send-and-forget 也是发送驱动不再完成请求的特殊情况。

## 取消与完成竞态

### [取消 I/O 请求](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/canceling-i-o-requests)

尚未交付的排队请求通常由框架处理取消。请求交付后又重新排队的情况需要特别注意：若注册 `EvtIoCanceledOnQueue`，回调负责完成该请求并清理相应状态。对于驱动长期持有的请求，按 DDI 契约使请求可取消并提供取消回调。

### [同步取消和完成代码](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/synchronizing-cancel-and-completion-code)

取消回调与设备完成路径可能并发，两者必须通过适用的框架自动同步或显式同步避免重复完成。正常路径在完成已标记可取消的请求前按 `WdfRequestUnmarkCancelable` 的契约取消标记；返回 `STATUS_CANCELLED` 时不得与取消回调竞争完成。

### 相关 DDI：标记和取消标记

- [WdfRequestMarkCancelableEx](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfrequest/nf-wdfrequest-wdfrequestmarkcancelableex)：检查返回值；若已经请求取消，按失败状态处理清理。转发到另一队列之前必须满足取消标记相关要求。
- [WdfRequestUnmarkCancelable](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/wdfrequest/nf-wdfrequest-wdfrequestunmarkcancelable)：仔细处理 `STATUS_CANCELLED` 及回调竞态；请求已被完成后不能再调用，即使仍持有对象引用也不例外。

## 待覆盖

以上是 WDF 目录中与生命周期及 I/O 相关的一小部分，未覆盖全部失败语义、IRQL、UMDF 差异、DMA、中断、对象模型和全部 DDI。应继续逐页阅读并标注来源，不可把本节视作完整 WDF 支持矩阵。
