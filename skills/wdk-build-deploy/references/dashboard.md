# Partner Center、签名和 Windows Update 分发：逐页蒸馏

用于硬件提交、WHLK/HLK 签名、attestation/preproduction、shipping label、CHID、extension INF 和 gradual rollout。

## Hardware submission

- 在 Partner Center 注册 Hardware Developer Program 后创建 new hardware submission；提交文件按目标 OS 和工具链选择 `.hlkx`、`.hckx` 或旧 `.cab`。
- Windows 11/10 和 Windows Server 2016+ 使用 WHLK/HLK package；Windows 8/8.1 等使用 HCK；更早 Server 使用 WLK。
- HLK package 可以 merge 多组测试结果，但提交前必须确认日志架构和目标 OS 与签名请求一致；签单架构只提交该架构。
- submission 可选择 test-signing；测试签名不要求 HLK、不能代表 public retail cert，也不通过正常 Windows Update retail audience 分发。
- submission 完成后配置 distribution/shipping label；未配置或未发布时不应假定已分发到用户。
- package 中所有二进制应由 INF 引用；提交根目录或无效的 CAB/ZIP 结构会失败。缺失文件、文件夹层级和 Zip64 需要按工具要求重新打包。

来源：[Create Hardware Submission](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/hardware-submission-create)、[View Submissions](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/hardware-submissions-view)、[Technical Support](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/technical-support)

## 签名选项

| 签名方式 | 用途 | 限制 |
| --- | --- | --- |
| HLK/HCK dashboard release signing | retail release 或 Windows Server 等认证 | 需要匹配目标的测试/HLK 结果，分发和加载策略更严格。 |
| Attestation signing | 测试或有限 co-development 场景 | 不要求 HLK，但不能作为普通 retail WU 签名；只支持受限 OS/PE 情况；需要 EV 证书和正常包结构。 |
| Preproduction signing | Secure Boot 环境下的早期 validation | test devices 需 trust preproduction signature；retail system 不会默认加载；与 HVCI/完整性测试同时使用。 |
| Test signing | 本地开发/目标机 | 仅测试机，必须明确恢复和证书；不能替代 dashboard/WHCP 签名。 |

- dashboard 发布的 driver 可能嵌入 Microsoft SHA-2 signature；submission 不只是提交一个 `.sys`，还要提交 INF、PDB（attestation 自动 crash 分析）、catalog 及其他被 INF 引用的文件。
- Attestation CAB 中每个 driver package 应在独立 subfolder，并保持文件夹架构一致；不使用 UNC 路径或特殊字符，不把 package 放在 CAB root。
- Microsoft 会重新生成 catalog 并替换提交的 catalog；签名前不要把提交 catalog 视为最终受信任版本。
- ELAM、HAL、Windows Hello 等特殊 PE attribute 和 Windows Server/filter drivers 的要求可能不同，核对当前 signing offerings。

来源：[Signing Options](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/driver-signing-offerings)、[Attestation Signing](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/code-signing-attestation)、[Preproduction](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/preproduction-driver-signing-and-install)、[Signing Requirements](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/code-signing-reqs)

## Shipping label 和 Windows Update

- Shipping label 包含 label name、target destination、delivery method 和 HWID/CHID/OS audience。
- 发布到 Windows Update 需要通过 [Manage driver distribution with shipping labels](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/manage-driver-distribution-by-submission) 创建；自动/upgrade/optional 等策略相互影响。
- 发布前核对 base/extension、签名、target OS、Hardware ID、CHID、test distribution 和 rollout。
- Expire 取消一个 shipping label 后可停止未来分发，但已安装设备仍需通过替代 package、回滚或修复版本处理。
- Test distribution 不会自动 expire；测试机通过 registry key 接收 prerelease and firmware content，同时仍接收 production update。

来源：[Shipping Labels](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/manage-driver-distribution-by-submission)、[Publish to WU](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/publish-a-driver-to-windows-update)、[Expire](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/expire-a-driver-from-windows-update)、[Test Distribution](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/publishing-for-test-distribution)

## CHID 和 target audience

