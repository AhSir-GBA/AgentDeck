# 更新记录

Release 按平台分为两个独立系列，各自使用本平台的版本号，互不混用：
- **Android**：标签 `android-v<版本>`，Release 标题 `Android v<版本>`，仅包含 APK 与 `SHA256SUMS.txt`。
- **Windows 桌面端**：标签 `windows-v<版本>`，Release 标题 `Windows v<版本>`，包含 Setup / Portable、对应源码包与 `SHA256SUMS.txt`。

此前统一版本 `v0.7.9`~`v0.7.11` 的资产已按平台拆分。公开仓仅保留已启用个人免费 / 商业授权限制的版本（Android `android-v0.7.8`、`android-v0.7.9`，Windows `windows-v0.7.11`）；早期无限节点/分屏版本（Android `android-v0.7.7`、Windows `windows-v0.7.9`、`windows-v0.7.10`）及其 GPL-3.0 源码包已移至私有仓库 `AhSir-GBA/AgentDeck-Private` 归档，不在公开仓发布。

## Android v0.7.9 — 2026-12-30

**Android 0.7.9（versionCode 32）**

- **修复设置页滑动不顺畅、按钮/开关需要点几下才生效**：移除设置页根 `Surface` 在 `PointerEventPass.Final` 阶段无条件 `consume()` 触摸事件的逻辑（该逻辑会让 Compose 点击/拖拽检测器把手势判定为被拦截而取消）；改为只监听不消费的全屏触摸占位，继续防止触摸穿透到底层 WebView。
- **触控目标优化**：设置卡片操作按钮与缓存上限选项高度从 36dp 调整为 40dp，降低误触和点不中概率。
- 版本号 `versionCode 32 / versionName 0.7.9`。
- **Release**：独立 Android Release `android-v0.7.9`（`AgentDeck-v0.7.9-release.apk` + `SHA256SUMS.txt`），与 Windows 桌面端 Release 分开管理。

## v0.7.11 — 2026-12-29

**Android 0.7.8（versionCode 31） · Windows 桌面端 0.7.11**

- **许可调整**：自本版本起改为**个人非商业使用免费、商业/组织使用需购买商业授权**；协议见 `LICENSE`，功能边界分析见 `LICENSING.md`。此前以 GPL-3.0-only 发布的 v0.7.9 / v0.7.10 副本继续适用 GPL-3.0（`LICENSE-GPL-3.0`）。
- **发布仓库**：公开仓库 `AhSir-GBA/AgentDeck` 继续作为最新版本的发布页，发布安装包、对应版本源码包、功能与使用说明及许可说明；完整源码与开发历史归档在私有仓库 `AhSir-GBA/AgentDeck-Private`。
- **个人免费版 / 商业授权版**：
  - 个人免费版（默认，无需密钥）：最多 5 个节点，Windows 桌面版最多 4 列分屏。
  - 商业授权版（激活商业授权密钥后）：最多 100 个节点，Windows 桌面版解锁 6 列分屏，并允许商业/组织使用。
  - 新增离线授权校验（不联网）；无效、过期或移除授权自动回退个人免费版。
  - 新增「设置 → 授权」（Android 为「权限与设置 → 授权」）区块：显示当前授权状态/持有人/到期信息，支持粘贴授权密钥激活、移除授权。
  - 新增节点、批量添加、导入配置均受节点上限约束（超出时给出提示）；已有超出上限的旧配置保留不丢数据，但不能再继续新增；无商业授权时 6 列分屏按钮显示为锁定并提示需要商业授权。
  - 桌面端节点管理显示当前授权版本与节点上限；关于信息更新为 Desktop 0.7.11 / 基于 Android 0.7.8。
- **Android 0.7.8**：新增授权校验、节点上限拦截、授权激活/移除 UI；版本号 versionCode 31 / versionName 0.7.8。
- **Release 资产**：Android v0.7.8 APK、Windows 桌面端 v0.7.11 安装版/便携版与 `SHA256SUMS.txt`（原发布于统一版本 v0.7.11 Release；现已拆分迁移为 `android-v0.7.8` 与 `windows-v0.7.11`，对应源码包随 `windows-v0.7.11` Release 提供）。

## v0.7.10 — 2026-12-28

- 公开 Release 资产：Android v0.7.7 APK、Windows 桌面端 v0.7.10 安装版/便携版、对应源码包与 SHA-256 校验文件。
- Windows 桌面端 v0.7.10：每个分屏窗口增加节点标题栏；点击上方标签切换当前节点时，对应窗口通过主题色高亮边框、标题栏高亮和“当前”标记明确标识；点击分屏标题栏也可切换当前节点。

## v0.7.9 — 2026-12-28

首个统一公开版本（对应源码标签 `v0.7.9`）。

- 公开 Release 资产：Android v0.7.7 APK、Windows 桌面端 v0.7.9 安装版/便携版、对应源码包与 SHA-256 校验文件。
- Windows 桌面端 v0.7.9：所有弹窗只能通过弹窗内按钮关闭，点击遮罩和按 `Esc` 不再关闭弹窗，避免节点管理、选择页面、删除确认、设置等操作被误关或丢失输入。
- Android v0.7.7：接入 PilotDeck `session-notification`，任务完成/出错时发送系统通知，并避免与待确认提醒重复响铃。

## v0.7.8 — 2026-12-28

- Windows 桌面端 v0.7.8：添加/编辑节点弹窗不再因点击外部而丢失已填写内容；地址栏默认预填 `https://` 并优化前缀输入；修复主窗口标题栏拖动与双击最大化/最小化。

## 桌面端 v0.7.7 — 2026-12-27

- 首个 Electron 桌面端版本：多标签、2/4/6 列分屏布局、托盘常驻、待确认与任务事件提醒、节点配置导入/导出、NSIS 安装版与 Portable 便携版打包。

## Android v0.7.7 — 2026-12-27

- 接入 PilotDeck `session-notification`，任务完成/出错时发送系统通知。

## Android v0.7.6 — 2026-12-27

- WebView 下载文件名优先从 `Content-Disposition` / URL 路径参数推导。

## Android v0.7.5 — 2026-12-27

- WebView 下载交由系统 `DownloadManager` 处理。

## Android v0.7.4 — 2026-12-27

- 对齐 PilotDeck 审批事件与页面文案；清理已取消的待确认状态；改进通知文案可读性。

## Android v0.7.3 — 2026-12-27

- 原生侧驱动后台定时器与 `requestAnimationFrame` 泵，保持页面进度与待确认扫描在后台继续运行。

## Android v0.7.2 — 2026-12-25

- 修复后台监控与审批提醒去重；优化会话回收冷却与服务生命周期。
