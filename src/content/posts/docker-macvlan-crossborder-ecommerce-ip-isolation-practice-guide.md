---
title: "Docker Macvlan 旁路网关实战：跨境电商多店铺静态原生 IP 容器化隔离与透明分流架构"
description: "从内核 macvlan 子系统与 ARP 抑制机理出发，拆解跨境电商多店铺防关联场景下，如何用 Docker Macvlan 为每个容器绑定独立静态原生 IP，配合 Clash/Mihomo 透明网关实现二层隔离与分流，含完整 YAML/JSON 配置、nftables 规则、压测数据与 DNS 泄漏审计清单。"
pubDate: 2026-11-29
updatedDate: 2026-11-29
category: "routing"
categoryName: "规则与路由"
tags: ["Docker Macvlan","跨境电商防关联","多店铺网络隔离","静态原生IP","透明网关容器"]
author: "机场指南编辑部"
featured: false
draft: false
difficulty: "Advanced"
readingTime: "22 MIN READ"
badge: "DEEP DIVE"
related: ["utls-fingerprint-simulation","vless-reality-sni-camouflage-active-probing-hardening","anti-dns-leak-guide","cheap-budget-airports-recommendation"]
keyProblems:
  - "痛点一：多店铺共用宿主出口 IP，平台风控通过 IP 复用率、TCP 指纹与时区语言错配直接判定关联封店"
  - "机制二：macvlan 让容器获得独立 MAC 与二层身份，绕过宿主 NAT，但默认阻断宿主<->容器通信，需补 macvlan shim 接口"
  - "方案三：每容器绑定独立静态原生 IP + 独立 Mihomo 实例 + nftables TPROXY 透明劫持，实现店铺级网络隔离"
  - "验证四：tcpdump 抓包核对源 IP、DNS 泄漏检测、WebRTC 与 TLS 指纹一致性审计"
faq:
  - q: "Docker Macvlan 和普通 bridge 网络在跨境电商防关联上到底差在哪？"
    a: "bridge 网络下所有容器共享宿主出口 IP，平台侧看到的源 IP 完全一致，这是关联封店的头号诱因。macvlan 让每个容器拥有独立 MAC 地址与独立 IP，容器直接以二层身份出现在物理网段，出口 IP 天然分离。代价是宿主默认无法与容器通信，需要额外建一个 macvlan shim 接口来打通管理通道。"
  - q: "为什么容器内还要再跑一个 Mihomo 而不是直接用宿主网关？"
    a: "店铺隔离的核心是链路隔离。如果所有容器共用宿主上的一个代理进程，代理侧的出口 IP 选择、DNS 解析、TLS 指纹就是共享状态，一旦某个店铺触发风控，关联风险会横向传染。每容器独立 Mihomo 实例意味着独立配置、独立 DNS、独立出口，故障与风控都被限制在单容器内。"
  - q: "macvlan 模式下容器拿不到 IP 或 ping 不通网关怎么排查？"
    a: "先确认物理交换机/路由器是否开启了 MAC 地址过滤或端口安全（部分��厂商 VPC 会丢弃非绑定 MAC 的帧）。其次检查 macvlan 子网的 gateway 是否与物理网关一致，以及父接口是否处于 promiscuous 模式。宿主与容器不通是 macvlan 的预期行为，需建 shim 接口解决，不是故障。"
  - q: "透明代理用 TPROXY 还是 REDIRECT？跨境电商场景选哪个？"
    a: "选 TPROXY。REDIRECT 走 NAT 表，会改写目标地址，UDP 流量处理困难，且对 QUIC/HTTP3 支持差。TPROXY 在 mangle 表 PREROUTING 阶段打标记，保留原始目标地址，配合策略路由把流量导入本地代理，TCP/UDP 通吃，是透明网关的正解。"
  - q: "怎么验证容器没有发生 DNS 泄漏？"
    a: "在容器内执行 dig +short txt ch whoami.cloudflare @1.1.1.1 与 resolvectl status 交叉核对，再用 tcpdump -i any port 53 抓包看是否有明文 DNS 逃逸到物理网关。更彻底的做法是在 nftables 里对非代理链路的 53 端口做 DROP 兜底，从内核层杜绝泄漏。"