- CHID 基于大小写敏感的 SMBIOS 字段组合，缺失 SKU 或 manufacturer 等值会导致对应 CHID 无法生成。
- ComputerHardwareIds 工具可输出本机 CHID 和模拟 SMBIOS 组合；OEM 与 IHV 应共享准确的 CHID 信息，不假定制造商名称大小写一致。
- Windows 10 1507-1703 会对 CHID 排序；Windows 10 1709+ 将 CHID 0-14 适用性组合在一起后再做 PnP ranking。
- 更具体 CHID 不会永久阻止另一个 package；在旧系统和新系统中的排序行为不同，最终应以 target OS 当前规则核对。

来源：[Using CHIDs](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/using-chids)、[Computer Hardware IDs](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/computer-hardware-ids)

## Extension INF 发布

- base 和 extension INFs 应分开提交；base 保持向后兼容，extension 单独包含定制或 filter/setting。
- extension 使用 `Class=Extension`、固定的 `ExtensionId` 和 universal INF；一个设备同一 ExtensionId只应用一个最高版本。
- extension 目标必须具体，尽量使用四部分 HWID，并可叠加 CHID。
- extension 在 Partner Center distribution 中需选择自动 promotion checkbox；only automatic ext drivers，因为 end user 不会在 Device Manager 中直接选择它们。
- 不同 extension 的不同 ExtensionId 可以同时应用，但不能对相同设置有 deterministically conflict。
- extension 的 rank 不按 Feature/Identifier score，主要按 DriverVer date/version；CHID 不阻止其本身其他 extension。

来源：[Working with Extension INFs](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/submit-dashboard-extension-inf-files)、[Using Extension INF](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/using-an-extension-inf-file)

## Gradual rollout

- rollout 包含 30 天 monitoring 和 throttling；部分发布可直接到 100%，或从 1% 到 100%，也可能先覆盖 highly active targeting cluster。
- optional/ test registry 等 package 的 throttle 曲线可能不同；Microsoft 会根据 telemetry、flighting、retail population 和质量检查决定速度或暂停。
- paused label 的 throttle percentage 为 0%；调查后可继续，或由 shiproom 取消/过期。
- Shipping Label 在 approval/rollout 阶段锁定编辑，只能取消；取消整个 label 不自动修复已安装系统。
- 驱动从 1709 起可以 gradual rollout；旧系统可能在 finalize 后才收到。

来源：[Gradual Rollout](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/gradual-rollout)、[Flighting](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/driver-flighting)

## 发布前检查清单

1. package INF/CAT/PDB/二进制完整且架构一致。
2. HLK/attestation/preproduction/release 签名类型符合目标。
3. Shipping label target、HWID/CHID、OS 和自动/optional/upgrade 策略准确。
4. base/extension 的兼容性、ExtensionId 和发布顺序明确。
5. pilot/gradual rollout、telemetry、pause/cancel 和回滚方案准备。

## Partner Center API 与报告

- API 使用 Entra application、Hardware Developer roles 和 client credentials 获取 60 分钟资源 token。提交前先确认账号、role、tenant 和资源 URI。
- submission flow：create product → create submission → upload package to SAS URI → commit → poll status。commit 返回 202，不表示 signing 已完成。
- API returns IDs 可能超过 JavaScript safe integer；保存为字符串或 64-bit 表示，不做浮点转换。
- shipping label API 应基于实际 metadata/HWID/INF/OS/PNP combination 构建 target；CHID 关系、receiver PublisherId、audience 和 OS ceiling 应逐项验证。
- shipping label targeting PATCH 需要明确 `add`/`remove`；修改 audience 可能替换原值。cancel 是 separate API and can take more than a day。
- install/health summary 聚合 30 天内安装成功/失败、BSOD/live-kernel-dump；不能用“安装数除以崩溃数”直接推断因果。Cohort、PnP 和 reliability report 可按 HWID/CHID/OS 细分。
- API response 的 `currentStep` 不保证可用于识别 gradual rollout；以 shipping label 及报告状态逐步核对。

官方入口：[Dashboard API](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/dashboard-api)、[Product Submission](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/manage-product-submissions)、[Shipping Label APIs](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/create-a-new-shipping-label)、[Reports](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/driver-install-health-summary-report)
