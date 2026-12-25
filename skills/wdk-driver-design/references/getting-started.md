# 驱动基础：逐页蒸馏

用于确定是否开发驱动、选择模型和理解请求路径。本文是对下列具体页面的任务化归纳，不代表已覆盖整个“入门”目录；编译、安装、测试和设备专项仍需对应技能及官方资料。

来源为 MicrosoftDocs/windows-driver-docs 的 `windows-driver-docs-pr/gettingstarted/`；下表中的短 SHA 是阅读时的 Git blob 标识，用于识别已阅读的页面版本，并非整库提交号。对应 Learn 页可能已更新，实施时以最新版本为准。

## 先确定要不要写驱动

### [什么是驱动](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/what-is-a-driver-) · `061f3e7`

- 应用一般通过系统接口发起设备操作；请求可由多个驱动配合处理。功能驱动承担设备功能，过滤驱动提供附加处理或观察能力，二者的作用不可仅凭模块名称推断。
- 不要把“功能驱动”一概理解为直接读写设备寄存器：例如 USB 外设的功能驱动通常通过下层 USB 栈间接访问设备，而主机控制器驱动与控制器硬件交互。
- 软件驱动不关联硬件设备，运行于内核模式；设备驱动则可能运行于用户模式或内核模式。是否需要内核组件仍应按能力和安全边界单独论证。

### [Windows 内置驱动](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/do-you-need-to-write-a-driver-) · `afbe5c7`

- 先检查目标设备类别及 Windows 版本是否已有合适的内置驱动；标准 USB 类可能已有对应类驱动，仍须核对具体类别与设备实现。
- `driverquery` 可列出本机已安装的驱动及属性；它反映的是当前机器的安装情况，不能单独证明目标设备会自动匹配或目标系统支持该驱动。

### [选择驱动模型](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/choosing-a-driver-model) · `69e6314`

| 需求 | 决策路径 |
| --- | --- |
| 设备功能驱动 | 先查设备技术专页和现有系统驱动；有指定的 minidriver 模型时按专项模型开发，否则依技术文档选择 UMDF、KMDF 或 WDM。 |
| 设备过滤驱动 | 优先遵循设备类别专门指导；没有指导时先评估 UMDF，能力不足再评估 KMDF，仍不足时考虑 WDM。 |
| 软件驱动 | 考虑 KMDF 或传统 NT 模型；需处理 PnP/电源事件时不能采用与其独立的传统模型，极少数 KMDF 能力不足的场景才考虑 WDM。 |
| 文件系统或过滤 | 按文件系统专用模型和 minifilter 指南选型，而不是套用普通设备过滤模型。 |

记录选型所依赖的设备类别、功能需求及目标系统；框架偏好不能覆盖类别专属要求。

## 模式与内存

### [用户模式与内核模式](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/user-mode-and-kernel-mode) · `e4c35dd`

- 用户模式进程拥有独立的虚拟地址空间和句柄表，通常不能访问系统空间；内核代码共享系统空间。内核驱动的错误写入可能破坏其他驱动或系统，崩溃可能导致整个系统崩溃。
- 可在用户模式满足需求时评估用户模式方案；跨边界数据仍需按接口契约验证，进程隔离并不能替代访问控制。

### [虚拟地址空间](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/virtual-address-spaces) · `2f5c5f3`

- 虚拟地址连续不意味着物理地址连续；相同用户虚拟地址在不同进程可对应不同物理页面。内核能访问系统空间及**当前进程**用户空间，并不意味着任意进程上下文中的用户指针都有效。
- 异步 I/O 的中断可能在任意线程/进程上下文中到达，不能在该上下文中直接解引用最初进程提供的用户虚拟地址；按传输方式及对应 DDI 契约获取和使用缓冲区。
- 分页池可能被换出，非分页池不会被换出。内存种类、可分页代码和可用 IRQL 必须按具体访问路径和 API 要求决定，不要只按同步路径推断。

## 设备树、设备栈和请求

### [设备节点和设备栈](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/device-nodes-and-device-stacks) · `bf0ae69`

- PnP 设备树表达父子枚举关系；设备节点通常代表设备或复合设备中的一个功能，也可能代表软件组件。每个节点有自己的设备栈，不能将树的父子关系等同于单个栈内上下层。
- 总线驱动枚举子设备并创建其 PDO；PnP 管理器为节点组织功能和可选过滤驱动。功能驱动创建设备栈的 FDO，过滤驱动创建过滤设备对象；PDO 位于栈底，过滤器可在功能驱动上方或下方。
- 同一模块相对于不同节点可能有不同角色：某总线的功能驱动也可能是其子节点的总线驱动。部分设备还具有用户模式设备栈；阅读模型时应区分 UMDF 版本，不要将旧版接口细节直接套到 UMDF 2。