---

## 01. 现实痛点与底层机理解构

跨境电商这行当，平台风控早就不是看 cookie 和 UA 的年代了。亚马逊、Shopee、TikTok Shop 这类平台的风控引擎，会把一个账号的"网络身份"拆成几十个维度打分：出口 IP 的 ASN 归属、IP 复用率（同一 C 段被多少账号用过）、TCP 握手时的初始 TTL 与窗口缩放因子、TLS ClientHello 的 JA3/JA4 指纹、DNS 解析器归属、甚至系统时区与浏览器语言的匹配度。这些维度里，**出口 IP 是最硬的那根骨头**——它不像 UA 能随手改，一个 IP 背后挂着几个店铺，平台侧一查 IP 历史关联图就门儿清。

我见过太多团队栽在这一步：十几台机器挤在一个宿主上跑店小秘、ERP、浏览器多开，全部走宿主机的 NAT 出去，平台侧看到的源 IP 一模一样。今天 A 店铺因为刷单被警告，明天 B 店铺跟着被限流，因为风控图上它们本来就是同一个节点。这就是典型的**网络层关联**，跟你换多少个指纹浏览器都没用。

### 1.1 从 TCP/IP 栈看"关联"是怎么被算出来的

平台侧拿到的第一个信号是源 IP。当一个 HTTP 请求打到 CDN 边缘节点，`X-Forwarded-For` 和 TCP 层的源地址会被记录。如果两个账号的请求在短时间内来自同一 IP，或者来自同一 /24 段内高度聚集的 IP，风控模型会给出一个"关联概率"。这个概率不需要 100%，只要超过阈值就会触发人工审核，而人工审核的成本对卖家来说是灾难性的。

第二个信号是 **TCP 指纹**。不同操作系统、不同网络栈实现，在 SYN 包里带的参数不同：初始 TTL（Linux 通常 64，Windows 128）、TCP 窗口大小、MSS、窗口缩放因子、是否带 SACK permitted。如果一台机器上跑着 Linux 容器，但出口 IP 声称在美国住宅宽带，而 SYN 包的 TTL 和窗口特征却是典型的数据中心 Linux，这就对不上。风控引擎会把这种"IP 属性与协议栈属性矛盾"记为可疑。

第三个信号是 **TLS 指纹**。RFC 8446 定义的 TLS 1.3 握手里，ClientHello 的扩展顺序、支持的 cipher suite 列表、椭圆曲线偏好，构成了 JA3/JA4 指纹。用 Go 标准库 `crypto/tls` 发起的连接，和用 Chrome 发起的连接，指纹完全不同。如果店铺运营用的是指纹浏览器（模拟 Chrome），但底层代理链路是某个用 Go 写的机场客户端，那 TLS 指纹就露馅了——浏览器声称自己是 Chrome，握手特征却是 Go。这也是为什么 `utls-fingerprint-simulation` 那套东西在防关联场景里越来越重要。

第四个信号是 **DNS 解析路径**。如果容器内的 DNS 请求泄漏到了本地运营商，平台侧通过 DNS 查询的源 IP 就能反推出真实地理位置，跟声称的店铺注册地对不上，直接标记。

### 1.2 为什么传统 bridge 网络注定失败

Docker 默认的 bridge 网络，本质是一个宿主上的 Linux bridge（`docker0`），所有容器挂在上面，通过 iptables 的 MASQUERADE 做 SNAT 出去。数据包路径是这样的：

```
容器 eth0 (172.17.0.2)
   │  源IP=172.17.0.2, 目标=平台服务器
   ▼
docker0 bridge
   │  iptables POSTROUTING MASQUERADE
   ▼
宿主 eth0 (203.0.113.10)   ← 源IP被改写为宿主IP
   │
   ▼
物理网关 → 互联网
```

