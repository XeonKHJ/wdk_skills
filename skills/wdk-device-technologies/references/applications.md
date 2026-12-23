# 设备配套应用与 Partner App：逐页蒸馏

用于 DCH HSA、UWP device app、Print Support App、自定义 capability、partner settings app 和 mobile broadband。

## UWP Device App 与 DCH

- DCH 的 Hardware Support App 是可选的 device-specific app；UI 与设备定制应放在 Store/MSIX app，不放在 core driver package。
- 旧 UWP Device App/Device Metadata 是历史入口；当前页面提示 Device Metadata 已被 deprecate，现代方式应核对 [Driver Package Container Metadata](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/driver-package-container-metadata) 和各技术替代。
- HSA 可通过 device interface custom capability 与 driver/RPC endpoint 配对；它不是普通 UWP app 的全部 API/privilege 权限，可以做 firmware update 等受限操作。
- HSA 分发、更新和卸载应由 Microsoft Store/partner app lifecycle 管理，不把 app state写进 kernel package 或 hardcode arbitrary path。

来源：[UWP Device Apps](https://learn.microsoft.com/en-us/windows-hardware/drivers/devapps/)、[HSA Driver Steps](https://learn.microsoft.com/en-us/windows-hardware/drivers/devapps/hardware-support-app--hsa--steps-for-driver-developers)、[HSA App Steps](https://learn.microsoft.com/en-us/windows-hardware/drivers/devapps/hardware-support-app--hsa--steps-for-app-developers)

- legacy Store device app can consist of app、device、device metadata and driver；`StoreManifest.xml`/experience ID connects app to metadata, but ordinary peripheral protocol apps don't require this mechanism.
- modern Store acquisition via `AddSoftware` Type 2 can use PFN directly; it queues installation and may not guarantee time or success. device uninstall does not automatically uninstall app.
- since 1709, app can declare `uap5:DriverDependency`/`uap5:DriverConstraint`; Store can choose latest compatible app or older app version.

## Custom Capability 与 SCCD

1. driver/RPC owner 向 Microsoft reserve unique custom capability，格式通常为 `Company.capabilityName_PublisherID`。
2. driver 或 INF 将 capability SID 转入 RPC endpoint ACE 或 device interface property。
3. app developer 提供 Package Family Name 和 certificate signature hash。
4. capability owner 生成 SCCD XML，Microsoft 签名后交给 app；app 将 signed SCCD 放入 app package。
5. SCCD 声明 AuthorizedEntity；多 SCCD 时可放在 app root，允许多个 capability。

- 不建议使用 `AllowAny`；如确需，需要合理 justification。`DeveloperModeOnly`仅用于受限测试，不可描述为 retail capability。
- custom capability 不是完全的访问控制替代：RPC/driver endpoint 仍需最小权限、validation 和 lifetime；应用不能仅凭 capability 名称绕过 IOCTL/buffer checks。

来源：[HSA Custom Capability](https://learn.microsoft.com/en-us/windows-hardware/drivers/devapps/hardware-support-app--hsa--steps-for-driver-developers)、[Custom Capability FAQ](https://learn.microsoft.com/en-us/windows-hardware/drivers/devapps/faq-on-custom-capabilities)

## Print Support App

- PSA is the modern customization and UI app for print devices, replacing most Win32 customization/third-party installer needs。
- PSA 应按 current Windows 11/Server/IPP/Mopria model 选择；v1/v2/v3/v4 guide 不能混用。
- network/USB print/scan/fax endpoint 可能通过 IPP、IPP Fax Out、WS-Scan/eSCL 等不同协议；测试要覆盖完整 device function，不只打印页面。
- legacy v3/v4 printer drivers are moving to end of servicing: after timeline, new updates are restricted and security-related fix only; existing signed package may install but new HWID/ranking policies will restrict.
- HSA/PSA 的 metadata/app association 需要与 printer INF、Mopria/IPP、device ID 和 package distribution 一起核对。

来源：[PSA Design Guide](https://learn.microsoft.com/en-us/windows-hardware/drivers/devapps/print-support-app-design-guide)、[PSA v3](https://learn.microsoft.com/en-us/windows-hardware/drivers/devapps/print-support-app-v3-design-guide)、[Printer Driver End of Servicing](https://learn.microsoft.com/en-us/windows-hardware/drivers/print/end-of-servicing-plan-for-third-party-printer-drivers-on-windows)

- PSA v3 adds IPP compression controls, job error handling, timeout and fax out; PSA v4 adds virtual printer support. These are app API versions and not legacy printer-driver v3/v4.
- extension INF matches printer HWID/compatible ID and uses PFN/AUMID; enterprise registry can override association. Windows Server uses sideload/enterprise deployment, not automatic Store acquisition.

## Partner Settings App 与 Partner 访问

- partner-specific settings app 可以受限/特殊 capability 访问系统 API，需要 controlled partner approval。
- app/driver/RPC/registry/driver package 之间不应形成隐式密钥或不受限同步机制；使用 documented bus interface、capability、device property 或 IPC。
- background tasks and OEM triggers 可结合 device update; PnP/firmware update/registry state changes 不应假定 app always running。
- mobile broadband 和 Wi-Fi Direct 是 partner app 的专项场景，需按 [Mobile Broadband](https://learn.microsoft.com/en-us/windows-hardware/drivers/mobilebroadband/) 和 [Wi-Fi Direct](https://learn.microsoft.com/en-us/windows-hardware/drivers/partnerapps/wi-fi-direct) 的版本/权限。

来源：[Partner Apps](https://learn.microsoft.com/en-us/windows-hardware/drivers/partnerapps/)、[Background Tasks/OEM Triggers](https://learn.microsoft.com/en-us/windows-hardware/drivers/partnerapps/background-tasks-and-oem-triggers)、[System Settings App](https://learn.microsoft.com/en-us/windows-hardware/drivers/partnerapps/create-a-system-settings-application)

- custom system event and OEM background task can share a GUID to signal app; availability starts at Windows 10 1803 and still needs PnP/permission/lifetime design.
- partner settings app is preinstalled/signed/hidden from Store search and updates via Store; app/driver/state linkage should use documented property/trigger not registry mailbox.

## 应用交付清单

1. App与driver的interface/property/capability匹配；没有同样的 app package family/cert hash 不授予 HSA capability。
2. app/driver/RPC endpoint 的 IOCTL、length、access 和 ownership 逐项验证。
3. Store/MSIX、SCCD、INF、catalog、signing、uninstall/upgrade 均可追溯。
4. Print device app 选择 modern IPP/PSA，legacy v3/v4 只保留兼容或安全修复。
