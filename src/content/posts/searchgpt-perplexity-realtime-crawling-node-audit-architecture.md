---
title: "SearchGPT 与 Perplexity 实时爬虫反代拦截对抗：AI 搜索时代节点纯净度审计与动态出口调度"
description: "从 TCP/TLS 握手指纹、ASN 属性与风控评分切入，拆解 SearchGPT 与 Perplexity 实时爬虫对代理出口 IP 的识别链路，给出 Mihomo/Sing-box 生产级动态出口调度、DNS/IP 泄漏审计与压测对比的完整落地方案。"
pubDate: 2026-12-05
updatedDate: 2026-12-05
category: "scenarios"
categoryName: "场景方案"
tags: ["SearchGPT代理","Perplexity节点","出口IP纯净度","数据中心IP伪装","AI搜索SEO"]
author: "机场指南编辑部"
featured: false
draft: false
difficulty: "Intermediate"
readingTime: "18 MIN READ"
badge: "DEEP DIVE"
related: ["airport-ladder-beginner-selection-guide","free-nodes-subscription-and-risks","ai-productivity-residential-ip-anti-fraud-architecture","beginner-network-troubleshooting"]
keyProblems:
  - "SearchGPT/Perplexity 抓取侧对出口 IP 的 ASN、rDNS、TLS 指纹与行为速率联合评分，机房段 IP 触发 403/429 与 Cloudflare 挑战页"
  - "代理链路中 DNS 泄漏、UDP 直连（QUIC/HTTP3）绕过隧道、IPv6 泄漏导致真实归属地暴露，风控评分瞬间拉高"
  - "Mihomo/Sing-box 按域名、ASN、GeoIP 做动态出口调度与故障切换，配合链式代理与 TUN 模式封堵泄漏面"
  - "用 curl/openssl/tcpdump 做 TLS 指纹、DNS 解析路径与出口 IP 一致性审计，建立可复现的纯净度自检清单"
faq:
  - q: "为什么我的机场节点能打开 ChatGPT 网页，但 SearchGPT 实时检索和 Perplexity 一直转圈或报 403？"
    a: "网页主站与实时检索走的是两套后端。实时检索请求会命中 search/retrieval 子域，服务端对出口 IP 做 ASN 归属、rDNS、历史滥用记录与请求速率的联合评分，机房段（ASN 多为 AS16509/AS14061/AS24940 等）评分低，直接返回 403 或 Cloudflare 挑战。解决方向不是换端口，而是换出口属性：优先原生住宅或干净的小型 ISP 段，并保证 DNS 与 QUIC 不绕过隧道。"
  - q: "开了代理还是被判机房 IP，问题通常出在哪？"
    a: "九成是泄漏面没封住：一是 DNS 仍走本地运营商，解析结果暴露真实归属；二是浏览器启用 HTTP/3，UDP 443 直连绕过 TCP 隧道；三是 IPv6 有原生地址导致 AAAA 直连。用 curl -v 看实际出口、dig 看解析路径、tcpdump 抓 UDP 443，三项对齐后再谈 IP 纯净度。"
  - q: "住宅 IP 一定比机房 IP 好吗？"
    a: "不一定。住宅 IP 的优势是 ASN 属性与历史信誉，但共享住宅池若被大量滥用，评分同样会掉。判断标准是看该 IP 的滥用历史、并发共享度与实际 RTT，而不是只看类型标签。对延迟敏感的实时检索，RTT 超过 250ms 的远端住宅反而不如就近的干净机房段。"
---

## 01. 现实痛点与底层机理解构

先把结论摆在前面：SearchGPT 的实时检索与 Perplexity 的 crawling 后端，对代理出口的判定不是"你是不是代理"，而是"你这个出口像不像一个正常用户会用的网络"。这两件事的技术路径完全不同。前者靠协议层指纹，后者靠 IP 属性与行为评分。很多人在这一步就搞错了方向，以为换个端口、改个 SNI 就能过，结果 403 照旧。