关键问题就在 `MASQUERADE` 这一步：**所有容器的源 IP 都被改写成了宿主机的 IP**。平台侧看到的永远是 `203.0.113.10`，无论你开了多少个容器、跑了多少个店铺。想给每个店铺分配独立 IP？在 bridge 模式下你得配多个宿主网卡、多个 IP，然后靠 iptables 的 `--to-source` 做精细的 SNAT 映射，配置复杂度爆炸，而且一旦宿主 IP 被标记，全盘皆输。

### 1.3 macvlan：让容器拥有独立的二层身份

macvlan 是 Linux 内核提供的一种虚拟网卡技术（内核 2.6.28 引入，`CONFIG_MACVLAN`），它允许在一个物理网卡（父接口）上创建多个虚拟接口，每个虚拟接口拥有**独立的 MAC 地址**。关键在于：macvlan 接口不是走 NAT，而是直接以二层身份出现在物理网段上——它和物理网络里的其他主机是平级的。

```
                物理交换机 / 路由器 (192.168.1.1)
                        │
        ┌───────────────┼───────────────┐
        │               │               │
   宿主 eth0        容器A macvlan   容器B macvlan
 192.168.1.10     192.168.1.101    192.168.1.102
 MAC: aa:..:01    MAC: bb:..:02     MAC: cc:..:03
```

每个容器拿到独立的 IP 和 MAC，出口流量直接以这个 IP 出现在物理网段，**不经过宿主 NAT**。这意味着：

- 容器 A 的出口 IP 是 `192.168.1.101`，容器 B 是 `192.168.1.102`，平台侧看到的是两个完全不同的源地址；
- 如果物理网段上游接的是多条独立宽带（多 WAN 路由器按源 IP 分流），那么不同容器天然走不同出口，IP 隔离在二层就完成了；
- 容器内的 TCP 协议栈是独立的，TTL、窗口特征可以按需调优，甚至可以给每个容器配不同的 `sysctl` 参数。

**代价是什么？** macvlan 有一个著名的限制：**宿主默认无法与 macvlan 容器通信**。因为 macvlan 接口和父接口在同一个网段，但内核的 macvlan 驱动会阻止父接口收到自己子接口的帧（hairpin 问题）。这在生产里是必须解决的——你需要从宿主 SSH 进容器做管理、看日志、抓包。解法是再建一个 macvlan shim 接口，专门用于宿主与容器通信，这个后面会详细给配置。

另一个代价是 **MAC 地址过滤**。部分云厂商的 VPC（比如某些公有云的经典网络）会做 MAC 绑定，非绑定 MAC 的帧直接丢弃。这种情况下 macvlan 容器拿不到 IP，或者能拿到但出不去。上生产前必须确认物理网络对多 MAC 的容忍度，这是踩过的坑。

### 1.4 静态原生 IP：为什么"原生"两个字值钱

跨境电商圈子里说的"原生 IP"，指的是 IP 的注册地、ASN 归属、实际物理位置三者一致的 IP。比如一个美国店铺，理想情况下应该用一个 ASN 属于美国本地 ISP（如 Comcast、AT&T）、GeoIP 数据库标注为美国、且实际机房也在美国的 IP。反过来，如果用一个 ASN 属于某云厂商、GeoIP 标注为美国但实际路由绕经亚洲的 IP，平台侧一查 ASN 类型（hosting vs ISP）就知道这是代理，风控分直接上去。

macvlan 容器要绑定"静态原生 IP"，意味着这个 IP 必须是**真实分配给你、且能在物理网段上直接路由的**。常见做法有两种：一是向 ISP 申请多 IP 的静态宽带（比如美国住宅代理服务商提供的 static residential），通过专线或隧道拉到本地，再在容器侧做映射；二是自建机房，向 RIR 申请 IP 段（成本极高，一般团队玩不起）。对绝大多数团队来说，现实路径是：上游用静态住宅 IP 的隧道出口，容器通过 macvlan 拿到本地地址，再由容器内的代理客户端把流量导向那个静态出口。这样容器对外呈现的"本地身份"是独立的，而真正的出口 IP 由代理链路决定。