### [I/O 请求包](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/i-o-request-packets) · `b6bfd50`

- 许多设备请求以 IRP 表示。WDM 中 `IoCallDriver` 将 IRP 发送给指定设备对象及其关联驱动；请求通常先到设备栈顶部，再由参与者根据契约处理或下传。
- 不是每个 IRP 都到达 PDO：上层驱动也可能完成它。IRP 同时包含共享信息和每个参与驱动各自的信息；转发、完成和取消必须遵循具体路径的所有权规则。

### [驱动栈](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/driver-stacks) · `8204d26`

- **设备栈**是某设备节点关联的设备对象和驱动的有序集合；**请求的驱动栈**是处理某次 I/O 的驱动序列，可能跨多个设备栈；**技术驱动栈**是某技术的驱动集合示意。
- 排查请求时同时标注节点、设备对象和请求流向；例如 USB 存储请求可以跨存储设备、集线器及主机控制器层，不能只看某个节点的设备栈就认定完整路径。

## 框架、驱动对和接口边界

### [小型驱动与驱动对](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/minidrivers-and-driver-pairs) · `4bcb73d`

- 技术专属驱动对把通用处理和设备特定处理分开；通用部分通常由微软提供，设备厂商提供 miniport/minidriver 等部分。初始化和回调职责由所属模型定义。
- 驱动对在设备栈中可表现为一个 WDM 驱动、一个设备对象；通用部分调用设备特定回调不等同于把 IRP 向设备栈下一层转发。类别文档中的“class driver”含义也需按上下文区分。

### [KMDF 作为通用驱动对](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/kmdf-as-a-generic-pair-model) · `956a7d2`

- 可把 KMDF 驱动和框架看作设备特定部分与通用部分：框架管理分发并提供队列、同步及大量 PnP/电源支持；驱动注册适用的事件回调处理设备特定工作。
- 框架提供机制并不免除驱动确认回调契约、资源所有权、并发与错误处理；某些任务由框架独立处理，另一些才会回调驱动。

### [KMDF 扩展与驱动三元组](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/extensions-and-driver-triples) · `fc497f7`

- 类扩展在通用框架与设备特定驱动之间提供设备类别专用能力；三部分组合为一个 WDM 驱动。具体回调及职责由扩展定义。
- 例如 SPB 控制器涉及框架、SPB 类扩展及控制器驱动；不能把它们简单当成设备栈中的三个独立设备对象。

### [驱动的上边缘与下边缘](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/upper-and-lower-edges-of-drivers) · `c66633a`

- 上边缘是供较高层调用的接口，下边缘是供较低层调用的接口；接口调用方向与设备栈内 IRP 转发不是同一个概念。
- 驱动对在请求处理示意中可画成上下关系，却仍可能只占设备栈一个层级；协议驱动也不一定属于目标设备节点的设备栈。

## 版本与交付

### [WDK 头文件](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/header-files-in-the-windows-driver-kit) · `ed9412c`

- Windows 版本相关声明可能受 `NTDDI_VERSION` 等条件控制；能看到声明不等于任意目标系统运行时都能调用。KMDF/UMDF 不同版本的头文件位于不同目录，框架版本与 Windows 版本是不同维度。
- 对每个调用核对 DDI 页的目标平台、最低版本、头文件、库、IRQL 和框架要求；不要从文章中列出的历史版本常量推断当前工具链支持范围。

### [支持不同 Windows 版本](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/platforms-and-driver-versions) · `bd4dd74`

- 最简单的多版本方案是针对最低目标系统构建，并仅使用所有目标系统均支持的接口；新版本仍需实测，不能因使用公开接口就保证未来兼容。
- 如确需新系统能力，优先检查功能或 API 是否可用并提供受支持的回退路径；内核驱动可在适用范围内使用系统提供的运行时例程查询机制，且必须核对查询 API 本身的支持版本及调用契约。

### [示例到生产驱动](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/from-sample-code-to-production-driver) · `7b40e26`

- 盘点示例专有的接口/事件/跟踪 GUID、设备名、符号链接、池标签、IOCTL、文件名、PnP 标识、服务名、设备描述与资源字符串，替换为适合产品且不冲突的值；同步检查 INF 和源代码。
- 不能无差别替换微软定义的标准设备类或接口 GUID、标准名称及系统组件。自定义安装类和接口类应分别使用正确的唯一标识；设备名称和接口还需要独立的访问控制审查。
- 此页部分示例安装方式和路径具有历史背景；采用前须结合当前 DCH、包隔离、签名和目标系统文档复核，而不是照搬。

## 尚未覆盖

本批未逐页蒸馏入门目录中的 KMDF/UMDF 教程、目标机配置与其他链接页面；WDF、内核、DDI、设备专项及其子页面也不能因为上面的链接而视为已完成。后续按官方目录逐页补充，保留页面版本与未覆盖状态。