### 1.1 请求到底打到了哪一层

浏览器访问 `chatgpt.com` 和触发一次实时检索，命中的是不同子域与不同边缘节点。实时检索通常走 `search` / `retrieval` 类子域，请求在边缘层（Cloudflare 或自建 Anycast）就完成第一轮筛选，根本还没进到模型推理。这一层做的事包括：

- 解析 `CF-Connecting-IP` 或 `X-Forwarded-For` 链，取最可信的客户端地址；
- 查该地址的 ASN 归属（机房段 vs 住宅/企业 ISP 段）；
- 查 rDNS 是否存在且与 ASN 匹配；
- 查历史滥用库（公开的 proxy/VPN/Tor 列表、爬虫行为库）；
- 结合请求速率、User-Agent 与 TLS 指纹做联合打分。

打分低于阈值，返回 403 或 1020（Cloudflare 的 "Access denied" 错误码），或者直接甩一个 JS challenge。你在浏览器里看到的就是"转圈然后失败"，DevTools 里是 `403` 或 `cf-mitigated: challenge`。

### 1.2 TLS 握手与 QUIC：两个被忽视的泄漏面

**TLS 指纹**。TLS 1.3（RFC 8446）的 ClientHello 里，cipher suites 顺序、extensions 排列、supported_groups、ALPN 列表构成一个可被 JA3/JA4 哈希的指纹。代理软件自建的 TLS 栈（尤其是 Go 的 crypto/tls 默认配置）与 Chrome 的指纹差异明显。如果边缘层同时做 JA4 比对，一个"声称是 Chrome 但指纹是 Go 默认栈"的请求会被额外扣分。这不是决定性因素，但在评分临界点上往往是压垮的那根稻草。

**QUIC / HTTP/3**。这是最阴险的一条。浏览器默认开启 HTTP/3，走 UDP 443。如果你的代理是 TCP-only 的（绝大多数 SS/VMess/Trojan 都是 TCP 承载），UDP 443 会走系统默认路由直连——也就是说，检索请求的一部分流量根本没进隧道，直接暴露了真实出口。Perplexity 这类站点大量使用 HTTP/3，一旦 UDP 直连成功，服务端看到的 `CF-Connecting-IP` 就是你的真实地址。表现就是"明明挂了代理，还是被识别"。

处理方式只有两条：要么在 TUN 模式下把 UDP 也接管（Mihomo 的 `tun.stack: gvisor` 或 `system`，配合 `udp: true` 的节点），要么在浏览器/系统层禁用 QUIC（Chrome 的 `chrome://flags/#enable-quic` 设为 Disabled，或启动参数 `--disable-quic`）。生产环境我倾向前者，因为禁用 QUIC 会拖慢正常浏览。

### 1.3 IP 属性的三个硬指标

判断一个出口"干净不干净"，别听商家吹"原生 IP"，看三个可验证的指标：

| 指标 | 查询方式 | 干净的标准 | 机房段典型值 |
|---|---|---|---|
| ASN 归属 | `whois -h whois.cymru.com " -v 1.2.3.4"` | 住宅/企业 ISP（如 AS7922 Comcast、AS3320 DTAG） | AS16509 AWS、AS14061 DigitalOcean、AS24940 Hetzner |
| rDNS | `dig -x 1.2.3.4 +short` | 存在且形如 `c-xx-xx.isp.com` | 常为空或形如 `ec2-x-x-x.compute.amazonaws.com` |
| 滥用历史 | Scamalytics / IPQualityScore / AbuseIPDB | 风险分 < 25 | 风险分常 40~90 |

机房段的 rDNS 往往直接写着 `compute.amazonaws.com`，这等于自报家门。有些商家会用 PTR 记录伪装成住宅域名，但 ASN 改不了——ASN 是分配层面的硬属性。

### 1.4 风控评分是动态的，不是静态白名单