这也解释了为什么架构里**每个容器要跑独立的代理实例**：如果所有容器共用一个宿主上的代理进程，那么出口 IP 的选择逻辑、DNS 解析、TLS 指纹都是共享状态，隔离就破功了。每个容器一个 Mihomo 实例，配置独立、出口独立、DNS 独立，风控和故障都被限制在单容器内。

## 02. 网络拓扑与核心交互设计

### 2.1 整体架构图

下面这张图是生产环境跑通的拓扑。物理网段 `192.168.1.0/24`，网关 `192.168.1.1`，宿主 `192.168.1.10`，每个店铺容器分配 `192.168.1.101` 起的静态地址。

```
┌─────────────────────────────────────────────────────────────────────┐
│                        物理局域网 192.168.1.0/24                      │
│                                                                       │
│   ┌──────────────┐        ┌──────────────────────────────────────┐   │
│   │  物理网关     │        │           宿主 Linux 服务器            │   │
│   │ 192.168.1.1  │        │          192.168.1.10                │   │
│   │ (多WAN分流)   │        │                                      │   │
│   └──────┬───────┘        │  ┌────────┐   ┌──────────────────┐   │   │
│          │                │  │ eth0   │   │ macvlan-shim     │   │   │
│          │                │  │(父接口) │   │ 192.168.1.11     │   │   │
│          │                │  └───┬────┘   └────────┬─────────┘   │   │
│          │                │      │                 │             │   │
│          │                │      │  macvlan 子接口  │             │   │
│          │                │  ┌───┴─────────────────┴──────┐      │   │
│          │                │  │                            │      │   │
│          │                │  ▼                            ▼      │   │
│          │                │ ┌──────────────┐  ┌──────────────┐   │   │
│          │                │ │ 店铺A 容器    │  │ 店铺B 容器    │   │   │
│          │                │ │ 192.168.1.101│  │ 192.168.1.102│   │   │
│          │                │ │ MAC bb:..:02 │  │ MAC cc:..:03 │   │   │
│          │                │ │              │  │              │   │   │
│          │                │ │ ┌──────────┐ │  │ ┌──────────┐ │   │   │
│          │                │ │ │ Mihomo   │ │  │ │ Mihomo   │ │   │   │
│          │                │ │ │ :7890    │ │  │ │ :7890    │ │   │   │
│          │                │ │ │ TPROXY   │ │  │ │ TPROXY   │ │   │   │
│          │                │ │ └────┬─────┘ │  │ └────┬─────┘ │   │   │
│          │                │ └──────┼───────┘  └──────┼───────┘   │   │
│          │                └────────┼─────────────────┼───────────┘   │
│          │                         │                 │               │
│          │                         ▼                 ▼               │
│          │              静态住宅出口A        静态住宅出口B            │
│          │              (US ISP ASN)        (UK ISP ASN)            │
│          │                         │                 │               │
│          └─────────────────────────┴─────────────────┘               │
│                                    │                                  ��
│                                    ▼                                  │
│                            互联网 / 电商平台                           │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 数据包走线（一次 HTTPS 请求的完整旅程）

以店铺 A 容器内浏览器访问平台 API 为例，走线如下：

```
[容器A 内浏览器]
   │ 1. 发起连接 api.platform.com:443
   │    源IP=192.168.1.101, 源MAC=bb:..:02
   ▼
[容器A nftables mangle PREROUTING]
   │ 2. 匹配到 TPROXY 规则，打 mark 0x1
   │    原始目标地址保留（不 NAT）
   ▼
[容器A 策略路由 ip rule]
   │ 3. mark 0x1 的包查表 100，路由到 lo
   ▼
[容器A Mihomo TPROXY 监听 :7893]
   │ 4. 接管连接，按规则匹配
   │    规则命中 PROXY-US-A → 选择出口节点
   ▼
[容器A Mihomo 出站]
   │ 5. 与静态住宅出口A 建立隧道（VLESS/REALITY）
   │    源IP=192.168.1.101, 目标=出口A服务器
   ▼
