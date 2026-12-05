# CCNA Subnet Master v3.2.1 - System Architecture & Engineering Specification

## 1. Vision & Educational Engineering Objectives

**CCNA Subnet Master** is a high-speed dual-stack IPv4 and IPv6 subnetting drill engine and procedural networking practice environment engineered specifically for networking students and Cisco Certified Network Associate (CCNA 200-301) candidates.

### 1.1 The CCNA 200-301 Time-Constraint Challenge
* **Exam Reality**: The CCNA 200-301 exam presents approximately 100 questions within a 120-minute window, providing an average of ~72 seconds per item.
* **Subnetting as a Foundational Skill**: IPv4 and IPv6 addressing calculations are rarely tested in isolation; they are embedded prerequisites for:
  - Routing table evaluations (`show ip route` and `show ipv6 route` Longest Prefix Match lookups).
  - Multi-floor VLSM address assignments, IPv6 prefix subnetting, and router interface configurations.
  - Access Control List (ACL) and OSPF wildcard mask statements.
  - Modified EUI-64 interface IDs, SLAAC/DHCPv6 CLI selection, and Layer 2 / Layer 3 gateway mismatch troubleshooting.
* **Speed Target**: Candidates must resolve IPv4/IPv6 subnet boundaries, usable host limits, and routing decisions in **15 to 25 seconds** using pure mental math without physical scratch paper or calculators.

### 1.2 Limitations of Static Question Banks vs Procedural Generation
* **Static Question Banks**: Encourage superficial pattern recognition and rote memorization rather than deep algorithmic understanding.
* **Procedural Engine (v3.2.1)**: Procedurally synthesizes billions of unique, mathematically verified IPv4 and IPv6 topologies, routing tables, and interface configurations on demand. Every drill is paired with a multi-step human mental math explanation based on Cisco's **Magic Number (Block Size)** method for IPv4 or deterministic **8-Hextet / Bitwise** step-by-step derivations for IPv6.

---

## 2. System Architecture

```
+----------------------------------------------------------------------------------------------------------+
|                                          Browser Client (PWA)                                            |
|                                                                                                          |
|   +-----------------------------------------+     +--------------------------------------------------+   |
|   |          UI Presentation Layer          |     |            State & Event Controller              |   |
|   | - 3 Eye-Care Themes (Nord/Sepia/Day)    |     | - Single-Source-of-Truth App State               |   |
|   | - Theme-Adaptive CLI Exhibits           |     | - localStorage Theme Persistence & Drawer Pin    |   |
|   | - 2-Tier 4-Track Tabs & Sub-Topic Pills |     | - Debounced Event Loop (350ms anti-jump)         |   |
|   | - Slim Header & 1-Click Mode Pills      |     | - 1-Click Stopwatch & Flashcard Mode Toggles     |   |
|   | - Unified [IPv4] / [IPv6] Ref Drawer    |     | - In-Place Reactive i18n & Scope Auto-Hide       |   |
|   +-------------------^---------------------+     +-----------------------^--------------------------+   |
|                       |                                                   |                              |
|   +-------------------v---------------------------------------------------v--------------------------+   |
|   |                         Procedural Dual-Stack Question Generation Engine                         |   |
|   |  Suite 1: IPv4 Core (1–6) | Suite 2: IPv4 Applied (7–12) | Suite 3: IPv6 Suite (13–17)           |   |
|   |  1. Network Address       | 7. LPM (show ip route)       | 13. RFC 5952 Compression & IOS CLI    |   |
|   |  2. Directed Broadcast    | 8. Multi-Site Design Lab     | 14. Modified EUI-64 & SLAAC/DHCPv6    |   |
|   |  3. Usable Host Bounds    | 9. VLSM Capacity & Alignment | 15. /48–/64, /127 Links & Anycast     |   |
|   |  4. Mask / CIDR / Binary  | 10. Wildcard & OSPF / ACL    | 16. IPv6 Static, ::/0, Floating & LPM |   |
|   |  5. Hosts & Subnets Count | 11. CIDR Route Summarization | 17. Address Types & Scope CLI         |   |
|   |  6. Same Subnet L2 Check  | 12. IOS 'Bad mask' Troubleshoot                                      |   |
|   +-------------------------------------------------^------------------------------------------------+   |
|                                                     |                                                    |
|   +-------------------------------------------------v------------------------------------------------+   |
|   |                            Dual-Stack Bitwise Algorithmic Core                                   |   |
|   |   [IPv4 Engine]                                 |  [IPv6Utils 8-Hextet Core]                     |   |
|   |   - Unsigned 32-Bit Math (uint32 via >>> 0)     |  - 8 x 16-bit Tuple ([0..0xFFFF] x 8)            |   |
|   |   - Multi-Octet Magic Number Engine             |  - RFC 5952 Longest-Run State Machine          |   |
|   |   - IPv4 LPM (LPM > AD > Metric)                |  - 128-Bit Prefix Masking & Non-Nibble Steps   |   |
|   |   - XOR Route Summarization & Wildcard Rules    |  - macToEui64 Bit-Flip (byte0 ^ 0x02) + FF:FE  |   |
|   |   - RFC 3021 (/31) & Host Route (/32)           |  - 128-Bit IPv6 LPM & RFC 6164 (/127)          |   |
|   +--------------------------------------------------------------------------------------------------+   |
+----------------------------------------------------------------------------------------------------------+
```