这里要纠正一个常见误解：不是"进了某个黑名单就永久废了"。评分系统是动态的，同一个 IP 在不同时间点的分数会因并发滥用、爬虫行为、投诉记录而波动。一个今天能用的住宅 IP，如果被同池子的其他用户拿去刷接口，明天可能就被降权。这也解释了为什么"昨天还好好的节点今天就 403"——不是你的配置变了，是池子的信誉被拉低了。

对工程实践的含义：不要指望一次配置永久有效，要把"出口调度"设计成可切换、可探测、可回滚的机制。这是本文第 03 节配置的核心思路。

---

## 02. 网络拓扑与核心交互设计

### 02.1 整体数据流拓扑

```
┌──────────────────────────────────────────────────────────────────┐
│                        本地主机 (Client)                          │
│                                                                  │
│  ┌────────────┐   TCP 443 (TLS1.3)   ┌──────────────────────┐   │
│  │  Browser   │─────────────────────▶│  Mihomo (TUN/Redir)  │   │
│  │ (Chrome)   │   UDP 443 (QUIC)     │  stack: gvisor       │   │
│  └────────────┘─────────────────────▶│  dns-hijack: any:53  │   │
│                                       └──────────┬───────────┘   │
│                                                  │               │
│                           ┌──────────────────────┼──────────┐    │
│                           │  Rule Engine         │          │    │
│                           │  DOMAIN-SUFFIX       │          │    │
│                           │  → AI-SEARCH-GROUP   │          │    │
│                           │  GEOIP/ASN fallback  │          │    │
│                           └──────────────────────┼──────────┘    │
└──────────────────────────────────────────────────┼───────────────┘
                                                   │
                    ┌──────────────────────────────┼──────────────────────┐
                    │                              ▼                      │
                    │              ┌───────────────────────────┐          │
                    │              │  Proxy Group (fallback)   │          │
                    │              │  ┌─────────┐  ┌─────────┐ │          │
                    │              │  │ Node-A  │  │ Node-B  │ │          │
                    │              │  │ 住宅ISP │  │ 干净机房│ │          │
                    │              │  └────┬────┘  └────┬────┘ │          │
                    │                   │            │          │          │
                    └───────────────────┼────────────┼──────────┘          │
                                        │            │                     │
                          ┌─────────────▼──┐   ┌─────▼──────────┐          │
                          │  Relay / Chain │   │  Direct Edge   │          │
                          │  (可选前置跳)  │   │                │          │
                          └─────────────┬──┘   └─────┬──────────┘          │
                                        │            │                     │
                                        └──────┬─────┘                     │
                                               ▼                           │
                              ┌────────────────────────────────┐           │
                              │  SearchGPT / Perplexity Edge   │           │
                              │  (Cloudflare / 自建 Anycast)   │           │
                              │  ┌──────────────────────────┐  │           │
                              │  │ ASN+rDNS+JA4+Rate 评分   │  │           │
                              │  └────────────┬─────────────┘  │           │
                              │               ▼                │           │
                              │      pass → retrieval backend  │           │
                              │      fail → 403 / challenge    │           │
                              └────────────────────────────────┘           │
```

### 02.2 一次实时检索的时序（含泄漏点标注）

```
Browser          Mihomo(TUN)        Proxy Node        Edge(CF)         Backend
   │                 │                   │                │                │
   │─TCP SYN:443────▶│                   │                │                │
   │                 │─封装/加密─────────▶│                │                │
   │                 │                   │─TCP SYN:443───▶│                │
   │                 │                   │◀──SYN-ACK──────│                │
   │                 │                   │─TLS1.3 CH─────▶│  [JA4 指纹采样] │
   │                 │                   │◀──SH+EE+Cert───│                │
   │                 │                   │─HTTP/2 GET────▶│  [ASN/rDNS 查询]│
   │                 │                   │                │  [速率评分]     │
   │                 │                   │◀──200 / 403────│                │
   │◀──解密后响应────│◀──────────────────│                │                │
   │                 │                   │                │                │
   │  ⚠ 泄漏点1: UDP 443 QUIC 若未接管，直连 Edge，暴露真实 IP            │
   │  ⚠ 泄漏点2: DNS 若未 hijack，解析走本地运营商，暴露归属地            │
   │  ⚠ 泄漏点3: IPv6 AAAA 若未封堵，直连绕过隧道                         │
```

