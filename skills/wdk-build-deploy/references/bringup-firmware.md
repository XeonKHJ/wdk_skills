# Bringup、UEFI、ACPI 与固件更新：逐页蒸馏

用于 SoC 平台、UEFI firmware、Secure Boot、ACPI、电源、firmware package 和 Windows Update 固件交付。

## 固件交付平台

- Windows 8.1 起支持将 system/device firmware 更新包交给 UEFI `UpdateCapsule`，最终由 platform firmware 验证并应用。
- system firmware 是整个系统关键 boot/runtime 服务；device firmware 附属到硬件设备。二者都可能作为 firmware driver package 分发，但不是传统可执行驱动，包里包含 INF 和 payload binary。
- UEFI 更新平台适用于 Windows 10 desktop 等目标；UEFI 不适合通过运行时重启更新可移除、不能保证现存的外围设备。
- 平台必须实现 `UpdateCapsule` 和 `QueryCapsuleCapabilities`，支持 Windows 发起的更新，并在 ESRT 暴露并维护 firmware resource。

来源：[Firmware Update](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/firmware-update)、[Windows UEFI Firmware Update Platform](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/windows-uefi-firmware-update-platform)

## 平台启动和目标版本

- SoC guide 的 UEFI 要求随 release 变化；UEFI 2.3.1 或特定 2.3.1c 的表述应限定到当时的 Windows 版本，不直接当成当前所有版本的最低要求。
- Windows 10 SoC 平台应在启动交接前完成 ACPI RSDP/SMBIOS、required services、GPT/EFI system partition、debug hardware、interrupt masking 和 pin/pad setup。
- `ExitBootServices` 后中断不可残留在未屏蔽状态；所有控制器、GPIO/SPB 和内存 attributes 必须在 OS 接管前初始化或确定状态。

## ESRT、CHID 和包

- 固件资源在 EFI System Resource Table (ESRT) 中定义；每个资源提供 unique ID、current version 和上次更新状态。Windows 根据 Hardware ID 枚举 firmware device instance，并用 CHID + unique ESRT ID 定向。
- 不要假定预置 ESRT unique ID 一定属于当前产品；产品和平台所有者应管理自己的 unique ID，记录并与发布流程绑定。
- Microsoft 不替代固件厂商验证 payload；payload 必须进行强密码学验证，不能只使用 checksum/CRC；失败时记录 ESRT status。
- 一个 package 推荐只更新一个 firmware resource。设备不能被多个 package 同时定向；若 package 同时更新 system 和 device，不能再由另一个 device-only package 定向同一设备。
- 每个 package 应独立可安装，不依赖另一个 firmware/package；交付时包含一个 payload binary 和安全目录，payload 由 OS loader 在 reboot 前传入 CapsuleHeaderArray。
- 每个 capsule 包含 firmware ID 和完整 payload 信息；platform firmware负责最终验证、应用和状态记录。
- target MBB 等设备时还需考虑 SoC 连接方式、MNO/运营商、地区 RF 和 OEM 定制；ESRT、payload 和设备地址都必须受适当约束。

来源：[Authoring a Firmware Update Package](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/authoring-a-firmware-update-package)、[ESRT Table Definition](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/esrt-table-definition)、[CHID](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/target-a-system-using-chid)

- ESRT 条目应包含 GUID、current/lowest supported version、capsule flags、last attempt version/status；device and system entries must align with hardware ID and package target.
- firmware package 的 INF 可使用 `FirmwareId`、`FirmwareVersion`、`FirmwareFilename`、`PnpLockdown=1` 和 DIRID 13 等机制；payload 必须能独立安装并在包移除或重试时恢复。
- package catalog/trust、capsule trust 和 firmware image authentication 是三层不同验证；不能只依赖 Windows catalog 签名替代 firmware 自验证。

## Secure Boot 和引导

- Secure Boot 基于 UEFI，检查 boot software/option ROM/操作系统签名，签名无效时阻止启动。它是 Windows 8 及以后版本的硬件兼容要求。
- 固件、Option ROM、bootloader、OS 和防篡改更新链必须分别保持真实、可测量和可恢复；Secure Boot 配置不能替代 UpdateCapsule payload 验证。
- 发布前用 Secure Boot 和 preproduction signing 测试；不要把测试机关闭 Secure Boot 的设置作为产品要求。
- 现代固件必须考虑 VBS/HVCI、WSMT、debug port 和 trusted firmware chain 的组合，不只检查一个单独开关。

来源：[Secure Boot](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/secure-boot)、[UEFI CA requirements](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/uefi-ca-memory-mitigation-requirements)、[HVCI/Firmware](https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/implement-hvci-compatible-code)

- HVCI requires firmware runtime memory represented in Memory Attributes Table and marked RO/XP when appropriate; check WSMT and SMM protections rather than only pointer locations outside SMM.
- UEFI third-party image should align PE sections to 4 KiB or larger power of 2 and not mix writable and executable; validate with present-day image validator and runtime test.

## ACPI 和平台模型

