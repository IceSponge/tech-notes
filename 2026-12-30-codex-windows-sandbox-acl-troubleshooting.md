# Windows 下 ChatGPT/Codex 本地执行失败：从 setup refresh had errors 到工作区 ACL 修复

> 实测日期：2026-12-29 至 2026-12-30  
> 分类：AI 工具 / Windows / 故障排查  
> 状态：✅ 本机已解决（不代表所有同名错误均适用）

## 一、问题现象

此前 ChatGPT/Codex 可以正常访问本地项目，后来突然无法运行任何本地命令。即使只是执行 Get-Location，也会在 PowerShell 启动前失败：

~~~text
exec-server rejected request (-32603):
helper_unknown_error: setup refresh had errors
~~~

计算机操作接口依赖的 Node kernel 也在 Windows 沙箱初始化过程中退出。禁用 PowerShell 登录配置重试，同样失败。

本机环境：

- Windows 11
- 桌面客户端包：OpenAI.Codex 26.1218.14179.0（x64）
- 日志中记录的命令运行组件：0.180.0-alpha.5.1
- workspace-write 沙箱，项目位于本地 D: 盘

## 二、不要直接根据通用报错决定修复方法

GitHub 上已有多个相关问题：

- [#44425：Windows execution helper fails with setup refresh had errors](https://github.com/openai/codex/issues/44425)
- [#52488：运行库文件被占用，导致 Windows error 32](https://github.com/openai/codex/issues/52488)
- [#51712：PowerShell commands fail to start](https://github.com/openai/codex/issues/51712)
- [#43373：可信 Node 进程启动失败及临时目录 ACL 问题](https://github.com/openai/codex/issues/43373)

相同的顶层错误可由不同底层故障引起。应先读取真实日志，而不是直接重装、删除缓存、关闭沙箱或重置整个磁盘的权限。

本机最初怀疑过运行库文件占用，但最终日志指向不同的原因。

## 三、从日志定位实际失败路径

由于 Codex 自身已无法调用终端，下面的检查均在独立打开的 Windows PowerShell 中完成。

~~~powershell
$roots = @("$env:USERPROFILE\.codex\.sandbox")
if ($env:CODEX_HOME) {
    $roots += (Join-Path $env:CODEX_HOME ".sandbox")
}
foreach ($root in ($roots | Sort-Object -Unique)) {
    if (Test-Path -LiteralPath $root) {
        $errorFile = Join-Path $root "setup_error.json"
        if (Test-Path -LiteralPath $errorFile) {
            Get-Content -LiteralPath $errorFile -Raw
        }
        Get-ChildItem -LiteralPath $root -Filter "sandbox*.log" -File |
            Sort-Object LastWriteTime -Descending |
            Select-Object -First 2 |
            ForEach-Object {
                Write-Host $_.FullName
                Get-Content -LiteralPath $_.FullName -Tail 300 |
                    Select-String "error|failed|violation|denied|refresh" |
                    Select-Object -Last 30
            }
    }
}
~~~

本机日志中决定性的记录如下（路径已脱敏，中文错误已翻译）：

~~~text
write ACE grant failed on D:\MyProject:
open ACL target for update (READ_CONTROL | WRITE_DAC):
Access is denied. (os error 5)

setup refresh completed with errors
setup refresh: exited with status ExitStatus(ExitStatus(1))
~~~

较早的日志里存在初始化成功的记录，错误列表为 errors=[]；后续记录则重复出现上述工作区根目录权限错误。故障发生在 shell 启动前，不是项目脚本执行失败。

Windows error 5 表示访问被拒绝。这里实际失败的位置是工作区根目录的访问控制授权，而非运行库文件共享冲突（error 32）。

## 四、检查目录所有者与 ACL

以下操作只读取安全描述信息，不修改权限。请替换成实际工作区路径。

~~~powershell
whoami

Get-Acl -LiteralPath 'D:\MyProject' |
    Format-List Owner, AreAccessRulesProtected, AccessToString

icacls 'D:\MyProject'

([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
~~~

本机工作区根目录的权限检查结果：

| 主体 | 权限 |
| --- | --- |
| BUILTIN\Administrators | 完全控制（继承） |
| NT AUTHORITY\SYSTEM | 完全控制（继承） |
| NT AUTHORITY\Authenticated Users | 修改（继承） |
| BUILTIN\Users | 读取和执行（继承） |
| 当前登录账户 | 无单独显式授权条目 |

目录所有者是 BUILTIN\Administrators，继承开启。普通 PowerShell 的管理员角色检查返回 False。

Windows UAC 下，属于管理员组的用户启动普通应用时，不一定使用完整的管理员访问令牌。常规修改权限也不包含修改 DACL 所需的 WRITE_DAC 权限。这与日志中的失败相吻合。

但这里仍需区分：已证实的是访问控制更新被拒绝；失败 helper 的具体安全令牌及权限问题突然出现的原因，尚未独立查明。现有 ACL 也不能单凭这一点认定为损坏。

## 五、本机验证成功的最小修复

> ⚠️ 此步骤会修改目录访问控制。仅在日志明确指出自己拥有或获授权管理的工作区根目录发生 READ_CONTROL / WRITE_DAC 访问拒绝时考虑采用。公司、共享、受管或不信任的目录，应先咨询管理员，不要盲目复制执行。

本机先在普通 PowerShell 中执行下面的授权命令，结果为“拒绝访问”，处理成功数为 0。随后以管理员身份打开 PowerShell，执行相同命令，结果为成功处理 1 项、失败 0 项。

~~~powershell
# 示例：请替换为自己的工作区路径及 Windows 账户
icacls "D:\MyProject" /grant "COMPUTER\YourUser:(RC,WDAC)"
~~~

其中：

- RC：读取目录权限信息。
- WDAC：修改目录的自主访问控制列表（DACL）。

该命令仅为指定个人账户增加工作区根目录上的显式权限，不使用 /T 或继承标志，不接管目录所有权，不重置现有 ACL，不给 Everyone 授权，也不关闭沙箱。

这是权限变更，而不是普通的只读检查；不要应用到整个 D: 盘、用户目录或私人数据集合。建议保留变更前 ACL 记录，以便需要时由管理员准确撤回本次新增授权。

## 六、修复后实测

返回正常的 ChatGPT/Codex 会话，让其通过原有的本地执行接口运行：

~~~powershell
Get-Location
Get-Content -LiteralPath 'D:\MyProject\AGENTS.md' -Encoding UTF8 -TotalCount 10
~~~

本机验证结果：

| 项目 | 结果 |
| --- | --- |
| 沙箱化终端启动 | 成功 |
| Get-Location | 成功，返回工作区路径 |
| 项目文件读取 | 成功，退出码 0 |
| 第二次 UTF-8 文本读取 | 成功，退出码 0 |

没有重装客户端、结束后台进程、删除缓存、禁用沙箱或递归重置权限。计算机操作接口没有在修复后重新测试，因此此文只确认本地 shell 和文件读取功能恢复。

## 七、总结

关键在于区分失败发生在哪一层：

~~~text
客户端 → Windows 沙箱权限刷新 → shell / Node 启动 → 项目文件
                 ↑
             本次故障
~~~

这不是所有 setup refresh had errors 问题的通用解决方案。如果日志显示 error 32、临时目录访问错误或其他失败路径，应针对相应证据调查，而非照搬本文的工作区授权命令。

已将英文版实测结论补充至 OpenAI/Codex 官方 Issue：

[openai/codex #44425 — Confirmed recovery on Windows (OS error 5)](https://github.com/openai/codex/issues/44425#issuecomment-8222067563)

## 参考资料

- [Microsoft Learn：icacls 命令](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
- [Microsoft Learn：用户账户控制（UAC）的工作原理](https://learn.microsoft.com/windows/security/application-security/application-control/user-account-control/how-it-works)
- [Microsoft Learn：Windows 标准访问权限](https://learn.microsoft.com/en-us/windows/win32/secauthz/standard-access-rights)
- [Codex PR #51822：修复 Windows 运行库 ACL 更新时的共享冲突](https://github.com/openai/codex/pull/51822)

---

本记录源于实际故障和修复过程，私人项目路径、账户名及其他私人标识已作脱敏处理。欢迎补充不同环境的复现和修复结果。