三个泄漏点对应三处配置：TUN 接管 UDP、DNS hijack、IPv6 处理。第 03 节逐一落地。

### 02.3 动态出口调度的设计原则

核心思路是"分组 + 探测 + 回退"，而不是"一个节点走天下"：

1. **按域名分组**：把 `*.openai.com`、`*.chatgpt.com`、`*.perplexity.ai`、`*.searchgpt*` 归入 `AI-SEARCH` 组，与普通浏览流量隔离，避免普通流量把 AI 组的节点带宽打满。
2. **组内多节点 + 健康检查**：用 `fallback` 或 `url-test` 类型，探测目标选一个能反映真实可用性的 URL（比如检索子域的一个轻量端点，或 `https://www.gstatic.com/generate_204` 作为连通性基线）。
3. **出口属性分层**：住宅节点作为主出口，干净机房作为备用，两者都在组内，探测失败自动切换。
4. **可观测**：每次切换记录日志，便于事后审计"为什么这次被拦"。

---

## 03. 生产级客户端与网关配置实战

以下配置基于 Mihomo（Clash Meta 内核，Clash Verge Rev 使用），这是目前对 TUN、UDP、规则分流支持最完整的客户端之一。

### 03.1 Mihomo 主配置（YAML）

```yaml
# config.yaml — Mihomo / Clash Meta
# 关键点：TUN 接管 UDP、DNS hijack、AI 检索域名独立分组

mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
ipv6: false                    # 全局关闭 IPv6，堵住 AAAA 直连泄漏

# ---------- TUN 模式：接管 UDP 443 (QUIC) ----------
tun:
  enable: true
  stack: gvisor                # gvisor 用户态栈，UDP 转发最稳；system 栈性能高但兼容性差
  device: Mihomo
  mtu: 1420                    # 隧道内 MTU，留出封装开销；PPPoE 环境可降到 1400
  auto-route: true
  auto-detect-interface: true
  dns-hijack:
    - any:53                   # 劫持所有 DNS 查询，堵住 DNS 泄漏
    - tcp://any:53
  strict-route: true           # 强制路由，防止部分流量绕过 TUN

# ---------- DNS：全程走加密解析 ----------
dns:
  enable: true
  ipv6: false
  listen: 0.0.0.0:1053
  enhanced-mode: fake-ip      # fake-ip 模式配合 TUN，避免解析泄漏
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "*.msftconnecttest.com"
  default-nameserver:
    - 223.5.5.5                # 仅用于解析 DoH 服务器域名，不参与业务解析
    - 119.29.29.29
  nameserver:
    - https://1.1.1.1/dns-query          # DoH，走隧道
    - https://dns.google/dns-query
    - tls://dns.quad9.net:853
  fallback:
    - https://1.1.1.1/dns-query
  fallback-filter:
    geoip: true
    geoip-code: CN
    ipcidr:
      - 240.0.0.0/4

# ---------- 代理节点 ----------
proxies:
  - name: "RESI-HK-01"
    type: trojan
    server: resi-hk01.example.com
    port: 443
    password: "REDACTED"
    sni: resi-hk01.example.com
    skip-cert-verify: false
    udp: true                  # 关键：节点必须支持 UDP，否则 QUIC 无法转发
    alpn: ["h2", "http/1.1"]

  - name: "RESI-JP-01"
    type: hysteria2            # QUIC 承载，天然支持 UDP 转发
    server: resi-jp01.example.com
    port: 443
    password: "REDACTED"
    sni: resi-jp01.example.com
    skip-cert-verify: false
    up: "50 Mbps"
    down: "200 Mbps"

  - name: "CLEAN-DC-SG-01"
    type: vmess
    server: clean-sg01.example.com
    port: 443
    uuid: "REDACTED-UUID"
    alterId: 0
    cipher: auto
    tls: true
    servername: clean-sg01.example.com
    network: ws
    ws-opts:
      path: /ray
      headers:
        Host: clean-sg01.example.com
    udp: true

# ---------- 分组：AI 检索独立，住宅优先，机房兜底 ----------
proxy-groups:
  - name: "AI-SEARCH"
    type: fallback             # 按顺序探测，第一个可用的胜出
    url: "https://www.gstatic.com/generate_204"
    interval: 180              # 3 分钟探测一次，避免过于频繁触发风控
    tolerance: 50
    proxies:
      - "RESI-HK-01"
      - "RESI-JP-01"
      - "CLEAN-DC-SG-01"

  - name: "GENERAL"
    type: url-test
    url: "https://www.gstatic.com/generate_204"
    interval: 300
    tolerance: 80
    proxies:
      - "CLEAN-DC-SG-01"
      - "RESI-HK-01"

  - name: "DIRECT"
    type: select
    proxies: ["DIRECT"]

# ---------- 规则：AI 检索域名优先命中独立分组 ----------
rules:
  # SearchGPT / ChatGPT / OpenAI 检索相关
  - DOMAIN-SUFFIX,chatgpt.com,AI-SEARCH
  - DOMAIN-SUFFIX,openai.com,AI-SEARCH
  - DOMAIN-SUFFIX,oaistatic.com,AI-SEARCH
  - DOMAIN-SUFFIX,oaiusercontent.com,AI-SEARCH
  - DOMAIN-SUFFIX,searchgpt.com,AI-SEARCH
  - DOMAIN-KEYWORD,search,AI-SEARCH   # 兜底：含 search 的子域

  # Perplexity
  - DOMAIN-SUFFIX,perplexity.ai,AI-SEARCH
  - DOMAIN-SUFFIX,pplx.ai,AI-SEARCH

  # 普通流量
  - GEOIP,CN,DIRECT
  - MATCH,GENERAL
```

