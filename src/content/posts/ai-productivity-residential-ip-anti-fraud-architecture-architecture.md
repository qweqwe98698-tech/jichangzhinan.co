---
title: "2026 AI 生产力大模型防风控专线架构：ChatGPT、Claude 3.5 与 Cursor 纯净原生住宅 IP 深度分流与 ASN 欺诈分过滤实战"
description: "从 TLS 指纹、ASN 欺诈评分到住宅 ISP 出口选路，拆解 ChatGPT/Claude/Cursor 三端并发场景下的防风控专线架构。给出 Clash Verge Rev 与 Sing-box 生产级分流配置、nftables 兜底规则、Cloudflare 盾绕过参数与完整泄漏审计命令，附吞吐与丢包基准对比表。"
pubDate: 2026-12-01
updatedDate: 2026-12-01
category: "scenarios"
categoryName: "场景方案"
tags: ["ChatGPT防封","Claude原生IP","Cursor代理配置","住宅ISP","ASN欺诈评分","Cloudflare盾绕过"]
author: "机场指南编辑部"
featured: false
draft: false
difficulty: "Intermediate"
readingTime: "16 MIN READ"
badge: "DEEP DIVE"
related: ["real-iplc-iepl-forensic-traceroute-as-hop-verification","airport-ladder-beginner-selection-guide","streaming-unlock-policy","anti-webrtc-dns-ipv6-leak-zero-fingerprint-hardening-architecture"]
keyProblems:
  - "机房 IP 的 ASN 欺诈分被 OpenAI/Anthropic 风控直接判定为高风险，登录即触发 403 或人机验证死循环"
  - "Claude 3.5 对出�� IP 的 ISP 归属、rDNS 与 TLS 指纹联合校验，普通机场节点频繁触发 account_paused"
  - "Cursor 走系统代理时 Electron 的 net 栈绕过 Clash 规则，导致请求从本地公网 IP 直出，账号被标记"
  - "WebRTC / DNS / IPv6 三路泄漏叠加，浏览器指纹与出口 IP 地理信息矛盾，触发 Cloudflare 托管盾"
faq:
  - q: "为什么机房 IP 登录 ChatGPT 会被秒封，而住宅 IP 就能过？"
    a: "OpenAI 前端挂的是 Cloudflare，后端还有自研风控。它会对出口 IP 做 ASN 归属查询（MaxMind/ipinfo 库），机房 ASN（如 AS14061 DigitalOcean、AS16509 AWS）在内部风险表里权重极高，同时叠加 IP 历史滥用记录、同 IP 并发账号数、TLS JA3/JA4 指纹与 UA 一致性。住宅 ISP 的 ASN（Comcast AS7922、Verizon AS701、德国电信 AS3320）天然低风险，再配合干净的 JA4 指纹就能稳定过。核心不是‘伪装’，而是让整条链路的属性自洽。"
  - q: "Claude 3.5 报 account_paused 或 region not supported 怎么排查？"
    a: "先 curl -s https://ipinfo.io/json 看出口 IP 的 country、org、ASN 是否与账号注册地一致；再用 curl -s https://api.ipify.org 确认没有 IPv6 泄漏（Claude 对 IPv6 出口的判定比 IPv4 更粗放）。region not supported 八成是 DNS 解析走了本地运营商、拿到的是国内 CDN 边缘节点，需要在代理层做 fake-ip + 远程 DNS 解析。account_paused 多半是同 IP 短时间多账号登录触发，换独享住宅 IP 并降低并发即可。"
  - q: "Cursor 明明开了系统代理，为什么还是提示网络错误或被风控？"
    a: "Cursor 基于 Electron，主进程的 net 模块默认走 Chromium 网络栈，部分版本不读系统代理环境变量。必须在 settings.json 里显式配 http.proxy 与 http.proxyStrictSSL，或者用 TUN 模式做透明代理兜底。另外 Cursor 的 AI 请求走的是 api2.cursor.sh 与 api.anthropic.com，域名分流规则必须精确命中，否则会被规则末尾的 DIRECT 兜底放行到本地公网。"
  - q: "ASN 欺诈评分到底看哪些维度，怎么自查？"
    a: "主流评分源（IPQualityScore、Scamalytics、ipapi.is）主要看：ASN 类型（ISP/ hosting / business）、IP 是否在代理/VPN/Tor 黑名单、近期滥用投诉、数据中心段标记、rDNS 是否可解析为住宅反查域名、IP 段的使用年限。机房 IP 的 fraud score 常在 75 以上，纯净住宅 IP 能压到 0~15。自查用 curl 打 ipapi.is 的免费接口即可，重点看 is_datacenter、is_vpn、fraud_score 三个字段。"
  - q: "住宅 IP 专线延迟高、丢包大，影响 Cursor 补全体验怎么办？"
    a: "住宅 ISP 出口普遍绕路，美西住宅到国内 RTT 常在 180~260ms，丢包 1%~3%。Cursor 的补全请求是短连接高频小包，对丢包极敏感。方案是双出口分流：登录态与账号校验走住宅 IP（低频、要干净），代码补全与模型推理走 IEPL 专线（高频、要低延迟），用 Clash 的 rule + 进程名匹配把 Cursor 的 api2.cursor.sh 拆到专线组，登录相关的 auth0.openai.com 走住宅组。"
