<div align="center">

<img src="docs/icon.png" width="140" height="140" alt="封心广告插件图标">

# 封心广告插件

**本地 DNS 广告拦截 · 无需 Root**

<img alt="version" src="https://img.shields.io/badge/version-7.0.2-2F81F7">
<img alt="android" src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white">
<img alt="license" src="https://img.shields.io/badge/license-GPL--3.0-orange">
<img alt="abi" src="https://img.shields.io/badge/ABI-universal-6E7781">

[下载](#下载) · [功能](#功能) · [安装](#安装与首次设置) · [隐私](#隐私与权限) · [常见问题](#常见问题) · [开源与许可](#开源与许可)

</div>

---

封心广告插件 是一款 Android 广告拦截工具。它通过本地 VPN 或 Root 代理接管 DNS 查询，在设备本地完成广告、跟踪器及恶意域名匹配，支持离线规则、HTTPS 过滤、WireGuard 导入、自定义规则和查询日志等功能。

> [!IMPORTANT]
> 本应用包名为 `com.fxkj.cn`。

## 下载

**当前版本：7.0.2（versionCode 72）**

- [前往 GitHub Releases 下载](../../releases/latest)
- 完整变更见 [CHANGELOG.md](CHANGELOG.md)
- Release 文件：`封心广告插件-v7.0.2.apk`
- APK 大小：69,708,861 字节（66.5 MiB）
- SHA-256：`2aea27d90a0ef42ed8a7a085bbb691d0111a8585c1ca7bdac33352bd1d461367`

该 APK 是 **universal 构建**，同时包含 `arm64-v8a`、`armeabi-v7a`、`x86`、`x86_64` 四种 ABI，无需额外选择架构包。

> [!NOTE]
> 请从本仓库 Releases 下载，并在安装前核对 [CHECKSUMS.txt](CHECKSUMS.txt)。以本页给出的 SHA-256 为准。

## 版本信息

| 项目 | 内容 |
| --- | --- |
| 应用名称 | 封心广告插件 |
| 包名 | `com.fxkj.cn` |
| 版本 | 7.0.2（versionCode 72） |
| 系统要求 | Android 8.0 及以上（minSdk 24） |
| 目标系统 | Android 16（targetSdk 36） |
| 支持架构 | arm64-v8a / armeabi-v7a / x86 / x86_64 |
| 内置离线规则 | 4 套，共 219,148 条 |
| 发布日期 | 2026-12-26 |

**签名证书 SHA-256：** `0afe23b757c6975e64f3bb197a577cfee8543b6501a0e069261fe4f770eee5ad`

> APK 使用 APK Signature Scheme v2 + v3 签名。如需自行校验，可执行：
>
> ```bash
> apksigner verify --print-certs 封心广告插件-v7.0.2.apk
> sha256sum 封心广告插件-v7.0.2.apk
> ```

## 功能

- **两种拦截模式**：本地 VPN 模式无需 Root；Root 代理模式通过 iptables 重定向 DNS，需要设备已获取 Root。
- **开箱即用的离线规则**：内置 4 套规则，首次启动、尚未联网时也能拦截广告和跟踪域名。
- **HTTPS 过滤（测试功能）**：安装本地 CA 证书后，对选定浏览器进行 HTTPS 过滤，支持 cosmetic CSS 与脚本规则。
- **WireGuard 配置导入**：支持导入 `.conf` 配置；与 HTTPS 过滤互斥。
- **防护配置（Profiles）**：默认、家庭、游戏、强力、强效家庭等预设，支持自定义配置和按计划自动切换。
- **精细控制**：自定义拦截/放行规则、域名与应用白名单、分应用 VPN 路由与统计、防火墙、安全搜索。
- **DNS 与规则管理**：DoH、多 DNS 服务商、规则自动更新（6 / 12 / 24 / 48 小时）、自定义规则和查询日志。
- **本地优先的隐私设计**：DNS 查询日志和设置保存在本机；匿名崩溃报告可在应用内管理。
- **日常便利功能**：设置导出/导入、开机自动重连、快捷设置磁贴、桌面小组件、浅色/深色/跟随系统主题与 Material You 动态取色。
- **多语言界面**：跟随系统语言，支持简体中文、繁体中文、英文、日文、韩文、泰文、越南文等。

### 内置规则

| 规则集 | 条数 | 来源 |
| --- | ---: | --- |
| AdGuard DNS filter | 178,283 | [AdGuard Filters](https://github.com/AdguardTeam/AdguardFilters) |
| AdGuard Mobile Ads filter | 4,442 | [AdGuard Filters](https://github.com/AdguardTeam/AdguardFilters) |
| Peter Lowe's Ad and tracking server list | 3,559 | [pgl.yoyo.org](https://pgl.yoyo.org/adservers/) |
| 中国大陆规则集 | 32,864 | anti-AD / EasyList China / ADgk / AdGuard 中文规则合并去重 |

以上规则集直接打包在 APK 内，用于首次启动的离线拦截；它们不会取代用户在设置中启用的其他规则列表。各规则集的版权和许可信息见 [NOTICE.md](NOTICE.md)。

## 安装与首次设置

1. 从 Releases 下载 `封心广告插件-v7.0.2.apk`，核对 SHA-256。
2. 在手机上允许“安装未知应用”，然后安装 APK。
3. 打开应用，按引导授予通知权限、关闭电池优化，并允许创建 VPN 连接。
4. 在首页开启保护。默认使用本地 VPN 模式；如设备已有 Root，可在设置中切换到 Root 代理模式。
5. 若系统设置了“私人 DNS”，请将其设为“关闭”或“自动”，否则 DNS 请求会绕过本应用的过滤。
6. 在“规则列表”中选择需要的规则集，或使用内置规则直接开始拦截。
7. 如需隐藏网页上的广告横幅、遮罩等页面元素，可在设置中开启 HTTPS 过滤，并按引导安装本地 CA 证书。


## 使用提示

- Android 同一时间只允许一个 VPN 连接。使用本应用时，请先断开其他 VPN。
- 默认的本地 VPN 模式只处理 DNS 和可选的 HTTPS 过滤流量，不会把普通上网流量转发到远程服务器。启用 WireGuard 后，流量会按你导入的配置发往对应端点，请自行确认配置可信。
- DNS 级过滤无法拦截与页面同域名的广告、原生应用内嵌广告，或被应用证书固定（certificate pinning）保护的流量。这类情况可尝试开启 HTTPS 过滤或添加自定义规则。
- Root 代理模式依赖设备 Root 和 iptables；不同机型/系统上的兼容性可能不同。
- 如果后台过滤经常中断，请把应用加入电池优化白名单，并保持通知权限开启。
- 开启 HTTPS 过滤后，部分应用可能出现证书错误。可在“HTTPS 过滤”中选择浏览器或关闭该功能。
- 内置规则会随版本更新；在线规则列表可在设置中单独更新。

## 隐私与权限

### 权限

| 权限 | 用途 |
| --- | --- |
| `INTERNET`、`ACCESS_NETWORK_STATE`、`ACCESS_WIFI_STATE` | 下载/更新规则列表、执行 DNS 查询、感知网络切换 |
| `FOREGROUND_SERVICE`、`FOREGROUND_SERVICE_SPECIAL_USE` | 保持本地 VPN / Root 代理服务运行 |
| `POST_NOTIFICATIONS` | 显示前台服务和过滤状态通知 |
| `RECEIVE_BOOT_COMPLETED` | 开机后自动恢复保护（可在设置中关闭） |
| `WAKE_LOCK` | 维持短时间网络与规则更新任务 |
| `BIND_VPN_SERVICE` | 由系统绑定的 VPN 服务（不是普通应用权限） |

本应用未申请位置、通讯录、短信、相机、麦克风或外部存储权限。若你在系统设置中看到某个权限说明，以系统实际授予情况为准。

### 数据处理

- 广告拦截和域名匹配在设备本地完成，不提供浏览历史云同步。
- DNS 查询日志默认只保存在本机，可随时清除。
- 你选择的 DoH、DNS 服务商或 WireGuard 配置会将相关 DNS/隧道流量发送到对应服务商；请自行选择可信服务商。
- 匿名崩溃报告可在“设置 → 隐私与诊断”中管理。报告不包含账号、位置等个人数据，提交前可查看应用内的隐私政策。
- 完整说明见应用内“关于 → 隐私政策”（离线内置页面）。

## 常见问题

<details>
<summary><strong>为什么开启后部分广告仍然存在？</strong></summary>

本应用以 DNS 过滤为主。与网站同域名下发的广告、应用内原生广告、部分视频广告，以及使用证书固定的应用无法仅靠 DNS 过滤。可以尝试开启 HTTPS 过滤、添加自定义拦截规则，或把相关域名加入白名单排查误拦截。
</details>

<details>
<summary><strong>为什么提示“另一个 VPN 正在使用”？</strong></summary>

Android 同时只允许一个 VPN。请断开系统或其他 VPN 应用，并检查系统设置中的“始终开启的 VPN”。确认后重新点击开启即可。
</details>

<details>
<summary><strong>需要 Root 吗？</strong></summary>

不需要。普通用户直接使用本地 VPN 模式即可；Root 代理模式是可选项，只适用于已 Root 的设备。
</details>

<details>
<summary><strong>为什么安装后提示无法覆盖安装？</strong></summary>

本应用包名为 `com.fxkj.cn`。
</details>

<details>
<summary><strong>如何更新？</strong></summary>

应用版本通过 GitHub Releases 更新；过滤规则列表可在应用内“设置 → 规则列表”中更新。更新应用前建议先用“设置 → 导出设置”备份配置。
</details>

<details>
<summary><strong>日志在哪里？</strong></summary>

DNS 查询日志在“日志”页。离线调试日志可在“设置 → 隐私与诊断 → 导出本地日志”中导出；提交反馈前请先删除域名、账号、设备标识等个人信息。
</details>

## 开源与许可

再分发或商用前，请阅读 [NOTICE.md](NOTICE.md) 中的许可说明并自行确认合规性。

## 反馈

- 提交问题：[GitHub Issues](../../issues)
- 安全问题：请按 [SECURITY.md](SECURITY.md) 私下报告
- 封心科技 QQ 官方群：[点击加入](https://qm.qq.com/q/cJfuX3vuzm)
- 邮箱：2978141511@qq.com

提交问题时请尽量附上：应用版本、设备型号、Android 版本、运行模式（VPN / Root 代理）、复现步骤、相关日志和截图。**请先对日志和截图中的域名、账号、设备信息做脱敏处理。**


## 免责声明

本项目仅供学习、研究与个人使用。广告拦截可能影响部分网站或应用的正常功能；请遵守所在地法律法规及相应服务条款，自行承担使用风险。
# Fengxin-Ad-Plugin
一个免费开源的安卓广告拦截插件