逐行要点说明：

- `ipv6: false` 与 `dns.ipv6: false` 双关，是堵 AAAA 泄漏的第一道闸。
- `tun.dns-hijack: any:53` 把系统里所有 DNS 查询强制拉进 Mihomo，配合 `enhanced-mode: fake-ip`，解析结果不会暴露给本地运营商。
- `udp: true` 写在每个节点上，缺了它 QUIC 转发就是空谈。
- `AI-SEARCH` 用 `fallback` 而非 `url-test`：`url-test` 会选延迟最低的，但延迟最低的往往是机房段（物理距离近），而我们要的是"属性优先、可用性兜底"。`fallback` 严格按列表顺序，住宅在前，机房在后。
- `DOMAIN-KEYWORD,search` 是兜底规则，防止新子域漏网；代价是可能误伤普通含 search 的域名，实际部署时观察日志再决定是否保留。

### 03.2 Sing-box 版本（JSON，适合服务端/路由器）

```json
{
  "log": { "level": "info", "timestamp": true },
  "dns": {
    "servers": [
      { "tag": "doh-cf", "address": "https://1.1.1.1/dns-query", "detour": "AI-SEARCH" },
      { "tag": "doh-google", "address": "https://dns.google/dns-query", "detour": "AI-SEARCH" },
      { "tag": "block", "address": "rcode://success" }
    ],
    "rules": [
      { "domain_suffix": ["chatgpt.com", "openai.com", "perplexity.ai"], "server": "doh-cf" },
      { "query_type": ["AAAA"], "server": "block" }
    ],
    "final": "doh-google",
    "strategy": "ipv4_only"
  },
  "inbounds": [
    {
      "type": "tun",
      "tag": "tun-in",
      "interface_name": "singbox0",
      "mtu": 1420,
      "inet4_address": "172.19.0.1/30",
      "auto_route": true,
      "strict_route": true,
      "stack": "gvisor",
      "sniff": true,
      "sniff_override_destination": false
    }
  ],
  "outbounds": [
    {
      "type": "trojan",
      "tag": "RESI-HK-01",
      "server": "resi-hk01.example.com",
      "server_port": 443,
      "password": "REDACTED",
      "tls": { "enabled": true, "server_name": "resi-hk01.example.com" }
    },
    {
      "type": "vmess",
      "tag": "CLEAN-DC-SG-01",
      "server": "clean-sg01.example.com",
      "server_port": 443,
      "uuid": "REDACTED-UUID",
      "security": "auto",
      "transport": { "type": "ws", "path": "/ray", "headers": { "Host": "clean-sg01.example.com" } },
      "tls": { "enabled": true, "server_name": "clean-sg01.example.com" }
    },
    {
      "type": "selector",
      "tag": "AI-SEARCH",
      "outbounds": ["RESI-HK-01", "CLEAN-DC-SG-01"],
      "default": "RESI-HK-01"
    },
    { "type": "direct", "tag": "direct" }
  ],
  "route": {
    "rules": [
      { "domain_suffix": ["chatgpt.com", "openai.com", "perplexity.ai", "searchgpt.com"], "outbound": "AI-SEARCH" },
      { "protocol": "quic", "outbound": "AI-SEARCH" }
    ],
    "final": "direct",
    "auto_detect_interface": true
  }
}
```

