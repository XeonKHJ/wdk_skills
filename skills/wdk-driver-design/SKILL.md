---
name: wdk-driver-design
description: 设计和实现 Windows 驱动；用于选择 WDF、WDM、用户模式或内核模式，设计设备栈、PnP、电源、I/O、同步和资源生命周期。
---

# Windows 驱动设计

## 开始之前

1. 收集设备及总线、硬件 ID、目标 Windows 版本与架构、应用接口、性能/功耗要求和部署约束；确认是否已有系统类驱动或适用的驱动扩展，避免不必要的内核代码。
2. 画出设备栈：总线、功能驱动、可选过滤驱动和应用；明确谁拥有硬件、哪些请求向下转发、完成和取消由谁负责。过滤驱动不得假设自己控制整个栈。
3. 依据设备技术和功能需求选择框架及模式。优先考虑适用的系统驱动、类扩展和用户模式方案；需要内核能力时评估 KMDF，只有在框架不适用或必须使用底层接口时才选择 WDM。UMDF 与 KMDF 功能并不完全等价，应核实具体 DDI 和设备类型支持。
4. 按目标版本核对 WDK、框架版本、API 最低支持版本、头文件、链接库和 IRQL；不要把示例项目的配置当作目标设备的兼容性证明。

## 生命周期与请求

- **创建与销毁**：区分驱动、设备、队列、文件对象和每个请求的状态；说明父子对象、引用、清理回调和异步操作的所有权。每条失败路径都释放已成功取得的资源；不要在回调仍可能运行时释放上下文。
- **PnP 与电源**：把发现、硬件资源准备、D0 进入/退出、资源释放、停止、意外移除和重新枚举作为独立状态。仅在硬件有效且处于合适电源状态时访问寄存器；验证暂停、恢复和移除与未完成 I/O 的竞态。
- **I/O**：定义读写、IOCTL 和内部请求的输入、输出、长度与状态码；每个请求在成功、失败、取消或转发后均必须恰好完成一次。设计队列的顺序、并发度、停止/恢复和取消策略，避免完成后访问请求。
- **并发与 IRQL**：列出各回调、ISR、DPC、工作项运行环境以及共享状态；选择匹配 IRQL 的同步方式，限定锁顺序和持锁范围。不可在高 IRQL 运行可分页代码或等待只能在低 IRQL 完成的操作；按各 DDI 的实际约束核对。
- **硬件访问**：验证分配的资源类型和范围；依总线/框架接口映射和释放资源，区分端口、内存、中断和 DMA。设计中断确认、DPC、DMA 缓冲区与停止路径，考虑设备移除时的并发访问。
- **应用边界**：设备接口、句柄权限和 IOCTL 构成安全边界；结合 `wdk-driver-security` 验证输入、授权及内存访问。

需要选型依据、设备树与请求路径、驱动对、版本兼容或示例转生产的逐页说明时，阅读 [驱动基础参考](references/getting-started.md)。涉及 WDF 设备创建、PnP/电源、队列及请求取消时，阅读 [WDF 生命周期与 I/O 参考](references/wdf-lifecycle-io.md)。涉及 WDM、IRP、内核内存、I/O、中断/DPC、同步和可靠性时，阅读 [内核架构参考](references/kernel-architecture.md)。

涉及 WDF 对象生命周期、同步锁、定时器、work item 或 UMDF 2 选择时，阅读 [WDF 对象与同步参考](references/wdf-objects-sync.md)。

涉及具体函数、结构、回调、IRQL、头文件、库和框架版本时，先用 [DDI/API 核查索引](references/ddi-index.md)定位并逐页核对官方参考。

## 实施与交付

从最接近的官方示例出发，记录每个回调的触发条件和状态转换，再逐项实现与目标设备有关的部分。分别验证正常路径、资源获取失败、取消、并发打开、休眠/恢复、禁用/启用和拔插。交付时说明支持矩阵、设备栈、对象/请求所有权、已知限制与验证结果；构建和测试另用对应技能。

## 官方深入资料

- [驱动类型](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/windows-driver-types)、[创建设备功能驱动](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/creating-a-new-driver)、[过滤驱动](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/creating-a-new-filter-driver)
- [WDF 文档](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/)、[内核模式驱动架构](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/)、[DDI 参考](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/)
- [驱动示例](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/)、[设备技术总览](https://learn.microsoft.com/en-us/windows-hardware/drivers/device-and-driver-technologies)
