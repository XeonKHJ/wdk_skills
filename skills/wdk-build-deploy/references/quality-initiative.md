# Driver Quality Initiative：逐页蒸馏

用于把驱动架构、Partner Center 信任、生命周期和质量度量与 DQI 的四个支柱对齐。来源：[Driver Quality Initiative](https://learn.microsoft.com/en-us/windows-hardware/drivers/driver-quality-initiative)。

## 四个支柱

| Pillar | 目标 | 工作 |
| --- | --- | --- |
| Architecture | Secure by design | 内核功能优先评估 Microsoft class driver、UMDF 或更小内核特权面。 |
| Trust | Verified and certified | CodeQL、WHCP/HLK、签名、漏洞扫描和可信 partner 流程。 |
| Lifecycle | Secure and reliable | 发布、更新、退役、catalog hygiene、CHID targeting、flighting 和 expire。 |
| Quality measures | Quality quantified | stability、functionality、performance、power/thermal、security 和 Partner Center measures。 |

## Architecture

- 内核模式共享 OS 地址空间，一个 bug 可以 crash 整机或形成安全漏洞。
- 优先使用 inbox/Microsoft class driver；例如 SDCA、I3C class、USB NCM Ethernet 和已有系统组件。
- 无法使用 class driver 时评估 UMDF；必须保留 KMDF/WDM 时遵守 security checklist、HVCI、package isolation 和 least-privilege IOCTL。

来源：[DQI: Architecture](https://learn.microsoft.com/en-us/windows-hardware/drivers/driver-quality-initiative#architecture-secure-by-design)

## Trust

- 提交前运行适用 CodeQL suites、修复 Must-Fix；partner 和 driver 的 certification state 应可追溯。
- WHCP requirement 和 HLK current policy随 OS 更新，不能从旧 sample 或 stale DVL 推断合规。
- 驱动签名、catalog、firmware/PDB 和 vulnerability data 共同构成 trust boundary。

来源：[DQI: Trust](https://learn.microsoft.com/en-us/windows-hardware/drivers/driver-quality-initiative#trust-verified-and-certified)

## Lifecycle

- precise targeting use HWID/CHID/OS/Extension INF；不得靠 broad update 或 exact firmware dependency。
- flight 先在 limited audience 运行，再 gradual rollout；问题包通过 pause/expire/cancel 处理。
- 过时或低质量包应 retire；catalog、firmware、symbols 和 rollback candidate 要同步维护。

来源：[DQI: Lifecycle](https://learn.microsoft.com/en-us/windows-hardware/drivers/driver-quality-initiative#lifecycle-secure-and-reliable)

## Quality measures

- 不能只看 crash：同时看 install、PnP、reliability、hang、audio/video stream、network、firmware、user-mode crash 和 device measure。
- Partner Center report 应按 HWID/CHID/OS、时间窗口、population 和 threshold 分解；不要用简单率除法替代 cohort evidence。
- 量化指标应与验收清单连接：每个异常都有 owner、repro、fix、回归测试和 rollout decision。

来源：[DQI: Quality measures](https://learn.microsoft.com/en-us/windows-hardware/drivers/driver-quality-initiative#quality-measures-quality-quantified)

## 交付清单

1. Architecture：是否使用 class/inbox/user-mode，是否必须 kernel。
2. Trust：CodeQL/DVL/HLK/signing/WHCP current policy 是否齐全。
3. Lifecycle：targeting/flight/rollout/retirement 和 rollback 是否明确。
4. Quality：哪些 Partner Center measure、cohort、threshold 和 post-install window 用于验收。
