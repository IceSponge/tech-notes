# Codex Desktop 在 Windows + FlClash 环境下反复重连的排查记录

- 日期：2026-11-29
- 状态：已解决（个人环境实测）
- 环境：Windows、Codex Desktop、FlClash、GPT-6.2 Sol（轻度）
- 软件具体版本：未记录

## 1. 故障现象

Codex 发送普通问答后长期没有输出，反复出现 `Reconnecting 5/5`，曾提示：

- `stream disconnected before completion`，伴随 `os error 10061`（连接被拒绝）
- `request timed out`（请求超时）

在一次测试中，简单的“你好”最终成功返回，但耗时约 1 分 54 秒，期间仍然多次重连。

## 2. 排查过程

### 检查本地代理端口

在 PowerShell 中运行：

```powershell
Test-NetConnection 127.0.0.1 -Port 7890
```

初次测试返回 `TcpTestSucceeded : False`。随后检查监听端口与代理进程：

```powershell
netstat -ano | findstr LISTENING
Get-Process | Where-Object ProcessName -Match 'clash|mihomo'
Get-NetTCPConnection -State Listen | Where-Object OwningProcess -in (Get-Process | Where-Object ProcessName -Match 'clash|mihomo').Id
```

后续检测发现 FlClash 相关进程已经运行，7890 端口也已经监听。再次测试返回 `TcpTestSucceeded : True`。

### 检查 Windows 系统代理与环境变量

```powershell
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' | Select-Object ProxyEnable, ProxyServer
Get-ChildItem Env: | Where-Object Name -Match 'PROXY'
```

初次系统代理检查显示 `ProxyEnable = 0`，保留的代理地址为 `127.0.0.1:7890`；当前 PowerShell 未显示代理环境变量。

开启 FlClash 系统代理后，再次检测显示 `ProxyEnable = 1`，代理地址仍为 `127.0.0.1:7890`。

### 检查 HTTPS 连接

```powershell
curl.exe -I --proxy http://127.0.0.1:7890 --max-time 20 https://chatgpt.com
```

返回了 `HTTP/1.1 200 Connection established` 和 `HTTP/1.1 200 OK`，说明此次 HTTPS 代理测试成功。不过，这不能证明 Codex 的流式连接也正常。

此时重启 Codex 再次测试，仍出现多次重连和超时。

## 3. 最终有效的解决方法

1. 保持 FlClash 运行，系统代理开启。
2. 按 `Win + R`，输入 `%USERPROFILE%\.codex`，打开配置目录。
3. 建议先备份 `config.toml`，再使用文本编辑器打开。
4. 在已有的 `[features]` 区块下加入：

```toml
respect_system_proxy = true
system_proxy_fallback = true
```

如果尚无该区块，则可尝试添加 `[features]` 标题及上述两行。不要重复创建同名区块或重复定义同一个参数。

5. 保存文件，彻底退出并重启 Codex。
6. 新建普通对话，发送简单问候进行验证。

完成配置修改后，本人的连接问题已解决。排查过程中未启用 TUN 模式，也未重装 Codex。

## 4. 结论与局限

本次故障可能与 Codex 对 Windows 系统代理或流式连接的处理有关，但未通过日志或源码验证根本原因，也没有分别测试两个配置项的效果。

这两项配置在其他版本中的支持情况未核实。上述方法是个人实测有效的处理过程，不是适用于所有版本和网络环境的通用修复。如果修改后出现错误，请恢复原配置。

7890 是本次实际使用的代理端口，其他用户应以自己软件中的端口为准。修复后的具体响应耗时没有记录。

## 5. 经验总结

- 本地代理端口可连接，不等于远端服务可访问。
- 普通 HTTPS 请求成功，不等于应用的所有流式连接都正常。
- 逐层验证网络连接，比盲目重装软件或提高模型推理强度更有针对性。
- 分享排查记录时，应区分已经验证的事实与尚未验证的原因。

相关项目：[OpenAI Codex](https://github.com/openai/codex)、[FlClash](https://github.com/chen08209/FlClash)。
