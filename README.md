# XenxzTunnel

**XenxzTunnel** is an Android VPN app with two engines in one: modern Xray protocols, plus SSH with SlowDNS — the combo the free-net community actually uses, in a single app with a single connect button.

## ✨ Features

- **Xray protocols** — VLESS, VMess, Trojan, Shadowsocks, Hysteria and more, powered by the Xray core
- **SSH mode** — connect with plain SSH profiles (host, port, username, password)
- **SlowDNS mode** — SSH tunnelled through DNS (DNSTT): nameserver, resolver and server public key, just like the SlowDNS configs from other tunnel apps
- **One server list** — Xray and SSH/SlowDNS profiles side by side; tap one, hit connect
- **Locked config files (.xzt)** — export and share your configs locked with AES-256-GCM encryption, so the server details stay hidden
- **Share links** — `xenxztunnel://` links for one-tap import
- **Easy import** — from file, clipboard, QR code, subscription links, or the JSON output of config tools
- **Original app** — its own name, package and config format, built for this project

## 📥 Download

Get the APK from the [**Releases**](https://github.com/tmfahad39/XenxzTunnel/releases) page and install it (you may need to allow "Install from unknown sources" for your browser).

| File | For |
|---|---|
| `XenxzTunnel_1.0.0_arm64-v8a.apk` | Most modern phones |
| `XenxzTunnel_1.0.0_armeabi-v7a.apk` | Older 32-bit phones |
| `XenxzTunnel_1.0.0_universal.apk` | Any device (all architectures, bigger file) |
| `XenxzTunnel_1.0.0_x86_64.apk` | 64-bit x86 devices / emulators |
| `XenxzTunnel_1.0.0_x86.apk` | 32-bit x86 devices / emulators |

**Requirements:** Android 7.0 or higher.

## 🔐 About .xzt configs

A `.xzt` file is a locked XenxzTunnel config: `xenxz:v1:` followed by the encrypted profile. Only XenxzTunnel can open it. Export any server from its menu in the app ("Export as XenxzTunnel file") and share the file or link — anyone with the app can import it without seeing the raw server credentials in other tools.

---

Made for the community. Enjoy! 🚀
