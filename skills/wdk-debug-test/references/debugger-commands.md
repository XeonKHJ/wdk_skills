# WinDbg 与 debuggercmds 命令：逐页蒸馏

用于内核崩溃、PnP、IRP、设备栈、线程、进程、pool、WDF 和 UMDF 调试时选择命令。命令环境、版本和参数以对应 reference 为准。

## 基础流程

1. 用 `.sympath` 设置 private PDB 和 Microsoft public symbols，`.reload` 后用 `lm`确认模块。
2. 用 `k/kb/kp/kP/kv` 查看调用栈；`kp/kP`需要完整符号，`kv`额外包含 FPO 和调用约定。
3. 用 `dt`检查结构，`!process`和`!thread`查看进程/线程状态，`.process/.thread`切换 context。
4. 用 `!drvobj`、`!devstack`、`!devnode`、`!irp`定位设备栈和请求；用 `!analyze -v`分析当前 bugcheck/exception。
5. 对 WDF 用 `!wdfkd.wdfdevice`、`wdfqueue`、`wdfrequest`、`wdfldr`、`wdflogdump`和`wdfpoolusage`；对 UMDF 使用对应 host process。

## Context 与断点

- `.process <EPROCESS>`改变进程页面表 context；live debugging 可用 `.process /p /r`加载并解析 user modules。`/r`需要`/p`；`/i`是 invasive，不能用于 dump/local kernel。
- `.thread <ETHREAD>`改变 register context，不是“切换当前线程所有状态”；切换后用 k 查看该 context。
- `.trap`和`.cxr`可把 register context 改成 trap frame 或 exception record；`.exr`显示 exception record。
- `bp`地址/表达式断点；`bu`跟随 symbol reload；`bm`按 symbol pattern；解析失败时可能自动转成`bu`。kernel context `bp`的`/p /t`参数需要 EPROCESS/ETHREAD object address，不是 PID/TID。
- `dt`读取 typed structure，`-r2`可递归字段；PDB absent 时结构解释可能不足。`lmv m <module>`显示 verbose module；`lm e`定位 symbol 问题。

## Stack 和 bugcheck

- `k`只显示栈框架；`kb`显示前三参数；`kp/kP`显示完整参数；`kv`显示 FPO/calling convention。堆栈参数缺少 full PDB 时可能不完整。
- `kd`用于 raw stack/DWORD，不应直接替代符号化 stack。
- 在函数 prolog 未执行时 `k`可能不准确；kernel mode stack based on current register context，可切换到线程/context/trap frame。
- `!analyze -v`分析最新 bugcheck；`.bugcheck`只显示 bugcheck data；`-hang`可分析 hung target；`-show`可分析已知 bugcheck code/参数。
- dump analysis 要加载匹配 PDB；small/complete/kernel dump 的上下文可用性不同，敏感 dump 应受控保存。

官方入口：[k stack](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/k--kb--kc--kd--kp--kv--display-stack-backtrace-)、[!analyze](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-analyze)、[Bug Checks](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-code-reference2)

## 对象、设备栈和 IRP

| 命令 | 用途 | 注意 |
| --- | --- | --- |
| `lm` | 列出加载模块及符号状态 | 检查目标模块/PDB是否匹配 |
| `dt` | 显示结构和字段 | 确认符号和 module 前缀 |
| `!drvobj DriverName 0x3` | 显示设备对象和 dispatch routine | 0x1包含设备对象，0x2包含 dispatch |
| `!devstack DeviceObject` | 显示设备栈和对象关系 | address 可来自 PDO/!devnode |
| `!devobj` | 显示单个 DEVICE_OBJECT | 配合!devstack和!irp |
| `!irp Address 1` | 显示 IRP 状态、MDL、thread、stack and completion | 检查 major/minor、current stack 和 completion conditions |
| `!ioctldecode` | 解码 IRP 或 IOCTL | third !irp argument often is IOCTL |
| `!irpfind` | 查找系统中的 IRP | 适合长时间 pending/漏完成 |

