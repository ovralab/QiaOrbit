# <img src="assets/icon.png" height="60" align="middle" alt="">&nbsp; <img src="assets/wordmark-tagline-en.svg" height="45" align="middle" alt="QiaOrbit — Connect easily. Route traffic with clarity.">

Import a configuration, route by website or app, and see where each connection actually went.

<img src="assets/badges/macos.svg" height="28" alt="macOS 14+">&nbsp; <img src="assets/badges/silicon.svg" height="28" alt="Apple Silicon">&nbsp; <img src="assets/badges/native-en.svg" height="28" alt="Native macOS UI">&nbsp; <img src="assets/badges/notarized-en.svg" height="28" alt="Apple Notarized">

<a href="https://github.com/nop0x/QiaOrbit/releases/latest/download/QiaOrbit.dmg"><img src="assets/buttons/download-en.png" width="200" height="36" alt="Download for macOS"></a>&nbsp; <a href="https://minovra.app/products/qiaorbit"><img src="assets/buttons/website-en.png" width="180" height="36" alt="Official website"></a>

<sup><a href="https://github.com/nop0x/QiaOrbit/releases/latest"><img src="https://img.shields.io/github/v/release/nop0x/QiaOrbit?label=Version&amp;labelColor=0066FF&amp;color=white&amp;style=plastic" height="20" align="middle" alt="Current release"></a></sup>&nbsp; · <a href="README.zh-CN.md">简体中文</a>

<img src="assets/screenshots/dashboard-en.png" width="820" alt="QiaOrbit dashboard showing connection state, live throughput, network diagnostics and routing policy">

## Core features

| Feature | What it does |
| --- | --- |
| **Rule-based routing** | Set direct, proxy, or block per domain, IP address, or app, with built-in routing lookup and corporate VPN coexistence. |
| **Two ways to take over traffic** | Enable System Proxy or the native virtual network interface (TUN) as needed, with optional encrypted DNS resolution. |
| **Node testing and failover** | Compare latency, stability, exit IP, and AI service availability; automatically fail over when the active node drops. |
| **Security checks and history** | Inspect imported subscriptions for common risks; search, filter, and export connection history to CSV. |

## Check a node before switching

Open **Node Details** to inspect connection quality, latency samples, actual exit IP, and AI service availability before switching.

<img src="assets/screenshots/node-details-en.png" width="820" alt="QiaOrbit node details showing connection quality, latency samples, exit IP and AI service availability">

## Choose how traffic is routed

Set rules by domain, IP address, or app to send traffic directly, route it through a proxy, or block it. Changes apply automatically to new connections.

Use QiaOrbit alongside your corporate VPN. QiaOrbit lists the VPN routes it detects under **Other VPN Rules**. Traffic to internal company services that matches those routes bypasses QiaOrbit’s proxy and continues through your corporate VPN.

<img src="assets/screenshots/rules-en.png" width="820" alt="QiaOrbit traffic rules screen showing custom rules and the Other VPN Rules tab">

## See where every connection went

In **History**, search by app or destination to see whether traffic went direct, through the proxy, or was blocked — and which rule matched. Export filtered records to CSV anytime.

<img src="assets/screenshots/history-en.png" width="820" alt="QiaOrbit connection history listing app, destination, method and matched rule">

## Get started

1. Open the DMG and drag QiaOrbit into **Applications**.
2. Import a Mihomo (Clash.Meta) subscription or local configuration, then select a node. QiaOrbit does not provide nodes or subscriptions.
3. Enable **System Proxy** or **Virtual NIC (TUN)** as needed. The first time you enable TUN, approve the network extension when macOS asks.

## FAQ & support

<details>
<summary>System Proxy or TUN — which one?</summary>

System Proxy covers apps that follow macOS proxy settings without requiring system extension approval. TUN captures system-wide traffic (including CLI tools and apps that ignore system proxy) and requires approving the macOS network extension once.

</details>

<details>
<summary>Where are my configuration and connection history stored?</summary>

Configuration, rules, and connection history are stored locally in `~/Library/Application Support/QiaOrbit`. Logs are rotated automatically under `~/Library/Logs/QiaOrbit`.

</details>

<details>
<summary>What if certain websites or apps fail to connect?</summary>

Try enabling custom encrypted DNS in **Settings → Network → DNS Resolution**, or check **Traffic Rules → Other VPN Rules** if a corporate VPN is also active.

</details>

<details>
<summary>How do I completely uninstall QiaOrbit?</summary>

Go to **Settings → Advanced → Uninstall App**. QiaOrbit will restore system proxy settings, remove the network extension and local data/logs, and move the app to Trash.

</details>

Having trouble with a connection or the app? [Submit a support ticket](https://minovra.app/support/new) with your QiaOrbit version, macOS version, and steps to reproduce the issue.

[Official website](https://minovra.app/products/qiaorbit) · [Release notes](https://github.com/nop0x/QiaOrbit/releases) · [Built-in rules](rules/rules.yaml)

<sub>© 2026 Minovra</sub>