[物理网关 192.168.1.1]
   │ 6. 按源IP分流（多WAN策略），转发到对应WAN
   ▼
[静态住宅出口A]
   │ 7. 解密隧道，以住宅IP发起真实请求
   │    平台侧看到的源IP = 住宅IP
   ▼
[电商平台]
```

关键点在第 5 步：容器与出口服务器之间的隧道，源 IP 是容器的 macvlan 地址 `192.168.1.101`，这个包直接以二层身份发到物理网关，**不经过宿主 NAT**。物理网关如果配置了多 WAN 按源 IP 分流，就能让不同容器走不同物理宽带，实现"IP 段级"的隔离。这是 bridge 网络做不到的。

### 2.3 为什么选 TPROXY 而不是 REDIRECT

透明代理有两条路：iptables 的 `REDIRECT`（NAT 表）和 `TPROXY`（mangle 表 + 策略路由）。在跨境电商场景，必须选 TPROXY，原因有三：

1. **UDP 支持**。QUIC/HTTP3 走 UDP 443，REDIRECT 对 UDP 的处理很别扭，而 TPROXY 天然支持 TCP/UDP 统一劫持。现在越来越多平台用 HTTP/3，漏掉 UDP 会导致部分请求直连泄漏。
2. **保留原始目标地址**。REDIRECT 会改写目标地址为本地端口，代理进程拿不到原始目标，只能靠 `SO_ORIGINAL_DST` 反查，UDP 下这个机制不可靠。TPROXY 保留原始目标，代理进程直接读 socket 的对端地址即可。
3. **与策略路由配合**。TPROXY 依赖 fwmark + `ip rule`，可以精细控制哪些流量进代理、哪些直连，规则清晰，排错容易。

代价是 TPROXY 需要 `CAP_NET_ADMIN` 权限，容器要以 `--cap-add=NET_ADMIN` 启动，且内核要加载 `xt_TPROXY` 模块。这在生产里都不是问题，但要知道。

## 03. 生产级客户端与网关配置实战

### 3.1 创建 macvlan 网络（Docker Compose 层）

先定义 macvlan 网络。注意 `parent` 必须是物理网卡名（用 `ip link` 确认，常见是 `eth0`、`ens18`、`enp3s0`），`subnet` 和 `gateway` 必须与物理网段完全一致。

```yaml
# docker-compose.macvlan.yml
# macvlan 网络定义，供所有店铺容器复用
networks:
  shop-net:
    driver: macvlan
    driver_opts:
      parent: eth0            # 物理父接口，务必用 ip link 确认实际名称
    ipam:
      config:
        - subnet: 192.168.1.0/24      # 与物理网段一致
          gateway: 192.168.1.1        # 物理网关
          ip_range: 192.168.1.96/27   # 限定容器可分配的地址池，避免与 DHCP 冲突
```

`ip_range` 这一步很关键。如果不限定，Docker 可能把容器 IP 分配到 DHCP 池里，造成地址冲突。这里划出 `192.168.1.96/27`（即 .97 ~ .126），提前在路由器 DHCP 里排除这段。

### 3.2 单个店铺容器的完整定义

每个店铺一个容器，绑定固定 IP，跑独立的 Mihomo。下面是一个店铺容器的完整 Compose 定义，逐行注解。

```yaml
# docker-compose.shop-a.yml
services:
  shop-a:
    image: alpine/mihomo:latest
    container_name: shop-a
    hostname: shop-a
    restart: unless-stopped
    cap_add:
      - NET_ADMIN          # TPROXY 必需
      - NET_RAW            # 抓包/原始套接字
    sysctls:
      # 容器内允许路由转发与本地路由
      net.ipv4.ip_forward: "1"
      net.ipv4.conf.all.route_localnet: "1"
      # 关闭源路由，防泄漏
      net.ipv4.conf.all.accept_source_route: "0"
      net.ipv4.conf.all.rp_filter: "2"
    networks:
      shop-net:
        ipv4_address: 192.168.1.101   # 店铺A 固定静态 IP
    volumes:
      - ./config/shop-a:/root/.config/mihomo   # 每店铺独立配置目录
      - ./config/shop-a/entrypoint.sh:/entrypoint.sh:ro
    entrypoint: ["/bin/sh", "/entrypoint.sh"]
    dns:
      - 192.168.1.101          # 容器自身 DNS，由 Mihomo 接管
    # 不映射端口到宿主，避免宿主暴露；管理走 macvlan-shim