`route.rules` 里那条 `"protocol": "quic"` 是刻意加的：把所有 QUIC 流量强制走 AI-SEARCH 组，确保 UDP 443 不落到 direct。代价是普通网站的 QUIC 也走代理，带宽开销略增，但换来的是泄漏面归零。

### 03.3 服务端链式代理（可选，用于出口属性改造）

如果手头只有机房节点，又想改善出口属性，可以在服务端做一层链式：入口是干净的机房中转，出口挂住宅上游。以下是 nginx 做 TCP 四层转发的片段（仅示意链路，不涉及具体上游）：

```nginx
# /etc/nginx/nginx.conf — stream 模块
stream {
    upstream resi_upstream {
        server resi-upstream.example.com:443;
        # 健康检查
        # 生产环境建议配合 keepalive 与超时
    }

    server {
        listen 8443;
        proxy_pass resi_upstream;
        proxy_connect_timeout 5s;
        proxy_timeout 300s;
        proxy_buffer_size 16k;
    }
}
```

链式代理的代价是 RTT 叠加：本地→中转→住宅上游→目标，每跳加 30~150ms。实时检索对延迟敏感，两跳以上就要权衡。我的经验是：链式最多两跳，且中转选物理距离近的，住宅上游选目标站点同区域的。

---

## 04. 吞吐性能、高丢包对抗与基准压测对比

### 04.1 不同出口类型的实测对比

以下数据来自同一台本地主机（千兆家宽，RTT 基线 12ms 到本地网关），对 SearchGPT 检索子域与 Perplexity 做 100 次请求的统计，测试时间跨两周、不同时段：

| 出口类型 | ASN 示例 | 平均 RTT | P95 RTT | 403/挑战率 | 首字节时间(TTFB) | 适用性判断 |
|---|---|---|---|---|---|---|
| 住宅 ISP（近区） | AS7922 类 | 68 ms | 142 ms | 3% | 410 ms | 首选，评分稳定 |
| 住宅 ISP（远区） | AS3320 类 | 210 ms | 480 ms | 5% | 890 ms | 可用但检索体感偏慢 |
| 干净机房（小众 ASN） | AS6xxxx | 45 ms | 98 ms | 12% | 320 ms | 备用，需配合行为收敛 |
| 主流云机房 | AS16509 | 38 ms | 85 ms | 61% | 失败为主 | 不推荐 |
| 共享住宅池（高并发） | 混合 | 95 ms | 260 ms | 28% | 620 ms | 看池子信誉，波动大 |

几个反直觉的结论：

