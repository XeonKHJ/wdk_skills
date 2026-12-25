# INF、设备匹配、Catalog 和 Driver Store：逐页蒸馏

用于设备和驱动安装、INF 结构、安装包匹配、签名目录、扩展 INF 和卸载。

## INF 与包内容

- INF 是 ASCII/Unicode UTF-16 文本，不是任意可执行脚本；设备安装组件读取它以加载 driver、配置设备和 registry。
- INX 可通过 Stampinf 等工具生成 INF；架构、WDF version、版本和字符串由 build 或 stamp 过程填入。
- 每个 package 至少包含 INF、catalog、binary/service 和所有其他文件；INF 必须明确 `[Manufacturer]`、Models/Device IDs、CopyFiles、AddReg、CatalogFile、service 和支持 OS。
- catalog 包含每个包文件的 cryptographic hash；签名目录 trusted 后 PnP 将它视为 package 的数字签名。
- 单个 byte 改动、硬件/固件导致的 hardware ID/INF 改动都会使 catalog 签名失效；修改后必须重新签名或重新提交。
- 目录文件与 INF 在分发目录同位置且不能被列在 SourceDisksFiles/CopyFiles；它通过 CatalogFile 在 [Version] 中引用，并在 staging 后装入 CatRoot。
- INF 可用 ANSI 或 UTF-16 LE；包含非 ASCII 文本时用 UTF-16 LE。INX 的变量由 Stampinf/build 替换，不应把 `.inx` 当成最终设备安装文件直接分发。
- INF section 和 directive 通常不区分大小写；duplicate section 合并。分号开头为注释，逗号保留中间空字段，literal `%` 使用 `%%`。
- 包内 [SourceDisksNames]/[SourceDisksFiles] 描述源位置，DestinationDirs 和 CopyFiles 描述目标位置；架构源 section 使用 `.amd64` 等，不使用 `.ntamd64`。

来源：[Overview of INF Files](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/overview-of-inf-files)、[Components](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/components-of-a-driver-package)、[Catalog Files](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/catalog-files)

## INF Version 和匹配

关键 `[Version]` 字段：

| 字段 | 作用 |
| --- | --- |
| `Signature` | 必须是 `$Windows NT$` 或 `$Chicago$`；实际支持范围也由 DDInstall 装饰决定。 |
| `Class/ClassGuid` | 壁设备 setup class；新增类必须生成唯一 GUID。 |
| `Provider` | INF 发布方字符串；PnP package 必须有。 |
| `CatalogFile` | 包目录文件名；也可按架构平台装饰。 |
| `DriverVer=mm/dd/yyyy,w.x.y.z` | 供 rank 和更新选择使用；新包应采用真实 build 版本和日期。 |
| `PnpLockdown=1` | 阻止应用直接修改 CopyFiles 所复制的包文件，保护 PnP 安装完整性。 |
| `ExtensionId` | 同一 extension INF 系列保留；初次生成后更新不得改变。 |

- 系统按硬件 ID 和兼容 ID 匹配 `[Models]`；硬件 ID 更具体，兼容 ID 适合作为后备。
- 有多个包匹配时，Windows 首先比较 rank：signature score、feature score 和 identifier score。rank 的低整数字段代表更好的匹配，不是“越新越好”。
- 同 rank 时使用 INF DriverVer 的日期，然后版本。扩展 INF 在 base 安装后应用，并按同 ExtensionId 的最高 DriverVer 选择。
- 不应把 rank、版本或日期单独视为安装成功证明；仍需验证设备、签名、CAT 和目标架构。

来源：[INF Version](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/inf-version-section)、[Hardware/Compatible IDs](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/device-identification-strings)、[How Windows Ranks](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/how-windows-ranks-driver-packages)、[Selection](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/overview-of-the-driver-selection-process)

## AddService 和设备栈

