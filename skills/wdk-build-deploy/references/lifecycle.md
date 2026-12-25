# 构建、包、签名与发布：逐页蒸馏

用于 WDK 安装、项目配置、包隔离、INF、测试签名、发布签名、部署和发布。只覆盖列出的官方页面；当前工具链版本会随官方下载页更新，实施前重新核对。

## 工具链和目标

- 使用匹配的 Visual Studio、SDK 和 WDK 版本；SDK 与 WDK 的完整 kit build number 应匹配，QFE 在使用特定更新接口时才需要匹配。
- 最新 WDK 是构建和开发基线；目标旧版 Windows 时先核对官方跨版本构建规则，不把旧 OS 上运行视为编译成功的证明。
- EWDK 是不依赖完整 Visual Studio 安装的命令行构建环境；必须使用匹配的 Build Tools、SDK 和 WDK，网络共享挂载的当前版本可能有限制。
- 可使用 NuGet 或 EWDK 获取工具链；NuGet 方式下需按官方页面配置，`dotnet` CLI 不能替代当前 WDK 的完整构建流程。
- ARM64 可在 ARM64 主机本机构建、测试和部署，也可从 ARM64/x64 主机部署到 ARM64 目标机；x86 KMDF/UMDF 2 可在 ARM64 上以兼容方式运行，具体模拟范围须核对。
- 构建前固定目标 OS、架构、配置、目标平台、框架版本和证书；构建产物应保留 .sys/.dll、INF/INX、目录文件、PDB、日志和所用工具版本。

官方入口：[下载 WDK](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk)、[构建 ARM64](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/building-arm64-drivers)、[构建 OneCore](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/building-for-onecore)、[Enterprise WDK](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/)

## Windows Driver、DCH 和包隔离

“Windows Driver”不是简单的构建目标；它要求使用受支持的 API、通用 INF、包隔离及其他现代驱动要求。

- **Declarative**：安装只依靠声明式 INF 操作，不使用 co-installer 或 RegisterDll 等额外安装代码。
- **Componentized**：基础包提供核心功能；OEM/版本/可选定制放入独立组件包，避免把基包与定制信息紧耦合。
- **Hardware Support App**：设备相关 UI 若需要，优先按 HSA/MSIX 方式通过 Microsoft Store 发布，不把应用或其定制逻辑塞进内核驱动包。
- 使用 Universal/OneCore 兼容 API；`OneCore.lib` 与 `OneCoreUAP.lib` 的适用环境不同。无 UWP 依赖时不要盲目选择含 UWP 的库。
- ApiValidator 检查二进制调用的受支持 API；每个架构要使用匹配的 UniversalDDIs.xml。工具发现不支持或缺少运行时存在性检查的 API 时，应替换、移除或按 `IsApiSetImplemented` 包装。
- INF 应通过 `infverif /w` 检查 DCH 声明性要求和驱动包隔离；平台/OS 装饰和跨旧系统兼容性时使用 `/wbuild` 指定隔离检查起始版本。
- `InfVerif` 模式要分开理解：`/k` 检查 declarative/DCH 规则，`/u` 检查 universal INF，`/w` 检查 Windows Driver 隔离，`/h` 检查当前 WHQL 条件。一次调用只选一个模式；`/h` 的例外随政策变化，不可替代 `/w`。
- Driver Verifier 从 Windows 11 开始可监控绝对路径、未经批准的句柄及非隔离文件/注册表访问；启用时区分 debugger、事件日志和 bugcheck 模式，并根据测试和测试集重置节流。
- KMDF 通过 WDF registry API 的访问发生在 wdf01000.sys；检查 KMDF 驱动隔离时同时启用框架二进制的相应检查。

源码和链接：[DCH 设计原则](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/dch-principles-best-practices)、[驱动包隔离](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/driver-isolation)、[验证 Windows Drivers](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/validating-windows-drivers)、[ApiValidator](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/validating-windows-drivers)、[OneCore](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/building-for-onecore)

## 驱动包与 INF

驱动项目编译二进制，驱动包项目收集供设备安装的文件。包至少应包含 INF、它引用的二进制及必要目录/元数据；一个包可引用多个项目，但发布前应明确文件归属和签名对象。

包包含 INF、目录文件和所有 INF 引用的二进制/数据文件；目录文件放在包内但通常不列入 `SourceDisksFiles` 或 `CopyFiles`。缺少引用文件会在 staging 时失败，任何二进制或 INF 修改都可能使目录签名失效。PDB 不是运行包的必需载荷，但调试和某些提交（例如 attestation）需要保留或提交匹配 PDB。

包制作前后检查：

1. INF 的 `[Manufacturer]`、`[Models]`、设备硬件 ID/兼容 ID、service、`CopyFiles`、`AddReg` 和目标目录与目标设备一致。
2. INF 不引用已删除、重命名或未实际进入目录的文件；目录文件、二进制和证书的最终版本相一致。
3. 通用或 Windows Driver 包避免 co-installer、无效删除/更新类指令、不受支持的服务或安装程序。`infverif /u` 检查通用 INF，`infverif /w` 检查 Windows Driver 隔离要求。
4. 使用 DIRID 13 时，源和目标子目录一致、每个文件名称唯一，不能用 CopyFiles 重命名。运行中的二进制应动态发现同包或其他包的文件，不硬编码 `%SystemRoot%\System32\drivers` 或旧安装路径。
5. 运行文件时不能在卸载包仍使用设备时强制删除；只有设备不再安装该包后才可安全移除。
6. 包升级时考虑 base/extension INF、版本排序、硬件匹配范围、固件和应用依赖，不用紧耦合精确版本组合替代稳定接口。
7. `[Version]` 明确 Signature、Provider、Class/ClassGuid、DriverVer、CatalogFile 和适用的 PnpLockdown；`[Manufacturer]` 与装饰后的 `[Models]` 显式限定实际硬件/兼容 ID。
8. `SourceDisksFiles` 与 `CopyFiles` 声明的文件一致，架构源文件段使用 `.amd64` 等目标架构装饰而不是只依据桌面常用约定。
9. 扩展 INF 应声明独立 ExtensionId 并保留该 ID；它的 base 包必须可独立工作。多个扩展彼此没有确定性应用顺序，不应重叠或依赖未定义顺序。

