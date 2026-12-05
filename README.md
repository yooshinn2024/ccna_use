# CCNA Subnet Master v3.2.0

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Web%20%2F%20PWA-brightgreen.svg)]()
[![Exam](https://img.shields.io/badge/Exam-Cisco%20CCNA%20200--301-049fd9.svg)]()
[![Languages](https://img.shields.io/badge/Languages-JA%20%7C%20EN%20%7C%20ZH-orange.svg)]()
[![Version](https://img.shields.io/badge/Version-3.2.0-blueviolet.svg)]()

> An enterprise-grade, zero-dependency procedural IPv4 & IPv6 dual-stack subnetting trainer and algorithmic practice engine purpose-built for networking students and Cisco Certified Network Associate (CCNA 200-301) candidates.

---

## 🌐 Live Demo

- **Custom Domain**: [https://subnet.yooshinngotanidea.com](https://subnet.yooshinngotanidea.com)
- **GitHub Pages**: [https://yooshinn2024.github.io/ccna_use/](https://yooshinn2024.github.io/ccna_use/)

---

## 🚀 What's New in v3.2.0

Version 3.2.0 introduces a **Minimalist Eye-Care UI Overhaul** designed for long, distraction-free study sessions across lighting environments, building on the **17-Category Dual-Stack IPv4 & IPv6 Algorithmic Practice Suite** introduced in the v3.x architecture.

### Highlights of v3.2.0
- **Two-Tier Topic Navigation**: Replaces the 22-item monolithic dropdown with a 4-track segmented tab bar (**All Mixed**, **IPv4 Core 1–6**, **IPv4 Applied 7–12**, **IPv6 Suite 13–17**) paired with an on-demand row of concise sub-topic pill chips. The chip row stays hidden in **All Mixed**, and the IPv4 Class A/B/C scope selector automatically hides when **IPv6 Suite 13–17** is active.
- **Three Eye-Friendly Color Themes (`localStorage` Persisted)**:
  - **Soft Nord Dark (Default)**: Low-glare slate-blue dark palette with warm off-white text and ice-blue accents for extended evening practice.
  - **Warm Sepia Paper**: E-reader warm paper palette with deep charcoal ink and forest sage accents for daytime reading comfort.
  - **Clean Daylight**: Crisp cloud-gray light theme with soft indigo accents.
  - **Theme-Adaptive Cisco IOS Exhibits (`cli-exhibit`)**: Terminal exhibit blocks adapt smoothly to the active palette so light themes avoid harsh high-contrast black boxes.
- **Slim Header, 1-Click Mode Pills & Unified Quick-Reference Drawer**:
  - Compact inline header statistics pill to maximize question viewport space.
  - 1-click **Flashcard Mode** and **Stopwatch Timer** toggle pills right in the practice controls.
  - **Single Collapsible Quick-Reference Drawer** unifying IPv4 Magic Numbers and IPv6 Prefixes/CLI under internal `[IPv4]` / `[IPv6]` tabs, auto-switching with the active question unless manually pinned.
- **17 Dual-Stack Networking Practice Categories**: Organized across **IPv4 Core 1–6**, **IPv4 Applied 7–12**, and **IPv6 Suite 13–17**, covering full IPv4 (`/8`–`/30` + `/0`, `/31`, `/32`) and IPv6 (`/0`, `/48`–`/64`, `/127`, `/128`) arithmetic, RFC 5952 compression, Modified EUI-64, Subnet-Router Anycast avoidance, and 128-bit Longest Prefix Match routing.

---

## 🎯 17 Dual-Stack Networking Practice Categories

Questions are algorithmically generated and partitioned into three distinct preparation tracks:

### Suite 1: IPv4 Core Speed Drills (1–6)
Designed to build instantaneous mental math reflex under 20 seconds:
1. **Network Address (Network ID)**: Calculate the true wire network address from arbitrary host IPs. Includes tricky `.0` and `.255` valid unicast host address boundary pitfalls on `/8` through `/23` networks.
2. **Directed Broadcast Address**: Two-step deduction to calculate the directed broadcast boundary for any given host IP.
3. **Usable Host Bounds**: Rapidly identify the First Usable Host, Last Usable Host, or DHCP `default-router` Next-to-Last Usable IP.
4. **Mask / CIDR / 32-Bit Binary Mask Conversion**: Bidirectional conversions between prefix length notation (`/XX`), dotted-decimal masks (`255.255.X.X`), and 32-bit binary representations.
5. **Usable Host ($2^H - 2$) & Subnet Count ($2^S$) Calculation**: Instantaneous host capacity and subnet multiplier calculations from prefix lengths and borrowed bits.
6. **Same Subnet Check (Layer 2 Direct Communication)**: Determine whether Host A and Host B can communicate directly at Layer 2 without crossing an intermediate router or default gateway.

### Suite 2: IPv4 Applied Networking Scenarios (7–12)
Covers multi-step operational and design scenarios relevant to networking students and CCNA 200-301 candidates:
7. **Longest Prefix Match (LPM) Routing Table Lookup**: Evaluate realistic `show ip route` outputs using the strict Cisco decision hierarchy: **Longest Prefix Match (LPM) > Administrative Distance (AD) > Metric**. Tests non-matching `/31` & `/32` boundary pitfalls and `0.0.0.0/0` Gateway of Last Resort fallback.
8. **Multi-Site Subnet Design Lab (Nth Subnet & Interface IP)**: Multi-site address allocation tasks. Calculate the exact interface `IP/CIDR` or next available subnet after subdividing Class A/B/C spaces (including non-octet `/19` blocks).
9. **VLSM Capacity, Growth Buffer & Subnet Alignment**: Size multi-floor SVI subnets given specific host counts and required percentage growth buffers (e.g. $+25\%$). Conserve point-to-point WAN links and detect misaligned subnet ID boundary pitfalls.
10. **Wildcard Mask & OSPF / Extended ACL Matching**: Calculate inverse wildcard masks ($255.255.255.255 - \text{Mask}$) across `/8` to `/32`. Validate OSPF `network <net> <wildcard> area <id>` matching statements and Extended ACL Access Control Entries (ACEs).
11. **CIDR Route Summarization (Supernetting)**: Aggregate contiguous route blocks into optimal summary advertisements (`IP/CIDR`) via common binary prefix bit analysis.
12. **Cisco IOS `Bad mask` & Gateway/Subnet Mismatch Troubleshooting**: Diagnose and resolve `Bad mask /XX for address <IP>` CLI configuration errors, PC-to-gateway subnet mask mismatches, and overlapping router interface assignments.

### Suite 3: IPv6 Addressing, Configuration & Routing Suite (13–17)
Covers 128-bit IPv6 addressing mechanics, Cisco IOS interface configuration, and IPv6 routing evaluation:
13. **IPv6 Address Compression & IOS Interface CLI (RFC 5952)**: Strict leading-zero omission, single `::` longest zero-run collapsing (with leftmost tie-breaking), retaining trailing zeros, and validating `ipv6 address` interface commands.
14. **Modified EUI-64 & Dynamic IPv6 Assignment CLI**: 48-bit MAC splitting, `FF:FE` insertion, 7th-bit (U/L bit) inversion (`byte0 ^ 0x02`), and distinguishing `ipv6 address <prefix>/64 eui-64`, `ipv6 address autoconfig` (SLAAC), and `ipv6 address dhcp`.
15. **IPv6 Multi-Site Prefix Subnetting (`/48`–`/64`), `/127` Links & Subnet-Router Anycast**: Borrowing bits across nibble and non-nibble boundaries (`/50`→`/54`, `/56`→`/62`), calculating the $N$-th subnet's first usable unicast IP (`::1` while avoiding the reserved `::0` Subnet-Router Anycast address), `/127` RFC 6164 point-to-point router links, and `/128` loopback migrations.
16. **IPv6 Static, Default (`::/0`), Floating Static Routing & LPM**: Enabling `ipv6 unicast-routing`, configuring next-hop static/host (`/128`)/default (`::/0`) and floating static routes (Administrative Distance > primary), and evaluating `show ipv6 route` tables via 128-bit Longest Prefix Match (`LPM > AD > Metric`).
17. **IPv6 Address Types & Scope CLI (`GUA` / `ULA` / `LLA` / `Multicast` / `Anycast`)**: Identifying `2000::/3` (GUA), `FC00::/7` / `FD00::/8` (ULA), `FE80::/10` (Link-Local), `FF00::/8` (`FF02::1`, `FF02::2`, `FF02::1:FF00:0/104` Solicited-Node), `::1/128` (Loopback), and selecting valid interface configurations by scope.

---

## ⚡ Prefix Difficulty & Practical Networking Distribution

| Scope | Prefix Range | Focus | Practical Networking Distribution |
| :--- | :--- | :--- | :--- |
| **Class C** | `/24` ~ `/30` | 4th Octet Arithmetic | Branch LANs, point-to-point links, fast mental drills |
| **Class B** | `/16` ~ `/23` | 3rd Octet Arithmetic | Enterprise campus subnets, multi-floor SVIs, route summarization |
| **Class A** | `/8` ~ `/15` | 2nd Octet Arithmetic | Large enterprise backbones, ISP address allocations |
| **Mixed (Balanced Scope)** | `/8` ~ `/30` | Practical Networking Distribution | Balanced mix reflecting practical enterprise networking and CCNA 200-301 syllabus topics |
| **Boundary Edge Cases** | `/0`, `/31`, `/32` | Boundary Edge Cases | `/0` default routes, `/31` RFC 3021 p2p links (2 hosts, no broadcast), `/32` host routes |

#### IPv6 Prefix & Address Scope Coverage

| Scope | Prefix / Range | Focus | Practical Networking Distribution |
| :--- | :--- | :--- | :--- |
| **Site & LAN Subnets** | `/48` ~ `/64` | 4th Hextet (Nibble & Non-Nibble) | Enterprise/ISP allocations, `/50`→`/54` & `/56`→`/62` bit borrowing, `::1` first unicast |
| **Point-to-Point & Host** | `/127`, `/128`, `::/0` | 8th Hextet & Default Route | RFC 6164 `/127` router links, `/128` loopback/host routes, `::/0` default gateway |
| **Address Scopes** | `2000::/3`, `FC00::/7`, `FE80::/10`, `FF00::/8` | Scope & CLI Validation | Global Unicast, Unique Local (`FD00::/8`), Link-Local, Multicast (`FF02::1`, `FF02::2`, `FF02::1:FF00:0/104`) |

---

## 🧠 The "Magic Number" Step-by-Step Breakdown

In accordance with Cisco Official Cert Guides (Wendell Odom) and Jeremy's IT Lab, the solution engine breaks down every question using the **Magic Number (Block Size)** mental math technique:

1. **Octet Boundary Check**: Identifies clean octet boundaries (`/8`, `/16`, `/24`) where no bit borrowing occurs.
2. **Interesting Octet**: Pinpoints the active working octet:
   $$\text{OctetIndex} = \lfloor \text{Prefix} / 8 \rfloor + 1$$
3. **Magic Number Calculation**: Determines the exact block increment:
   $$\text{Magic Number} = 256 - \text{Subnet Mask Octet}$$
4. **Subnet Interval Localization**: Calculates the multiples of the Magic Number to pinpoint the base Network Address, usable host span, and Directed Broadcast boundary.

---

## 🖥️ Eye-Care UI, Cisco IOS Exhibits & Keyboard Workflow

- **Two-Tier Topic Navigation**: A 4-track segmented tab bar (**All Mixed**, **IPv4 Core 1–6**, **IPv4 Applied 7–12**, **IPv6 Suite 13–17**) pairs with an on-demand row of concise sub-topic pill chips (hidden in **All Mixed**, and automatically hiding the IPv4 Class A/B/C scope selector in **IPv6 Suite 13–17**).
- **Three Eye-Friendly Color Themes (`localStorage` Persisted)**: Switch anytime between **Soft Nord Dark (Default)** (low-glare slate-blue dark palette with warm off-white text and ice-blue accents), **Warm Sepia Paper** (e-reader warm paper palette with deep charcoal ink and forest sage accents), and **Clean Daylight** (crisp cloud-gray light theme with soft indigo accents).
- **Theme-Adaptive Cisco IOS Terminal Blocks (`cli-exhibit`)**: Styled terminal panels rendering standard Cisco IOS command outputs (`show ip route`, `show ipv6 route`, `show ip interface brief`, `ipv6 unicast-routing`, `ipv6 address` blocks, and CLI syntax diagnostics) with palette-matched contrast so light themes avoid harsh black boxes.
- **Slim Header & 1-Click Mode Pills**: A compact inline header statistics pill saves vertical space, while 1-click **Flashcard Mode** and **Stopwatch Timer** toggle pills let you switch between unhurried study and sub-20-second speed drills immediately.
- **Dual Input Methods**:
  - **Multiple Choice**: Standard 4-option questions with keyboard shortcuts `[A]`, `[B]`, `[C]`, `[D]` (or `[1]`, `[2]`, `[3]`, `[4]`).
  - **Flexible Text Input**: High-speed entry accepting IPv4 CIDR notation (`192.168.1.0/24`), traditional IPv4 IP/Mask format (`192.168.1.0 255.255.255.0`), and RFC 5952 IPv6 notation.
- **Zero-Jump Layout**: Viewport locking and a 350ms anti-bounce mechanism prevent layout shifts when revealing answers.

---

## 📊 Unified Collapsible Quick-Reference Drawer

A **Single Collapsible Quick-Reference Drawer** combines both IPv4 and IPv6 study tables under internal **`[IPv4]`** and **`[IPv6]`** tabs. The drawer automatically switches to match the active question's IP family unless manually pinned by the learner:

### `[IPv4]` Magic Number & Wildcard Reference (`/8` – `/32`)
- Prefix length (`/8` through `/32`)
- Dotted-decimal subnet masks
- Borrowed host/subnet bits
- Magic Numbers (block sizes)
- Usable host counts ($2^H - 2$)
- Inverted wildcard mask bytes

### `[IPv6]` Prefix, EUI-64 & Routing CLI Reference
- **RFC 5952 Compression Rules**: Leading-zero suppression, single `::` longest-run rule (leftmost tie-break), and trailing-zero preservation
- **Nibble & Bit-Level Prefix Stepping**: `/48`–`/64` subnet increments (including non-nibble boundaries like `/50`→`/54` and `/56`→`/62`), `/127` RFC 6164 p2p links, `/128` host routes, and `::0` Subnet-Router Anycast awareness
- **Modified EUI-64 Conversion**: 48-bit MAC split + `FF:FE` insertion + 7th-bit (U/L bit) inversion (`byte0 ^ 0x02`)
- **IPv6 Address Scopes & IOS CLI Syntax**: `2000::/3` (GUA), `FC00::/7` / `FD00::/8` (ULA), `FE80::/10` (LLA), `FF00::/8` (`FF02::1`, `FF02::2`, `FF02::1:FF00:0/104`), `ipv6 unicast-routing`, `ipv6 address`, and `ipv6 route` syntax

---

## 🌍 Tri-Lingual Support (i18n)

Switch languages instantaneously without resetting active streaks or question state:
- **Japanese (`JA` - Default)**: Aligned with standard Japanese Cisco networking and CCNA 200-301 curriculum.
- **English (`EN`)**: Cisco Global Standard networking terminology.
- **Chinese (`ZH`)**: Standard Simplified Chinese network engineering terminology.

---

## 🛠️ Technical Stack & Architecture

- **Zero-Dependency Single-Page Architecture**: Written in pure HTML5, modern CSS3, and vanilla ES6 JavaScript. No build step, no npm packages, no CDN requirements.
- **Dual-Stack Algorithmic Engines**:
  - **IPv4 Bitwise Engine**: Powered by 32-bit unsigned bitwise operators (`>>> 0`) for guaranteed mathematical precision.
  - **`IPv6Utils` 8-Hextet Core**: Models 128-bit addresses as 8 × 16-bit integer tuples (`[0..0xFFFF] × 8`) for RFC 5952 compression, Modified EUI-64 derivation, prefix masking, and 128-bit LPM evaluation.
- **100% Offline & Private**: Fully functional without network connectivity. Zero telemetry, zero analytics cookies, and zero external tracking.

For complete mathematical models, routing decision algorithms, and software architecture, see [DESIGN.md](DESIGN.md).

---

## 📱 Mobile & PWA Usage

1. Open the application in **Safari (iOS)** or **Chrome (Android)**.
2. Tap the **Share** / **Menu** button and select **"Add to Home Screen"**.
3. Launch full-screen directly from your home screen for rapid daily study.

---

## ⚖️ Disclaimer

> **Independent Educational Tool**: All exercises, IPv4 and IPv6 addresses, routing tables, and CLI scenarios in this project are **100% algorithmically synthesized at runtime** using standard RFC IPv4 bitwise arithmetic, RFC 4291 / RFC 5952 / RFC 6164 IPv6 addressing rules, and public networking principles. This repository contains zero actual certification exam items or proprietary materials.
>
> This project is an independent open-source study aid and is not affiliated with, endorsed by, or sponsored by Cisco Systems, Inc. *Cisco* and *CCNA* are registered trademarks or trademarks of Cisco Systems, Inc. and/or its affiliates in the United States and certain other countries.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