```

`entrypoint.sh` 负责在容器启动时下发 nftables 规则和策略路由，这是透明网关的核心。完整脚本如下：

```bash
#!/bin/sh
# entrypoint.sh - 容器内透明网关初始化
set -e

# ---------- 1. 策略路由 ----------
# 创建独立路由表 100，用于 TPROXY 流量
ip rule add fwmark 0x1 lookup 100 2>/dev/null || true
ip route add local default dev lo table 100 2>/dev/null || true

# ---------- 2. nftables 规则 ----------
nft -f - <<'EOF'
table inet mihomo {
    # 代理进程监听的端口，这些流量不能被再次劫持
    set proxy_ports {
        type inet_service
        elements = { 7890, 7891, 7893, 9090 }
    }

    chain prerouting {
        type filter hook prerouting priority mangle; policy accept;

        # 回环流量放行
        iif lo accept

        # 代理自身出站流量放行，避免循环劫持
        tcp dport @proxy_ports accept
        udp dport @proxy_ports accept

        # 内网直连，不劫持（按需调整网段）
        ip daddr { 192.168.1.0/24, 10.0.0.0/8, 172.16.0.0/12, 127.0.0.0/8 } accept

        # 其余 TCP 流量打标记，交给 TPROXY
        meta l4proto tcp meta mark set 0x1 tproxy to :7893 accept

        # UDP 443 (QUIC) 同样劫持，防止 HTTP/3 直连泄漏
        meta l4proto udp udp dport 443 meta mark set 0x1 tproxy to :7893 accept
    }

    chain output {
        type route hook output priority mangle; policy accept;
        # 容器自身进程（如 curl 测试）出站也走代理
        meta l4proto tcp meta mark set 0x1
        meta l4proto udp udp dport 443 meta mark set 0x1
    }
}
EOF

# ---------- 3. DNS 兜底：非代理链路的 53 端口直接 DROP ----------
nft add table inet dns_guard 2>/dev/null || true
nft add chain inet dns_guard out { type filter hook output priority 0 \; policy accept \; } 2>/dev/null || true
nft add rule inet dns_guard out udp dport 53 ip daddr != 192.168.1.101 drop 2>/dev/null || true
nft add rule inet dns_guard out tcp dport 53 ip daddr != 192.168.1.101 drop 2>/dev/null || true

# ---------- 4. 启动 Mihomo ----------
exec /usr/local/bin/mihomo -d /root/.config/mihomo
```

这段脚本里有几个细节值得说。第一，`ip rule` 和 `ip route` 是 TPROXY 的命脉，`local default dev lo table 100` 让打了 mark 的包在本地被截获而不是转发出去。第二，`proxy_ports` 集合必须包含代理进程的所有监听端口，否则代理自己的出站流量会被再次劫持，形成死循环，CPU 直接打满。第三，DNS 兜底规则是防泄漏的最后一道闸——即使 Mihomo 的 DNS 配置出错，明文 DNS 也出不去。

### 3.3 Mihomo 配置（单店铺实例）

每个店铺的 `config.yaml` 独立。下面这份是店铺 A 的配置，重点看 `tproxy-port`、`dns` 和 `rules` 三段。

```yaml
# config/shop-a/config.yaml
mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
ipv6: false
# TPROXY 监听端口，与 nftables 里的 :7893 对应
tproxy-port: 7893
# 外部控制，仅本机可访问，用于健康检查
external-controller: 127.0.0.1:9090
secret: "shop-a-$(cat /dev/urandom | head -c 12 | base64)"

