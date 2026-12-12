# WorkBuddy · 飞牛 fnOS 原生版（x86_64 / arm64）

把腾讯 WorkBuddy 的 Linux 运行时适配成飞牛 fnOS 的**原生 Web 应用**（非 Docker、非桌面串流）：
服务端跑在 NAS 上，浏览器 / 飞牛桌面里直接用完整工作台——Agent 对话、文件与终端操作、办公文档、专家技能、MCP / Skills，关掉浏览器后任务仍在 NAS 上继续。

- **开发者**：腾讯科技（深圳）有限公司（WorkBuddy，专有软件）
- **飞牛移植 / 打包 / 发布**：[Kasbuky-sudo](https://github.com/Kasbuky-sudo)
- **同时支持 x86_64 与 arm64**，两个独立安装包；原生模块按架构提供 linux-x64 / linux-arm64
- **自带官方 Node.js v22.22.2**，不再依赖应用中心的 `nodejs_v22`，安装即用
- 端口 **28471**，桌面图标页内（iframe）打开；统一网关前缀 `/app/icu.anlanas.workbuddy`，局域网备用直连 `http://<NAS IP>:28471/<令牌>`
- 登录态与工作区保存在 NAS 上，升级 / 重装后保留
- 安装向导设置**访问令牌**（完整路径 `/app/icu.anlanas.workbuddy/<令牌>`），桌面入口自动携带，局域网内其他设备没有令牌无法使用

## 功能

- Agent 对话与任务执行：文件读写、终端命令、Web 搜索 / 抓取、任务与计划模式、子 Agent
- 办公与内容场景：Word / Excel / PPT / PDF 处理、深度研究、专家技能与内置专家
- 扩展体系：MCP、Skills、插件、自定义 Agent、知识库
- 服务端权威：关掉浏览器，长任务继续在 NAS 上跑
- 访问令牌鉴权：入口路径携带令牌，并通过 cookie 保护静态资源与 WebSocket

## 安装与依赖

1. 从 [Releases](https://github.com/Kasbuky-sudo/FnDepot/releases/tag/WorkBuddy-v5.11.8) 按设备架构下载 `workbuddy-5.11.8-x86.fpk`（x86_64）或 `workbuddy-5.11.8-arm64.fpk`（arm64）；
2. 应用中心 → 手动安装 → 选择 fpk（本版自带 Node.js 22，无需先装 nodejs_v22）；
3. 安装向导填写「完整访问路径」`/app/icu.anlanas.workbuddy/<令牌>`（末尾令牌 8-64 位字母、数字、下划线或中划线）；
4. 安装完成后从桌面图标打开；局域网备用直连 `http://<NAS IP>:28471/<令牌>`。

> 支持 x86_64 与 arm64 设备；请按设备架构选择对应 fpk，不能混装。
>
> **从 5.6.2.x 升级**：本版包名改为 `icu.anlanas.workbuddy`，数据目录随包名变化，旧版的登录态 / 会话 / 工作区不会自动迁移，需重新登录；请先卸载旧包再安装本版（旧版卸载时的「保留数据」只对同包名重装有效）。
>
> 想让 FnDepot 显示「可更新」并接收后续版本提示，请通过 FnDepot 安装或覆盖安装本应用；直接手动安装的 fpk 会被 FnDepot 视为「本地应用」，按 FnDepot 的规则不提供更新入口。
>
> 卸载时请选择「保留数据」（默认选项），登录态、MCP / 技能配置和会话会保留在应用数据目录，重新安装后可直接恢复。

## 访问令牌

- 安装向导填写完整路径 `/app/icu.anlanas.workbuddy/<令牌>`，会自动写进入口路径，平时无需手动输入。
- 想更换：应用中心 → 已安装 → WorkBuddy → 应用设置 → 重新保存「完整访问路径」（建议沿用原令牌；若更换令牌需重启应用）。
- 令牌只保护入口与 WebSocket；请勿把带令牌的完整链接发给不可信的人。

## 登录

- 首次打开点「登录」后，浏览器会尝试打开 WorkBuddy 登录页；如果被拦截，页面顶部会出现「打开登录页」提示条，也可以点「复制登录链接」手动打开。
- 登录采用浏览器登录 + NAS 端轮询 token 的方式，登录页可以在手机 / 电脑上打开；**NAS 本身需要能访问 `www.workbuddy.cn`**，否则会一直停留在「登录中...」直到超时。
- 局域网 HTTP 入口已内置 `crypto.randomUUID` 兼容，点击登录不会再因为非 HTTPS 环境而无反应。

## 工作区与数据

- 默认工作区：安装时创建共享目录 `workbuddy/workspace`（文件管理器可见）。
- 要操作已有目录，在应用设置的「访问权限」里授权目录，然后重启应用。
- 登录态、配置、会话数据保存在应用数据目录（`TRIM_PKGVAR`），升级 / 重装后保留。

## 已知限制

- **双架构**：x86_64 与 arm64 分别打包；ARM 包内 `node-pty`、`@tencent/qimei-node`、腾讯文档引擎等原生模块均为 aarch64（5.11.8 起 daemon 使用 Node 内置 `node:sqlite`，不再有 better-sqlite3）。
- 依赖桌面 Chromium 的功能（如浏览器自动化 / Computer Use、本地模型管理等）在纯 NAS 环境下不可用或受限。
- 首次启动与登录需要外网；内网离线环境只能打开界面，无法完成账号登录。
- 应用更新仍通过 FnDepot / fpk 升级，不走 WorkBuddy 桌面版自动更新。

## 本版更新（5.11.8）

- 应用内核升级到腾讯官方 WorkBuddy 5.11.8.45417984；包名改为 `icu.anlanas.workbuddy`，数据目录随包名变化，从 5.6.2.x 升级需重新登录并重新配置授权目录。
- 自带官方 Node.js v22.22.2，不再依赖应用中心 `nodejs_v22`；daemon 改用 Node 内置 `node:sqlite`，不再需要 better-sqlite3。
- 网关前缀改为 `/app/icu.anlanas.workbuddy`（符合官方 `/app/{appname}` 规范）；适配层同时兼容旧前缀 `/app/workbuddy`，升级后如桌面入口未更新，在应用设置重新保存完整访问路径并沿用原令牌。
- 补齐 `wizard/upgrade` 与 `cmd/config_init`；适配 5.11.x 分帧协议与 `extensions:startupFinished`，Edge Sync 等常驻扩展正常启动，NAS 实例可在手机端显示在线。
- sandbox-center 按需拉起（`wb-sandbox-cli` shim）；内置扩展 UI 资源（agent-mail / ima / community / edge-sync）由适配层本地代理。
- 本地模型部署明确返回不支持，云端与自定义模型配置不受影响；微云 OAuth 回调失败日志脱敏。

## 包信息

- Release：[WorkBuddy-v5.11.8](https://github.com/Kasbuky-sudo/FnDepot/releases/tag/WorkBuddy-v5.11.8)
- x86_64：`workbuddy-5.11.8-x86.fpk`，346,298,196 bytes（约 330 MiB），SHA-256 `da27a21006b2ceeb8f863b5013d505dd2ae7296c35b50f6f73fb2f7a9284f9de`
- arm64：`workbuddy-5.11.8-arm64.fpk`，339,634,825 bytes（约 324 MiB），SHA-256 `12d6f83344419b76225132abb0cb8c235924416f9c10f06894cceb8988d8ff60`
- 本版为未签名打包（应用源分发）；安装时如出现签名相关提示属预期，完整性以上方 SHA-256 为准。

## 致谢

- 感谢酷安 **@城北徐公Doreen** 反馈并定位启动脚本 `pid_alive` 的 glob / 正则 bug。

## 链接

- 应用源：[Kasbuky-sudo/FnDepot](https://github.com/Kasbuky-sudo/FnDepot)
- 问题反馈：[FnDepot Issues](https://github.com/Kasbuky-sudo/FnDepot/issues)
- WorkBuddy 官网：<https://www.workbuddy.cn>