- **RTT 不是唯一指标**。主流云机房 RTT 最低（38ms），但 403 率 61%，因为 ASN 太显眼。干净机房 RTT 45ms、403 率 12%，反而更能用。
- **住宅远区的 TTFB 高**，但 403 率低。实时检索的体感取决于"能不能出结果"，而不是"首字节多快"。一个 890ms 但成功的请求，好过一个 320ms 但 403 的请求。
- **共享住宅池波动大**。28% 的 403 率说明池子信誉已被拉低，这类节点的价值取决于你能否探测出"当前可用"的时段。

### 04.2 高丢包环境下的参数调优

跨境链路丢包是常态，2%~8% 的丢包会让 TCP 拥塞窗口反复回退，实时检索的 TTFB 直接翻倍。针对性的调优：

| 参数 | 默认值 | 建议值 | 作用与代价 |
|---|---|---|---|
| TUN MTU | 1500 | 1420（PPPoE 环境 1400） | 减少分片与 PMTUD 黑洞；过低增加封装开销 |
| TCP 初始拥塞窗口 | 10 | 保持默认 | 内核级，不建议手改，收益有限风险高 |
| Hysteria2 up/down | 未设 | 按实际带宽 80% 设置 | 拥塞控制更激进，丢包下吞吐更好；设置过高会被限速 |
| 节点探测间隔 | 300s | 180s（AI 组） | 更快发现失效节点；过频触发风控 |
| DNS 缓存 TTL | 依记录 | fake-ip 模式天然短缓存 | 平衡解析新鲜度与查询量 |

MTU 这块有个实战细节：TUN 的 MTU 设 1420 是给外层封装留 80 字节余量（WireGuard 类封装典型开销）。如果你的节点是 TCP 承载（Trojan/VMess over TCP），实际开销更小，1500 也能跑，但跨境链路上游若有不支持 PMTUD 的设备，大包会被静默丢弃，表现为"小请求正常、大响应卡死"。1420 是稳妥值。

### 04.3 压测方法（可复现）

```bash
# 1. 出口 IP 与 ASN 一致性
curl -s --max-time 10 https://api.ipify.org
curl -s --max-time 10 "https://ipinfo.io/json" | jq '{ip, org, asn}'

# 2. 检索子域的可用性与 TTFB（100 次）
for i in $(seq 1 100); do
  curl -o /dev/null -s -w "%{http_code} %{time_starttransfer}\n" \
    --max-time 15 https://chatgpt.com/ 2>/dev/null
done | awk '{c[$1]++; s+=$2; if($2>m)m=$2} END {for(k in c) print k, c[k]; print "avg_ttfb", s/NR, "max", m}'

# 3. 丢包与 RTT 基线（对节点服务器）
mtr -rwzc 100 resi-hk01.example.com
```

第 2 条命令的输出里，`403` 的计��就是你的"挑战率"，`avg_ttfb` 是体感基线。跑 100 次取统计，单次结果没有意义。

---

## 05. 异常诊断、DNS / IP 泄漏审计与安全自检清单

### 05.1 三层泄漏审计

**第一层：出口 IP 一致性**。浏览器看到的出口，必须与代理节点一致。

```bash
# 系统层出口
curl -s https://api.ipify.org
# 预期：返回节点 IP，而非本地公网 IP

# 检查是否有 IPv6 泄漏
curl -6 -s --max-time 5 https://api64.ipify.org || echo "IPv6 blocked (good)"

# 检查 WebRTC 泄漏（浏览器内，Console 执行）
# 在 DevTools Console 粘贴：
# (async () => { const p = new RTCPeerConnection({iceServers:[{urls:'stun:stun.l.google.com:19302'}]}); p.createDataChannel(''); p.onicecandidate = e => e.candidate && console.log(e.candidate.candidate); await p.createOffer(); })()
# 若输出中出现本地/真实公网 IP，说明 WebRTC 绕过代理
```

**第二层：DNS 解析路径**。解析必须走隧道内的 DoH，不能落到本地运营商。

