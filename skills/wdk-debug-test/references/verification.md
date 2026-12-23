# 调试、符号和验证：逐页蒸馏

用于建立可复现的驱动调试与验证环境、分析 bug check/转储、运行动态验证并区分静态工具能力。本文不替代具体版本的 Debugger/Verifier/DDI 页面。

## 调试环境

- Host/target 分离运行可保证目标机暂停时仍能分析；低级硬件问题优先真实目标机，虚拟机适合协议、框架和多数内核调试。
- KDNET 网络、USB、串口等连接方式分别适用；虚拟机、ARM64 和虚拟化平台应核对对应配置。
- 区分 WDM/KMDF 为内核模式，UMDF 为用户模式；部分问题需要在 host 和 target 同时检查用户/内核上下文。
- 调试会话前记录 Windows build、架构、host/target、驱动及依赖模块版本、符号、复现步骤和最近变化。
- 目标机必须可恢复，尤其启用强制验证器或内存完整性时；保留禁用 Verifier、重置设置和安全启动的恢复方法。

来源：[Get Started with Windows Debugging](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/getting-started-with-windows-debugging)、[WinDbg Kernel Mode](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/getting-started-with-windbg--kernel-mode-)、[Debugging Setup](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/setting-up-kernel-mode-debugging-in-windbg--cdb--or-ntsd)

## 符号、模块和源

- WinDbg 使用 `.sympath` 设置符号源并用 `.reload` 加载；Microsoft public symbol server 可按需下载符号，offline package 已废弃。
- 用 `lm` 检查加载模块；用 `.reload /f` 等适当选项确认当前模块和 PDB 是否加载；匹配的私有 PDB 能提供本驱动源、变量和行号。
- 目标操作系统、模块、驱动和符号版本不匹配时调用栈和类型可能失真。先确认 `.sympath`、PDB SHA/时间戳和版本，再解释结果。
- 源路径、source server、PDB 和 build 信息应在交付或故障包中可追溯；不要把匿名地址栈直接当成根因。
- 私有 PDB 应与每个测试/发布二进制绑定；WPP 的 Tracepdb 可提取 TMF，Tracefmt 可用匹配 PDB 格式化 ETL。
- 建议命令：`.sympath C:\MySymbols;srv*C:\SymbolCache*https://msdl.microsoft.com/download/symbols`、`.reload /f`、`lm`、`!sym noisy`、`windbg -z <dump>`。

常用命令：`.sympath`、`.reload`、`lm`、`k`、`dt`、`x`、`bp/bu`、`bl`、`bc`、`g`、`!process`、`!thread`、`!devnode`、`!devstack`、`!drvobj`。完整语义以调试器命令参考为准。

来源：[Windows Symbols](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/debugger-download-symbols)、[Symbols and PDB](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/symbols-and-symbol-files)

## 转储和 Bug Check

- Bug check 表示系统判定继续运行会破坏数据或安全性；可能创建 crash dump，并在 debugger 连接时 break 目标机。
- 分析时先记录 stop code、module name、参数、current instruction、current thread/process 和栈，然后用 `!analyze -v` 和版本匹配的符号补充上下文。
- 不只看 faulting module 名：可能是调用方传入坏参数、对象生命周期错误或共享状态竞态。核对 IRQL、缓冲区、锁、取消和移除路径。
- `PAGE_FAULT_IN_NONPAGED_AREA`、`DRIVER_IRQL_NOT_LESS_OR_EQUAL`、`DRIVER_VERIFIER_DETECTED_VIOLATION`、`DRIVER_POWER_STATE_FAILURE` 等要结合具体参数和扩展说明逐项验证。
- 能分析完整内核转储时再做状态关联；如果只有小转储或实时会话，明确缺少的上下文，不确定时不强行归因。
- 完整转储可能包含用户态内存等敏感信息，作为受控工件保存和传输；不要把转储或符号附件公开到日志或外部系统。

来源：[Bug Checks](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-checks--blue-screens-)、[Analyze Bug Check](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/blue-screen-data)、[Bug Check Reference](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-code-reference2)

## Driver Verifier

- Verifier 是运行时动态验证工具，只在测试机使用；可检查非法调用、special pool、释放后使用、提升 IRQL、低资源、泄漏、I/O 超时、DDI compliance 和 DMA。
- 推荐通过 `verifier /standard /driver <driver.sys>` 从命令行启动；`/reset` 删除设置，`/query` 查看统计，`/querysettings` 查看配置，通常需重启。
- 高覆盖率可同时验证多个设备栈或全系统，低资源和 special pool 最适合每次聚焦少量驱动。不要把“标准设置通过”等同于全规则和全测试通过。
- 启用 Verifier 会改变系统行为、资源、性能和 bugcheck 风险；先有 kernel debugger，再复现和分析，异常时从最近的设置与代码变化缩小范围。
- 常见违规会触发 bugcheck C1/C4/C6/C9/D6/E6 等；用 `!analyze -v`、`!verifier`、`!deadlock`、`!iovirp` 和违规对应规则定位。
- 低资源模拟和高级选项应隔离运行，便于区分正常功能失败与模拟资源失败。
- 包隔离检查可用 `verifier /rc 33 36 /driver myDriver.sys` 或 `/onecheck` 触发 bugcheck；HLK/WHCP 对应模式应核对并使用准确的 `/dif 33` 参数，不把两种报告模式混用。
- 当前可用的补充工具包括 KASAN；它只能在满足目标 OS、VS 和 WDK 前提的特定架构/配置使用，不能替代 Verifier 或功能测试。

