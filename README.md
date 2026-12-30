# AgentDeck

**专用于 PilotDeck 的远程 Agent 控制台（Android + Windows）**

> **仓库说明**：本公开仓库发布 AgentDeck 最新版本的安装包、对应版本源码包、功能与使用说明以及许可说明；完整源码与开发历史归档于私有仓库。

AgentDeck 面向这样的使用场景：PilotDeck 运行在通过 Tailscale 组网的私有节点上，你需要在手机或 Windows 电脑上集中查看这些节点、远程继续/执行 Agent 任务，并在 Agent 等待确认、审批或任务结束时及时收到提醒。

它不是通用浏览器或远程桌面工具，也不是 VPN 客户端。AgentDeck 只负责把你指定的 PilotDeck 网页节点装进一个适合长期挂着、随时切换的客户端里，并针对 PilotDeck 的待确认/审批交互提供后台提醒。

> **核心用途**：**PilotDeck + Tailscale VPN 组网 + 手机远程执行任务 / 审批 Agent 请求**。详细流程见[典型使用流程](#典型使用流程pilotdeck--tailscale)。

## 下载

发布页按平台分为两个独立 Release 系列：

- Android 最新版：**[Android v0.7.9 Release](https://github.com/AhSir-GBA/AgentDeck/releases/tag/android-v0.7.9)**
- Windows 最新版：**[Windows v0.7.11 Release](https://github.com/AhSir-GBA/AgentDeck/releases/tag/windows-v0.7.11)**

| 平台 | 构建版本 | 资产文件 | 说明 |
| --- | --- | --- | --- |
| Android 8.0+ | v0.7.9 | [AgentDeck-v0.7.9-release.apk](https://github.com/AhSir-GBA/AgentDeck/releases/download/android-v0.7.9/AgentDeck-v0.7.9-release.apk) | 手机/平板客户端，release 构建（versionCode 32） |
| Windows 10/11 x64 | v0.7.11 | [AgentDeck-Setup-0.7.11-x64.exe](https://github.com/AhSir-GBA/AgentDeck/releases/download/windows-v0.7.11/AgentDeck-Setup-0.7.11-x64.exe) | NSIS 安装版，支持快捷方式与卸载 |
| Windows x64 | v0.7.11 | [AgentDeck-Portable-0.7.11-x64.exe](https://github.com/AhSir-GBA/AgentDeck/releases/download/windows-v0.7.11/AgentDeck-Portable-0.7.11-x64.exe) | 免安装便携版 |
| 对应源码 | v0.7.11 | [AgentDeck-v0.7.11-source.tar.gz](https://github.com/AhSir-GBA/AgentDeck/releases/download/windows-v0.7.11/AgentDeck-v0.7.11-source.tar.gz) | 含 Android + 桌面端源码 |
| 校验和 | 各自 Release | [Android SHA256SUMS.txt](https://github.com/AhSir-GBA/AgentDeck/releases/download/android-v0.7.9/SHA256SUMS.txt) / [Windows SHA256SUMS.txt](https://github.com/AhSir-GBA/AgentDeck/releases/download/windows-v0.7.11/SHA256SUMS.txt) | 对应 Release 资产的 SHA-256 |

**版本号说明**：Android 与 Windows 桌面端各自维护独立版本号，并分别发布 Release：Android 使用标签 `android-v<版本>`（当前 `android-v0.7.9`），Windows 使用标签 `windows-v<版本>`（当前 `windows-v0.7.11`）。两个平台的版本号可能不同，任一平台更新时只发布该平台的新 Release，不再合并到统一版本号。历史统一 Release 已拆分迁移至对应平台系列。

> 对应源码包随各平台 Release 提供；完整开发历史归档于私有仓库。

> **节点限制说明**：公开仓仅提供已启用个人免费 / 商业授权限制的版本——个人免费版最多 5 个节点（Windows 桌面端 4 列分屏），商业授权版最多 100 个节点（Windows 桌面端 6 列分屏）。早期无限制版本（Android v0.7.7、Windows v0.7.9、v0.7.10）已移至私有仓库归档，公开仓不再提供下载。

> **许可变更**：自 v0.7.11 起，许可证调整为**个人非商业使用免费、商业/组织使用需购买商业授权**，详见 [LICENSING.md](LICENSING.md) 与 [LICENSE](LICENSE)。此前以 GPL-3.0-only 发布的 v0.7.9、v0.7.10 副本仍按 GPL-3.0 适用于其已获得的副本（全文见 [LICENSE-GPL-3.0](LICENSE-GPL-3.0)）。

## 典型使用流程（PilotDeck + Tailscale）

### 1. 准备 Tailscale 私有网络

1. 在运行 PilotDeck 的每台机器上安装并登录 Tailscale，加入同一个 tailnet。
2. 确认每台 PilotDeck 节点在 tailnet 内可达，例如 `http://100.64.0.11:8080`、`http://100.64.0.12:8080`，或使用 MagicDNS 域名。
3. 建议先在同一 tailnet 的另一台设备上用浏览器打开节点地址，确认网络和端口正常。PilotDeck 不需要暴露到公网。

### 2. 准备手机 / 电脑

- **Android**：安装 AgentDeck APK 与 Tailscale，登录同一个 Tailscale 账号并连接。若手机同时开着其他 VPN，请先关闭其他 VPN——其他 VPN 会占用系统 VPN 通道，导致 `100.x` 或 `*.ts.net` 内网地址不可达。
- **Windows**：安装 AgentDeck（Setup 或 Portable）并登录 Tailscale，确保 Tailscale 处于已连接状态。

### 3. 在 AgentDeck 里添加节点

1. 打开 AgentDeck，进入节点管理/节点面板，点击“添加节点”。
2. 填写一个容易辨认的名称（如“主力机”“编译机”）和 PilotDeck 节点地址。
   - Android 示例：`http://100.64.0.11:8080`；省略协议时默认按 `http://` 处理。
   - Windows 添加框默认预填 `https://`，按你的 PilotDeck 实际协议填写；如果是 HTTP，改成 `http://` 或直接粘贴完整地址。
   - 若 PilotDeck 已配置 HTTPS，优先使用 `https://`。
3. 保存后打开该节点，在网页里像平时一样登录 PilotDeck。

### 4. 远程执行任务

- 在节点的 PilotDeck 页面中查看任务列表、进入会话、发送指令或继续执行任务。
- Android 支持多节点切换：顶部节点卡片切换、单指横滑（页面需要横向手势时让给页面）以及双指横滑强制切换节点；已开启（常驻）的节点切换回来时不会重新加载页面，登录态和页面临时状态都保留。
- Windows 支持多标签和分屏列布局：可以同时查看多个节点，最多并排显示 6 列，拖动列间分隔条调整宽度，双击分隔条恢复平分。

### 5. 接收提醒并审批 Agent 请求

1. 保持 Tailscale 在线。
2. Android 端授予通知权限、关闭电池优化限制，并按需完成厂商自启动设置；App 退到后台或锁屏后会自动开启前台服务，在通知栏保留“后台监控中”的常驻通知，持续探测待确认任务。**从最近任务里划掉 AgentDeck 会停止后台监控。**
3. Windows 端默认关闭窗口时缩小到系统托盘，程序继续在后台运行并检测提醒；右键托盘图标选择“退出”才会真正退出。
4. 当 PilotDeck 页面出现“待确认 / 待审批 / 是否继续 / Allow …”等请求时，AgentDeck 会触发通知（Android 同时有应用内横幅/提示音；Windows 有系统通知与提示音），并在对应标签/节点上标记“待确认”。
5. **点击通知会跳转到对应节点的页面。请先在页面里核对请求内容，再在 PilotDeck 页面中点击批准、拒绝或继续按钮。** AgentDeck 不会自动替你批准任何请求。
6. PilotDeck 的 `session-notification` 任务完成/出错事件也会被转发为通知，方便在不盯着页面的情况下知道任务进展。

### 6. 后台提醒排查（Android）

- 进入“权限与设置”，逐项确认：通知权限、忽略电池优化、自启动/关联启动（华为、荣耀、鸿蒙机型需改为“手动管理”并打开三项开关）、Tailscale 已连接。
- 设置页提供“发送测试通知”“模拟审批探测（完整链路）”“应用内横幅”测试，以及后台探测诊断日志。后台常驻通知上的“最近扫描 HH:mm:ss”应大约每 3 秒更新；停住不动通常表示进程或后台服务被系统冻结。

## 功能概览

### Android 客户端

- 一个节点对应一个常驻 WebView 会话；Activity 重建或切换节点时不丢失页面状态、登录态和临时输入。
- 多节点管理：启用/关闭节点、顶部下拉切换、单指/双指横滑切换；可按设备内存自动调整常驻会话数量。
- 后台审批探测：DOM 扫描 + 注入式网络钩子（WebSocket / EventSource / 流式 fetch）+ 后台定时器/rAF 泵，尽量避免页面切后台后审批卡片不渲染导致漏报。
- 提醒去重与已完成/出错任务通知；点击通知直达对应节点并确认已读。
- 文件选择、WebView 下载（交给系统 DownloadManager，按 `Content-Disposition` / URL 推导文件名）。
- 节点配置导入/导出、权限与设置中心、后台诊断、Tailscale 状态识别、应用内自检。

### Windows 桌面端

- 多标签页 + 2/4/6 列自适应分屏（最多 6 列），支持调整页面列表、拖动重排标签、拖动列宽、恢复平分。
- 每个分屏窗口显示节点标题栏；点击上方标签切换当前节点时，对应窗口会以主题色边框、标题栏高亮和“当前”标记明确标出。
- 关闭窗口最小化到托盘；托盘可快速打开全部已开启节点。
- 待确认提醒、任务完成/出错提醒、下载完成/失败提醒；支持系统通知、提示音、应用内提醒条与测试提醒。
- 节点管理、节点启用/关闭、导入/导出节点配置（JSON，不包含网页登录态）。
- 所有弹窗只能通过弹窗内的按钮关闭，点击遮罩或按 `Esc` 不会误关，避免填写内容丢失。
- 快捷键：`Ctrl+T` 节点管理、`Ctrl+W` 关闭当前标签、`Ctrl+Tab` 切换标签、`Ctrl+1…9` 定位标签、`F5` / `Ctrl+R` 刷新当前页面。

## 安全与隐私

- **网络边界**：AgentDeck 不提供云中转、账号系统或遥测服务。除你添加的 PilotDeck 节点页面外，客户端不会把节点内容发送到第三方。
- **本地数据**：节点地址、开关状态、窗口布局与网页登录态保存在本机；登录态由 WebView/Electron 会话保存，不会随配置导出。
- **Tailscale 建议**：使用 tailnet ACL 限制哪些设备可以访问 PilotDeck 节点；不要把 PilotDeck 管理页面直接暴露到公网。
- **审批安全**：审批提醒基于页面文案与网络事件做启发式探测，可能因页面改版或网络延迟出现漏报/延迟。它只是提醒工具，不能替代你在 PilotDeck 页面上核对命令、范围和风险后手动确认。
- **HTTPS**：Android 为兼容内网 `http://100.x.x.x` 节点允许明文流量；如果条件允许，请为 PilotDeck 配置 HTTPS 并优先使用 `https://` 地址。
- **Windows 安装包**：安装包未使用商业代码签名证书，Windows SmartScreen 可能提示“未知发布者”。请核对 `SHA256SUMS.txt` 中的哈希后再运行。

## 源码说明

本公开仓库仅发布文档、安装包与对应版本源码包；完整源码、构建脚本和开发历史归档于私有仓库。当前版本源码对应信息：

- Android：`versionName = "0.7.9"`、`versionCode = 32`（`app/build.gradle.kts`）。
- Windows 桌面端：`0.7.11`（`desktop/package.json`）。

如需商业授权或源码相关咨询，请通过本仓库 [Issues](https://github.com/AhSir-GBA/AgentDeck/issues) 联系作者。

## 版本与发布

- Release 按平台分为两个独立系列：Android 使用标签 `android-v<版本>`，当前最新为 `android-v0.7.9`；Windows 桌面端使用标签 `windows-v<版本>`，当前最新为 `windows-v0.7.11`。更新记录见 [CHANGELOG.md](CHANGELOG.md)。
- **公开仓库**（本仓库 [AhSir-GBA/AgentDeck](https://github.com/AhSir-GBA/AgentDeck)）发布各平台最新版本的安装包、对应源码包、功能与使用说明及许可说明，并通过对应平台 Release 提供 `SHA256SUMS.txt` 校验文件；公开仓仅保留已启用节点限制的版本（Android `android-v0.7.8`、`android-v0.7.9`，Windows `windows-v0.7.11`）。早期无限使用版本（Android `android-v0.7.7`、Windows `windows-v0.7.9`、`windows-v0.7.10`）及其 GPL-3.0 历史资产已移至私有仓库归档，公开仓不再提供下载。
- **私有仓库**（`AhSir-GBA/AgentDeck-Private`）保存完整源码、构建脚本、全部开发进度与源码包。

## 授权（个人免费 / 商业授权）

- **个人免费版**（默认，无需密钥）：个人非商业使用免费，最多 5 个节点；Windows 桌面版最多 4 列分屏。
- **商业授权版**（购买并激活授权密钥后解锁）：最多 100 个节点、Windows 桌面版最多 6 列分屏，并允许企业/团队等商业或组织使用。
- 激活方式：打开「设置（Android 为 权限与设置）→ 授权」，粘贴以 `ADK1.` 开头的商业授权密钥并点「激活授权」。授权离线校验，密钥只保存在本机。
- 完整的免费/商用功能边界、商业使用定义与授权说明见 [LICENSING.md](LICENSING.md)。

## 许可证

Copyright (c) 2026 AgentDeck. All rights reserved except as expressly granted.

自 **v0.7.11**（Windows 桌面端 0.7.11 / Android 0.7.8）起，本项目采用 **个人非商业使用免费、商业/组织使用需购买商业授权** 的许可协议，全文见 [LICENSE](LICENSE)。

此前以 GPL-3.0-only 发布的 v0.7.9、v0.7.10 副本仍按 GPL-3.0 适用于其已获得的副本（全文见 [LICENSE-GPL-3.0](LICENSE-GPL-3.0)）。本协议不撤销、不改变已取得副本所适用的 GPL 权利。

商业授权购买与咨询：请通过本仓库 [Issues](https://github.com/AhSir-GBA/AgentDeck/issues) 或作者公布的联系方式联系。

PilotDeck、Tailscale、Electron、Chromium、Android 等名称与商标归各自权利人所有。AgentDeck 是独立的配套工具，与上述项目的官方无隶属关系。