### Architectural Principles
1. **Zero Backend & 100% Offline Capable**: Zero server-side API requests, zero npm bundles, and zero third-party script dependencies. The entire application runs inside the client browser sandbox.
2. **Pure Bitwise & Tuple Arithmetic**: All IPv4 calculations, prefix manipulations, routing lookups, and wildcard matches execute as unsigned 32-bit integers (`uint32`), while all 128-bit IPv6 operations execute on deterministic 8 × 16-bit integer tuples (`[0..0xFFFF] × 8`) inside `IPv6Utils`.
3. **Viewport Stability**: DOM updates are strictly localized. Revealing solutions or cycling questions dynamically expands content without triggering window scrolling or viewport jumping.
4. **Strict Privacy**: Zero tracking cookies, zero analytics beacons, and zero telemetry.

---

## 3. Prefix Scope & Practice Distribution Model

The procedural generator samples prefixes across the IPv4 space according to a balanced scope reflecting practical networking and CCNA 200-301 syllabus topics:

| Scope | Prefix Range | Focus Octet | Practical Networking Distribution |
| :--- | :--- | :--- | :--- |
| **Class C** | `/24` ~ `/30` | 4th Octet | Core speed drills, branch office subnets, WAN point-to-point links. |
| **Class B** | `/16` ~ `/23` | 3rd Octet | High-frequency practical target. Enterprise campus VLANs, multi-floor SVIs, `.0` and `.255` valid host address pitfalls. |
| **Class A** | `/8` ~ `/15` | 2nd Octet | Enterprise core backbones, ISP supernetting, large-scale route summarization. |
| **Mixed Mode** | `/8` ~ `/30` | Multi-Octet | Balanced scope reflecting enterprise networking and CCNA 200-301 syllabus domains. |
| **Edge Cases** | `/0`, `/31`, `/32` | Boundary Cases | Routing and ACL scenarios: `/0` default route (`0.0.0.0/0`), `/31` RFC 3021 point-to-point links (2 usable hosts, 0 network/broadcast IDs reserved), and `/32` host routes / loopback interfaces. |

### 3.1 IPv6 Prefix & Scope Distribution Model

For Suite 3 (Categories 13–17), the generator samples prefixes and scopes aligned with enterprise dual-stack deployments and CCNA 200-301 IPv6 objectives:

| IPv6 Scope | Prefix / Range | Boundary Focus | Practical Networking Distribution |
| :--- | :--- | :--- | :--- |
| **Site & Subnet Prefixing** | `/48` ~ `/64` | 4th Hextet (Nibble & Non-Nibble) | Campus/branch allocations (`2001:db8::/48`, `/56`), nibble (`/52`, `/60`, `/64`) and non-nibble (`/50`→`/54`, `/56`→`/62`) borrowing, avoiding `::0` Subnet-Router Anycast. |
| **Point-to-Point & Host** | `/127`, `/128`, `::/0` | 8th Hextet & Default Route | RFC 6164 `/127` inter-router links, `/128` loopback/host routes, `::/0` default static routing. |
| **Address Scope Matrix** | `2000::/3`, `FC00::/7`, `FE80::/10`, `FF00::/8`, `::1/128` | Type & CLI Scope | Global Unicast (GUA), Unique Local (`FD00::/8` ULA), Link-Local (LLA), Multicast (`FF02::1`, `FF02::2`, `FF02::1:FF00:0/104`), and Loopback. |

---

## 4. Mathematical & Algorithmic Foundation

### 4.1 Unsigned 32-Bit Integer Representation
Because JavaScript bitwise operators coerce operands into signed 32-bit two's complement integers, the engine utilizes the unsigned right-shift operator (`>>> 0`) after every bitwise operation:

$$\text{IP}_{\text{int}} = \left( (O_1 \ll 24) \mid (O_2 \ll 16) \mid (O_3 \ll 8) \mid O_4 \right) \ggg 0$$

### 4.2 Standard Bitwise IPv4 Formulas
Given a prefix length $n$ ($0 \le n \le 32$):
* **Subnet Mask**:
  $$\text{Mask} = \begin{cases} 0 & n = 0 \\ (\sim 0 \ll (32 - n)) \ggg 0 & 1 \le n \le 32 \end{cases}$$
* **Wildcard Mask**:
  $$\text{Wildcard} = (\sim \text{Mask}) \ggg 0$$
* **Network Address (Network ID)**:
  $$\text{Network} = (\text{IP} \;\&\; \text{Mask}) \ggg 0$$
* **Directed Broadcast Address**:
  $$\text{Broadcast} = (\text{Network} \mid \text{Wildcard}) \ggg 0$$