- Windows 支持 ACPI 5.0 的部分子集并按设计指南实现；硬件-reduced ACPI 平台可支持低功耗 S0 idle。更高 ACPI revision 不自动意味着完整兼容。
- `_SB` 是 ACPI namespace 的根；每个 bus/controller 下的设备和资源 node 要准确反映实际拓扑。命名、hardware ID、interrupt、GPIO/SPB 和设备资源都应与平台一致。
- ACPI `FADT` 的 HARDWARE_REDUCED_ACPI 和 LOW_POWER_S0_IDLE_CAPABLE 等标志决定固定硬件和低功耗 idle 模型；错误设置会影响电源、休眠和唤醒。
- RSDP 在 UEFI system table 中定位，RSDT/XSDT 指向 FADT、MADT、CSRT、DBG2、DSDT/SSDT 等表；RSDT 与 XSDT 若都存在 Windows 优先 XSDT。
- `MADT` 描述 Arm GIC 或传统 interrupt controller；`GTDT` 描述 timer；CSRT 描述没有通用标准的 SoC core resource，并通过 HAL extension 使用。
- `DSDT/SSDT` 保存 AML namespace 和 control methods；ACPI.sys 在运行时解释 AML，`OpRegions` 用于访问平台地址空间。namespace 错误可能导致设备枚举、GPIO、电源或中断冲突。
- `DBG2` 表连接 debug port 与 namespace、Port Type/Subtype 和寄存器地址；平台必须支持所有系统需要的 kernel debug 以及 normal device conflict 管理。

来源：[ACPI 5.0 Overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/overview-of-windows-support-for-acpi-5-0)、[ACPI Tables](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/acpi-system-description-tables)、[ACPI Namespace](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/acpi-namespace-hierarchy)、[Microsoft ASL Compiler](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/microsoft-asl-compiler)

- `_HID` 识别 ACPI devices，`_ADR` 关联 bus-enumerated device，`_UID` 区分重复 devices，`_CRS` 描述资源；`_DEP` 在 hierarchy/connection 不能表达时声明 OpRegion 依赖。
- `DSDT/SSDT` 中的 control methods 不得无约束访问 device/bus registers；platform-specific `_PSx`、`_Dsw` 等只能由对应 owner 按规范调用。

## D3cold 和运行时电源

- D0 到 D3 变化是设备功能状态，不等于系统 Sx；SoC integrated devices 可能由 PoFx 和 microPEP 管理，外部/peripheral devices 由 ACPI Device Power Management 管理。
- `_PR0` 到 `_PR3` 声明设备各状态所需 power/clock；`_PSx` 是平台状态动作，不可访问 function/bus registers 或代替 ACPI.sys 开关资源。
- D3cold 完全移除电源，只有 driver、bus 和 platform 都 opt in 且能从移除状态恢复时才可启用；D3hot 保留 bus 可见性和软件命令能力。
- `_S0W` 决定平台在低功耗 idle 中是否能响应设备唤醒；D3cold 设备如果要唤醒需按平台特定要求报告；`_DSW`/`_PRW` 用于预配置和 wake 电源。
- wake-capable interrupt 需要在 `_CRS` 中标记；只有实际 armed 时平台才启用 wake 资源，不能假定所有 wake 设备都必须持续 wake。

来源：[Device Power Management](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/device-power-management)、[D3cold](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/supporting-d3cold-in-a-driver)、[Firmware Requirements for D3cold](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/firmware-requirements-for-d3cold)

- `_S0W(4)` 在支持 D3cold 时是设备 wake 能力要求，即使设备不支持 wake，平台也可能需要该状态；不要只看 `_PR3` 就判定 wake 能力。
- `_OSC`/platform OSPM capability 允许平台声明 `_PR3` 支持；不应在 platform 不支持时强制 D3cold 或依赖 `_PR2` 作为完整恢复。

## GPIO 和平台总线

- GPIO controller 集成在 SoC 时需要 level interrupts、High/Low polarities 和 runtime reprogramming，资源 `_CRS` 包含所有 bank/interrupt 映射。
- `_AEI` 和 `_Exx`/`_Lxx`/`_EVT` 方法需要对应 GPIO signaled ACPI events；`_REG` 确认 OpRegion handler 可用，不可在 `_REG` 后继续使用不可用的区域。
- GpioClx controller 需要 QueryEnabledInterrupts、bank/device idle context 保存恢复、ActiveBoth 和 debounce 支持。interrupt masked/unmasked state 必须随 bank context 保存。
- SPB/GPIO/ACPI power 等资源的映射不能彼此假定独立；在 firmware 和 driver 之间核对 connection ID、interrupt、bank、clock、power resource 和 wake.

来源：[GPIO Requirements Checklist](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/gpio-controller-requirements-checklist)、[Simple Peripheral Bus](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/simple-peripheral-bus--spb-.)、[ACPI Namespace](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/acpi-namespace-hierarchy)

- GPIO controller `_CRS` 要按 bank 排序 interrupts；每个 peripheral GPIO connection 和 wake-capable interrupt 都要在 `_CRS` 中准确标记。
- `_AEI`、ActiveBoth、debounce、`_REG` 和 OpRegion 使用必须一致，不能让 ASL/driver 同时拥有同一个 GPIO I/O resource。
- SPB consumer 使用 `_DLM`/connection descriptors 与 ACPI namespace/资源 hub 关联；PnP 将其转成 connection ID，不能让 ASL 和 peripheral driver 同时任意访问同一端口。

## 固件交付验证清单

1. ESRT unique ID、CHID、Hardware ID、payload 和 firmware version 范围一致。
2. 更新包可以独立安装、独立恢复，不依赖其他 package 的精确版本。
3. payload 有密码学验证和完整性检查，失败状态可写入 ESRT。
4. UpdateCapsule/QueryCapsuleCapabilities 和 reboot/CapsuleHeaderArray 路径在目标平台实测。
5. Secure Boot、VBS/HVCI、WSMT、D3cold、wake、GPIO、SPB 和 ACPI namespace 在真实固件上互相兼容。
6. 验证失败、重试上限、断电、brick detection、BitLocker recovery、WHEA 和 heartbeat 回退。
