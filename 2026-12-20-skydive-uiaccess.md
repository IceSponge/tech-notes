# Windows 11 下 Skydive 启动失败：Skydive did not receive UIAccess

2026-12-20 · 已解决

点击桌面客户端左下角的「打开 Skydive」，还没进入设置界面，就弹出了红色提示：

> 未能打开 Skydive  
> Skydive did not receive UIAccess.

我的电脑上，Windows 用户账户控制（UAC）已被禁用。重新启用 UAC 并重启后，Skydive 可以正常打开了。

## 排查过程

我先用 PowerShell 核对了应用版本、安装位置和 UAC 设置。以下两条命令只读取信息。

```powershell
Get-AppxPackage *OpenAI* | Select-Object Name, Version, InstallLocation
Get-ItemPropertyValue -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name EnableLUA
```

| 检查项 | 本机结果 |
| --- | --- |
| 系统 | Windows 11 |
| 应用包 | OpenAI.Codex 26.1215.5372.0 |
| 安装目录 | `C:\Program Files\WindowsApps` 下 |
| EnableLUA | 两次查询都返回 `0` |

应用已经装在系统盘。看到 [OpenAI Codex 的同类反馈](https://github.com/openai/codex/issues/69338) 中有人通过恢复 UAC 解决了问题，我决定先验证这一点。

## 解决方法

仅当上面的 `EnableLUA` 返回 `0` 时，才需要重新启用 UAC。如果已经是 `1`，可以跳过这一步，继续排查其他原因。

以管理员身份打开 PowerShell，执行：

```powershell
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name EnableLUA -Value 1
```

保存手头的工作，选择 Windows 开始菜单中的「重启」。重新登录后，打开桌面客户端，再点击 Skydive。

这项修改会在整个系统上启用 UAC，其他程序申请管理员权限时也可能出现确认提示。对于由单位管理的电脑，请先联系管理员。

## 验证结果

重启后，我能正常打开 Skydive。这个方法在我的电脑上有效，但单凭 UIAccess 报错无法判断其他电脑是否也关闭了 UAC。建议先查 `EnableLUA`，再决定是否需要修改。

- [我在 GitHub 上的反馈](https://github.com/openai/codex/issues/69338#issuecomment-7888488043)
- [微软文档 · UAC 配置](https://learn.microsoft.com/windows/security/application-security/application-control/user-account-control/settings-and-configuration)