* **Usable Host Bounds**:
  $$\text{FirstHost} = \begin{cases} \text{Network} & n = 31 \\ \text{Network} + 1 & n \le 30 \end{cases}$$
  $$\text{LastHost} = \begin{cases} \text{Broadcast} & n = 31 \\ \text{Broadcast} - 1 & n \le 30 \end{cases}$$
* **Usable Host Count**:
  $$\text{UsableHosts} = \begin{cases} 1 & n = 32 \\ 2 & n = 31 \quad (\text{RFC 3021}) \\ 2^{(32 - n)} - 2 & 0 \le n \le 30 \end{cases}$$
* **Subnet Count ($2^S$)**:
  Given $S$ borrowed subnet bits:
  $$\text{Subnets} = 2^S$$

---

### 4.3 Longest Prefix Match (LPM) Routing Table Evaluation Algorithm
In Category 7, the engine simulates the Cisco IOS packet forwarding decision process. When a router evaluates a destination IP against routing table entries, it executes the following strict hierarchy:

$$\text{Decision} = \text{LPM (Most Specific Prefix Length)} \succ \text{Administrative Distance (AD)} \succ \text{Metric / Cost}$$

```
                          [ Incoming Destination IP ]
                                       |
                   +-------------------v-------------------+
                   |   Filter Matching Routes in Table     |
                   |      (DestIP & RouteMask == RouteNet) |
                   +-------------------+-------------------+
                                       |
                   +-------------------v-------------------+
                   |     Find Longest Prefix Match (LPM)   |
                   |      Select Route(s) with Max Prefix  |
                   +-------------------+-------------------+
                                       |
                     +-----------------+-----------------+
                     | Multiple routes with SAME prefix? |
                     +-----------------+-----------------+
                                       |
                    YES                |                NO
                     |                 |                 |
         +-----------v------------+    |     +-----------v------------+
         | Compare Admin Distance |    |     | Forward to Next-Hop /  |
         | (Lowest AD Wins)       |    |     | Exit Interface         |
         +-----------+------------+    |     +------------------------+
                     |                 |
         +-----------v------------+    |
         | If ADs are Equal,      |    |
         | Lowest Metric Wins     |    |
         | (ECMP if Identical)    |    |
         +-----------+------------+    |
                     |                 |
                     +-----------------+
```

#### Administrative Distance (AD) Reference Values
* Directly Connected (`C`): `0`
* Static Route (`S`): `1`
* External BGP (`B`): `20`
* EIGRP (`D`): `90`
* OSPF (`O`): `110`
* RIP (`R`): `120`
* Gateway of Last Resort (`S*` / `0.0.0.0/0`): Match-all fallback when no specific route matches.

#### Boundary Pitfalls in LPM Drills
1. **LPM Overrides AD**: A candidate might see a Static Route (`AD 1`) for `10.1.0.0/16` and an OSPF Route (`AD 110`) for `10.1.1.0/24`. For destination `10.1.1.55`, the packet is forwarded via **OSPF** because `/24 > /16`, regardless of Administrative Distance.
2. **Non-Matching `/31` & `/32` Routes**: Common boundary pitfalls where a learner assumes a `/32` host route matches because the first three octets look similar, but the 4th octet fails bitwise comparison.

---

### 4.4 CIDR Route Summarization (Supernetting) Algorithm
Category 11 evaluates the aggregation of multiple contiguous IP subnets into a single compact CIDR route advertisement:

1. **Bitwise Difference Range**:
   Given a set of $M$ contiguous subnets with minimum IP $\text{IP}_{\min}$ and maximum IP $\text{IP}_{\max}$:
   $$\Delta_{\text{diff}} = (\text{IP}_{\min} \oplus \text{IP}_{\max}) \ggg 0$$
2. **Common Prefix Length ($K$)**:
   The number of common leading binary bits is determined by the position of the most significant bit in $\Delta_{\text{diff}}$:
   $$K = \begin{cases} 32 & \Delta_{\text{diff}} = 0 \\ 32 - \lfloor \log_2(\Delta_{\text{diff}}) + 1 \rfloor & \Delta_{\text{diff}} > 0 \end{cases}$$
3. **Summary Network Address**:
   $$\text{SummaryNet} = (\text{IP}_{\min} \;\&\; (\sim 0 \ll (32 - K))) \ggg 0$$
4. **Optimal Route Advertisement**:
   The algorithm outputs the aggregated route in standard $\text{SummaryNet}/K$ format while verifying that all subnets fall within the block and no foreign subnets are unintentionally advertised.

---

### 4.5 Wildcard Mask & OSPF / Extended ACL Matching Algorithm
Category 10 assesses inverse wildcard masks used in Cisco IOS OSPF configurations and Access Control Lists:

1. **Inverse Mask Formula**:
   $$\text{Wildcard} = 255.255.255.255 - \text{Subnet Mask}$$