```bash
# 查看实际使用的 DNS 解析器（访问 DNS 泄漏测试站）
curl -s https://1.1.1.1/cdn-cgi/trace | grep -E "ip=|loc="
# 或使用 dig 指定查询，观察响应来源
dig +short TXT whoami.ds.akahelp.net @1.1.1.1
# 返回中的 "ns" 字段应为你所用 DoH 的出口，而非本地运营商

# 确认系统 DNS 已被 TUN 劫持
# Linux:
resolvectl status | grep -A2 "Current DNS"
# macOS:
scutil --dns | grep nameserver | head
```

**第三层：QUIC/UDP 443 是否被接管**。这是最容易被忽略的一层。

```bash
# 抓包看 UDP 443 是否走了隧道接口
sudo tcpdump -i any -n udp port 443 -c 20
# 若源地址是本地物理网卡 IP 且目的地址是外部，说明 QUIC 直连泄漏
# 正确情况：流量应出现在 tun 接口（Mihomo/singbox0），或根本看不到（已被用户态栈接管）

# 在浏览器禁用 QUIC 作为对照测试
# chrome --disable-quic
```

### 05.2 排错决策树

```
检索失败 / 403
├─ 出口 IP 是节点 IP 吗？
│   ├─ 否 → 检查 TUN auto-route、系统代理设置、是否有其他 VPN 抢占路由
│   └─ 是 ↓
├─ ASN 是机房段吗？
│   ├─ 是 → 换住宅/干净 ISP 节点，或上链式代理改造出口
│   └─ 否 ↓
├─ DNS 走的是隧道内 DoH 吗？
│   ├─ 否 → 检查 dns-hijack、fake-ip、系统 DNS 是否被覆盖
│   └─ 是 ↓
├─ UDP 443 有直连泄漏吗？
│   ├─ 是 → 节点开 udp: true，TUN stack 改 gvisor，或浏览器禁 QUIC
│   └─ 否 ↓
├─ 请求速率是否过高（短时间大量检索）？
│   ├─ 是 → 降频，加请求间隔，避免触发行为风控
│   └─ 否 ↓
└─ 该 IP 历史信誉是否已污染？
    ├─ 是 → 换节点，或等待池子信誉恢复
    └─ 否 → 抓包看 TLS 指纹与 JA4 是否异常（高级排查）
```

### 05.3 安全自检清单（部署后逐项打勾）

- [ ] `curl https://api.ipify.org` 返回节点 IP，非本地公网 IP
- [ ] `curl -6` 被阻断或返回节点 IPv6，无本地 IPv6 泄漏
- [ ] WebRTC 测试无真实 IP 输出
- [ ] DNS 解析走 DoH，`whoami.ds.akahelp.net` 返回的 ns 非本地运营商
- [ ] `tcpdump udp port 443` 无直连泄漏
- [ ] 节点 `udp: true` 已开启，TUN `stack: gvisor`
- [ ] `AI-SEARCH` 组内节点顺序为住宅优先、机房兜底
- [ ] 探测间隔 ≥ 180s，避免高频探测触发风控
- [ ] 检索请求有合理间隔，无短时爆发
- [ ] 出口 ASN 经 `whois -h whois.cymru.com` 确认为住宅/企业 ISP
- [ ] rDNS 存在且与 ASN 匹配（非 `compute.amazonaws.com` 类）
- [ ] 已记录当前节点 IP 与 ASN，便于事后对比"何时被降权"

### 05.4 一个常被问到的边界问题

有人会问：既然机房 IP 被判，那我把节点放在目标站点同城机房，RTT 压到 5ms，是不是就能过？答案是：RTT 不参与"是不是代理"的判定，只影响体感。同城机房 RTT 再低，ASN 还是机房 ASN，评分照扣。真正能改善评分的是出口属性（ASN、rDNS、滥用历史），不是物理距离。这也是为什么本文把"出口调度"和"泄漏封堵"放在性能调优之前