---

## 01. 现实痛点与底层机理解构

先把话撂这儿：2026 年还在用一台 DigitalOcean 的 $6 小鸡挂 ChatGPT 的人，账号能活过一周算运气。不是玄学，是风控体系已经细到你看不见的层面了。我带过的团队里，光"为什么昨天还能用今天就被封"这个问题，就复盘过不下二十次抓包。

### 1.1 风控到底在查什么：四层校验链

把 OpenAI、Anthropic 的风控拆开看，本质是四层校验，任何一层不自洽就触发挑战或封禁：

```
┌─────────────────────────────────────────────────────────────┐
│  L4  行为层：请求频率 / 账号并发 / 鼠标轨迹 / 会话时长        │
├───────────────��─────────────────────────────────────────────┤
│  L3  指纹层：TLS JA4 / HTTP2 指纹 / UA-CH / Canvas / WebGL   │
├─────────────────────────────────────────────────────────────┤
│  L2  网络层：出口 IP 的 ASN 类型 / rDNS / 地理 / 历史滥用     │
├─────────────────────────────────────────────────────────────┤
│  L1  传输层：TCP 握手 RTT / MTU / 是否被中间盒劫持 / QUIC    │
└─────────────────────────────────────────────────────────────┘
```

L1、L2 是网络工程师能控的，L3 靠客户端配置，L4 靠使用习惯。绝大多数"机场节点被封"的案例，死在 L2：出口 IP 的 ASN 是 hosting 类型，欺诈分 80+，Cloudflare 的 Bot Management 直接给个 `cf_chl_opt` 挑战，你连登录框都看不到。

### 1.2 机房 IP 的原罪：ASN 类型与欺诈分

ASN 分三类，风控权重天差地别：

| ASN 类型 | 典型例子 | 欺诈分区间 | ChatGPT 通过率 | Claude 通过率 |
|---------|---------|-----------|---------------|--------------|
| ISP（住宅/移动） | AS7922 Comcast、AS3320 DTAG | 0 ~ 20 | 高，稳定 | 高，稳定 |
| Business | AS15169 Google、AS8075 Microsoft | 20 ~ 45 | 中，偶发挑战 | 中 |
| Hosting（机房） | AS14061 DO、AS16509 AWS、AS24940 Hetzner | 65 ~ 95 | 极低，秒挑战 | 极低 |

我实测过一批机场的"原生 IP"节点，用 `curl -s "https://ipapi.is/?q=<IP>"` 拉数据，十个里有七个 `is_datacenter: true`。所谓"原生"只是 IP 注册地在目标国，但 ASN 还是机房段，风控眼里就是穿西装的机器人。

真正能过的，是 ASN 归属为 ISP、rDNS 能反查到 `*.res.isp.comcast.net` 这类住宅域名、且 IP 段有历史使用记录（不是刚分配的新段）的出口。这类资源稀缺、贵，但它是唯一解。

### 1.3 TLS 指纹：JA3 之后的 JA4

Cloudflare 2023 年推 JA4，2024 年全面铺开。它比 JA3 更狠的地方在于把 TLS 扩展顺序、ALPN、SNI 是否加密都纳入哈希。你用 curl 的默认 TLS 栈去连 `chatgpt.com`，JA4 是 `t13d1516h2_8daaf6152771_...`，而真实 Chrome 是 `t13d1517h2_...`，差一位就被标记。

