# Windows 11 Virtual Machine Platform 启用失败排查：从 0x800f0922 到 VMware Bridge Protocol 残留组件清理

- 日期：2026-12-14
- 状态：**已解决（个人环境实测）**。重启后确认虚拟机平台已启用，VMware Bridge Protocol 已卸载。
- 环境：Windows 11 23H2，系统映像版本为 `10.0.22631.6199`，DISM 工具版本为 `10.0.22621.2792`。

DISM 的进度条走到了 100%，下一行写着“操作成功完成”。可一重启，Windows 又撤销了更改。**既然系统已经接受了启用请求，为什么还会回滚？**

转折点是同一个错误码出现了两次。第一次在 Windows 安装网络组件的日志摘录中，第二次在我尝试卸载 VMware Bridge Protocol 时。两次都指向 `0x8007007e`，即找不到指定模块。沿着这条线索，我找到了两处指向失效路径的 VMware 注册信息。清理并卸载桥接协议后，最终复查确认虚拟机平台已启用。

## 目录

1. [故障背景与系统环境](#1-故障背景与系统环境)
2. [故障现象与排查路径](#2-故障现象与排查路径)
3. [初步排查](#3-初步排查)
4. [CBS 日志分析](#4-cbs-日志分析)
5. [VMware 残留组件定位](#5-vmware-残留组件定位)
6. [修复过程](#6-修复过程)
7. [修复前后对比](#7-修复前后对比)
8. [根因分析与证据](#8-根因分析与证据)
9. [重启后的验证方法与实测结果](#9-重启后的验证方法与实测结果)
10. [经验总结](#10-经验总结)
11. [参考资料](#11-参考资料)

## 1. 故障背景与系统环境

事情起于一次虚拟化环境检测。最初提示的是“Windows 虚拟机监控程序平台”，后续反复回滚的却是名称相近的“虚拟机平台”（Virtual Machine Platform，简称 VMP）。这两个 Windows 可选功能可以分别查询。

| 名称 | 对应对象 | 清理前的查询结果 |
| --- | --- | --- |
| `HypervisorPlatform` | Windows 虚拟机监控程序平台 | DISM 显示“已启用” |
| `VirtualMachinePlatform` | 虚拟机平台 | 再次请求启用前，DISM 显示“已禁用” |
| `vmware_bridge` | VMware Bridge Protocol 的网络组件 ID | `netcfg -q` 显示“已安装” |

我在 ChatGPT 协助下排查，自己执行命令并反馈结果。本文区分直接保留的终端输出、当时从附件中整理的摘录，以及供读者复查的命令示例。除 WinDbg 指令外，以下命令均可在管理员 PowerShell 中运行。

## 2. 故障现象与排查路径

勾选功能并按提示重启后，Windows 在配置阶段提示失败，随后自动回滚。此次启用失败对应的错误码为 `0x800f0922`。

```mermaid
flowchart TD
    A["勾选可选功能，重启回滚"] --> B["检查系统完整性与遗留驱动"]
    B -.-> D["WinDbg 调用栈出现 nllSP.sys<br/>蓝屏原因未定"]
    B --> C["清理 Norton 残留<br/>DISM 最终成功，SFC 复查正常"]
    C --> E["VMP 在线启用达到 100%<br/>重启回滚 0x800f0922"]
    E --> F["安装 ms_l2bridge 时<br/>NetCfg 通知对象调用报 0x8007007e"]
    F --> G["桥接协议仍在<br/>CLSID 与 TypeLib 指向失效路径"]
    G --> H["首次卸载 vmware_bridge<br/>同样返回 0x8007007e"]
    H --> I["清理已核实的注册项后卸载成功<br/>查询结果为“尚未安装”"]
    I --> J["重启后复查：桥接协议仍未安装<br/>VMP 状态为 Enabled"]
```

## 3. 初步排查

### 检查 Windows 映像和系统文件

```powershell
DISM.exe /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

复查系统完整性时，可先用 DISM 修复组件存储，再运行系统文件检查器（SFC）。这次排查经历了多轮检查，早期的异常和最后一次复查的结果需要分开看。

| 检查对象 | 早期排查摘要 | 最终结果 |
| --- | --- | --- |
| DISM 修复 Windows 映像 | 曾报错误 3（`0x80070003`），系统找不到指定路径 | 修复成功 |
| SFC 扫描受保护的系统文件 | 曾发现损坏文件并报告已修复 | 未发现完整性冲突 |

早期的 `0x80070003` 对应 `ERROR_PATH_NOT_FOUND`。现有记录没有指出那次找不到的具体路径，不能把它直接归到后来发现的 VMware 目录上。

### 单独看待 Norton 驱动和蓝屏

当时的蓝屏分析摘要提到 `KMODE_EXCEPTION_NOT_HANDLED`（`0x1E`，内核模式程序产生了未被捕获的异常），WinDbg 调用堆栈中也出现了 `nllSP.sys`。这条记录来自当时的分析，本文没有重新解析转储。排查中发现并清理了 Norton 遗留驱动。

打开转储后，可在 WinDbg 命令窗口用以下命令查看详细分析，重点核对异常上下文和调用栈。

```text
!analyze -v
```

堆栈记录的是崩溃发生时的调用路径。仅凭模块名，还无法认定该驱动是蓝屏的唯一原因，也无法把这次蓝屏与 VMP 回滚归为同一故障。

### 区分在线启用和重启配置

系统完整性复查通过后，我先分别查询两个功能。以下保留了当时的命令和关键回显。

```powershell
DISM /Online /Get-FeatureInfo /FeatureName:HypervisorPlatform
DISM /Online /Get-FeatureInfo /FeatureName:VirtualMachinePlatform
```

```text
功能名称 : HypervisorPlatform
状态 : 已启用

功能名称 : VirtualMachinePlatform
状态 : 已禁用
```

接着单独请求启用 VMP。

```powershell
DISM /Online /Enable-Feature /FeatureName:VirtualMachinePlatform /All /NoRestart
```

```text
启用一个或多个功能
[==========================100.0%==========================]
操作成功完成。
```

`/Online` 指向当前运行的系统，`/All` 会一并启用所需的父功能，`/NoRestart` 将重启留给用户安排。预期是命令完成，按需重启后功能处于 `Enabled` 状态。

这次重启时，Windows 再次提示无法完成功能配置，正在撤销更改。接下来要查的是重启时执行的安装步骤。

## 4. CBS 日志分析

Windows 的组件服务机制（Component-Based Servicing，CBS）会在 `CBS.log` 中记录安装过程。复查时，先记下那次重启的大致时间，再查找功能名和失败标记。

```powershell
$log = Join-Path $env:windir 'Logs\CBS\CBS.log'
Select-String -LiteralPath $log -SimpleMatch -Context 12,4 -Pattern @(
    'VirtualMachinePlatform'
    '0x800f0922'
    'CBS_E_INSTALLERS_FAILED'
    'ms_l2bridge'
    'Invoke NetCfg Notify Objects'
    '8007007e'
)
```

`-Context 12,4` 显示匹配行之前 12 行和之后 4 行，便于找到起点。若附近只有回滚摘要，就扩大范围，沿同一安装会话向前查看失败的具体操作、组件名和底层错误码。日志中可能混有其他更新的记录，时间上相邻的两行未必属于同一次操作。

### 从回滚摘要往前找

下面是当时直接粘贴的 CBS 输出节选，省略包名等无关字段并合并终端换行。

```text
status: 0x800f0826, failure source: CSI Other
2026-12-14 01:20:53, Info  CBS  Startup: Processing complete. [HRESULT = 0x800f0922 - CBS_E_INSTALLERS_FAILED]
```

多条包记录都出现了 `0x800f0826`。它提示某个待安装的包受其他失败操作牵连。此时更有用的问题是，哪个安装程序先报了错？

第二轮查看更详细的日志时，问题缩小到了网络驱动安装。以下字段来自当时对日志附件的摘录。完整附件未能重新展开，因此这里只列出关键字段，行与行之间可能还有其他记录。

```text
Installing network driver ms_l2bridge
Invoke NetCfg Notify Objects for install
HRESULT_FROM_WIN32(ERROR_MOD_NOT_FOUND)
Installer: Network Drivers
Binary Name: NetSetupAI.dll
ErrorCode: 8007007e
```

这里要分清三个角色。`ms_l2bridge` 是当时正在安装的网络组件，`NetSetupAI.dll` 出现在安装程序的二进制文件字段中，而失败的操作涉及调用 NetCfg 通知对象。**摘录没有指出究竟缺了哪个模块。** 这也是接下来需要检查其他已注册网络组件的原因。

### 三个错误码分别说明了什么

| 出现位置 | 错误码与符号 | 解读 |
| --- | --- | --- |
| VMP 配置失败 | `0x800f0922` · `CBS_E_INSTALLERS_FAILED` | `Processing advanced installers and generic commands failed.` 高级安装程序或通用命令处理失败，仍需查找具体步骤。 |
| 多个包的状态报告 | `0x800f0826` · `CBS_E_PENDING_VICTIM` | 其他待处理包安装失败，导致本包未能完成安装。仅凭这一行无法认定该包最先出错。 |
| 网络安装摘录与首次卸载 VMware Bridge Protocol | `0x8007007e` · `ERROR_MOD_NOT_FOUND` | `The specified module could not be found.` 找不到指定模块，可能涉及目标 DLL 或其依赖项。 |

`0x8007007e` 是 Win32 错误 `126`（`0x7E`）对应的 HRESULT。两次操作报告相同的错误码，说明错误类型一致，仍需独立核对具体的文件路径。

## 5. VMware 残留组件定位

### 从系统安装日志查到第三方组件

网络组件可以通过通知对象（notify object）响应网络配置变化。Windows 创建这类对象时，需要找到实现它的动态链接库（DLL）。这就解释了为什么安装一个 Windows 组件时，还值得检查其他软件注册的通知对象。

当时先用 `netcfg -s n` 列出网络组件，再检查网卡绑定。根据当时对命令输出的整理，常规卸载列表里已找不到 VMware，但虚拟网卡 VMnet1、VMnet8 仍在，多张网卡也仍绑定着 VMware Bridge Protocol。下列命令可复查与桥接协议有关的项目。

```powershell
netcfg -s n
Get-NetAdapterBinding -AllBindings -ComponentID vmware_bridge |
    Select-Object DisplayName, ComponentID, Enabled
netcfg -q vmware_bridge
```

列表用于找到组件 ID，绑定查询用于判断网卡是否启用了该绑定，最后一条单独检查协议是否安装。当时的对话引用了这条查询的回显。

```text
“vmware_bridge”已安装。
```

可见，主程序是否出现在卸载列表中、协议是否仍在系统中注册、具体网卡是否使用它，分别是三个问题。

### 同名 DLL 存在，为什么还会找不到模块

本次找到的两处记录都指向 `D:\VMWARE\vmnetbridge.dll`。

| 检查对象 | 作用 | 当时的发现 |
| --- | --- | --- |
| VMware Bridge notifier object 的 CLSID | 用类标识符定位 COM 类，进程内服务器路径通常见于 `InprocServer32` | 注册路径指向已不存在的 DLL |
| 对应的 TypeLib | 记录类型库及其文件位置 | 同样指向该失效路径 |

以下是按 DLL 文件名反查的**只读示例**，可用于核对类似问题。

```powershell
reg.exe query "HKCR\CLSID" /s /f "vmnetbridge.dll" /d
reg.exe query "HKCR\TypeLib" /s /f "vmnetbridge.dll" /d
Test-Path -LiteralPath 'D:\VMWARE\vmnetbridge.dll' -PathType Leaf
```

前两行递归搜索注册表值数据。最后一行检查注册路径指向的文件是否存在。复查其他机器时应换成实际查到的路径。若得到 `False`，先排除盘符变化、卷未挂载或权限问题。

当时的检查摘要还提到，`%SystemRoot%\System32` 里另有一份 `vmnetbridge.dll`，签名验证有效。但 COM 注册项写的是 D 盘的绝对路径。系统目录中存在同名文件，无法证明原路径可以加载，也不能据此判断两份文件能够互换。

**搜索结果只能提供候选项。** 还需要逐项核实。

1. 核对 CLSID 对应的对象名称，确认它属于 VMware Bridge，并检查 `InprocServer32` 的默认值是否指向失效路径。
2. 如果类下有 `TypeLib` 子键，将其默认值与查到的类型库标识符比对，再检查相关版本是否仍被其他组件使用。
3. `HKCR` 合并了用户级和计算机级注册信息。确认注册项实际来自哪个位置，避免误改另一处同名项。

## 6. 修复过程

> [!WARNING]
> 卸载桥接协议可能中断虚拟机桥接网络，误删 COM 注册项也可能影响其他软件。仍在使用 VMware 时，优先通过其安装程序修复或卸载。手动操作前应导出相关键并准备恢复方案。无法确认归属或共享关系时，请停在只读检查阶段。

### 第一次卸载失败

我当时已经不再需要 VMware，因而选择卸载残留的桥接协议。

`netcfg` 的 `-u` 参数按组件 ID 卸载网络组件。本次目标是移除 `vmware_bridge`。

```powershell
netcfg -u vmware_bridge
```

首次卸载失败，返回以下错误码。

```text
0x8007007e
```

“找不到指定模块”与刚查到的失效路径相符。接下来可以用同一条命令，比较清理注册项前后的卸载结果。

### 清理已确认的注册项并重试

首次卸载失败后，当时的建议是先用 `reg export` 分别备份两个目标键。现有记录没有保留可单独核对的导出成功回显。实际操作时应先确认备份文件可用。

根据我当时的操作反馈和排查记录，清理对象是以下两个注册表项。这里用占位符表示具体标识符，避免把这台电脑的删除操作当成通用命令。

```text
HKLM\SOFTWARE\Classes\CLSID\{VMware Bridge 通知对象的类标识符}
HKLM\SOFTWARE\Classes\TypeLib\{对应的类型库标识符}
```

在清理这两项之前，D 盘注册路径下的 DLL 就已经不存在了。它何时、因何消失，现有记录无法确定。请勿据此删除整个 VMware 目录、系统目录中的 DLL 或虚拟网卡。

随后再次卸载，并单独查询安装状态。

```powershell
netcfg -u vmware_bridge
netcfg -q vmware_bridge
```

第二次卸载成功。随后用 `-q` 查询组件是否安装，输出中的这几个字确认了预期结果。

```text
尚未安装
```

到这里，**VMware Bridge Protocol 已确认卸载成功**。我随后在排查对话中确认已重启。重启后的建议是先检查桥接协议，再按需启用 VMP 并复查。中间没有完整的命令回显，无法确定重新提交启用请求的时点和总重启次数。第 9 节给出了最终确认状态的两条实际查询。

## 7. 修复前后对比

| 观察项 | 清理已确认的注册项前 | 清理后 |
| --- | --- | --- |
| VMware Bridge 注册信息 | CLSID、TypeLib 均指向失效路径 | 已删除核实过的对应项 |
| `netcfg -u vmware_bridge` | `0x8007007e` | 卸载成功 |
| `netcfg -q vmware_bridge` | 已安装 | 卸载后及重启后均显示“尚未安装” |
| VMP 重启后的状态 | 在线操作成功，重启时配置失败并回滚 | **`State : Enabled`** |
| CBS 中的网络组件安装记录 | 原失败会话中有安装错误 | 未取得清理后的同类日志，无法逐项对照 |

## 8. 根因分析与证据

### 已确认的事实

桥接组件存在失效注册。清理前后，两次卸载使用相同的组件 ID，结果从报错变成成功。重启后，`netcfg` 确认桥接协议仍未安装，DISM 确认 `VirtualMachinePlatform` 已启用。本次启用目标已经达成。

### 有日志支持的推断

VMware 残留与 VMP 配置阶段的网络组件安装失败有较强关联。日志摘录把故障缩小到调用 NetCfg 通知对象的环节。检查发现一个通知对象指向失效的 DLL 路径，首次卸载它所属的桥接协议又返回了同一个模块缺失错误。三条线索指向同一类问题。

### 尚未证实的因果关系

清理后 VMP 已启用，这让上述解释更可信。但现有记录无法证明 Windows 在那次失败的 VMP 安装会话中尝试加载了 `vmnetbridge.dll`，并因加载失败而触发回滚。CLSID 与 TypeLib 注册项一起清理，也无法单独判断各自对结果的影响。

## 9. 重启后的验证方法与实测结果

最终验证时，我在管理员 PowerShell 中执行了两条只读查询。第一条检查桥接协议是否仍被识别为已安装，第二条读取当前系统中 VMP 的功能状态。

```powershell
netcfg -q vmware_bridge
DISM.exe /Online /English /Get-FeatureInfo /FeatureName:VirtualMachinePlatform
```

### 本次实际输出

`netcfg` 返回了卸载时相同的结果。

```text
“vmware_bridge” 尚未安装。
```

以下摘录 DISM 的关键输出，省略了含个人目录的终端提示符和无关字段。

```text
Deployment Image Servicing and Management tool
Version: 10.0.22621.2792

Image Version: 10.0.22631.6199

Feature Information:

Feature Name : VirtualMachinePlatform
Display Name : 虚拟机平台
Description : 为虚拟机启用平台支持
Restart Required : Possible
State : Enabled
```

**判断这次是否启用成功，关键看 `Feature Name` 和 `State`。** 前者确认查的是 `VirtualMachinePlatform`，后者明确显示 `Enabled`。`Restart Required : Possible` 表示更改该功能时可能需要重启，当前状态仍以 `State` 为准。

这两条查询确认了本次修复目标。它们没有测试具体虚拟机能否启动，也没有验证蓝屏是否还会复现。

### 如何判断其他机器上的结果

| 可能读到的状态 | 如何判断与继续 |
| --- | --- |
| `Enabled` | 功能已启用。本次重启后读到的就是这个状态。 |
| `Enable Pending` | 启用仍待完成。按系统提示完成重启，再查询状态。 |
| `Disabled` | 当前未启用。若清理后尚未重试，按第 3 节执行启用命令，重启后再查。 |

**要区分“清理桥接协议后重启”和“重新启用 VMP 后重启”。** 若尚未重试，单看 `Disabled` 无法判断清理是否有效。

如果重新启用后再次回滚，记下操作时间和错误码，按第 4 节对照新旧会话。重点看网络组件安装是否仍然失败，以及底层错误是否改变。完整日志和转储留在本机，对外只分享脱敏后的必要片段。

## 10. 经验总结

- 把“命令执行完成”和“重启后功能已启用”分开记录，才能看清故障发生在哪个阶段。
- 先根据 CBS 确认失败的操作，再去核对具体组件。单凭 `0x800f0922` 无法决定该清理哪个软件。
- 用各自的查询命令验收每一步。`netcfg -q` 回答桥接协议是否还在，DISM 回答 VMP 是否已启用。

## 11. 参考资料

- [微软支持 · 使用 DISM 和 SFC 修复系统文件](https://support.microsoft.com/zh-cn/windows/experience/backup-recovery/use-the-system-file-checker-tool-to-repair-missing-or-corrupted-system-files) · [Windows 11 版本与构建号](https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information)
- [Microsoft Learn · 使用 DISM 启用或禁用 Windows 功能](https://learn.microsoft.com/zh-cn/windows-hardware/manufacture/desktop/enable-or-disable-windows-features-using-dism?view=windows-11) · [VMP 启用命令](https://learn.microsoft.com/en-us/windows/wsl/install-manual#step-3---enable-virtual-machine-feature) · [功能状态取值](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/take-inventory-of-an-image-or-component-using-dism?view=windows-11)
- [Microsoft Learn · CBS.log 的位置和用途](https://learn.microsoft.com/en-us/windows/deployment/update/windows-update-logs) · [WinDbg 的 !analyze 命令](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/-analyze) · [蓝屏代码 0x1E](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-0x1e--kmode-exception-not-handled)
- [Microsoft Learn · Windows 常见错误及 0x80070003](https://learn.microsoft.com/en-us/troubleshoot/windows-client/installing-updates-features-roles/common-windows-update-errors) · [Microsoft Q&A · 0x800f0826 释义](https://learn.microsoft.com/en-us/answers/questions/2503947/windows-7-cant-install-sp1)（社区答复，仅参考错误码释义）
- [Microsoft Learn · 0x800f0922 的定义](https://learn.microsoft.com/en-us/troubleshoot/windows-server/installing-updates-features-roles/error-0x800f0922-mpio-feature-installation-fails#explanation-of-the-error-codes)（仅引用错误码释义）· [Win32 错误 126](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-) · [HRESULT_FROM_WIN32](https://learn.microsoft.com/en-us/windows/win32/api/winerror/nf-winerror-hresult_from_win32)
- [Microsoft Learn · 网络组件通知对象](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/notify-objects-for-network-components) · [通知对象的创建过程](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/creating-and-initializing-an-instance-of-a-notify-object) · [netcfg 参数](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netcfg)
- [Microsoft Learn · InprocServer32](https://learn.microsoft.com/en-us/windows/win32/com/inprocserver32) · [已注册的类型库路径](https://learn.microsoft.com/en-us/windows/win32/api/oleauto/nf-oleauto-querypathofregtypelib) · [HKCR 合并视图](https://learn.microsoft.com/en-us/windows/win32/sysinfo/merged-view-of-hkey-classes-root)
- [Microsoft Learn · 网卡绑定查询](https://learn.microsoft.com/en-us/powershell/module/netadapter/get-netadapterbinding?view=windowsserver2025-ps) · [reg query 参数](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-query)

**GitHub Topics 建议**　`windows-11` · `troubleshooting` · `virtualization` · `vmware` · `dism` · `windows-networking`