- `[DDInstall.Services]` 通过 `AddService` 定义服务名、ServiceType、StartType、ErrorControl 和 `ServiceBinary`。每个设备通常只有一个 associated service，除非设施性技术另有定义。
- 包安装时 INF 可以 CopyFiles、AddReg、设置 device setup class 和接口；然后 PnP 从下到上构建设备栈：lower filter、function、upper filter。
- base package 应实现核心设备功能并可独立启动；extension package 不应 `SPSVCINST_ASSOCSERVICE`，只能补充设置或 filter/service 等允许的组件。
- 同一设备上多个 extension INF 无确定应用顺序；同一 setting 不应由多个扩展同时覆盖。
- class-specific INF/安全设置可由 [ClassInstall32]、[DDInstall.HW] 或 [DDInstall.WMI] 控制；不要假定默认 SDDL 对所有应用都适合。

来源：[INF AddService](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/inf-addservice-directive)、[Device Stack Installation](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/step-3--the-driver-for-the-device-is-installed)、[Extension INF](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/using-an-extension-inf-file)

## Universal INF 和隔离

- Universal INF 不依赖外部安装 code/未声明操作；co-installer 和不可声明的删除/注册行为不适合。
- 通用 INF 使用允许的 dirid 和 AddReg；CopyFiles 目标只允许少量系统目录、vendor subdir 和 DIRID 13。不能用无效删除、RegisterDll、Ini2Reg 或 renaming 类指令。
- `infverif /u` 验证 universal；`infverif /w` 验证 Windows Driver isolation；`infverif /k` 用于 declarative/DCH；`infverif /h` 用于特定 WHQL 当前要求。
- `/wbuild` 可指定隔离检查应用的最低 OS 版本；跨旧版本平台时不要因为 /w失败就把文件和行为改成不受目标支持的格式。

来源：[Universal INF](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/using-a-universal-inf-file)、[InfVerif](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/running-infverif-from-the-command-line)、[Isolation](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/driver-isolation)

## Driver Store

- Driver Store 是可信的 inbox/third-party package 集合，位置受系统保护。只有 staged package 可安装到设备。
- staging 先验证 trust：CatalogFile、trusted signature、所有 INF 引用文件都存在且 hash 一致，再验证当前用户权限和 INF syntax。
- staging 与设备安装是两个步骤：先 copy/verify package 到 store，再匹配并安装到设备。
- staged 后不得直接修改、删除或添加文件；所有变化必须通过新的 package staging 过程，不能在 INF 后续处理中从 Driver Store 外部创建内容。
- base 和 extension package 都经过 staging；device 仍可在 package 未分发时使用 inbox/base package。

来源：[Driver Store](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/driver-store)、[Run From Driver Store](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/run-from-driver-store)

## 安装、升级和卸载

- Windows 在 Driver Store 中查找 hardware/compatible ID 匹配；找到后按 rank、DriverVer 和版本选择最终 package。
- 不要只检查 INF 文件存在；要核对 `.sys/.dll/.cat`、签名、目录、service binary、device instance、堆栈和日志。
- 升级前记录当前 service binary、DriverVer、设备实例和 roll-back package；每次仅在隔离目标机验证。
- 卸载时先处理设备 stack 和 package reference，再在不再关联任何设备后删除 package。`pnputil /delete-driver oem#.inf /uninstall` 可先把关联设备迁移到可用 package。
- 由于部分 package 可重新被 Windows Update 提供，卸载和阻止重新安装需要分别设计。
- SetupAPI 程序要检查所有返回值、长度、`GetLastError` 和 setup device info set 释放；不能只根据函数返回布尔成功就假定 package 选中。
- SetupAPI 日志通常位于 `%SystemRoot%\inf\SetupAPI.dev.log`，可查看 rank、signature、catalog、匹配 ID 和安装失败阶段。

来源：[Step 1 Identification](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/step-1--the-new-device-is-identified)、[Step 2 Selection](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/step-2--a-driver-for-the-device-is-selected)、[Step 3 Installation](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/step-3--the-driver-for-the-device-is-installed)、[PnPUtil](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