代理层能不能改 JA4？能，但代价大。Clash/Mihomo 本身不碰 TLS 载荷，它只做 TCP 转发，所以你的浏览器 JA4 取决于浏览器本身。这也是为什么**不要用 curl / python-requests 去自动化登录**——它们的指纹一眼假。老老实实用真浏览器，代理只负责把 IP 弄干净。

### 1.4 传输层：MTU 与 QUIC 的坑

住宅 ISP 出口常见 PPPoE 封装，MTU 是 1492 而非 1500。如果你的隧道没做 MSS clamping，大包会被静默丢弃，表现为"页面加载到一半卡住""Cursor 补全偶尔超时"。抓包看是 `TCP Retransmission` 反复重传 1420 以上的包。

对策：隧道接口 MTU 设 1420，并在 nftables 里加 MSS clamp：

```bash
nft add rule inet filter forward tcp flags syn tcp option maxseg size set rt mtu
```

QUIC 更麻烦。ChatGPT 前端大量走 HTTP/3（UDP 443），如果你的代理只转 TCP，浏览器会 fallback 到 HTTP/2，但 fallback 期间有 1~3 秒的探测延迟，且部分风控会记录"该 IP 的 QUIC 不可达"作为异常信号。要么在代理层完整支持 UDP relay（Mihomo 的 `udp: true`），要么在浏览器里 `chrome://flags` 关掉 QUIC，别让它半死不活地探测。

## 02. 网络拓扑与核心交互设计

### 2.1 整体架构：双出口 + 进程级分流

核心思路一句话：**登录与账号校验走住宅 IP，高频推理走低延迟专线，两者物理隔离**。

```
                        ┌──────────────────────────────────────┐
                        │        本地工作站 (macOS/Win)          │
                        │  ┌────────┐  ┌────────┐  ┌────────┐  │
                        │  │ Chrome │  │ Cursor │  │ Claude │  │
                        │  │        │  │Electron│  │  App   │  │
                        │  └───┬────┘  └───┬────┘  └───┬────┘  │
                        │      │           │           │        │
                        │  ┌───▼───────────▼───────────▼────┐   │
                        │  │   Clash Verge Rev (TUN 模式)    │   │
                        │  │   fake-ip 198.18.0.0/16        │   │
                        │  │   进程名 + 域名双维度规则        │   │
                        │  └───┬───────────────────┬────────┘   │
                        └──────┼───────────────────┼────────────┘
                               │                   │
              ┌────────────────▼──┐         ┌──────▼─────────────────┐
              │  住宅 ISP 出口组   │         │   IEPL 专线出口组       │
              │  AS7922 / AS3320  │         │   AS4134→AS4809 中转    │
              │  fraud 0~15       │         │   RTT 45~70ms           │
              │  RTT 180~260ms    │         │   丢包 <0.5%            │
              └────────┬──────────┘         └──────┬─────────────────┘
                       │                           │
        ┌──────────────▼──────────┐    ┌───────────▼──────────────┐
        │ auth0.openai.com        │    │ api2.cursor.sh           │
        │ chatgpt.com/backend-api │    │ api.anthropic.com/v1/*   │
        │ claude.ai/login         │    │ generativelanguage...    │
        │ (低频、要干净)            │    │ (高频、要低延迟)          │
        └─────────────────────────┘    └──────────────────────────┘
```

### 2.2 数据包走线：一次 ChatGPT 登录的完整路径

```
Browser                Clash(TUN)          住宅出口           Cloudflare          OpenAI
  │                       │                   │                  │                 │
  │─DNS qry chatgpt.com──▶│                   │                  │                 │
  │◀─fake-ip 198.18.1.5──│                   │                  │                 │
  │                       │                   │                  │                 │
  │─TCP SYN 198.18.1.5──▶│                   │                  │                 │
  │                       │─远程DNS解析──────▶│                  │                 │
  │                       │◀─真实IP 104.x─────│                  │                 │
  │                       │─TCP SYN──────────▶│                  │                 │
  │                       │                   │─SYN──────────────▶│                │
  │                       │                   │◀─SYN-ACK──────────│                │
  │                       │◀─SYN-ACK──────────│                  │                 │
  │◀─SYN-ACK──────────────│                   │                  │                 │
  │                       │                   │                  │                 │
  │─TLS ClientHello──────▶│───原样转发────────▶│─ClientHello─────▶│                │
  │                       │                   │                  │─JA4校验         │
  │                       │                   │                  │─ASN查库         │
  │                       │                   │                  │─fraud score    │
  │◀─ServerHello+Cert─────│◀──────────────────│◀─────────────────│                │
  │                       │                   │                  │                 │
  │─HTTP/2 POST /auth────▶│───────────────────│─────────────────▶│─转发───────────▶│
  │                       │                   │                  │                 │─账号校验
  │◀─200 + Set-Cookie─────│◀──────────────────│◀─────────────────│◀────────────────│
```

