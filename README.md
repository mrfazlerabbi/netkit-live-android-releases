<div align="center">

<img src="icon.png" width="110" alt="NetKit Live icon">

# NetKit Live

**Your network, live and honest.**

A free Android network-diagnostics app — real-time connection monitor plus a full
toolkit: speed & BDIX testing, Wi-Fi spectrum analysis, DNS benchmarking, CGNAT
detection, LAN scanning with topology mapping, and one-tap health checks.

[![Download APK](https://img.shields.io/badge/Download-NetKit_Live_v1.0-C6F432?style=for-the-badge&logo=android&logoColor=black)](https://mrfazlerabbi.github.io/netkit-live-android-releases/netkit-live.apk)

**Version 1.0** · Android 8.0+ · Free · No ads · Direct download, no waiting

🌐 Website: https://mrfazlerabbi.github.io/netkit-live-android-releases/

</div>

---

## Screenshots

| Live | Tools | Speed & BDIX | Settings |
| :---: | :---: | :---: | :---: |
| ![Live screen](screenshots/live-dark.png) | ![Tools screen](screenshots/tools-dark.png) | ![Speed & BDIX screen](screenshots/speed-bdix-dark.png) | ![Settings screen](screenshots/settings-dark.png) |

### Every tool

| BDIX Tester | Cellular Meter | CGNAT IPv6 | DNS Benchmark |
| :---: | :---: | :---: | :---: |
| ![BDIX Tester](screenshots/tools/bdix-tester.png) | ![Cellular Meter](screenshots/tools/cellular-meter.png) | ![CGNAT IPv6](screenshots/tools/cgnat-ipv6.png) | ![DNS Benchmark](screenshots/tools/dns-benchmark.png) |

| DNS Leak | DNS Lookup | Full Health Check | Gaming Ping |
| :---: | :---: | :---: | :---: |
| ![DNS Leak](screenshots/tools/dns-leak.png) | ![DNS Lookup](screenshots/tools/dns-lookup.png) | ![Full Health Check](screenshots/tools/full-health-check.png) | ![Gaming Ping](screenshots/tools/gaming-ping.png) |

| LAN Scanner | OUI Lookup | Ping Monitor | Ping Plotter |
| :---: | :---: | :---: | :---: |
| ![LAN Scanner](screenshots/tools/lan-scanner.png) | ![OUI Lookup](screenshots/tools/oui-lookup.png) | ![Ping Monitor](screenshots/tools/ping-monitor.png) | ![Ping Plotter](screenshots/tools/ping-plotter.png) |

| Port Scanner | Signal Heatmap | Speed Test | Subnet Calc |
| :---: | :---: | :---: | :---: |
| ![Port Scanner](screenshots/tools/port-scanner.png) | ![Signal Heatmap](screenshots/tools/signal-heatmap.png) | ![Speed Test](screenshots/tools/speed-test.png) | ![Subnet Calc](screenshots/tools/subnet-calc.png) |

| Traceroute | Wake On LAN | WHOIS / RDAP | Wi-Fi Analyzer |
| :---: | :---: | :---: | :---: |
| ![Traceroute](screenshots/tools/traceroute.png) | ![Wake On LAN](screenshots/tools/wake-on-lan.png) | ![WHOIS / RDAP](screenshots/tools/whois-rdap.png) | ![Wi-Fi Analyzer](screenshots/tools/wifi-analyzer.png) |

---

## Features

### Live Dashboard
- **Health score & grade (0–100):** latency, jitter, packet loss and DNS response in one number.
- **Live Path:** real-time hop view from your phone through the router/gateway to the internet and DNS.
- **Latency monitoring:** continuous sparklines for gateway, `1.1.1.1`, `8.8.8.8` and your own ping targets.
- **Network summary:** adapter details, live bandwidth, optional public IP/ISP lookup, cellular signal.

### Tools
- **Run Full Health Check:** one tap across latency, Wi-Fi, DNS, CGNAT and speed, with saved report history.
- **Speed & BDIX:** multi-CDN download/upload, loaded ping (bufferbloat), jitter, live chart — plus BDIX peering server discovery and latency testing.
- **Wi-Fi & Heatmap:** channel spectrum analyzer (2.4 / 5 / 6 GHz) and walk-around signal heatmap.
- **DNS Suite:** resolver benchmark, hijack/leak checks, DNS-over-HTTPS lookup.
- **CGNAT & IPv6 Checker:** detect shared-IP (carrier-grade NAT) and IPv6 readiness.
- **LAN & OUI Suite:** subnet scanner with interactive topology map and offline vendor lookup.
- **Ping & Plotter:** continuous ICMP plotter, TCP ping, gaming-region latency.
- **More:** cellular meter, port scanner, traceroute, WHOIS/RDAP, subnet calculator, Wake-on-LAN, router admin launcher.

### System Integration
- Home-screen widget, Quick Settings tile, app shortcuts, share-to-inspect.
- Signal (dark), Paper (light) and AMOLED themes with accent colors.
- Optional threshold alerts via WorkManager.

---

## Download & Install

1. Tap **[Download NetKit Live v1.0](https://mrfazlerabbi.github.io/netkit-live-android-releases/netkit-live.apk)** (or open the [website](https://mrfazlerabbi.github.io/netkit-live-android-releases/)).
2. Open the downloaded `netkit-live.apk`.
3. If Android asks, allow **Install unknown apps** for your browser/file manager — normal for APKs outside the Play Store.
4. Install and open. Done.

**Updating:** download the newest APK and install it over the existing app. Settings and history are kept.

---

## Permissions

| Permission | Why |
| :--- | :--- |
| Internet / Network state | Run speed, ping, DNS and other network tests |
| Wi-Fi state | Read connection and nearby access-point details |
| Location (fine/coarse) | Android requires it to read Wi-Fi SSID/scan results |
| Nearby Wi-Fi devices | Wi-Fi scanning on newer Android versions |
| Phone state | Cellular signal information |
| Notifications | Optional threshold alerts you turn on in Settings |

---

## FAQ

**Is it free?** Yes — free, no ads, no account.

**Why location permission?** Android gates Wi-Fi scan details behind it. It stays on your device.

**What is BDIX?** The Bangladesh Internet Exchange. The BDIX tester measures latency to local peering servers, which affects local content speed on Bangladeshi ISPs.

**How do I update?** Install the newest APK over the old one; your data stays.

---

<div align="center">

NetKit Live · Package `com.mrfazlerabbi.netkitlive` · Version 1.0 (1)

</div>
