# 更新记录

公开 Release 使用统一版本号；Android 与 Windows 桌面端在同一个 Release 中保留各自的实际构建版本号。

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