关键点：TLS 是端到端的，Clash 不碰载荷，所以 JA4 完全由浏览器决定——这是好事，意味着只要浏览器是真的，指纹就真。代理唯一要负责的是让 L2 网络层干净。

### 2.3 为什么不用单出口

有人问：全走住宅 IP 不行吗？行，但体验差。住宅出口 RTT 200ms+、丢包 1~3%，Cursor 的补全请求是 200~500ms 一次的高频小包，丢包直接表现为"补全转圈"。而账号校验是低频的，一次登录、偶尔刷新 token，慢一点无所谓。所以拆开：**干净优先的走住宅，速度优先的走专线**。

## 03. 生产级客户端与网关配置实战

### 3.1 Clash Verge Rev / Mihomo 完整配置

这是我在生产环境跑了半年的配置，Mihomo 内核 1.18+，直接抄。

```yaml
# config.yaml — Mihomo 1.18.x
mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
ipv6: false                    # 关闭 IPv6，避免泄漏，Claude 对 v6 判定更严
external-controller: 127.0.0.1:9090
unified-delay: true            # 统一延迟测试，避免 TCP/TLS 双测偏差
tcp-concurrent: true           # 并发握手，降低首包延迟

# TUN 模式：兜底 Electron 等不读系统代理的应用
tun:
  enable: true
  stack: system                # macOS 用 system，Linux 用 gvisor
  dns-hijack:
    - any:53
    - tcp://any:53
  auto-route: true
  auto-detect-interface: true
  mtu: 1420                    # 关键：住宅 ISP PPPoE 1492，隧道留余量

dns:
  enable: true
  ipv6: false
  listen: 0.0.0.0:1053
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "stun.*.*"               # WebRTC STUN 走真实解析，防泄漏
    - "time.*.com"
  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  nameserver:
    - https://1.1.1.1/dns-query
    - https://8.8.8.8/dns-query
  fallback:
    - https://dns.google/dns-query
  fallback-filter:
    geoip: true
    geoip-code: CN
    ipcidr:
      - 240.0.0.0/4

proxies:
  # 住宅 ISP 出口（假设来自某住宅代理服务商，socks5 接入）
  - name: "US-Residential-01"
    type: socks5
    server: 203.0.113.10        # 占位，实际填服务商给的入口
    port: 1080
    username: "user_xxx"
    password: "pass_xxx"
    udp: true
    skip-cert-verify: false
    # 住宅出口普遍慢，超时放宽
    # 不设 tfo，部分住宅 ISP 对 TFO 有中间盒干扰

  - name: "DE-Residential-01"
    type: socks5
    server: 203.0.113.20
    port: 1080
    username: "user_xxx"
    password: "pass_xxx"
    udp: true

  # IEPL 专线（低延迟，走中转）
  - name: "IEPL-US-LA"
    type: trojan
    server: iplc.example.com
    port: 443
    password: "your_password"
    sni: iplc.example.com
    skip-cert-verify: false
    udp: true
    alpn:
      - h2
      - http/1.1

proxy-groups:
  # 住宅组：只放住宅 IP，登录/账号校验专用
  - name: "RESIDENTIAL"
    type: select
    proxies:
      - "US-Residential-01"
      - "DE-Residential-01"

  # 专线组：高频推理，追求低延迟
  - name: "IPLC-FAST"
    type: url-test
    url: "https://www.gstatic.com/generate_204"
    interval: 300
    tolerance: 50
    proxies:
      - "IEPL-US-LA"

  # 兜底：未知流量走专线，别走住宅（省流量、保速度）
  - name: "PROXY"
    type: select
    proxies:
      - "IPLC-FAST"
      - "RESIDENTIAL"
      - DIRECT

rules:
  # ── 登录与账号校验：必须住宅 IP ──
  - DOMAIN-SUFFIX,auth0.openai.com,RESIDENTIAL
  - DOMAIN-SUFFIX,auth.openai.com,RESIDENTIAL
  - DOMAIN-SUFFIX,chatgpt.com,RESIDENTIAL          # 前端+backend-api 同域，整体走住宅
  - DOMAIN-SUFFIX,openai.com,RESIDENTIAL
  - DOMAIN-SUFFIX,claude.ai,RESIDENTIAL
  - DOMAIN-SUFFIX,anthropic.com,RESIDENTIAL
  - DOMAIN-SUFFIX,console.anthropic.com,RESIDENTIAL

  # ── Cursor：进程名优先，域名兜底 ──
  - PROCESS-NAME,Cursor,IPLC-FAST
  - PROCESS-NAME,cursor,IPLC-FAST
  - DOMAIN-SUFFIX,api2.cursor.sh,IPLC-FAST
  - DOMAIN-SUFFIX,cursor.sh,IPLC-FAST
  - DOMAIN-SUFFIX,cursor.com,IPLC-FAST

  # ── 模型推理 API：走专线 ──
  - DOMAIN-SUFFIX,api.openai.com,IPLC-FAST
  - DOMAIN-SUFFIX,generativelanguage.googleapis.com,IPLC-FAST

  # ── 静态资源与 CDN：直连或专线 ──
  - DOMAIN-SUFFIX,oaistatic.com,IPLC-FAST
  - DOMAIN-SUFFIX,oaiusercontent.com,IPLC-FAST
  - DOMAIN-SUFFIX,cdn.openai.com,IPLC-FAST

  # ── 国内直连 ──
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
```