2. **Bitwise Wildcard Evaluation**:
   An IP address $\text{IP}_{\text{test}}$ matches an ACL/OSPF rule $(\text{IP}_{\text{rule}}, \text{Wildcard})$ if and only if:
   $$\left( \text{IP}_{\text{test}} \;\&\; (\sim \text{Wildcard}) \right) == \left( \text{IP}_{\text{rule}} \;\&\; (\sim \text{Wildcard}) \right)$$
3. **OSPF Area Matching Evaluation**:
   The engine tests statements such as `network 172.16.16.0 0.0.7.255 area 0` to identify which interface IPs fall within the wildcard range (`172.16.16.0` through `172.16.23.255`).

---

### 4.6 VLSM Sizing, Growth Buffer & Subnet Alignment Algorithm
Category 9 models enterprise multi-floor VLAN capacity planning:

1. **Growth Buffer Sizing**:
   Given $N_{\text{current}}$ required host devices and a future growth buffer percentage $P$ (e.g. $+25\%$):
   $$N_{\text{req}} = \lceil N_{\text{current}} \times (1 + P) \rceil$$
2. **Minimum Host Bits ($H$)**:
   Find the smallest integer $H$ satisfying the usable host condition ($2^H - 2 \ge N_{\text{req}}$):
   $$H = \lceil \log_2(N_{\text{req}} + 2) \rceil, \quad \text{Prefix} = 32 - H$$
3. **Subnet Boundary Alignment Check**:
   A valid subnet base address must be an exact multiple of the block size ($2^H$):
   $$\text{SubnetIP}_{\text{int}} \pmod{2^H} == 0$$
   If this condition is violated, the generator flags an **Unaligned Subnet Boundary Pitfall**.

---

### 4.7 Cisco IOS `Bad Mask` Diagnostic Algorithm
Category 12 evaluates Cisco IOS CLI configuration errors:

1. **Network / Broadcast Boundary Rejection**:
   Cisco IOS rejects assigning a subnet's wire network address (all host bits 0) or directed broadcast address (all host bits 1) to a standard `/8`–`/30` router interface:
   $$\text{Bad mask /XX for address } \langle\text{IP}\rangle$$
2. **Interface Subnet Overlap Detection**:
   When configuring two router interfaces (e.g. `GigabitEthernet0/0` and `GigabitEthernet0/1`), the router computes the network ID for both interfaces. If:
   $$(\text{IP}_1 \;\&\; \text{Mask}_1) == (\text{IP}_2 \;\&\; \text{Mask}_2)$$
   Cisco IOS generates `% 192.168.1.0/24 overlaps with GigabitEthernet0/0`.

---

### 4.8 `IPv6Utils` 8-Hextet Algorithmic Core

Because JavaScript native bitwise operators truncate operands to signed 32-bit integers, 128-bit IPv6 math cannot rely on `>>> 0` alone, and avoiding `BigInt` preserves broad compatibility and clean per-hextet hex formatting. `IPv6Utils` models every IPv6 address as an **8 × 16-bit unsigned integer tuple**:

$$H = [h_0, h_1, h_2, h_3, h_4, h_5, h_6, h_7], \quad h_i \in [0, \text{0xFFFF}]$$

#### 4.8.1 RFC 5952 Longest-Run Compression State Machine
To produce canonical RFC 5952 compressed IPv6 strings from an 8-hextet tuple $H$:
1. **Leading-Zero Omission**: Format each 16-bit hextet $h_i$ as lowercase hexadecimal without leading zeros (`0db8` $\rightarrow$ `db8`, `0000` $\rightarrow$ `0`), while preserving trailing zeros (`0db0` $\rightarrow$ `db0`).
2. **Zero-Run Scan**: Traverse $i = 0 \dots 7$ tracking contiguous runs where $h_i == 0$, recording `(currentStart, currentLen)` and `(bestStart, bestLen)`.
3. **Longest-Run & Leftmost Tie-Break**: Update the winning run only when `currentLen > bestLen` (strict inequality ensures leftmost tie-breaking when two runs share identical length).
4. **Single `::` Collapse Guard**: Apply `::` substitution **only if** `bestLen >= 2`. A lone `0` hextet (`bestLen === 1`) MUST NOT be collapsed to `::`.

#### 4.8.2 128-Bit Prefix Masking & Nibble / Non-Nibble Subnet Stepping
Given an 8-hextet tuple $H$ and prefix length $p \in [0, 128]$:
* **Prefix Mask Application**:
  Let $k = \lfloor p / 16 \rfloor$ be the boundary hextet index and $r = p \bmod 16$ be the kept bits within $h_k$. The masked network tuple $N = [n_0, \dots, n_7]$ is computed as:
  $$n_i = \begin{cases} h_i & i < k \\ h_i \;\&\; \left( (\text{0xFFFF} \ll (16 - r)) \;\&\; \text{0xFFFF} \right) & i = k \\ 0 & i > k \end{cases}$$
