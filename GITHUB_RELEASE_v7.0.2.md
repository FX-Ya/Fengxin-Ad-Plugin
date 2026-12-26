**本地 DNS 广告拦截 · 无需 Root**

封心广告插件 v7.0.2 通过本地 VPN 或 Root 代理接管 DNS 查询，在设备本地完成广告、跟踪器和恶意域名拦截。


## 本版内容

- 更新为封心科技品牌图标与应用名称，包名 `com.fxkj.cn`。
- 隐私政策改为应用内本地页面，离线可查看。
- 内置 4 套离线规则，共 219,148 条：
  - AdGuard DNS filter：178,283 条
  - AdGuard Mobile Ads filter：4,442 条
  - Peter Lowe's Ad and tracking server list：3,559 条
  - 中国大陆规则集：32,864 条
- 保留本地 VPN、Root 代理、HTTPS 过滤、WireGuard 导入、防护配置、防火墙、分应用管理、DoH、自定义规则与查询日志等功能。
- 版本号 7.0.2（versionCode 72），最低 Android 8.0，targetSdk 36，通用 APK（arm64-v8a / armeabi-v7a / x86 / x86_64）。

## 下载

- 文件：`封心广告插件-v7.0.2.apk`
- 大小：69,708,861 字节（66.5 MiB）
- SHA-256：`2aea27d90a0ef42ed8a7a085bbb691d0111a8585c1ca7bdac33352bd1d461367`
- 签名证书 SHA-256：`0afe23b757c6975e64f3bb197a577cfee8543b6501a0e069261fe4f770eee5ad`

请同时下载 `CHECKSUMS.txt` 并核对校验值。

## 安装

1. 允许“安装未知应用”，安装 APK。
2. 按引导授予通知权限、关闭电池优化，并允许创建 VPN 连接。
3. 在首页开启保护。
4. 如果系统设置了“私人 DNS”，请设为“关闭”或“自动”，否则会绕过本应用的 DNS 过滤。

Android 同时只允许一个 VPN。使用本应用时请先断开其他 VPN。

## 注意事项

- 本应用主要进行 DNS 级过滤，无法拦截同域名广告、应用内原生广告或证书固定的应用流量；可尝试开启 HTTPS 过滤或添加自定义规则。
- HTTPS 过滤需要安装本地 CA 证书，部分应用可能因此出现证书错误。
- Root 代理模式需要设备已 Root。
- 如需反馈问题，请附上应用版本、设备型号、Android 版本、运行模式、复现步骤和脱敏后的日志。

## 开源与许可

本项目遵循 ** 封心科技 **

## 联系

- 封心科技 QQ 官方群：[点击加入](https://qm.qq.com/q/cJfuX3vuzm)
- 邮箱：2978141511@qq.com