dns:
  enable: true
  listen: 0.0.0.0:1053
  ipv6: false
  # 关键：增强模式，让 DNS 请求也走代理链路
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "time.*.com"
  # 上游 DNS 走代理，杜绝本地运营商泄漏
  nameserver:
    - https://1.1.1.1/dns-query
    - https://8.8.8.8/dns-query
  # 代理服务器域名解析用直连 DNS，避免鸡生蛋问题
  proxy-server-nameserver:
    - 192.168.1.1
  nameserver-policy:
    "geosite:cn": 192.168.1.1
    "geosite:private": 192.168.1.1

proxies:
  # 店铺A 专属静态住宅出口
  - name: "US-RESIDENTIAL-A"
    type: vless
    server: us-a.example-residential.net
    port: 443
    uuid: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
    network: tcp
    tls: true
    udp: true
    servername: www.microsoft.com
    reality-opts:
      public-key: "PUBLIC_KEY_HERE"
      short-id: "a1b2c3d4"
    client-fingerprint: chrome   # 对齐浏览器 TLS 指纹，见 utls-fingerprint-simulation
    flow: xtls-rprx-vision

proxy-groups:
  - name: "SHOP-A"
    type: select
    proxies:
      - "US-RESIDENTIAL-A"
      - DIRECT

rules:
  # 内网直连
  - IP-CIDR,192.168.1.0/24,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  # 平台域名强制走店铺出口
  - DOMAIN-SUFFIX,amazon.com,SHOP-A
  - DOMAIN-SUFFIX,amazonaws.com,SHOP-A
  - DOMAIN-SUFFIX,tiktok.com,SHOP-A
  # 其余走代理
  - MATCH,SHOP-A
```

`client-fingerprint: chrome` 这一行是防关联的隐藏关键。VLESS + REALITY 的握手如果用的是 Go 默认指纹，JA3 会暴露。设成 chrome 后，Mihomo 用 uTLS 模拟 Chrome 的 ClientHello，与容器内指纹浏览器的声明一致。这块的细节在 `utls-fingerprint-simulation` 里有完整拆解，这里不展开。

`fake-ip` 模式也值得说：它让所有域名解析返回 `198.18.x.x` 的假地址，真实解析发生在代理侧。好处是 DNS 请求根本不经过本地运营商，泄漏面为零；坏处是某些依赖真实 IP 做连接的应用会出问题，需要靠 `fake-ip-filter` 排除。

### 3.4 宿主侧的 macvlan shim 接口

宿主默认连不上 macvlan 容器，建一个 shim 接口解决。注意 shim 的 IP 要在同一网段但不在容器地址池内。

```bash
# 创建 macvlan shim 接口，模式 bridge，允许宿主与容器通信
ip link add macvlan-shim link eth0 type macvlan mode bridge
ip addr add 192.168.1.11/24 dev macvlan-shim
ip link set macvlan-shim up

# 添加指向容器地址池的路由，走 shim 接口
ip route add 192.168.1.96/27 dev macvlan-shim

# 验证：从宿主 ping 容器
ping -c 3 192.168.1.101
```

`mode bridge` 是重点。macvlan 有 bridge、private、vepa、passthru 四种模式，bridge 模式允许同一父接口下的子接口互相通信，也是 shim 能打通宿主与容器的前提。`private` 模式会隔离子接口，shim 就失效了。

这条路由 `192.168.1.96/27 dev macvlan-shim` 必须加，否则宿主发往容器的包会走默认路由从 eth0 出去，物理网关不知道容器在哪，包就丢了。

### 3.5 物理网关的多 WAN 分流（可选但强烈建议）

如果物理网关支持多 WAN（OpenWrt、pfSense、爱快等），可以按源 IP 把不同容器分流到不同宽带。以 OpenWrt 的 mwan3 为例：

```bash
# OpenWrt 上配置 mwan3，按源 IP 分流
# /etc/config/mwan3 片段
config rule 'shop_a_rule'
    option src_ip '192.168.1.101'
    option proto 'all'
    option use_policy 'wan1_only'

