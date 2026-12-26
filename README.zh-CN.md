# <img src="assets/icon.png" height="60" align="middle" alt="">&nbsp; <img src="assets/wordmark-tagline-zh.svg" height="45" align="middle" alt="QiaOrbit — 连接更简单，流量有去向。">

导入配置，按网站或应用设置分流，并查看每条连接的实际走向。

<img src="assets/badges/macos.svg" height="28" alt="macOS 14+">&nbsp; <img src="assets/badges/silicon.svg" height="28" alt="Apple Silicon">&nbsp; <img src="assets/badges/native-zh.svg" height="28" alt="macOS 原生界面">&nbsp; <img src="assets/badges/notarized-zh.svg" height="28" alt="Apple 公证">

<a href="https://github.com/nop0x/QiaOrbit/releases/latest/download/QiaOrbit.dmg"><img src="assets/buttons/download-zh.png" width="182" height="36" alt="下载 macOS 版"></a>&nbsp; <a href="https://minovra.app/zh-CN/products/qiaorbit"><img src="assets/buttons/website-zh.png" width="146" height="36" alt="官方网站"></a>

<sup><a href="https://github.com/nop0x/QiaOrbit/releases/latest"><img src="https://img.shields.io/github/v/release/nop0x/QiaOrbit?label=%E5%BD%93%E5%89%8D%E7%89%88%E6%9C%AC&amp;labelColor=0066FF&amp;color=FFFFFF&amp;style=flat" height="20" align="middle" alt="当前正式版本"></a></sup>&nbsp; · [English](README.md)

<img src="assets/screenshots/dashboard.png" width="820" alt="QiaOrbit 控制台，显示连接状态、实时速率、网络诊断与分流策略">

## 核心功能

| 功能 | 可以做什么 |
| --- | --- |
| **按规则分流** | 按域名、IP 或应用设置直连、代理或拦截，支持分流查询与企业 VPN 路由共存。 |
| **两种接管方式** | 根据需要开启系统代理或原生虚拟网卡（TUN），支持按需启用加密 DNS 解析。 |
| **节点检测与自动切换** | 检测延迟、稳定性、实际出口 IP 与常用 AI 服务可用性，主节点异常时自动切换。 |
| **安全检查与连接记录** | 导入配置后支持基础安全检查；连接记录展示实际出站与命中规则，支持搜索、筛选和导出 CSV。 |

## 切换前先看节点质量

打开「节点详情」，查看连接质量、延迟采样、实际出口 IP 和 AI 服务可用性。

<img src="assets/screenshots/node-details-zh-CN.png" width="820" alt="QiaOrbit 节点详情，显示连接质量、延迟采样、实际出口 IP 和 AI 服务可用性">

## 决定流量怎么走

在「流量规则」中按域名、IP 或应用设置直连、代理或拦截。修改会自动应用于新连接。

QiaOrbit 可以检测其他 VPN，并在「其他 VPN 规则」中列出识别到的路由。命中这些规则的流量会绕过 QiaOrbit 代理，继续由企业 VPN 处理。这样可以减少两者同时运行时对公司内网访问的影响。

<img src="assets/screenshots/rules-zh-CN.png" width="820" alt="QiaOrbit 流量规则界面，展示自定义规则和「其他 VPN 规则」标签">

## 看清每条连接走了哪里

在「连接记录」中按应用或目标搜索，查看访问是直连、走代理还是被拦截，以及命中的规则，并可随时导出为 CSV。

<img src="assets/screenshots/history-zh-CN.png" width="820" alt="QiaOrbit 连接记录，逐条显示应用、目标、连接方式与命中依据">

## 开始使用

1. 打开 DMG，将 QiaOrbit 拖入「应用程序」。
2. 导入 Mihomo（Clash.Meta）订阅或本地配置，然后选择节点。QiaOrbit 不提供节点或订阅。
3. 按需启用「系统代理」或「虚拟网卡」。首次启用虚拟网卡时，请按 macOS 提示允许网络扩展。

## 常见问题与反馈

<details>
<summary>系统代理和虚拟网卡怎么选？</summary>

系统代理无需安装网络扩展，适合遵循 macOS 代理设置的常规应用。虚拟网卡（TUN）适合需要接管全系统流量（含命令行工具等不遵循系统代理的应用）的场景，首次使用须先完成网络扩展授权。

</details>

<details>
<summary>我的配置和连接记录存在哪里？</summary>

配置、规则和连接记录保存在本机的 `~/Library/Application Support/QiaOrbit`，运行日志保存在 `~/Library/Logs/QiaOrbit` 并自动轮转清理。

</details>

<details>
<summary>部分网页或应用打不开怎么办？</summary>

可尝试在「通用设置 → 网络配置 → DNS 解析」中开启加密 DNS 解析；如同时运行企业 VPN，可在「流量规则 → 其他 VPN 规则」中确认内网路由是否正常识别。

</details>

<details>
<summary>如何彻底卸载 QiaOrbit？</summary>

在「通用设置 → 高级 → 卸载应用」中即可一键还原系统代理、移除虚拟网卡扩展与本机配置日志，并将应用移入废纸篓。

</details>

遇到连接异常或界面问题？请[提交工单](https://minovra.app/zh-CN/support/new)，附上 QiaOrbit 版本、macOS 版本和复现步骤。

[官方网站](https://minovra.app/zh-CN/products/qiaorbit) · [发行说明](https://github.com/nop0x/QiaOrbit/releases) · [内置规则](rules/rules.yaml)

<sub>© 2026 Minovra</sub>