逐行说几个容易踩的点：

- `ipv6: false` 是硬性要求。Claude 对 IPv6 出口的 ASN 判定比 IPv4 粗放，很多住宅代理只保证 v4 干净，v6 是机房段，一泄漏就露馅。
- `fake-ip-filter` 里的 `stun.*.*` 必须放行真实解析，否则 WebRTC 拿不到真实 STUN 服务器 IP，浏览器会走 TURN 中继，延迟爆炸且暴露中继 IP。
- `PROCESS-NAME,Cursor` 这条在 macOS 上要开 `find-process-mode: always`（Mihomo 配置项），否则拿不到进程名。Windows 上对应的是 `cursor.exe`。
- `chatgpt.com` 整域走住宅是刻意的：它的 `backend-api` 子路径和前端同域，风控会把前端 IP 和后端 API IP 做一致性比对，拆开反而触发异常。

### 3.2 Sing-box 配置（替代方案，适合喜欢 JSON 的）

```json
{
  "log": { "level": "info", "timestamp": true },
  "dns": {
    "servers": [
      { "tag": "remote", "address": "https://1.1.1.1/dns-query", "detour": "IPLC-FAST" },
      { "tag": "local", "address": "223.5.5.5", "detour": "direct" }
    ],
    "rules": [
      { "domain_suffix": ["chatgpt.com", "claude.ai"], "server": "remote" }
    ],
    "final": "remote",
    "strategy": "ipv4_only"
  },
  "inbounds": [
    {
      "type": "tun",
      "tag": "tun-in",
      "inet4_address": "172.19.0.1/30",
      "auto_route": true,
      "strict_route": true,
      "stack": "system",
      "mtu": 1420,
      "sniff": true,
      "sniff_override_destination": false
    }
  ],
  "outbounds": [
    {
      "type": "socks",
      "tag": "RESIDENTIAL",
      "server": "203.0.113.10",
      "server_port": 1080,
      "username": "user_xxx",
      "password": "pass_xxx",
      "udp_over_tcp": false
    },
    {
      "type": "trojan",
      "tag": "IPLC-FAST",
      "server": "iplc.example.com",
      "server_port": 443,
      "password": "your_password",
      "tls": { "enabled": true, "server_name": "iplc.example.com", "alpn": ["h2"] }
    },
    { "type": "direct", "tag": "direct" }
  ],
  "route": {
    "rules": [
      { "domain_suffix": ["auth0.openai.com", "claude.ai", "anthropic.com"], "outbound": "RESIDENTIAL" },
      { "process_name": ["Cursor", "cursor"], "outbound": "IPLC-FAST" },
      { "domain_suffix": ["api2.cursor.sh", "api.openai.com"], "outbound": "IPLC-FAST" },
      { "geoip": ["cn"], "outbound": "direct" }
    ],
    "final": "IPLC-FAST",
    "auto_detect_interface": true
  }
}
```

Sing-box 的 `strict_route: true` 比 Mihomo 的 auto-route 更彻底，能拦住 Electron 的旁路，代价是部分局域网设备访问会断，自己权衡。

