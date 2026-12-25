# WDK 开发技能

本仓库把 [Microsoft Learn Windows 驱动文档](https://learn.microsoft.com/en-us/windows-hardware/drivers/)组织成面向任务的技能。每个目录的 `SKILL.md` 是入口；按任务先读对应技能，再沿文中的官方链接核对当前版本、适用条件和完整 API 契约。

| 任务 | 技能 |
| --- | --- |
| 选择驱动模型、设计设备栈、实现 WDF/内核生命周期 | [wdk-driver-design](skills/wdk-driver-design/SKILL.md) |
| 构建、INF、安装、签名、发布和更新 | [wdk-build-deploy](skills/wdk-build-deploy/SKILL.md) |
| 设计安全边界、审查内核接口和内存访问 | [wdk-driver-security](skills/wdk-driver-security/SKILL.md) |
| 调试、跟踪、验证和测试 | [wdk-debug-test](skills/wdk-debug-test/SKILL.md) |
| 定位总线、设备类别和专项技术的驱动模型 | [wdk-device-technologies](skills/wdk-device-technologies/SKILL.md) |

将需要的 `skills/<技能名>` 目录复制到支持 `SKILL.md` 的工具所使用的技能目录，或按工具的说明添加本仓库；不同工具的发现和安装方式可能不同。跨领域任务应同时使用相关技能。

## 逐页蒸馏进度

已逐批蒸馏[驱动基础](skills/wdk-driver-design/references/getting-started.md)、[WDF 生命周期与 I/O](skills/wdk-driver-design/references/wdf-lifecycle-io.md)、[WDF 对象与同步](skills/wdk-driver-design/references/wdf-objects-sync.md)、[内核架构](skills/wdk-driver-design/references/kernel-architecture.md)、[DDI/API 核查](skills/wdk-driver-design/references/ddi-index.md)、构建与发布、安装、固件/Bringup、安全和调试验证中的部分页面。[覆盖状态](COVERAGE.md)列出顶层目录的已核实、已核对目录和未开始状态。参考文档记录了具体来源和未覆盖范围。**尚未完成全部 WDK 文档或 DDI 的逐页穷举**；后续应继续按官方目录补充，不将仅链接到的页面算作已阅读。

这些内容是工作流程和检查点，不是 WDK 文档或 API 参考的替代品，也不保证穷尽全部版本和设备类别。WDK、Windows 版本、认证和签名要求会变化；实施前以链接的官方文档为准，特别要核对目标系统、架构、IRQL 和支持矩阵。官方入口：[文档目录](https://learn.microsoft.com/en-us/windows-hardware/drivers/)、[DDI 参考](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/)、[驱动示例](https://learn.microsoft.com/en-us/windows-hardware/drivers/samples/)。
