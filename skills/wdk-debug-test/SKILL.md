---
name: wdk-debug-test
description: 调试和测试 Windows 驱动；用于 WinDbg、符号、转储、WPP/ETW、Driver Verifier、静态分析和设备测试。
---

# 调试、跟踪与测试

## 建立可复现环境

记录系统版本和架构、硬件及固件、驱动包版本、复现步骤、预期/实际结果、复现频率和最近变化。使用可恢复的独立目标机或虚拟机；真实硬件相关的中断、DMA 和电源问题还需在目标硬件上验证。准备匹配构建的私有 PDB，并为系统模块配置微软符号；确认模块版本与符号匹配。

## 定位问题

1. 根据故障类型选择用户模式调试、内核实时调试或适当类型的转储；先确认转储完整性和符号，再看 bug check、异常、调用栈和相关线程/设备状态。优化构建、缺失内存或不匹配的符号都可能使推断失真。
2. 把日志/跟踪事件与 PnP、电源、队列及请求生命周期关联，标识设备实例和请求；关注创建、转发、完成、取消、资源取得与释放的先后关系。日志不应泄露密钥、用户数据或内核地址。
3. 对并发或低概率故障，缩小触发条件，检查 IRQL、锁顺序、对象引用、取消和移除竞态；用针对性实验区分假设，不仅凭最后一个栈帧归责。
4. 修改后重现原场景，并运行与修改相关的回归、并发和故障注入测试；记录实际运行结果，无法运行时明确说明。

## 验证层次

| 层次 | 检查内容 |
| --- | --- |
| 构建与静态分析 | 按当前 WDK/目标版本选择支持的代码分析工具；检查诊断而不是仅统计数量。 |
| 运行时验证 | 在可恢复的测试机上对目标驱动选择适当的 Driver Verifier 和框架验证选项；其可能导致系统崩溃，先准备禁用和恢复途径。 |
| 功能与边界 | 正常 I/O、无效长度/参数、并发句柄、取消、资源不足及错误传播。 |
| 设备生命周期 | 安装/卸载、启停、睡眠/唤醒、意外移除、重连及负载下的电源转换。 |
| 兼容与认证 | 目标系统/架构矩阵、设备基础测试及适用的 HLK 测试；认证要求以当前官方文档为准。 |

跟踪工具、测试框架和静态验证器随 WDK 版本改变；先检查工具的支持状态，不要假定历史工具在当前工具链可用。测试前后记录目标机配置及任何验证器设置，按测试环境恢复这些设置。

建立 WinDbg/symbol/dump 环境、运行 Verifier/CodeQL、采集 WPP 和执行 TAEF/WDTF 时，参阅 [调试符号与验证参考](references/verification.md)。

分析 stack、device stack、IRP、process/thread、pool、bugcheck 和 WDF IFR 时，参阅 [WinDbg 命令参考](references/debugger-commands.md)。

## 官方深入资料

- [Windows 调试工具](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/)、[调试器命令](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/)
- [驱动开发工具](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/)、[静态和动态验证工具](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/static-and-dynamic-verification-tools)
- [测试驱动](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/testing-a-driver)、[设备基础测试](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/how-to-select-and-configure-the-device-fundamental-tests)
- [TAEF](https://learn.microsoft.com/en-us/windows-hardware/drivers/taef/)、[WDTF](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdtf/)
