# 驱动安全：逐页蒸馏

用于威胁建模、内核特权边界、设备访问、IOCTL、内存、HVCI、二进制和发布前审查。只归纳已读取的官方页面；个别受日期影响的要求必须以最新页面核对。

## 先决定模型

- 能在用户模式或现有系统组件中完成时，不新增内核驱动；内核栈中的 bug 或越界可能导致系统崩溃或安全性丑化。
- 对每条设备接口、句柄、设备名、接口名、IOCTL、固件命令、共享内存、DMA 和日志记录建立资产及调用方清单。
- 威胁建模至少回答：攻击者能否直接或间接调用；能否以低权限执行；能否影响任意进程、内存、设备、MSR、端口或固件；错误状态是否泄漏内核地址或敏感数据。
- 安全边界包括应用、设备接口、设备对象命名空间、I/O stack、WDF object、注册表、文件、固件和硬件控制路径；模型不应只依据进程名或“管理员身份”判定。

来源：[Driver Security Guidance](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/)、[Threat Modeling](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/threat-modeling-for-drivers)、[Windows Security Model](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/windows-security-model)

## Windows 安全模型

- Windows 安全模型围绕可保护对象、安全描述符和访问请求展开；系统组件和驱动必须确保对象及对象动作受限。
- 对象允许按权限检查每项访问；没有已明确授权的通用内核操作不应暴露给任意调用者。
- privilege 是系统范围或不同于对象权限的附加能力；不要把“需要管理员”当成完整或稳定的安全边界，仍要核对对象句柄、目标进程、目标对象和具体动作。
- 设备名、符号链接、设备接口和控制设备都可以形成访问路径。默认命名和默认 SDDL 不一定适合产品的实际受众；使用最小权限和设备接口而不是增加不必要的设备对象名称。

来源：[Windows Security Model](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/windows-security-model)、[Controlling Device Access](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/controlling-device-access)、[SDDL for Device Objects](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/sddl-for-device-objects)

## KMDF 设备访问控制

- 框架通常不应为 FDO、filter DO 或 PDO 命名设备对象；使用设备接口时应审查 INF/设备的安全描述符。
- 每个命名设备对象都应有安全描述符；框架默认名用 `SDDL_DEVOBJ_SYS_ALL_ADM_ALL`，驱动可用 `WdfDeviceInitAssignSDDLString` 覆盖。
- PDO 的安全描述符控制设备接口；INF 可通过 AddReg 在 DDInstall.HW 或类安装部分设置设备安全。
- WDM/传统驱动若不设 `FILE_DEVICE_SECURE_OPEN`，设备 ACL 不一定会检查设备命名空间内对象；支持命名空间的过滤器应复制下层设备的特征，并在新对象中明确命名空间策略。
- 系统提供的设备设置类和接口类一般已有安全默认值；创建新类时需明确安全描述符，不覆盖系统目录之外的文件和服务的默认安全设置。
- 控制设备和文件对象也属于独立安全边界。不要假定句柄来自某个名称就确定授权，尤其是多个设备对象或符号链接具有不同 SDDL 时。
- 控制设备通常通过自己的初始化和安全描述符直接提供服务，不应假定其自动继承 PnP PDO 的策略；检查 `WdfControlDeviceInitAllocate` 的 SDDL 和后续覆盖。
- 用 `FILE_DEVICE_SECURE_OPEN` 时，系统把安全检查扩展到设备命名空间内对象；不要把只检查设备对象名而忽略子命名空间的配置视为完整保护。