- `!drvobj` 可接受 address 或 `\Driver\Name` 风格名称；不带前缀时默认 `\Driver\`。
- `!devstack` 用 DeviceObject address 或 `\Device\` name；它描述一个设备节点的 device stack，不等同于一次 I/O 的 driver stack。
- `!irp` detail 输出会指出 Success/Error/Cancel completion conditions；不要把任意 completion flag 视为已经发生，只表示满足条件时会调用。

官方入口：[!drvobj](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-drvobj)、[!devstack](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-devstack)、[!irp](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-irp)、[Plug and Play Debugging](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/plug-and-play-debugging)

- `!irpfind 0 0 device <DO>`可按设备 DO/ETHREAD 等准则搜索 pool 中 IRP；pool type 0/1/2/4 分别对应 nonpaged/paged/special/session pool。一次 pool 搜索不是其他 pool 的穷举。
- `!devobj`可查看 DO、current/queued IRP 和 attachment；`!devstack`为 stack 显示，`!drvobj 7`同时列设备对象、dispatch和详细 device。

## Process、thread 和 context

- `!process 0 0`列出系统进程；单进程使用 address/PID/image name 和 flags。
- flags 1=时间优先级，2=线程/wait，4=线程列表，8=return/stack，16=切换 process context。不要只看单个 !process 结果就认定内存池状态。
- `!thread Address Flags`查看 ETHREAD、owner process、wait state、priority 和 stack；`-p`带 process summary，`-t`把 address 当 thread ID。
- `.process /p /r`切换 process context and reload user module state；`.thread`切换 thread register context。切换前记录原 context，避免用户态地址解析失真。
- wait reason、paged/nonpaged pool、working set、QuotaPoolUsage 和 thread wait state 都可能指向死锁、泄漏或资源压力，但应结合代码和测试复现。

官方入口：[!process](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-process)、[!thread](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-thread)、[Changing Contexts](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/changing-contexts)

## Pool 和内存

- `!pool Address 1`显示 allocation header 与内容；`!pool Address`列出 pool tag/owner。用 pooltag.txt 报告 tag 所属组件，不等于根因。
- `!poolval`在报告 corruption 时进一步检查；
- `!address`、`!vad`、`!heap`等用户/内核内存命令按实际 memory location/模式选择，完整性受符号和 dump 类型影响。
- 内核 pool tags 应是唯一且不冲突；重名 tag 和 sample tag 会使 `!pool`分析失真。

官方入口：[!pool](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-pool)、[Pool and Memory](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/memory)

- `!poolused 2/4`按 nonpaged/paged pool 使用排序；`!poolfind <tag> 0/1`搜索 nonpaged/paged pool。tag case-sensitive，搜索可能慢。
- `!poolval`验证 pool corruption；`!vm 1`看系统虚拟内存，`!memusage 8`看 physical memory，`!pte`看 address mapping。
- 在 kernel mode，即使切换 process，`!address`仍搜索 kernel memory；不要假定它枚举 arbitrary user address。

## WDF/Wdfkd

- `!wdfkd.wdfdevice Handle [Flags]`查看 PnP/power/power policy/PnP callbacks and synchronization scope。Flags 1=verbose device，2=power，4=power policy，8=PnP，10=callbacks。
- `!wdfkd.wdflogdump [DriverName][Globals|-m]`读取 KMDF/UMDF 2 IFR；KMDF 需要 driver/WdfGlobals；UMDF 需要 driver.dll 和 host process ID。
- `!wdfkd.wdfldr`列出 framework loader and WdfGlobals；结合 `!wdfkd.wdfpoolusage`检查 object/pool leak。
- `-d/-f/-m`区分 driver/framework/merged log；small dump 和 live target 的可用日志范围不同。
- WDF object tree 和 request ownership 要结合 `!wdfkd.wdflogdump`、`wdfrequest`、`wdfqueue`和device PnP/power state，不能只看状态数字。

官方入口：[WDF Debugging](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/kernel-mode-driver-framework-debugging)、[!wdfdevice](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-wdfkd-wdfdevice)、[!wdflogdump](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-wdfkd-wdflogdump)

- `!wdfkd.help`列出命令；`wdfldr`显示 framework loader，`wdfdriverinfo`显示 handle hierarchy 和 callback/context。
- 从 `!devstack`的 DevExt 转到 `!wdfkd.wdfdevext`可得到 WDFDEVICE handle；不要把 WDM DEVICE_OBJECT address 直接传成 WDF handle。
- `!wdfkd.wdfdevicequeues`和`wdfqueue/wdfrequest`串起 queue/request 与 WDM IRP；`wdfpoolusage`用于对象/pool 漏漏审查。
- small dump 只保留有限框架 error log，可用 `wdfcrashdump`；live/complete/kernel dump 可用 `wdflogdump`读取 IFR。

## PnP、电源和常见 Bug Check

- `!devnode 0 1`看 device tree；`!devnode 1/2`看 pending removal/eject；`!pnpevent`看 PnP event queue。
- `!powertriage`汇总 power-related devices and links，适合现代 Windows。
- 0x9F Arg1=3：Arg2 PDO、Arg3 `_TRIAGE_9F_POWER`、Arg4 blocked IRP；依次用 `!devstack`、`dt`和`!irp 1`检查。
- 0x9F Arg1=4：Arg3 holding PnP lock 的 thread，Arg4 `_TRIAGE_9F_PNP`。
- 0x9F 的 Arg1=1表示 freed device object仍有未完成 power request；Arg1=2表示 system power IRP completion未调用 PoStartNextPowerIrp；Arg1=5/6表示 directed power callback未完成或失败；Arg1=500表示完成system power IRP后缺少PoStartNextPowerIrp。
- 0x9F 限制可用`!poaction`检查 allocated power IRP/worker；KMDF用`!wdfkd.wdflogdump`确认 pending request ACK，`wdfdevicequeues`检查 outstanding request。
- 0xD1：referenced address、IRQL、operation（read/write/execute）、referencing instruction。
- 0x139：Arg2 trap frame、Arg3 exception record；参数1=3常表示 corrupted `LIST_ENTRY`。corruption may detected after actual cause，不能只看 faulting instruction。
- 0xA 同样有 address/IRQL/operation/instruction 参数，但 operation encoding 与版本和 bugcheck-specific D1 页面要分别核对。
- 0x7E：Arg1 exception code，Arg2 exception address，Arg3 exception record，Arg4 context record；先用 `.exr`/`.cxr`。
- 0x50：Arg1 referenced address，Arg2 operation，Arg3 referencing address，Arg4 fault subtype；不要用 D1 的 operation assumptions 替代。
- 0x10D (WDF violation)：P1 WDF subtype，P2/P3/P4随 subtype改变；查 WDF request、buffer reference或PnP IRP等具体 subtype。
- 0x133：P1=0表示 DPC/ISR exceeded allotment；P1=1表示累计 elevated IRQL watchdog；P2/P3/P4分别指向 ticks、period或triage block。
- 0xD1常见于 bad/freed/null pointer、paged data/code在 high IRQL、unloaded driver function pointer；用`ln`解析 Arg4，`!pool`检查 Arg1，`!address/!pte`检查 memory mapping，`lm t n`和`!memusage`补充 context。

## 分析顺序模板

```text
1. record bugcheck/exception, target OS, architecture, modules and PDB
2. !analyze -v
3. k, kv/kp and !process/!thread if context is available
4. !devnode/!devstack/!drvobj for the named device
5. !irp address 1 if request stack is known
6. !pool and !verifier for memory or Verifier violations
7. WDF state/logs if framework-based
8. cross-check source and DDI contract, then reproduce
```