* **Subnet Block Step ($\Delta$)**:
  When borrowing bits from parent prefix $p_{\text{base}}$ to target prefix $p_{\text{new}}$ (for both nibble boundaries such as `/56` $\rightarrow$ `/60` and non-nibble boundaries such as `/50` $\rightarrow$ `/54` or `/56` $\rightarrow$ `/62`), the increment within boundary hextet $k_{\text{new}} = \lfloor p_{\text{new}} / 16 \rfloor$ is:
  $$\Delta = \begin{cases} 1 & p_{\text{new}} \bmod 16 = 0 \\ 2^{16 - (p_{\text{new}} \bmod 16)} & p_{\text{new}} \bmod 16 > 0 \end{cases}$$
  For example, on `/50` $\rightarrow$ `/54` ($k=3$, $r=6$), $\Delta = 2^{16 - 6} = 2^{10} = 1024$ (`0x0400` in the 4th hextet).
* **Subnet-Router Anycast Avoidance & `/127` Links**:
  Per RFC 4291, the all-zeros interface ID (`::0`) of a `/48`–`/64` subnet is reserved as the **Subnet-Router Anycast** address; therefore, the generator sets the first usable unicast interface IP to `::1` ($h_7 = 1$). On RFC 6164 `/127` point-to-point router links, Subnet-Router Anycast is inapplicable, so both addresses (`...::0` and `...::1`, or even/odd pair) are valid router interface endpoints.

#### 4.8.3 `macToEui64` Bit-Flip Formula
Given a 48-bit MAC address represented as six octets $[b_0, b_1, b_2, b_3, b_4, b_5]$:
1. **Split & Insert `FF:FE`**: Split between $b_2$ and $b_3$ and insert `0xFF`, `0xFE`:
   $$[b_0, b_1, b_2, \text{0xFF}, \text{0xFE}, b_3, b_4, b_5]$$
2. **7th-Bit (U/L Bit) Inversion**: Flip the Universal/Local bit (2nd least-significant bit of $b_0$, mask `0x02`):
   $$b_0' = b_0 \oplus \text{0x02}$$