官方入口：[创建设备驱动包](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/creating-a-driver-package)、[Driver Package](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/driver-packages)、[Universal INF](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/using-a-universal-inf-file)、[Run from Driver Store](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/run-from-driver-store)

## 安装匹配和设备栈

- 总线枚动提供硬件 ID 和兼容 ID；Windows 在 Driver Store 和其他来源搜索匹配，匹配项来自 INF Models section。
- 多个包匹配时按 rank 排序，再比较 INF DriverVer 的日期/版本。匹配成功不等于包能在目标硬件正常运行，仍需完成安装和 Device Fundamentals 测试。
- 包按 INF CopyFiles、AddReg 和版本段执行；装包后 PnP manager 加载功能/过滤驱动并构建设备栈。
- 每次重新枚举、升级、禁用或意外移除都可能重新执行驱动加载或设备栈构建；验证全新安装、升级、重装、卸载和无设备重启。

官方入口：[设备识别](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/step-1--the-new-device-is-identified)、[驱动选择](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/step-2--a-driver-for-the-device-is-selected)、[包安装](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/step-3--the-driver-for-the-device-is-installed)、[匹配排序](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/how-windows-ranks-driver-packages)

## 签名

测试签名、预生产签名、发布签名和证书嵌入是不同用途，不可混用。

| 阶段 | 用途 | 约束 |
| --- | --- | --- |
| 测试签名 | 开发和隔离测试机 | 启用 test signing 或将证书配置到目标机；私钥和 PFX 不进入仓库或日志。 |
| 预生产签名 | Secure Boot 环境中的发布前测试 | 使用适用的 WHQL/WHCP 预生产流程，不把测试配置描述为生产签名。 |
| 发布签名 | 公共分发 | 使用受信任证书或 WHQL/WHCP 签名流程；目录签名时保留二进制、INF 和目录的最终一致性。 |

- 64 位目标通常要求已加载的驱动二进制或包目录具有合法签名；不要以开发机签名设置推断生产或目标机策略。
- 驱动包项目的签名属性只保证包目录等目录文件由所配置方式签名；它不会自动替代每个独立依赖项目的嵌入签名策略。
- 保护 PFX 私钥、证书密码、审批凭据和发布凭据；共享时只在受控流程中分发最小必要的私钥或安全化构建凭据。
- WHQL 发布签名是签过目录文件，目录签名不修改提交的二进制或 INF 内容本身；提交前的测试日志、包内容和签名结果要可追溯。
- preproduction signing 可以在未禁用 Secure Boot 的目标上测试发布前包；attestation 签名适用特定测试或分发场景，不能替代 HLK/WHCP 或默认的零额外配置释放签名。

官方入口：[签名总览](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/signing-a-driver)、[开发测试签名](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/signing-a-driver-during-development-and-testing)、[发布签名流程](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/signing-a-driver-for-public-release)、[WHQL Release Signature](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/whql-release-signature)

## 部署和发布

- 测试部署先配置隔离目标机、恢复方式、符号源、验证器和部署属性；部署只能证明复制、签名、安装流程可工作，不替代设备功能、PnP、电源和压力测试。
- 部署失败时检查 INF/CAT/SYS/CER、目标机日志、证书、匹配 ID、安装路径和设备管理器状态；不要只看“build succeeded”或“copy succeeded”。
- 对已经枚举的 PnP 设备，使用 `pnputil /add-driver <package.inf> /install` 更贴近真实安装；它不会强制一个更低 rank 的包。根枚举或伪设备只应使用 DevCon 等专门场景，不可代替真实设备测试。
- 安装日志主要核对 `%windir%\inf\setupapi.dev.log`；同时保留目标机 Device Manager、服务、设备栈和事件状态。
- 回滚前保留已知良好包和恢复方式。`pnputil /delete-driver <oem#.inf> /uninstall` 会先把设备移到可用匹配包；Windows Update 也可能自动重新提供被移除的包。
- 发布前用目标系统、最新服务更新、硬件组合和固件组合执行测试；至少包含 HVCI/完整性、PnP、电源、stress、恢复和升级回滚。
- 优先通过 Windows Update 分发；Windows Update 提供签名、WHQL、质量检查、telemetry、gradual rollout 和健康度量。独立分发时仍需至少达到相近签名、测试和回滚水平。
- 分阶段发布时先内部/预生产，再 pilot，再 gradual rollout，监控安装失败、PnP、蓝屏、用户模式崩溃、固件依赖和设备健康，再决定扩散或暂停。
- 驱动和固件的依赖关系不能依赖精确版本匹配，交互必须通过稳定接口并提供正向/反向兼容性。发布包前定义回滚候选、暂停条件、取消或修复流程。

官方入口：[部署到测试机](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/deploying-a-driver-to-a-test-computer)、[安全部署](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/safe-deployment-best-practices-for-drivers)、[分发包](https://learn.microsoft.com/en-us/windows-hardware/drivers/develop/distributing-a-driver-package)、[渐进发布](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/gradual-rollout)