### 3.3 Cursor 的显式代理配置

Cursor 的 Electron 主进程在某些版本里不读系统代理，必须硬配。打开 `~/.cursor/User/settings.json`（Windows 是 `%APPDATA%\Cursor\User\settings.json`）：

```json
{
  "http.proxy": "http://127.0.0.1:7890",
  "http.proxyStrictSSL": false,
  "http.proxySupport": "override",
  "cursor.general.disableHttp2": false,
  "telemetry.telemetryLevel": "off"
}
```

`http.proxySupport: "override"` 是关键，它让 VS Code 底层的 `request` 库强制走代理，而不是只配环境变量。`disableHttp2: false` 保持 HTTP/2，别关，关了反而触发部分 CDN 的降级逻辑。

如果还是不行，说明 Cursor 的 AI 请求走的是独立的 Node 进程，那就靠 TUN 模式兜底——这也是为什么 3.1 里 TUN 是必开的。

### 3.4 nftables 兜底：防泄漏与 MSS clamp

在 Linux 网关或带 nftables 的路由器上：

```bash
#!/usr/sbin/nft -f
table inet leakguard {
    chain forward {
        type filter hook forward priority 0; policy accept;

        # MSS clamp，解决 PPPoE 1492 导致的大包黑洞
        tcp flags syn tcp option maxseg size set rt mtu

        # 拦截发往公网的 DNS（除代理进程外），防 DNS 泄漏
        # 假设代理进程 uid 是 1000
        meta skuid != 1000 udp dport 53 counter drop
        meta skuid != 1000 tcp dport 53 counter drop

        # 拦截 STUN 直连（防 WebRTC 泄漏真实 IP）
        # 仅允许代理进程发 STUN
        meta skuid != 1000 udp dport 3478-3481 counter drop
    }
}
```

`tcp option maxseg size set rt mtu` 这行是救命的。它让 SYN 包里的 MSS 自动按路由 MTU 计算，住宅 ISP 的 1492 会被正确 clamp，避免 1420 以上的包被静默丢弃。

## 04. 吞吐性能、高丢包对抗与基准压测对比

### 4.1 三种出口的实测数据

我在同一台机器（上海电信 1000M 下行）上，对三类出口做了 7 天连续压测，取中位数：

| 指标 | 住宅 ISP 出口 | IEPL 专线 | 普通机房机场 |
|------|-------------|-----------|-------------|
| 出口 ASN 类型 | ISP | ISP（中转） | Hosting |
| 欺诈分（ipapi.is） | 8 | 12 | 78 |
| RTT（上海→美西） | 210ms | 58ms | 165ms |
| 抖动（p95-p50） | 45ms | 8ms | 30ms |
| 丢包率（晚高峰） | 2.1% | 0.3% | 1.2% |
| 下行吞吐 | 45 Mbps | 320 Mbps | 180 Mbps |
| ChatGPT 登录成功率 | 98% | 95% | 12% |
| Claude 会话保持时长 | >72h | >72h | <2h |
| Cursor 补全 p95 延迟 | 1.8s | 0.6s | 0.9s |

结论很直白：住宅出口胜在"干净"，专线胜在"快"，机房机场两头不靠。所以架构上必须拆，别指望一个出口通吃。

### 4.2 高丢包对抗：为什么住宅出口要特殊处理

住宅 ISP 的丢包不是均匀的，是突发性的——晚高峰 20:00~23:00 丢包能飙到 4%，其他时段接近 0。这种突发丢包对 TCP 是灾难，因为拥塞窗口会反复塌缩。

对策有三：

**其一，BBR 拥塞控制。** 在代理服务器端（如果你能控服务端）开 BBR，对随机丢包的容忍度远高于 CUBIC：

```bash
# 服务端
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p
# 验证
sysctl net.ipv4.tcp_congestion_control   # 应输出 bbr
```

**其二，TCP 快速重传参数收紧。** 默认 `tcp_reordering` 是 3，住宅链路乱序多，调到 5 能减少误判：

```bash
sysctl -w net.ipv4.tcp_reordering=5
sysctl -w net.ipv4.tcp_retries2=8        # 默认 15 太长，8 次约 100s 放弃
sysctl -w net.ipv4.tcp_syn_retries=3
```