来源：[Controlling Device Access in KMDF](https://learn.microsoft.com/en-us/windows-hardware/drivers/wdf/controlling-device-access-in-kmdf-drivers)、[Creating Secure Device Installations](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/creating-secure-device-installations)、[Controlling Device Namespace Access](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/controlling-device-namespace-access)

## IOCTL 与缓冲区

### 定义

- 为新 IOCTL 设置合法的 DeviceType、FunctionCode 和 RequiredAccess；FunctionCode 一般应不小于 0x800；私有 IOCTL 仍要完整测试。
- 处理整个 32 位 IOCTL 值，不能只比较部分字段或忽略版本、FunctionCode 与 Reserved 区。
- 不定义任意内核、物理或设备内存读写接口；任何这类功能必须限定地址、长度、设备、上下文和调用权限。

### 缓冲区

- 先检查输入长度和输出长度，再访问 SystemBuffer、MDL 或 direct I/O 地址；不得写入超过 output buffer，不能返回未初始化或残留的内核内容。
- 对 METHOD_NEITHER 的地址和长度按明确的进程上下文、探测和异常规则处理，不把指针直接视为系统地址。
- 对 METHOD_IN_DIRECT/METHOD_OUT_DIRECT，检查映射是否成功并处理 NULL 或零长度；对 METHOD_BUFFERED，遵循 I/O manager提供的 SystemBuffer 和长度契约。
- 对应用可写和可读的数据分别设置输出和文件权限，不允许调用者修改内核使用的只读配置或返回任意系统值。
- 所有外部枚举、索引、偏移、计数、结构版本、标志位和数组长度都做整数溢出、下界、上界和倍数检查。
- 完整 32 位 IOCTL 值和文件句柄的访问位共同构成授权边界；`FILE_ANY_ACCESS` 不意味着绕过设备 ACL。`IoValidateDeviceIoControlAccess` 对 KernelMode 请求不执行相同的调用方检查，网络服务等内核请求可能掩盖原始调用方来源。
- 对 direct I/O 和可变长度缓冲区，先复制安全敏感参数到内核地址再验证和使用；不要边检查边读，避免调用者修改值形成 TOCTOU。
- 对 neither I/O，可从 EvtIoInCallerContext 中探测/锁定缓冲区并保存 memory object；嵌入在 SystemBuffer 内的用户指针仍不能直接使用，不能假定调用方进程上下文继续有效。

来源：[IOCTL Introduction](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/introduction-to-i-o-control-codes)、[IOCTL Security](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/security-issues-for-i-o-control-codes)、[Neither I/O](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/using-neither-buffered-nor-direct-i-o)

## 约束高权限行为

- 任意 MSR、端口 I/O、物理/内核/设备内存读写和任意进程终止都是高度危险能力。必须按预期设备、进程或地址范围验证，不允许仅接受任意 index/size/address。
- process termination 要检查目标进程并避免终止受保护进程/PPL；核对目标进程的引用、生命周期及 PsLookup/obdereference 竞态。
- 任意物理内存映射、`ZwMapViewOfSection`、`MmMapIoSpace` 或 `MmMapLockedPagesSpecifyCache` 映射到用户或任意地址时，可能被用作权限提升；限制地址和长度，并检查调用方、设备和操作。
- 不提供通用复制接口；src/dst 必须约束在产品已验证的范围内，并验证长度和重叠。不能仅依赖进程名判断调用者身份。
- 返回错误时不泄漏内核地址、PDO/FDO 指针、物理地址或未初始化数据。
- 官方安全示例只能作为禁用任意能力的方向，不是可复制的完整实现：范围检查必须实际覆盖上下界，复制长度和每个地址都必须受约束，进程终止还需处理受保护进程与引用生命周期。

来源：[Constraining High Privileged Behavior](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/driver-security-dev-best-practices)

## 并发、生命周期和取消

- 安全审查必须与 PnP/电源、取消和卸载一起做：低权限调用方可触发请求、取消、移除、休眠或卸载并制造竞态。
- 所有异步回调、I/O target、work item、timer 和 thread 要有明确 rundown、取消或完成规则；对象删除前不能继续访问资源。
- 同一请求只能由一个正常/取消所有者完成一次；取消后仍持有底层硬件或 DMA 的代码应先停止传输，再释放引用和映射。
- 资源不足、意外移除和异常情况不能绕过安全检查或把对象降级为更宽松状态。
- 不在日志中记录密码、证书私钥、用户数据、硬件密钥、完整输入或未脱敏的内核地址。

## HVCI 和二进制完整性

- Opt into NX，使用 NX pool/flags 和非可执行映射；不创建同时可写和可执行的 section，不修改可执行系统内存，不在内核加载数据为可执行代码或使用动态代码。
- section alignment 应符合目标页面对齐要求；不在可执行 section 放置 IAT；不要用会破坏内存完整性和重定位规则的 linker 或编译器设置。
- 检查影响的 DDIs，包括旧 `ExAllocatePool*`、Npaged lookaside、MmMapIoSpace、Zw/Nt Section、StorPort、WDF 和类厂商接口；迁移到适用的新版或 NX-safe API。
- 使用 BinSkim 检查过时工具链、不安全编译设置和签名问题，并检查 SARIF 或结构化输出中的明确 must-fix/error。
- HLK 的 memory integrity/VBS 和 Device Fundamentals 测试可验证实际兼容性；Driver Verifier 的 Code integrity 选项可启用额定的额外检查。

来源：[Implement HVCI-Compatible Code](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/implement-hvci-compatible-code)、[BinSkim](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/binskim-check-binaries)、[WHCP/HLK](https://learn.microsoft.com/en-us/windows-hardware/test/hlk/)

## 审查交付物

交付安全审查时至少包含：

1. 威胁模型、调用方、受信任边界和攻击面。
2. 设备对象、接口、命名空间、IOCTL、RequiredAccess 和缓冲区传输方式。
3. 任意内存/MSR/端口/进程/固件能力及约束。
4. PnP、power、cancel、remove、unload 和并发状态。
5. 静态分析、BinSkim、HVCI、Driver Verifier 和设备测试结果。
6. 日志脱敏、证书/私钥安全、安装安全和回滚计划。
