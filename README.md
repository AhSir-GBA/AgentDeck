# AgentDeck（已归档）

> **归档说明（2026-12-29）**：本仓库已归档并转为私有，不再公开发布。原有 Release 资产（安装包、源码包、校验文件）已完整迁移至私有归档仓库 `AhSir-GBA/AgentDeck-Private` 的 Releases 中。
>
> 自 **v0.7.11** 起，AgentDeck 的许可调整为 **个人非商业使用免费、商业使用需购买授权**，详见私有仓库中的 `LICENSE`。已按 GPL-3.0 发布的 v0.7.9 / v0.7.10 副本仍按 GPL-3.0 适用于其已获得的副本。

**专用于 PilotDeck 的远程 Agent 控制台（Android + Windows）**

AgentDeck 面向这样的使用场景：PilotDeck 运行在通过 Tailscale 组网的私有节点上，你需要在手机或 Windows 电脑上集中查看这些节点、远程继续/执行 Agent 任务，并在 Agent 等待确认、审批或任务结束时及时收到提醒。

它不是通用浏览器或远程桌面工具，也不是 VPN 客户端。AgentDeck 只负责把你指定的 PilotDeck 网页节点装进一个适合长期挂着、随时切换的客户端里，并针对 PilotDeck 的待确认/审批交互提供后台提醒。

> **核心用途**：**PilotDeck + Tailscale VPN 组网 + 手机远程执行任务 / 审批 Agent 请求**。详细流程见[典型使用流程](#典型使用流程pilotdeck--tailscale)。

## 下载

当前最新版本：**[v0.7.10 Release](https://github.com/AhSir-GBA/AgentDeck/releases/latest)**

| 平台 | 构建版本 | 资产文件 | 说明 |
| --- | --- | --- | --- |
| Android 8.0+ | v0.7.7 | [AgentDeck-v0.7.7-release.apk](https://github.com/AhSir-GBA/AgentDeck/releases/download/v0.7.10/AgentDeck-v0.7.7-release.apk) | 手机/平板客户端，release 构建 |
| Windows 10/11 x64 | v0.7.10 | [AgentDeck-Setup-0.7.10-x64.exe](https://github.com/AhSir-GBA/AgentDeck/releases/download/v0.7.10/AgentDeck-Setup-0.7.10-x64.exe) | NSIS 安装版，支持快捷方式与卸载 |
| Windows x64 | v0.7.10 | [AgentDeck-Portable-0.7.10-x64.exe](https://github.com/AhSir-GBA/AgentDeck/releases/download/v0.7.10/AgentDeck-Portable-0.7.10-x64.exe) | 免安装便携版 |
| 对应源码 | v0.7.10 | [AgentDeck-v0.7.10-source.tar.gz](https://github.com/AhSir-GBA/AgentDeck/releases/download/v0.7.10/AgentDeck-v0.7.10-source.tar.gz) | GPL-3.0 要求的对应源码包（含 Android + 桌面端源码） |
| 校验和 | v0.7.10 | [SHA256SUMS.txt](https://github.com/AhSir-GBA/AgentDeck/releases/download/v0.7.10/SHA256SUMS.txt) | 上述资产的 SHA-256 |

**版本号说明**：公开 Release 使用统一版本号，同一个 Release 中放入当前最新的 Android 与 Windows 构建。Android 当前最新构建为 v0.7.7，Windows 桌面端当前最新构建为 v0.7.10；后续任一平台有新版本时，会以新的统一版本号发布新的 Release，并更新对应资产与源码包。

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

## 从源码构建

源码包与仓库使用同一份代码。`v0.7.10` 源码包中：

- Android 源码位于 `app/`，版本号 `versionName = "0.7.7"`、`versionCode = 30`（`app/build.gradle.kts`）。
- Windows 桌面端源码位于 `desktop/`，版本号 `0.7.10`（`desktop/package.json`）。

### Android

环境要求：JDK 17、Android SDK 35、Gradle Wrapper（仓库自带）。

```bash
# 签名密码通过环境变量提供；也可以在本机 signing/keystore.properties 中配置（不会被提交）
export AGENTDECK_STORE_PASSWORD='...'
export AGENTDECK_KEY_PASSWORD='...'
./gradlew assembleRelease
```

release 密钥库与密码不随源码包分发；自行构建时请使用自己的签名密钥。构建产物位于 `app/build/outputs/apk/release/`。

### Windows 桌面端

环境要求：Windows x64、Node.js 22+。

```powershell
cd desktop
npm ci
npm test
npm run dist
npm run test:packaged
```

构建产物位于 `desktop/release/`（NSIS 安装版与 Portable 便携版）。Electron 相关许可文件（`LICENSE.electron.txt`、`LICENSES.chromium.html`）随桌面端安装目录一并分发。

## 版本与发布

- 本项目以 `v0.7.9` 作为第一个统一公开版本，当前最新版本为 `v0.7.10`；更新记录见 [CHANGELOG.md](CHANGELOG.md)。
- **公开仓库**（[AhSir-GBA/AgentDeck](https://github.com/AhSir-GBA/AgentDeck)）只放置发布说明、许可证与 Release 资产；每个 Release 同时附对应版本的源码压缩包，确保二进制接收者可以取得对应源码。
- **私有仓库**保存完整源码、构建脚本与全部开发进度；开发分支/历史不对外公开，但已发布版本的对应源码会随每个公开 Release 提供。

## 许可证

Copyright (C) 2026 AgentDeck contributors

本项目采用 **GNU General Public License v3.0 only（GPL-3.0-only）** 授权。你可以依据自由软件基金会发布的 GNU 通用公共许可证第 3 版（仅限第 3 版）条款重新分发和/或修改本程序。

全文见 [LICENSE](LICENSE)。每个公开 Release 的 `AgentDeck-v<版本>-source.tar.gz` 为对应二进制构建的完整源码包；如源码包缺失或无法下载，请通过公开仓库的 Issues 联系维护者。

PilotDeck、Tailscale、Electron、Chromium、Android 等名称与商标归各自权利人所有。AgentDeck 是独立的配套工具，与上述项目的官方无隶属关系。