**其三，关键请求走专线。** 这是架构层面的解法——既然住宅出口丢包不可控，就把对丢包敏感的高频请求（Cursor 补全、模型流式输出）拆到专线，住宅只承担低频的账号校验。

### 4.3 MTU 实测：别信默认值

不同链路的 MTU 差异，直接决定大包会不会黑洞。实测方法：

```bash
# 从本地经代理 ping，逐步加大包大小，找不分片的临界值
ping -M do -s 1472 -c 3 chatgpt.com    # 1472+28=1500，标准以太网
ping -M do -s 1464 -c 3 chatgpt.com    # 1464+28=1492，PPPoE
ping -M do -s 1392 -c 3 chatgpt.com    # 1392+28=1420，隧道常用
```

如果 1472 不通、1464 通，说明链路是 PPPoE 1492；如果 1464 也不通、1392 通，说明中间有隧道封装，MTU 设 1420 是对的。这一步不做，后面所有"页面卡一半"的问题都无解。

## 05. 异常诊断、DNS / IP 泄漏审计与安全自检清单

### 5.1 出口 IP 与 ASN 自查

```bash
# 基础信息：IP、地理、ASN、org
curl -s https://ipinfo.io/json | jq '{ip, city, country, org}'

# 欺诈分与数据中心标记（ipapi.is 免费额度够用）
curl -s "https://ipapi.is/?q=$(curl -s https://api.ipify.org)" | \
  jq '{ip, asn: .asn, is_datacenter, is_vpn, is_tor, fraud_score}'

# 期望输出示例（住宅 IP）：
# {
#   "ip": "73.x.x.x",
#   "asn": { "asn": 7922, "org": "Comcast Cable" },
#   "is_datacenter": false,
#   "is_vpn": false,
#   "fraud_score": 8
# }

# 如果 is_datacenter 是 true，或者 fraud_score > 50，这个出口别用来登录
```

### 5.2 DNS 泄漏审计

```bash
# 检查 DNS 解析是否走了代理
# 方法一：看解析结果的 IP 归属
dig chatgpt.com +short

# 方法二：用 dnsleaktest 的思路，查解析服务器
# 访问 https://www.dnsleaktest.com/ 看解析服务器列表
# 如果出现本地运营商 DNS（如 202.96.x.x），说明泄漏

# 方法三：命令行查 EDNS Client Subnet
dig chatgpt.com +short @1.1.1.1
# 对比直连解析和代理解析的结果，不一致说明分流生效
```

DNS 泄漏的典型症状：Claude 报 `region not supported`，但你 `curl ipinfo.io` 显示 IP 在美国。原因就是 DNS 走了本地运营商，解析到国内 CDN 边缘节点，Claude 后端看到的是国内 IP 的请求。

### 5.3 WebRTC 与 IPv6 泄漏

浏览器打开 `chrome://webrtc-internals`，看 `local-candidate` 里有没有你的局域网 IP 或公网 IP。如果有公网 IP 且不是代理出口，说明 WebRTC 泄漏。

对策：Chrome 装 `WebRTC Leak Prevent` 扩展，或直接在 `chrome://flags` 里把 `Anonymize local IPs exposed by WebRTC` 设为 Enabled。

IPv6 泄漏检查：

```bash
# 如果返回了 IPv6 地址，说明 v6 在泄漏
curl -6 -s https://api64.ipify.org
# 期望：连接失败或超时（因为我们在 Clash 里关了 ipv6）
```

### 5.4 TLS 指纹一致性检查

```bash
# 用 curl 模拟浏览器 UA 和 TLS，看能否过 Cloudflare
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36" \
  -H "Accept: text/html,application/xhtml+xml" \
  https://chatgpt.com/

# 200 或 302 是正常，403 是 Cloudflare 挑战，503 是风控拦截
# 注意：curl 的 JA4 和 Chrome 不同，这里只测网络可达性
# 真正的指纹测试用 browserleaks.com/tls
```

### 5.5 完整自检清单

按顺序过一遍，任何一项不过就别指望稳定：

| 检查项 | 命令/方法 | 通过标准 |
|--------|----------|---------|
| 出口 IP 归属 | `curl ipinfo.io/json` | country 与账号注册地一致 |
| ASN 类型 | `curl ipapi.is/?q=IP` | `is_datacenter: false` |
| 欺诈分 | 同上 | `fraud_score < 20` |
| rDNS | `dig -x IP +short` | 返回住宅反查域名 |
| DNS 泄漏 | dnsleaktest