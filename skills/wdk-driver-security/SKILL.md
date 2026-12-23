---
name: wdk-driver-security
description: 安全设计和审查 Windows 驱动；用于设备访问控制、IOCTL、用户缓冲区、权限边界、资源生命周期和 HVCI 兼容性。
---

# Windows 驱动安全

## 威胁建模

先判断是否必须编写内核驱动，能使用系统组件或用户模式则避免增加内核攻击面。列出调用方、设备接口和符号链接、文件对象、IOCTL、共享内存、硬件及固件数据，区分受信任边界。对每项操作写明允许的调用方、授权依据、可访问对象、权限和错误路径。

## 设计与审查清单

1. **访问控制**：按设备类型和实际使用场景配置设备对象/接口的安全描述符，采用最小权限；核实句柄访问权限和 IOCTL 所需访问位。不要把设备名隐藏、调用进程名或管理员身份假设当成授权机制。
2. **输入输出**：所有外部可控的长度、偏移、计数、枚举、标志位和结构版本都需验证；先检查范围与整数溢出，再分配或访问。输出仅返回已初始化且属于调用者的数据，避免泄露内核地址或残留内容。
3. **缓冲区**：按 IOCTL 传输方式及对应 DDI 契约处理缓冲区，不把用户提供的指针当成可信内核地址。若确需访问用户内存，遵循对应模式、进程上下文、探测、异常和生命周期要求；防范并发修改及检查后使用竞态。
4. **特权能力**：不要提供通用的任意内核/物理内存读写、端口 I/O、寄存器访问或任意进程操作接口。确有硬件控制需要时，限定设备、操作、范围及调用权限，并验证设备状态和资源归属。
5. **并发与资源**：验证取消、清理、进程退出、移除设备和电源转换与异步工作并发时不会导致双重完成、悬挂指针或资源泄漏；检查锁顺序、引用和失败路径。
6. **兼容性**：按目标版本检查内存完整性/HVCI、代码完整性及受支持的内核接口；不要依赖未公开结构或修改内核保护机制。

## 验证和报告

在隔离测试机上对允许及拒绝的访问、畸形和边界输入、并发、取消与设备移除建立测试；结合驱动验证、静态分析及代码审查。报告威胁模型、实际验证环境、权限边界和剩余风险；不在日志中记录敏感数据。关于工具与调试流程参见 `wdk-debug-test`。

设备访问、命名空间、用户缓冲区、特权接口和 HVCI 的逐页检查详见 [驱动安全参考](references/security.md)。

## 官方深入资料

- [驱动安全指南](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/)、[安全检查清单](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/driver-security-checklist)
- [驱动威胁建模](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/threat-modeling-for-drivers)、[Windows 安全模型](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/windows-security-model)
- [约束内核特权行为](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/driver-security-dev-best-practices)、[HVCI 兼容性](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/implement-hvci-compatible-code)
- [驱动 DDI 参考](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/)，逐项核对调用模式、IRQL 和缓冲区契约。
