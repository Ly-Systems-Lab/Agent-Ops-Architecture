# 实拍展示

7 张真机截图（**03 为定时主动推送的真实行情与天气数据**，不是模拟）。**点击缩略图查看原图**；05–07 为 2026-12-23 新增。截图中的 Windows 用户名已脱敏为 `<user>`（02 / 05 / 07），07 的飞书账号 ID 亦已脱敏；头像保留。

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="01-multi-device-control.webp"><img src="thumbs/01-multi-device-control.webp" width="240" alt="01 手机一句话，三台端侧设备依次响应"></a><br>
<b>01｜手机一句话，三台端侧设备依次响应</b>
</td>
<td align="center" valign="top" width="33%">
<a href="02-windows-local-work.webp"><img src="thumbs/02-windows-local-work.webp" width="240" alt="02 手机发指令 → Windows 本地干活"></a><br>
<b>02｜手机发指令 → Windows 本地干活</b>
</td>
<td align="center" valign="top" width="33%">
<a href="03-alerts.webp"><img src="thumbs/03-alerts.webp" width="240" alt="03 定时主动推送：实时行情与天气"></a><br>
<b>03｜定时主动推送：实时行情与天气</b>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="04-group-members.webp"><img src="thumbs/04-group-members.webp" width="240" alt="04 一个群里的成员"></a><br>
<b>04｜一个群里的成员</b>
</td>
<td align="center" valign="top" width="33%">
<a href="05-contract-ssh-restore.webp"><img src="thumbs/05-contract-ssh-restore.webp" width="240" alt="05 合同模式跨设备救回 SSH"></a><br>
<b>05｜合同模式跨设备救回 SSH</b>
</td>
<td align="center" valign="top" width="33%">
<a href="06-collab-natural-language.webp"><img src="thumbs/06-collab-natural-language.webp" width="240" alt="06 一句话触发跨设备协同"></a><br>
<b>06｜一句话触发跨设备协同</b>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="07-command-showcase.webp"><img src="thumbs/07-command-showcase.webp" width="240" alt="07 常用指令一览"></a><br>
<b>07｜常用指令一览</b>
</td>
<td></td>
<td></td>
</tr>
</table>

<details>
<summary><b>展开：逐张说明与实测细节</b></summary>

<br>

### 01 ｜ 手机上一句话，三台端侧设备依次响应

一条自然语言指令 → C3 小电视切模式 → P4 播放音乐 → 具身智能小车转一圈，
每一步都等到回执才继续，全程无超时、无重叠、无重跑。

### 02 ｜ 手机发指令 → Windows 本地干活

`@CC` 下达任务，结果落在本地磁盘；过程中三个工具调用各自先过「允许 / 拒绝」，
Agent 还自己发现并修复了审批 hook 的一个编码 Bug；
中途 `@DeepSeek` 解释了其中一个术语 —— 干活的和答疑的分开，各自只做自己的事。

### 03 ｜ 树莓派定时主动推送：订阅的实时行情与天气

树莓派（本地服务器端）按订阅定时把实时信息主动推到群里：股票现价（中国石油 601857）与杭州天气，均为**真实数据**。
不需要 Agent 开口 —— 这是底座自己的节律（monitor → 总线 → notify）。

### 04 ｜ 一个群里的成员：端侧设备、多个 Agent、真人成员

群成员**可自定义**：端侧设备（能联网 + 可编程即可接入）、多个 Agent（含不同设备）、真人成员，同在一个群里。

### 05 ｜ 合同模式跨设备救回 SSH

在手机上用 `/task` 让 Pi 侧的 Claude Code 恢复树莓派的 SSH 服务：先起草并确认判据，
冻结后把任务委托给 `pi/claude`；远端判据由对端桥在 Pi 本机求值（22 端口监听 + `/run/sshd.pid`），
结果回传并生成判据回执。最后 `systemctl is-active ssh` → `active`，`systemctl is-enabled ssh` → `enabled`。
SSH 不可用时仍可经 AO 委托对端 Agent 救回，这就是「与 SSH 互补，而不是替代」。

### 06 ｜ 一句话触发跨设备协同：Pi/OpenCode 写文件

普通会话里的一句话 → 协同草案 + 在线端点选择卡（`pi/claude` / `pi/opencode`）→
选择 `pi/opencode`（仅本次授权）→ 对端执行并在 Pi 的 `~/LSWJ` 写入 `hello world01`，结果回传主端。

### 07 ｜ 常用指令一览：工作区、`/devices`、`/mode`、`/platform`

一句话询问当前工作区 → `/devices` 列出 `pi/claude`、`pi/opencode` 在线与各自能力位 →
`/mode` 查看审批档位（`ask` / `auto` / `readonly`）→ `/platform` 查看当前平台与热切换提示。
（截图中的 Windows 用户名与平台账号 ID 已脱敏。）

</details>
