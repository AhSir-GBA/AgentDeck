# AgentDeck

配合 PilotDeck + Tailscale 使用的远程 Agent 控制台（Android / Windows）：集中查看节点、远程执行 Agent 任务，并在待确认或任务结束时提醒。

## 下载

本仓库仅保留最新版本，旧版本已归档至私有仓库 `AhSir-GBA/AgentDeck-Private` 的 Releases。

- Android v0.7.10：[AgentDeck-v0.7.10-release.apk](https://github.com/AhSir-GBA/AgentDeck/releases/download/android-v0.7.10/AgentDeck-v0.7.10-release.apk)（[Release](https://github.com/AhSir-GBA/AgentDeck/releases/tag/android-v0.7.10)）
- Windows v0.7.12：[AgentDeck-Setup-0.7.12-x64.exe](https://github.com/AhSir-GBA/AgentDeck/releases/download/windows-v0.7.12/AgentDeck-Setup-0.7.12-x64.exe) / [AgentDeck-Portable-0.7.12-x64.exe](https://github.com/AhSir-GBA/AgentDeck/releases/download/windows-v0.7.12/AgentDeck-Portable-0.7.12-x64.exe)（[Release](https://github.com/AhSir-GBA/AgentDeck/releases/tag/windows-v0.7.12)）
- 对应源码：[AgentDeck-v0.7.12-source.tar.gz](https://github.com/AhSir-GBA/AgentDeck/releases/download/windows-v0.7.12/AgentDeck-v0.7.12-source.tar.gz)
- 校验文件：各平台 Release 附 `SHA256SUMS.txt`

## 快速使用

1. 安装并登录 Tailscale，确认 PilotDeck 节点可达（如 `http://100.64.0.11:8080`）。
2. 打开 AgentDeck 添加节点（名称 + 地址），在页面中登录 PilotDeck。
3. 保持后台运行以接收待确认/审批与任务提醒；审批请在页面内核对后手动确认。

## 授权

- 个人非商业使用免费：最多 5 个节点，Windows 最多 4 列分屏。
- 商业/组织使用需购买商业授权：最多 100 个节点，Windows 最多 6 列分屏。
- 激活：打开「设置（Android：权限与设置）→ 授权」，复制「本机设备码」发给作者签发绑定到该设备的 `ADK1.` 密钥并激活。授权离线校验，密钥仅保存在本机，只对绑定的设备生效。

详见 [LICENSE](LICENSE) 与 [LICENSING.md](LICENSING.md)。商业授权咨询请通过 [Issues](https://github.com/AhSir-GBA/AgentDeck/issues) 联系。

## 构建

- Android：JDK 17 + Android SDK 35，`./gradlew assembleRelease`（签名密钥不在仓库内）。
- Windows：Node.js 22+，`cd desktop && npm ci && npm run dist`。

PilotDeck、Tailscale、Electron、Chromium、Android 等名称与商标归各自权利人所有。