3. **Pack 64-Bit Interface ID Hextets ($h_4 \dots h_7$)**:
   $$h_4 = (b_0' \ll 8) \mid b_1, \quad h_5 = (b_2 \ll 8) \mid \text{0xFF}, \quad h_6 = (\text{0xFE} \ll 8) \mid b_3, \quad h_7 = (b_4 \ll 8) \mid b_5$$

#### 4.8.4 128-Bit IPv6 LPM & Floating Static Evaluation
Category 16 applies the same Cisco forwarding decision hierarchy ($\text{LPM} \succ \text{AD} \succ \text{Metric}$) across 128-bit prefixes by comparing masked tuples $(D \;\&\; M_p) == R_p$:
* Evaluates `/128` host routes, `/48`–`/64` network routes, and `::/0` default routes in `show ipv6 route` tables.
* Verifies the mandatory global command `ipv6 unicast-routing` before a router forwards IPv6 packets or evaluates static routes.
* Validates floating static routes (`ipv6 route <prefix> <next-hop> <AD>`) by confirming $\text{AD}_{\text{floating}} > \text{AD}_{\text{primary}}$.

---

## 5. Detailed Specifications of the 17 Dual-Stack Networking Question Categories

### Suite 1: Core Speed Drills

#### Category 1: Network Address (Network ID)
* **Objective**: Compute the base wire address from an arbitrary IP and prefix.
* **Boundary Pitfalls**: Includes valid unicast host addresses ending in `.0` or `.255` on `/16` to `/23` networks (e.g. `172.16.1.0/22` is a valid host IP, with network address `172.16.0.0/22`).

#### Category 2: Directed Broadcast Address
* **Objective**: Calculate the directed broadcast IP for a given subnet.
* **Deduction Steps**: Identify the interesting octet, find the block size, locate the next subnet boundary, and subtract 1.

#### Category 3: Usable Host Bounds
* **Objective**: Rapidly determine the First Usable Host, Last Usable Host, or the DHCP `default-router` Next-to-Last Usable IP commonly configured on Cisco routers.

#### Category 4: Mask / CIDR / 32-Bit Binary Conversion
* **Objective**: Convert seamlessly between prefix lengths (`/XX`), dotted-decimal masks (`255.255.X.X`), and 32-bit binary notation without decimal-to-binary scratch pads.

#### Category 5: Usable Host ($2^H - 2$) & Subnet Count ($2^S$) Calculation
* **Objective**: Calculate the total usable host capacity or number of subnets created when borrowing $S$ subnet bits from a classful boundary.

#### Category 6: Same Subnet Check (Layer 2 Direct Communication)
* **Objective**: Evaluate whether two hosts with identical or different subnet masks reside in the same Layer 2 broadcast domain and can communicate directly without a router.

---

### Suite 2: Applied Networking Scenarios

#### Category 7: Longest Prefix Match (LPM) Routing Table Lookup
* **Objective**: Parse a simulated `show ip route` exhibit and determine which next-hop IP or egress interface forwards a packet addressed to destination $X$.
* **Rules Tested**: $\text{LPM} \succ \text{Administrative Distance} \succ \text{Metric}$. Covers default route (`0.0.0.0/0`) fallback and non-matching boundary pitfalls.

#### Category 8: Multi-Site Subnet Design Lab (Nth Subnet & Interface IP)
* **Objective**: Given a major network allocation (e.g. `10.20.0.0/19`), subdivide into equal subnets and calculate the exact interface IP and mask for the $N$-th subnet or the first/last usable IP for a router interface.

#### Category 9: VLSM Capacity, Growth Buffer & Subnet Alignment
* **Objective**: Calculate the optimal subnet mask for a VLAN requiring $X$ hosts plus a $Y\%$ growth buffer. Conserve IP address space on WAN point-to-point links and identify invalid, misaligned subnet boundaries.

#### Category 10: Wildcard Mask & OSPF / Extended ACL Matching
* **Objective**: Calculate inverse wildcard masks and determine which IP addresses match specific Cisco IOS OSPF `network` statements or Extended ACL permit/deny statements.

#### Category 11: CIDR Route Summarization (Supernetting)
* **Objective**: Aggregate a list of 4, 8, or 16 contiguous subnets into the most specific single summary route (`IP/CIDR`) for BGP or OSPF route advertisement.

#### Category 12: Cisco IOS `Bad Mask` & Gateway/Subnet Mismatch Troubleshooting
* **Objective**: Analyze Cisco IOS configuration snippets and identify configuration faults: invalid subnet masks, overlapping router interfaces, or host/default-gateway subnet mismatches.

---

### Suite 3: IPv6 Addressing, Configuration & Routing Suite (13–17)

#### Category 13: IPv6 Address Compression & IOS Interface CLI (RFC 5952)
* **Objective**: Compress expanded 128-bit IPv6 addresses into canonical RFC 5952 form (or expand compressed forms) and validate `ipv6 address <addr>/<prefix>` interface configurations.
* **Rules Tested**: Leading-zero omission, single `::` zero-run collapsing with leftmost tie-breaking, prohibiting `::` on a single `0` hextet, and preserving trailing zeros.

#### Category 14: Modified EUI-64 & Dynamic IPv6 Assignment CLI
* **Objective**: Derive a 64-bit Modified EUI-64 Interface ID from a 48-bit MAC address and select the proper Cisco IOS interface assignment command.
* **Rules Tested**: Splitting the MAC address, inserting `FF:FE`, inverting the 7th U/L bit (`byte0 ^ 0x02`), and distinguishing `ipv6 address <prefix>/64 eui-64`, `ipv6 address autoconfig` (SLAAC), and `ipv6 address dhcp`.

#### Category 15: IPv6 Multi-Site Prefix Subnetting (`/48`–`/64`), `/127` Links & Subnet-Router Anycast
* **Objective**: Subdivide site prefixes across nibble boundaries (`/48`→`/52`, `/56`→`/60`, `/60`→`/64`) and non-nibble boundaries (`/50`→`/54`, `/56`→`/62`) to determine the $N$-th subnet and first usable unicast IP.
* **Boundary Pitfalls**: Reserving `::0` as the Subnet-Router Anycast address (selecting `::1` as the first usable host/interface IP), RFC 6164 `/127` point-to-point router links, and `/128` loopback migrations.

#### Category 16: IPv6 Static, Default (`::/0`), Floating Static Routing & LPM
* **Objective**: Configure IPv6 routing prerequisites and evaluate `show ipv6 route` tables to select the winning forwarding path.
* **Rules Tested**: Requiring `ipv6 unicast-routing`, configuring next-hop static, host (`/128`), default (`::/0`), and floating static routes ($\text{AD}_{\text{backup}} > \text{AD}_{\text{primary}}$), and resolving 128-bit Longest Prefix Match ($\text{LPM} \succ \text{AD} \succ \text{Metric}$).

#### Category 17: IPv6 Address Types & Scope CLI (`GUA` / `ULA` / `LLA` / `Multicast` / `Anycast`)
* **Objective**: Classify IPv6 addresses by prefix scope and choose valid Cisco IOS interface configurations for each role.
* **Scopes Tested**: `2000::/3` (Global Unicast), `FC00::/7` / `FD00::/8` (Unique Local), `FE80::/10` (Link-Local), `FF00::/8` (`FF02::1` All-Nodes, `FF02::2` All-Routers, `FF02::1:FF00:0/104` Solicited-Node Multicast), `::1/128` (Loopback), and Anycast routing concepts.

---

## 6. High-Speed Mental Math Engine: The "Magic Number" Method

To prepare candidates for high-speed operational and exam conditions, explanations eschew raw 32-bit binary dumps in favor of Cisco's **Magic Number (Block Size)** mental math framework:

```
                           [ Given IP & Prefix /n ]
                                      |
                     +----------------v---------------+
                     |   1. Octet Boundary Check      |
                     |      n mod 8 == 0 ?            |
                     +----------------+---------------+
                                      |
                    NO                |                YES (/8, /16, /24)
                     |                |                 |
     +---------------v--------------+ |   +-------------v--------------+
     | 2. Identify Interesting      | |   | Subnet falls cleanly on    |
     |    Octet: floor(n / 8) + 1   | |   | boundary. Magic Number = 1 |
     +---------------+--------------+ |   +----------------------------+
                     |                |
     +---------------v--------------+ |
     | 3. Calculate Magic Number:   | |
     |    256 - SubnetMaskOctet     | |
     +---------------+--------------+ |
                     |                |
     +---------------v--------------+ |
     | 4. Localize Subnet Interval: | |
     |    Find largest multiple K   | |
     |    where K * Magic <= IPOctet| |
     +---------------+--------------+ |
                     |                |
                     +----------------+
                                      |
                     +----------------v---------------+
                     | Output Network ID, Host Range, |
                     | Broadcast & Gateway Limits     |
                     +--------------------------------+
```

### Mental Math Steps:
1. **Octet Boundary Detection**: If prefix $n \in \{8, 16, 24\}$, the address falls cleanly on an octet boundary; no borrowing is required.
2. **Interesting Octet Identification**:
   $$\text{OctetIndex} = \lfloor n / 8 \rfloor + 1$$
   - `/8` ~ `/15` $\rightarrow$ 2nd Octet
   - `/16` ~ `/23` $\rightarrow$ 3rd Octet
   - `/24` ~ `/30` $\rightarrow$ 4th Octet
3. **Magic Number (Block Size) Deduction**:
   $$\text{MagicNumber} = 256 - \text{MaskOctetValue}$$
4. **Subnet Interval Localization**:
   Given host octet value $V$, find multiplier $K = \lfloor V / \text{MagicNumber} \rfloor$:
   $$\text{SubnetBaseOctet} = K \times \text{MagicNumber}$$
   $$\text{NextSubnetBaseOctet} = (K + 1) \times \text{MagicNumber}$$
   $$\text{BroadcastOctet} = \text{NextSubnetBaseOctet} - 1$$

---

## 7. Internationalization (i18n) Architecture

The application provides instantaneous tri-lingual switching across English (`EN`), Japanese (`JA`), and Chinese (`ZH`):

* **Parameterized Dictionary Interpolation**: All UI strings, terminal headers, question templates, and step-by-step mental math explanations are stored as functions that accept dynamic network parameters.
* **In-Place Reactive Re-Rendering**: Language changes trigger immediate in-place DOM updates without re-generating the active question, resetting streak metrics, or triggering page reloads.

### Core Terminology Comparison Matrix

| Concept | English (Cisco Global) | Japanese (Cisco JA) | Chinese (Simplified) |
| :--- | :--- | :--- | :--- |
| **Network Address** | Network Address | ネットワークアドレス | 网络地址 |
| **Directed Broadcast** | Directed Broadcast Address | ディレクテッドブロードキャスト | 定向广播地址 |
| **First Usable Host** | First Usable Host | 最初の使用可能ホスト | 第一个可用主机 |
| **Last Usable Host** | Last Usable Host | 最後の使用可能ホスト | 最后一个可用主机 |
| **Magic Number** | Magic Number (Block Size) | マジックナンバー (ブロックサイズ) | 魔术数字 (步长/块大小) |
| **Interesting Octet** | Interesting Octet | 着目オクテット | 关键字节 |
| **Longest Prefix Match** | Longest Prefix Match (LPM) | 最長一致 (LPM) | 最长前缀匹配 |
| **Admin Distance** | Administrative Distance (AD) | アドミニストレーティブディスタンス | 管理距离 |
| **Wildcard Mask** | Wildcard Mask | ワイルドカードマスク | 反掩码 / 通配符掩码 |
| **Route Summarization**| Route Summarization | ルート集約 | 路由汇总 |
| **Same Subnet Check** | Same Subnet Check | 同一サブネット判定 | 同子网判定 |
| **Global Unicast** | Global Unicast Address (GUA) | グローバルユニキャストアドレス (GUA) | 全局单播地址 (GUA) |
| **Unique Local** | Unique Local Address (ULA) | ユニークローカルアドレス (ULA) | 唯一本地地址 (ULA) |
| **Link-Local** | Link-Local Address (LLA) | リンクローカルアドレス (LLA) | 链路本地地址 (LLA) |
| **Modified EUI-64** | Modified EUI-64 | 修正 EUI-64 | 改进型 EUI-64 |
| **Solicited-Node Multicast** | Solicited-Node Multicast | 要請ノードマルチキャスト | 被请求节点组播 |
| **`ipv6 unicast-routing`** | `ipv6 unicast-routing` (IPv6 Routing Enable) | `ipv6 unicast-routing` (IPv6 ルーティング有効化) | `ipv6 unicast-routing` (启用 IPv6 路由) |

---

## 8. UI/UX & Interactive Exhibit Engineering (v3.2.1 Minimalist Eye-Care Overhaul)

### 8.1 Eye-Friendly Color Themes (`localStorage` Persisted) & Adaptive `cli-exhibit` Blocks
To reduce eye strain during extended study sessions in varying ambient lighting, v3.2.1 introduces three curated color palettes persisted via `localStorage`:
- **Soft Nord Dark (Default)**: Low-glare slate-blue dark palette with warm off-white text and ice-blue accents for extended evening practice.
- **Warm Sepia Paper**: E-reader warm paper palette with deep charcoal ink and forest sage accents for daytime reading comfort.
- **Clean Daylight**: Crisp cloud-gray light theme with soft indigo accents.

**Theme-Adaptive Cisco IOS Terminal Exhibits (`cli-exhibit`)**:
- Renders `Router# show ip route` and `Router# show ipv6 route` outputs with authentic protocol codes (`C`, `S`, `O`, `D`, `B`, `S*`, `L`), interface configuration blocks (`ipv6 unicast-routing`, `ipv6 address`, `ipv6 route`), and diagnostic `% Bad mask` alerts in fixed-width typography.
- Surface, border, and syntax highlight tokens adapt to the active theme so light themes (**Warm Sepia Paper** and **Clean Daylight**) avoid harsh high-contrast black terminal boxes.

### 8.2 Two-Tier Topic Navigation, Slim Header & 1-Click Mode Pills
- **Two-Tier Topic Navigation**: Replaces the 22-item monolithic category dropdown with a 4-track segmented tab bar (**All Mixed**, **IPv4 Core 1–6**, **IPv4 Applied 7–12**, **IPv6 Suite 13–17**) plus an on-demand row of concise sub-topic pill chips.
  - The sub-topic chip row remains hidden when **All Mixed** is selected to minimize visual clutter.
  - Selecting **IPv6 Suite 13–17** automatically hides the IPv4 Class A/B/C scope selector so only relevant controls are displayed.
- **Slim Header & Compact Statistics**: Consolidates streak, attempt count, and accuracy into a compact inline header statistics pill alongside the language and theme controls.
- **1-Click Mode Pills**: Dedicated **Flashcard Mode** and **Stopwatch Timer** toggle pills sit directly in the control bar for instant switching without nested menus.

### 8.3 Dual Input System & Keyboard Workflows
- **Multiple Choice Mode**: 4 options rendered with keyboard hotkeys `[A]`, `[B]`, `[C]`, `[D]` (and numerical equivalents `[1]`, `[2]`, `[3]`, `[4]`).
- **Flexible Text Input**: Tolerant parser accepting IPv4 CIDR notation (`10.0.1.0/24`), IPv4 IP/Mask notation (`10.0.1.0 255.255.255.0`), and RFC 5952 / expanded IPv6 notation.
- **Flashcard Mode**: Pure mental math mode for rapid 10-second drill loops.
- **Keyboard Navigation**:
  - `[Enter]`: Submits typed answers or advances to the next question.
  - `[Space]`: Reveals solution breakdown in Flashcard mode.

### 8.4 Anti-Jitter Viewport Stability
- Submitting an answer or toggling explanations locks the input container height and smoothly animates the explanation drawer below.
- Built-in **350ms keydown debounce** prevents accidental double-submissions when holding down `[Enter]`.

### 8.5 Unified Collapsible Quick-Reference Drawer (`[IPv4]` / `[IPv6]`)
Replaces the prior dual-drawer layout with a **Single Collapsible Quick-Reference Drawer** organized under internal **`[IPv4]`** and **`[IPv6]`** tabs:
- **Context-Aware Auto-Switch & Manual Pinning**: The active drawer tab automatically follows the current question's IP family (`[IPv4]` for Categories 1–12, `[IPv6]` for Categories 13–17) unless manually pinned by the user.

1. **`[IPv4]` Multi-Octet Magic Number Tab (`/8` – `/32`)**:
   - Prefix Length (`/XX`)
   - Subnet Mask (`255.X.X.X`)
   - Borrowed Bits ($S$)
   - Magic Number (Block Size)
   - Usable Hosts ($2^H - 2$)
   - Wildcard Byte
2. **`[IPv6]` Prefix, EUI-64 & Routing CLI Tab**:
   - **RFC 5952 Compression Checklist**: Leading-zero omission, single `::` longest-run collapse (leftmost tie-break), single-zero retention, and trailing-zero preservation.
   - **Prefix & Boundary Reference**: Nibble (`/52`, `/56`, `/60`, `/64`) and non-nibble (`/50`→`/54`, `/56`→`/62`) stepping rules, `::0` Subnet-Router Anycast vs `::1` first usable unicast, `/127` RFC 6164 p2p links, and `/128` loopback routes.
   - **Modified EUI-64 Bit-Flip Guide**: 48-bit MAC split, `FF:FE` insertion, and 7th-bit inversion (`byte0 ^ 0x02`).
   - **Address Scopes & IOS CLI Syntax**: `2000::/3` (GUA), `FC00::/7` / `FD00::/8` (ULA), `FE80::/10` (LLA), `FF00::/8` (`FF02::1`, `FF02::2`, `FF02::1:FF00:0/104`), `ipv6 unicast-routing`, `ipv6 address`, and `ipv6 route` (static, `::/0` default, and floating static AD).