来源：[Driver Verifier](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/driver-verifier)、[Verification Tools](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/static-and-dynamic-verification-tools)

## 静态验证和 HLC

- 静态工具分析代码而不实际执行，覆盖代码路径更广，但可能有误报；动态工具在运行时拦截调用，误报少但依赖测试覆盖。
- CodeQL 用编译数据库和查询发现语言、语义和安全问题；WHCP要在提交中运行相应 Static Tools Logo/Test 并修复 Must-Fix。把版本、数据库、查询套件和 DVL 一起保留。
- WDK 中的 Static Driver Verifier 已不再作为推荐工具，现代和新 WDK 中无法保证可用性；不要把旧 SDV 验证等同于当前 WHCP 要求。
- KASAN 可检测非法内存访问，Application Verifier 用于适用的用户模式应用或 UMDF 相关测试；它们不是所有 bug 的替代品。
- 静态结果要配合动态复现和真实设备测试；单一工具通过不能证明安全、功能、兼容性或认证通过。
- 选择与目标 WHCP 发布配套的 CodeQL CLI、驱动查询包和 `mustrun.qls`；重建编译数据库后修复每个 Must-Fix，而不是只看 SARIF severity 或自定义抑制。
- 可用 `dvl.exe /manualCreate <driverName> <architecture> /sarifPath <SARIF-directory>` 等工具生成 DVL；不要把 `.sys` 文件名带入 driverName 参数。

来源：[CodeQL Overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/codeql-overview)、[Static and Dynamic Verification](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/static-and-dynamic-verification-tools)、[HLK](https://learn.microsoft.com/en-us/windows-hardware/test/hlk/)

## 跟踪、日志和 WPP

- 在源码中使用 WPP 宏、control GUID 和 trace flags；每个 provider 的 GUID/flags 应唯一且可被目标系统启用。
- 优先记录对象 ID、请求、设备实例、回调、状态转换、错误和 I/O 进度；避免记录密钥、完整敏感缓冲区、用户隐私和不必要的内核地址。
- 使用 Inflight Trace Recorder 时需要核对启动、缓冲区、停止及卸载回收；生产日志仍需保证可控容量和错误级别。
- 日志时间和设备实例要能对应测试结果；远程或并发请求中仅记录单一线程顺序可能无法还原完整竞态。
- WPP 要保留 provider GUID、flags、`.tmh`、启动/失败清理和匹配 PDB；一个 provider 同时只允许一个 active trace session。
- manifest-based ETW 需要编译 manifest、注册 provider/event/channel 和用 `wevtutil im` 安装；不应把开发 tracing 混成用户可见 operational log。
- IFR 可在无预启动 trace session 时保留循环日志；KMDF 用 `!wdfkd.wdflogdump`，WDM 可用 `!rcdrkd.rcdrloglist` 和 `!rcdrkd.rcdrlogdump`。

来源：[WPP Software Tracing](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/wpp-software-tracing)、[Using WPP in KMDF/UMDF](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/using-wpp-software-tracing-in-kmdf-and-umdf-2-drivers)

## TAEF、WDTF 和设备测试

- TAEF 提供一致的测试编写和执行基础设施，支持跨团队和自动化分发；测试应该明确设备、配置、权限、超时和清理步骤。
- WDTF 为设备为中心的场景测试提供 I/O、PnP、电源和重用机制；Simple I/O 插件应执行真实最小设备操作，而不是仅发送固定函数调用。
- Device Fundamentals 测试覆盖 PnP、I/O、power、stress 和兼容性；运行时应启用匹配的 Verifier 设置并记录目标设备/固件/系统版本。
- 实际硬件测试应包括热插拔、意外移除、休眠唤醒、重平衡、取消、资源不足、并发打开、格式协商和故障恢复；虚拟机无法替代真实中断/DMA/固件测试。
- HLK 对提交结果、日志和证据有明确要求；每次提交前核对目标 OS、测试版本、WHCP policy 和已知 waiver。
- TAEF 测试必须包含实际 Verify；没有任何 Verify 调用的测试默认可以被记为 passed。测试退出码低位统计未通过测试，高位可能表示 harness error。
- WDTF 的 SDEL/device target 不要假定拼写和选择无歧义；先验证实际 target 数量和属性，确认 device 有 Simple I/O 或定制测试插件。
- TAEF Exit Codes 中低位统计 non-passing tests，包括 skipped，high bits 可能表示 harness/no-tests；不把退出码只当作 binary pass/fail。
- DevFund tests 只运行在已安装 TAEF/WDTF 的 target；SDEL omission may target every device；reboot test should use RebootStateFile and target OS supported.

来源：[TAEF](https://learn.microsoft.com/en-us/windows-hardware/drivers/taef/)、[WDTF](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdtf/)、[Device Fundamentals](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/how-to-select-and-configure-the-device-fundamental-tests)、[HLK](https://learn.microsoft.com/en-us/windows-hardware/test/hlk/)