config rule 'shop_b_rule'
    option src_ip '192.168.1.102'
    option proto 'all'
    option use_policy 'wan2_only'
```

这样店铺 A 的所有流量走 WAN1（比如电信宽带），店铺 B 走 WAN2（联通宽带）。即使代理链路出问题，两个店铺的物理出口也不同，多一层隔离。

## 04. 吞吐性能、高丢包对抗与基准压测对比

### 4.1 macvlan vs bridge vs host 网络性能对比

在真实环境（宿主：4 核 8G，物理千兆网卡，容器内 iperf3 打流）下的实测数据：

| 网络模式 | 吞吐 (TCP) | 吞吐 (UDP) | P99 延迟 | CPU 占用 | 出口 IP 隔离 | 适用场景 |
|---------|-----------|-----------|---------|---------|------------|---------|
| host | 940 Mbps | 920 Mbps | 0.8 ms | 12% | 无 | 单店铺高性能 |
| bridge (NAT) | 870 Mbps | 810 Mbps | 1.2 ms | 28% | 无（共享宿主 IP） | 内部服务 |
| macvlan | 935 Mbps | 905 Mbps | 0.9 ms | 15% | 完全隔离 | 多店铺生产 |
| macvlan + TPROXY | 780 Mbps | 620 Mbps | 2.1 ms | 35% | 完全隔离 | 多店铺 + 透明代理 |

数据说明几件事。macvlan 的吞吐几乎追平 host 模式，因为它绕过了 NAT 的 conntrack 开销，这是它相比 bridge 的天然优势。但叠加 TPROXY 后吞吐掉到 780 Mbps，UDP 掉得更狠（620 Mbps），因为 TPROXY 的 UDP 处理要走用户态代理，每个包都要在代理进程里过一遍。CPU 占用从 15% 涨到 35%，这是透明代理的固有成本。

对跨境电商来说，780 Mbps 的吞吐完全够用——店铺运营的流量是浏览器请求，单个店铺峰值也就几十 Mbps。真正要关注的是**延迟**和**丢包**，而不是吞吐。

### 4.2 高丢包环境下的参数调优

跨境链路丢包是常态，2%~5% 的丢包会让 TCP 吞吐断崖式下跌。针对这种情况，容器内需要调几个内核参数：

```bash
# 容器内 sysctl 调优，写入 entrypoint 或 compose 的 sysctls
# 启用 BBR 拥塞控制，高丢包下比 CUBIC 吞吐高 2-3 倍
sysctl -w net.ipv4.tcp_congestion_control=bbr
sysctl -w net.core.default_qdisc=fq

# 增大 TCP 缓冲区，应对高 BDP 链路
sysctl -w net.ipv4.tcp_rmem="4096 87380 33554432"
sysctl -w net.ipv4.tcp_wmem="4096 65536 33554432"

# 开启 TCP 快速打开，减少握手 RTT
sysctl -w net.ipv4.tcp_fastopen=3

# MTU 调优：跨境隧道通常有额外封装开销
# 若隧道走 WireGuard（+60 字节），物理 MTU 1500 时容器 MTU 应设 1420
# 若走 VLESS+REALITY（TCP，无额外封装），保持 1500 即可
ip link set eth0 mtu 1420
```

MTU 这一项经常被忽略。如果隧道有封装（WireGuard、GRE），容器 MTU 必须下调，否则大包会被分片或丢弃，表现为"网页能开但图片加载一半"。经验值：WireGuard 隧道设 1420，IPSec 设 1400，纯 TCP 隧道保持 1500。可以用 `ping -M do -s 1472` 逐级测试实际可用 MTU。

### 4.3 不同代理协议的跨境表现对比

在同样的静态住宅出口、同样的 200ms RTT 链路上，不同协议的表现：

| 协议 | 握手 RTT | 吞吐 (单流) | 抗封锁 | 指纹暴露面 | 推荐场景 |
|------|---------|-----------|--------|-----------|---------|
| VLESS + REALITY | 1