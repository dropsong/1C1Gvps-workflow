# 1C1G 轻量公网 VPS 全栈个人工作流搭建与避坑指南

> 本文记录如何将一台 **1 vCPU / 1 GB RAM / 30 GB 磁盘** 的轻量公网 VPS（以 Google Cloud 免费层 `e2-micro` 俄勒冈节点 + Debian 13 为例），配合一个自有域名、Cloudflare、桌面端 Clash Verge Rev、Tailscale 与移动端 `sing-box`，打造成一套**极低内存占用（含 VPS Tailscale 私有管理面常驻约 450–490 MiB）、公网零 SSH 暴露、低成本、可长期维护**的个人基础设施工作流。
>
> **文档说明**：文中所有域名、IP、密钥、UUID、Token 均已脱敏为占位符（如 `example.com`、`<YOUR_VPS_IP>`、`<YOUR_UUID>`），读者按步骤替换为自己的信息即可完整复现。

---

## 目录

1. [需求动机与架构设计](#一需求动机与架构设计)
   - [为什么 AI 平台/Serverless 沙盒替代不了独立 VPS](#11-为什么-ai-平台serverless-沙盒替代不了独立-vps)
   - [选型取舍与边界收束（做什么 vs 不做什么）](#12-选型取舍与边界收束做什么-vs-不做什么)
   - [总体架构与端口/域名规划](#13-总体架构与端口域名规划)
   - [1C1G 内存优化原则与实测对比](#14-1c1g-内存优化原则与实测对比)
2. [云端与三方平台网页端配置](#二云端与三方平台网页端配置)
   - [Google Cloud（GCP）控制台配置](#21-google-cloudgcp控制台配置)
   - [域名注册商与 Cloudflare DNS 托管](#22-域名注册商与-cloudflare-dns-托管)
   - [Cloudflare SSL/TLS 与 15 年 Origin CA 源站证书](#23-cloudflare-ssltls-与-15-年-origin-ca-源站证书)
   - [GCP VPC 防火墙精细收敛](#24-gcp-vpc-防火墙精细收敛)
   - [本地 SSH 免密登录与主机加固](#25-本地-ssh-免密登录与主机加固)
3. [VPS 服务端常驻服务详解与部署](#三vps-服务端常驻服务详解与部署)
   - [基础准备、日志瘦身与内核网络调优（BBR）](#31-基础准备日志瘦身与内核网络调优bbr)
   - [服务 1：sing-box（VLESS Reality + Hysteria 2 双协议代理，端口 8443）](#32-服务-1sing-boxvless-reality--hysteria-2-双协议代理端口-8443)
   - [服务 2：Caddy（端口 443 统一 HTTPS 反向代理）](#33-服务-2caddy端口-443-统一-https-反向代理)
   - [服务 3：Memos（带数学公式的碎片化笔记、轻量书签与临时文件中转）](#34-服务-3memos带数学公式的碎片化笔记轻量书签与临时文件中转)
   - [服务 4：dufs（Zotero WebDAV 附件同步服务）](#35-服务-4dufszotero-webdav-附件同步服务)
   - [服务 5：vnstat + Shell + Cron + Telegram（流量与健康监控告警）](#36-服务-5vnstat--shell--cron--telegram流量与健康监控告警)
   - [服务 6：Tailscale（VPS 私有隧道管理面、收口公网 22 与停用 fail2ban）](#37-服务-6tailscalevps-私有隧道管理面收口公网-22-与停用-fail2ban)
4. [桌面端配置：Linux + Clash Verge Rev + Tailscale](#四桌面端配置linux--clash-verge-rev--tailscale)
   - [Clash Verge Rev 注入自建 VPS（Reality + Hysteria 2 弱网多模式）](#41-clash-verge-rev-注入自建-vpsreality--hysteria-2-弱网多模式)
   - [Clash Verge Rev 与 Tailscale 三层防冲突规则](#42-clash-verge-rev-与-tailscale-三层防冲突规则)
   - [Debian / Linux 本机安装并启动 Tailscale](#43-debian--linux-本机安装并启动-tailscale)
   - [配置 Taildrop 双向文件互传（自动收件 + 免 sudo 推送）](#44-配置-taildrop-双向文件互传自动收件--免-sudo-推送)
5. [移动端配置：Android sing-box 融合翻墙 + Tailscale 串流](#五移动端配置android-sing-box-融合翻墙--tailscale-串流)
   - [为什么移动端用 sing-box 融合 Tailscale](#51-为什么移动端用-sing-box-融合-tailscale)
   - [完整移动端 sing-box 配置模板与 VLESS 分享链接](#52-完整移动端-sing-box-配置模板与-vless-分享链接)
   - [手机/平板导入后的必做设置与 Moonlight 串流](#53-手机平板导入后的必做设置与-moonlight-串流)
   - [手机端 sing-box 使用 Taildrop 双向互传文件](#54-手机端-sing-box-使用-taildrop-双向互传文件)
6. [实战踩坑与排错全记录（11 个核心坑）](#六实战踩坑与排错全记录11-个核心坑)
7. [全链路验收清单](#七全链路验收清单)
8. [远期扩展路线图](#八远期扩展路线图)
   - [家庭内网服务公网反代（VPS Tailscale + Caddy，取代 Rathole）](#81-家庭内网服务公网反代vps-tailscale--caddy取代-rathole)
   - [Zotero WebDAV 迁至 Tailscale 内网](#82-zotero-webdav-迁至-tailscale-内网)
   - [公网浏览器串流完整版 Zotero（linuxserver/zotero + VPS Caddy）](#83-公网浏览器串流完整版-zoterolinuxserverzotero--vps-caddy)
   - [其他按需扩展项（公网实验沙盒 / CrossDesk）](#84-其他按需扩展项公网实验沙盒--crossdesk)

---

## 一、需求动机与架构设计

### 1.1 为什么 AI 平台/Serverless 沙盒替代不了独立 VPS

很多云 IDE、AI 服务或 Serverless 平台自带免费的小容器，但它们通常存在三个结构性限制：
1. **没有独立公网 IPv4 与可控入站端口**：隐藏在平台网关/NAT 后面，往往只放行 HTTP/HTTPS，无法监听自定义 TCP/UDP 端口，因此做不了代理服务端、内网穿透控制面、STUN/DERP 中继或公网网络协议实验。
2. **无状态与休眠回收机制**：容器空闲即挂起或销毁，无法 7×24 小时维持长连接、定时监控脚本或托管 SQLite 持久化数据库（如笔记库）。
3. **协议与权限限制**：禁止 TUN 设备、代理转发和底层网络实验。

因此，一台带**独立公网 IPv4 + 完整 root 权限 + 自有域名**的 1C1G VPS，在个人工作流中的最佳定位是：**全天候公网入口、轻量常驻服务与低延迟控制面**；而重算力、大存储与游戏/桌面渲染则保留在家里主力机上。

### 1.2 选型取舍与边界收束（做什么 vs 不做什么）

在 1C1G（实际可用物理内存约 `964 MiB` + `1 GiB` Swap）上，克制比堆功能更重要。以下是经过对比评估后的明确边界：

| 需求领域 | 最终选型 | 放弃的方案 | 决策依据 |
| :--- | :--- | :--- | :--- |
| **碎片化笔记 & 书签** | **Memos**（Go + SQLite） | Linkding / Shiori | Memos **原生支持 KaTeX 数学公式**（行内与块级 LaTeX），可用 `#bookmark` 标签兼做轻量书签，且支持 Local 文件系统临时传文件；Linkding 与 Shiori 均不原生支持数学公式。 |
| **代理服务端** | **纯 `systemd` `sing-box`** | 3x-ui Web 面板 + Xray | 3x-ui Web 面板常驻即占 `~100 MiB` 内存，且多开公网面板端口（如 `54321`）。单人自用完全不需要常驻 Web 面板，换纯 `sing-box` 立省 `120–160 MiB` 内存（实际常驻仅 `~15–30 MiB`），且桌面端 Clash Verge（Mihomo 内核）完全兼容无需更换客户端。 |
| **Web 入口 & HTTPS** | **Caddy**（单二进制独占 443） | Nginx + Certbot | Caddy 配置极简、单二进制约 `25–35 MiB`，配合 Cloudflare 15 年 Origin CA 证书连 80 端口与自动续期都不需要。 |
| **Zotero 附件同步** | **`dufs`**（Rust 单二进制 WebDAV） | Nextcloud / OwnCloud | 附件体量 `< 10 GB`（实际 `< 1 GB`），VPS 剩余 `25 GB` 磁盘绰绰有余。`dufs` 仅占 `~5–10 MiB` 内存，原生完整支持 WebDAV 协议。 |
| **流量与资源监控** | **`vnstat` + Shell + Cron + Telegram** | GCP 官方 Ops Agent | GCP Ops Agent 常态吃 `50–150 MiB` 内存，对 1C1G 太重；`vnstatd` 仅占 `2–5 MiB` 且重启不丢月度统计，配合每天跑一次的 Shell 脚本与 GCP 云端账单预算告警，几乎零常驻开销。 |
| **跨网组网 & 远程桌面/命令行** | **Tailscale 官方免费控制面 + SSH + Sunshine/Moonlight** | WebSSH / 俄勒冈私有 DERP / Headscale / CrossDesk（暂缓） | 1）公网裸奔 WebSSH 攻击面大，走 Tailscale 内网 SSH 最安全；<br>2）俄勒冈物理位置不占优，Tailscale 官方东京 DERP 仅 `~68 ms` 且家宽/移动网支持 UDP P2P 打洞直连，不走 VPS 流量；<br>3）已有 Sunshine + Moonlight，加 Tailscale 即是高帧率远程桌面。 |

### 1.3 总体架构与端口/域名规划

```mermaid
flowchart LR
    subgraph Desktop["桌面端 Linux"]
        CV["Clash Verge Rev (Mihomo)"]
        TSL["Tailscale 客户端 (--accept-dns=false)"]
        SUN["Sunshine / SSH"]
    end

    subgraph Mobile["移动端 Android 手机/平板"]
        SB_M["sing-box (SFA): 代理 + 内置 Tailscale Endpoint"]
        ML["Moonlight / 浏览器"]
    end

    subgraph Cloud["Cloudflare (DNS + WAF + Full Strict)"]
        CF_O["橙云 Proxied: notes / dav"]
        CF_G["灰云 DNS Only: vps"]
    end

    subgraph VPS["GCP 1C1G VPS (Standard Tier 200 GiB/月免费出站)"]
        CADDY["Caddy :443 (仅允许 CF 15个IP段)"]
        SB_S["sing-box :8443 (VLESS Reality TCP + Hysteria 2 UDP)"]
        TS_S["tailscaled (--accept-dns=false) -> sshd :22"]
        MEMOS["Memos 127.0.0.1:5230"]
        DUFS["dufs WebDAV 127.0.0.1:5240"]
        VN["vnstat + Cron -> Telegram"]
    end

    CV -->|"直连 <YOUR_VPS_IP>:8443 (Reality TCP / Hy2 UDP)"| SB_S
    CV -->|"晚高峰经机场前置 -> vps.example.com:8443"| SB_S
    SB_M -->|"外网流量 -> <YOUR_VPS_IP>:8443 (Hy2 / Reality)"| SB_S
    ML --> SB_M
    SB_M <-->|"Tailscale P2P UDP 打洞直连 (不走 VPS 流量)"| TSL
    TSL -->|"Tailscale 私有隧道 SSH (公网 22 已关闭)"| TS_S
    TSL --- SUN

    CF_O -->|"443 + 15年 Origin CA"| CADDY
    CADDY --> MEMOS
    CADDY --> DUFS
```

**端口与域名分配表**：

| 组件 | 监听地址/端口 | 公网访问方式 | 域名与代理状态 | GCP 防火墙策略 |
| :--- | :--- | :--- | :--- | :--- |
| **SSH** | `0.0.0.0:22` | **仅经 Tailscale 私有隧道**（禁密码、禁 root，公网直连已关闭） | Tailscale IP `<YOUR_VPS_TS_IP>` | **删除 `default-allow-ssh`**，仅放行 GCP IAP（`35.235.240.0/20 -> tcp:22`）作控制台网页应急救援 |
| **tailscaled** | WireGuard 隧道 | 私有 Tailnet（`gcp-vps` 节点） | — | 无需公网入站规则（自动打洞 / DERP） |
| **Caddy** | `*:443` | 仅经 Cloudflare 回源 | `notes.example.com`（橙云）<br>`dav.example.com`（橙云） | **仅放行 Cloudflare 官方 15 个 IPv4 网段**访问 `tcp:443` |
| **sing-box** | `*:8443`（TCP + UDP） | VLESS Reality 直连 / 机场中转 + Hysteria 2 弱网直连 | `vps.example.com`（灰云）或裸 IP | 放行 `tcp:8443` 与 `udp:8443`（`0.0.0.0/0`） |
| **Memos** | `127.0.0.1:5230` | 仅本机回环，由 Caddy 反代 | `https://notes.example.com` | 不对外开放 |
| **dufs WebDAV** | `127.0.0.1:5240` | 仅本机回环，由 Caddy 反代 | `https://dav.example.com/zotero/` | 不对外开放 |
| **vnstatd** | 本地守护进程 | 无网络监听 | — | — |

### 1.4 1C1G 内存优化原则与实测对比

**1C1G 黄金原则**：
1. **能用原生单二进制 + `systemd` 跑的服务，绝不常驻 Docker**（空跑 `dockerd + containerd` 就会吃掉 `70–120 MiB` 内存）。
2. **必须配置 `1 GiB` Swap** 作为峰值缓冲，防止瞬时内存尖峰触发 OOM Killer。
3. **限制 `systemd-journald` 体积**（默认可能吃掉 `45+ MiB` 内存）。

**实测内存对比（964 MiB 物理内存 + 1 GiB Swap）**：

| 状态 | 运行服务 | 已用内存 | 可用内存 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| **改造前** | OS + 3x-ui 面板（`~103 MiB`）+ Xray（`~34 MiB`） | `~465 MiB` | `~498 MiB` | 仅跑代理就吃掉近一半内存 |
| **基础改造后** | OS + `sing-box`（`~15 MiB`）+ `Caddy` + `Memos` + `dufs` + `vnstat` + `fail2ban` | `~380–440 MiB` | `~520–587 MiB` | 多跑了 4 个核心服务，可用内存反而增加 |
| **收口公网 SSH 后（最终态）** | 以上 5 项 + `tailscaled`（停用冗余 `fail2ban` 回收 `~20 MiB`） | **`~450–490 MiB`** | **`~474–510 MiB`** | **公网零 SSH 爆破面，物理可用内存仍接近一半** |

---

## 二、云端与三方平台网页端配置

### 2.1 Google Cloud（GCP）控制台配置

#### 1. 确认网络层级为 Standard Tier（防止高额流量账单）
GCP 免费层 `e2-micro`（美西俄勒冈 `us-west1` 等符合条件的区域）的免费出站规则差异极大：
* **Premium Tier（默认）**：每月仅 **1 GiB** 免费出站，超额立即按高价扣费。
* **Standard Tier**：每月每个计费账号提供 **200 GiB 免费公网出站（Egress / TX）**，入站（Ingress / RX）免费，按**美国太平洋时间每月 1 日**重置。

**操作路径**：
1. 打开 GCP 控制台 → **Compute Engine → 虚拟机实例** → 点击你的实例 → 点 **修改（Edit）**。
2. 在 **网络接口（Network interfaces）** 中展开主网卡 → 将 **网络服务层级（Network Service Tier）** 确认/修改为 **标准（Standard）** → 保存。

#### 2. 配置 Cloud Billing 账单预算告警（零资源兜底）
1. 打开 GCP 控制台 → **结算（Billing）→ 预算和提醒（Budgets & alerts）→ 创建预算**。
2. 范围选择当前项目，预算金额设为 **`$1`**（或你可接受的最低阈值），勾线 50% / 90% / 100% 邮件提醒。
3. 该告警完全在云端计费系统运行，不消耗任何 VPS 内存，可在意外触发付费 SKU 时第一时间邮件通知。

---

### 2.2 域名注册商与 Cloudflare DNS 托管

#### 1. 将域名添加到 Cloudflare
1. 登录 [Cloudflare 控制台](https://dash.cloudflare.com/) → **Domains → Add domain → Connect an existing domain**。
2. 输入你的主域名 `example.com` → 选择 **Free（`$0`）** 套餐。
3. Cloudflare 会分配一对专属 NS（名称服务器），形如：
   * `<ns1>.ns.cloudflare.com`
   * `<ns2>.ns.cloudflare.com`

#### 2. 在域名注册商网站修改 NS（**务必先关 DNSSEC！**）
> **极其关键的操作顺序**：切 NS 之前，务必先在原域名注册商后台检查 **DNSSEC** 是否开启！如果开启了，**必须先关闭/删除 DNSSEC**，等公网生效后再去修改 NS，否则会触发“DNSSEC 死锁”（详见第六章踩坑 #1）。

以 Northwest Registered Agent（其他注册商如 Namecheap / Porkbun / 阿里云同理）为例：
1. 进入 `example.com` 的 **DNS Settings → DNSSEC**，确认关闭（或先删掉旧 DS 记录）。
2. 进入 **General → Nameserver Settings → Edit / Add**，选择 **External nameservers（自定义 DNS 服务器）**。
3. 填入 Cloudflare 分配的两个 NS 地址并点击 **Save**。
4. 可在任意终端通过 `.com` 注册局 RDAP 实时验证是否生效（无需苦等本地 DNS 缓存）：
   ```bash
   curl -s "https://rdap.verisign.com/com/v1/domain/example.com" | jq '{delegationSigned: .secureDNS.delegationSigned, nameservers: [.nameservers[].ldhName]}'
   ```
   确认返回 `"delegationSigned": false` 且 `nameservers` 为 Cloudflare 的两个 NS 后，回到 Cloudflare 的 **Overview** 页面点击 **Check nameservers now**，通常 1–5 分钟内域名状态会变为 **Active**。

#### 3. 在 Cloudflare 配置 DNS 记录
进入 **DNS → Records → Add record**，添加以下 3 条 `A` 记录（均指向你的 VPS 公网 IP `<YOUR_VPS_IP>`）：

| Type | Name | Content | Proxy status（云朵） | 用途 |
| :--- | :--- | :--- | :--- | :--- |
| `A` | `notes` | `<YOUR_VPS_IP>` | **Proxied（橙云）** | Memos 笔记与轻量书签 |
| `A` | `dav` | `<YOUR_VPS_IP>` | **Proxied（橙云）** | Zotero WebDAV 同步 |
| `A` | `vps` | `<YOUR_VPS_IP>` | **DNS only（灰云）** | `sing-box` 机场中转域名 / 直连 SSH（**严禁开橙云**） |

> *注意*：若此前未用原注册商的停放页，建议删除自动扫描导入的无关 `*` 或 `www` 停放页 A 记录；若保留原邮箱则不要删 MX / TXT 记录。

---

### 2.3 Cloudflare SSL/TLS 与 15 年 Origin CA 源站证书

为了让浏览器 ↔ Cloudflare ↔ VPS 全程严格加密，同时省去在 VPS 开放 80 端口和频繁续期证书的麻烦，推荐组合：**`Full (Strict)` + Cloudflare 15 年免费 Origin CA 源站证书**。

1. **开启严格加密模式**：
   * 进入 Cloudflare → `example.com` → **SSL/TLS → Overview → Configure**。
   * 选择 **`Full (Strict)`** → 点击 **Save**。（切勿选 `Flexible`，否则回源明文且极易无限重定向。）
2. **签发 15 年免费源站证书**（需等域名状态变为 **Active** 后操作）：
   * 进入 **SSL/TLS → Origin Server → Create Certificate**。
   * 保持默认选项：
     * Generate private key and CSR with Cloudflare（`RSA 2048`）
     * Hostnames：`*.example.com`、`example.com`
     * Certificate Validity：**`15 years`**
   * 点击 **Create**，页面会给出两段 PEM 文本：
     * **Origin Certificate** → 保存到 VPS 的 `/etc/caddy/certs/origin.pem`
     * **Private Key** → 保存到 VPS 的 `/etc/caddy/certs/origin.key`（**仅此页面显示一次**，请妥善保存）
   * 点击 **OK** 完成。

> **安全提示**：Origin CA 证书仅受 Cloudflare 信任、不被浏览器直接信任，正好与下文“GCP 防火墙锁死 443 只允许 Cloudflare 回源”形成天作之合。

---

### 2.4 GCP VPC 防火墙精细收敛

核心思路：**最小暴露面 + 防恶意扫 IP 刷流量**。
* **`tcp:443`**：只允许 Cloudflare 官方公布的 15 个 IPv4 回源网段访问。任何非 Cloudflare IP 直接扫描你的 VPS 443 端口时，数据包在进入 VPS 网卡前就会被 GCP VPC 防火墙直接丢弃——**不打到 Caddy，也不产生任何出站流量费用**。
* **`tcp:8443` & `udp:8443`**：放行 `0.0.0.0/0` 给 `sing-box`——`tcp:8443` 承载 VLESS Reality（抗探测、兼容机场中转），`udp:8443` 承载 Hysteria 2（QUIC/UDP，专治跨海高丢包与弱 Wi-Fi 抖动，未授权探测返回 `403 Forbidden`）。建议拆成两条独立规则（`allow-singbox-8443` 与 `allow-singbox-hy2-8443`），便于独立开关与回滚。
* **`tcp:22`**：初期初始化阶段可暂保留 `default-allow-ssh`；待第 [3.7 节](#37-服务-6tailscalevps-私有隧道管理面收口公网-22-与停用-fail2ban) 将 VPS 接入 Tailscale 并验通私有 SSH 后，再替换为仅放行 GCP IAP（`35.235.240.0/20`）的 `allow-iap-ssh` 并删除 `default-allow-ssh`。
* **旧端口**：彻底删除历史面板端口规则（如 `54321`、`2096`）。

打开 GCP 控制台顶部右上角的 **激活 Cloud Shell（`>_`）**，执行以下几条命令即可一次性精确配置（自动拉取 Cloudflare 最新官方 IPv4 列表，零手抄出错风险）：

```bash
# 1. 拉取 Cloudflare 官方全部 IPv4 回源段并逗号拼接
CF_IPS=$(curl -fsSL https://www.cloudflare.com/ips-v4 | paste -sd,)

# 2. 创建（或更新）仅允许 Cloudflare 访问 443 的规则
# 若已有同名规则（如 allow-https-443），改用 update 即可：
gcloud compute firewall-rules create allow-https-443 \
  --direction=INGRESS \
  --priority=1000 \
  --network=default \
  --action=ALLOW \
  --rules=tcp:443 \
  --source-ranges="$CF_IPS"

# 3. 放行 sing-box 使用的 8443 端口（TCP 给 VLESS Reality，UDP 给 Hysteria 2）
gcloud compute firewall-rules create allow-singbox-8443 \
  --direction=INGRESS \
  --priority=1000 \
  --network=default \
  --action=ALLOW \
  --rules=tcp:8443 \
  --source-ranges=0.0.0.0/0

gcloud compute firewall-rules create allow-singbox-hy2-8443 \
  --direction=INGRESS \
  --priority=1000 \
  --network=default \
  --action=ALLOW \
  --rules=udp:8443 \
  --source-ranges=0.0.0.0/0

# 4. 如曾开过 3x-ui 面板或其他遗留端口，删除之
# gcloud compute firewall-rules delete allow-xui-panel --quiet

# 5. 核对最终入站防火墙规则表
gcloud compute firewall-rules list \
  --filter="direction=INGRESS" \
  --format="table(name,allowed,sourceRanges)"
```

---

### 2.5 本地 SSH 免密登录与主机加固

与其每次用 GCP 网页 SSH 手敲命令，不如配置本地专属 SSH 密钥，体验和自动化运维效率会提升一个量级：

1. **在本地电脑生成专用 Ed25519 密钥**：
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_gcp -C "<YOUR_LINUX_USER>"
   cat ~/.ssh/id_ed25519_gcp.pub
   ```
2. **在 GCP 控制台添加公钥**：
   * 打开 **Compute Engine → 虚拟机实例 → 修改 → SSH 密钥 → 添加项**，粘贴整行公钥并保存（GCP 会自动同步该公钥并赋予对应用户 `sudo` 权限）。
3. **配置本地 `~/.ssh/config`**（开启 `ControlMaster` 连接复用，连续执行命令极快）：
   ```sshconfig
   Host gcp
       HostName <YOUR_VPS_IP>
       User <YOUR_LINUX_USER>
       IdentityFile ~/.ssh/id_ed25519_gcp
       ServerAliveInterval 30
       ControlMaster auto
       ControlPath ~/.ssh/cm-%r@%h:%p
       ControlPersist 10m
       # 若本地直连 22 端口不稳定，可取消下行注释走本地代理端口：
       # ProxyCommand nc -X 5 -x 127.0.0.1:7897 %h %p
   ```
4. **确认 VPS 端 SSH 已加固**（Debian GCP 镜像默认通常已关闭密码与 root 登录，可用 `sshd -T` 核验生效值）：
   ```bash
   ssh gcp 'sudo sshd -T | grep -iE "^(port|permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication) "'
   ```
   理想输出应为：
   ```text
   port 22
   permitrootlogin no
   pubkeyauthentication yes
   passwordauthentication no
   kbdinteractiveauthentication no
   ```
   *(若仍有项为 `yes`，在 `/etc/ssh/sshd_config.d/99-hardening.conf` 中显式写死并 `sudo systemctl reload ssh`。完成第 3.7 节 VPS 接入 Tailscale 后，只需把本地 `~/.ssh/config` 的 `HostName` 改为 VPS 的 Tailscale IP `<YOUR_VPS_TS_IP>`，即可彻底关闭公网 22 端口。)*

---

## 三、VPS 服务端常驻服务详解与部署

### 3.1 基础准备、日志瘦身与内核网络调优（BBR）

先安装基础工具与 `vnstat`，限制 `systemd-journald` 体积防止日志吃掉过多 RAM 与磁盘，并**务必启用内核 TCP BBR + `fq` 队列与大 Socket 缓冲区**——GCP Debian 默认使用 `cubic` + 208 KB Socket 缓冲区，在跨太平洋 ~220 ms 高延迟与晚高峰丢包链路下吞吐会严重塌缩（详见第六章[坑 11](#坑-11晚高峰跨海高丢包1722叠加默认-tcp-cubic导致直连吞吐塌缩至十几-kbs)），且 Hysteria 2 / QUIC 也需要较大的 UDP 内核缓冲区：

```bash
# 安装基础依赖与流量统计守护进程
sudo apt-get update -qq
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y -qq vnstat jq curl ca-certificates tar gzip

# 限制 systemd-journald 磁盘与内存占用
sudo mkdir -p /etc/systemd/journald.conf.d
sudo tee /etc/systemd/journald.conf.d/size.conf >/dev/null << 'EOF'
[Journal]
SystemMaxUse=50M
RuntimeMaxUse=20M
EOF
sudo systemctl restart systemd-journald
sudo journalctl --vacuum-size=50M

# 持久化加载 BBR 与 FQ 模块并调优 TCP/UDP 缓冲区（重启不失效）
printf "tcp_bbr\nsch_fq\n" | sudo tee /etc/modules-load.d/bbr.conf >/dev/null
sudo tee /etc/sysctl.d/99-proxy-tuning.conf >/dev/null << 'EOF'
# Enable TCP BBR + Fair Queue (FQ) for high-RTT / lossy cross-border links
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr

# Enlarge socket buffers for high-BDP TCP and QUIC/Hysteria 2 (UDP)
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.core.rmem_default = 262144
net.core.wmem_default = 262144
net.ipv4.tcp_rmem = 4096 131072 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
net.core.netdev_max_backlog = 4096

# Enable MTU probing and disable slow start after idle for interactive responsiveness
net.ipv4.tcp_mtu_probing = 1
net.ipv4.tcp_slow_start_after_idle = 0
EOF
sudo modprobe tcp_bbr sch_fq
sudo /sbin/sysctl --system >/dev/null
cat /proc/sys/net/core/default_qdisc /proc/sys/net/ipv4/tcp_congestion_control /proc/sys/net/core/rmem_max

# 若之前安装过 3x-ui，备份数据后停用并取消自启（释放 ~135 MiB 内存与 443 端口）
# sudo mkdir -p /root/backup-xui
# sudo cp -a /etc/x-ui/x-ui.db /usr/local/x-ui/bin/config.json /root/backup-xui/ 2>/dev/null || true
# sudo systemctl disable --now x-ui
```

---

### 3.2 服务 1：`sing-box`（VLESS Reality + Hysteria 2 双协议代理，端口 `8443`）

* **它是做什么的？**
  新一代高性能通用代理内核（Go 单二进制，本架构实测常驻仅 `~15–30 MiB` 内存，官方 `.deb` 已内置 `with_quic` 编译标签）。本方案在**同一个 `sing-box` 进程内同时挂载两个入站（零额外内存开销）**，优势互补：
  1. **`vless-reality-8443`（TCP `8443`）**：VLESS + XTLS Vision + Reality，抗主动探测能力极强、不受运营商 UDP QoS 影响，且兼容机场中转（`VPS-经机场中转`）。
  2. **`hysteria2-8443`（UDP `8443`）**：基于 QUIC 的弱网加速协议，专治**跨海晚高峰高丢包（实测 17%–22%）与弱 Wi-Fi 波动**。同一服务端同时支持客户端两种模式：填写克制上下行带宽（如 `20/50 Mbps`）时启用 Brutal 抗丢包发包；省略上下行带宽时自动退化为温和的 **QUIC + BBR**，进退自如。
* **为什么复用 `8443`（TCP + UDP）端口？**
  * `443` 留给 Caddy 独占，彻底避免端口分流与证书耦合；
  * `tcp:8443` 与 `udp:8443` 在 Linux 内核与 `sing-box` 中完全隔离互不冲突，且 `8443` 是各地区机场普遍放行的标准 HTTPS 备选端口（详见第六章踩坑 #2）。

#### 安装、生成密钥与准备 Hysteria 2 证书

```bash
# 安装官方 sing-box .deb 包（会自动创建 sing-box 用户与 systemd 服务）
SB_URL=$(curl -s https://api.github.com/repos/SagerNet/sing-box/releases/latest \
  | jq -r '.assets[] | select(.name | test("sing-box_.*_linux_amd64\\.deb$")) | .browser_download_url' | head -n1)
curl -fsSL "$SB_URL" -o /tmp/sing-box.deb
sudo dpkg -i /tmp/sing-box.deb && rm -f /tmp/sing-box.deb

# 生成 VLESS Reality 凭据（UUID、Reality 密钥对与 Short ID）
sing-box generate uuid
sing-box generate reality-keypair
sing-box generate rand --hex 8

# 生成 Hysteria 2 独立随机密码（32 位字母数字，勿与 UUID 或 WebDAV 密码复用）
openssl rand -base64 32 | tr -dc 'A-Za-z0-9' | head -c 32; echo

# 复用第 2.3 节签发的 15 年 Cloudflare Origin CA 证书（*.example.com）给 Hysteria 2
# 将 Origin Certificate 写入 /etc/sing-box/certs/origin.pem，Private Key 写入 /etc/sing-box/certs/origin.key
# （若已先完成 3.3 节，也可直接从 /etc/caddy/certs/ 复制一份给 sing-box 独立持权）
sudo mkdir -p /etc/sing-box/certs
# sudo cp /etc/caddy/certs/origin.pem /etc/caddy/certs/origin.key /etc/sing-box/certs/
sudo chown -R root:sing-box /etc/sing-box/certs
sudo chmod 750 /etc/sing-box/certs
sudo chmod 640 /etc/sing-box/certs/origin.pem /etc/sing-box/certs/origin.key

# 计算证书 SHA-256 指纹（用于 Mihomo 客户端 fingerprint 证书钉扎，避免裸 skip-cert-verify 风险）
sudo openssl x509 -in /etc/sing-box/certs/origin.pem -noout -fingerprint -sha256 | cut -d= -f2 | tr -d ':' | tr 'A-F' 'a-f'
```

#### 服务端配置文件 `/etc/sing-box/config.json`

> **关键细节**：
> 1. GCP 免费层 VM 通常**没有外网 IPv6**，因此服务端必须显式配置 `"dns": { "strategy": "ipv4_only" }` 与 `"default_domain_resolver": "local"`，防止服务端解析出不可达的 IPv6 地址导致连接失败；
> 2. Hysteria 2 入站设置服务端硬上限 `up_mbps: 100` / `down_mbps: 100` 防止单客户端异常打满流量，并将 `masquerade` 设为本地静态 `403 Forbidden`（与 Caddy 443 未知域名行为一致，避免反代外站被扫描器刷 GCP 出站流量）。

```json
{
  "log": {
    "level": "warn",
    "timestamp": true
  },
  "dns": {
    "servers": [
      {
        "tag": "local",
        "type": "local"
      }
    ],
    "strategy": "ipv4_only"
  },
  "inbounds": [
    {
      "type": "vless",
      "tag": "vless-reality-8443",
      "listen": "::",
      "listen_port": 8443,
      "users": [
        {
          "name": "main",
          "uuid": "<YOUR_UUID>",
          "flow": "xtls-rprx-vision"
        }
      ],
      "tls": {
        "enabled": true,
        "server_name": "www.microsoft.com",
        "reality": {
          "enabled": true,
          "handshake": {
            "server": "www.microsoft.com",
            "server_port": 443
          },
          "private_key": "<YOUR_REALITY_PRIVATE_KEY>",
          "short_id": [
            "<YOUR_SHORT_ID>"
          ]
        }
      }
    },
    {
      "type": "hysteria2",
      "tag": "hysteria2-8443",
      "listen": "::",
      "listen_port": 8443,
      "up_mbps": 100,
      "down_mbps": 100,
      "users": [
        {
          "name": "main",
          "password": "<YOUR_HY2_PASSWORD>"
        }
      ],
      "masquerade": {
        "type": "string",
        "status_code": 403,
        "headers": {
          "Content-Type": "text/plain"
        },
        "content": "403 Forbidden"
      },
      "tls": {
        "enabled": true,
        "server_name": "vps.example.com",
        "certificate_path": "/etc/sing-box/certs/origin.pem",
        "key_path": "/etc/sing-box/certs/origin.key"
      }
    }
  ],
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "default_domain_resolver": "local",
    "rules": [
      {
        "ip_is_private": true,
        "action": "reject"
      }
    ],
    "final": "direct"
  }
}
```

#### 校验并启动

```bash
sudo chown -R sing-box:sing-box /etc/sing-box
sudo chmod 640 /etc/sing-box/config.json
sudo sing-box check -c /etc/sing-box/config.json
sudo systemctl enable --now sing-box
sudo ss -tulpn | grep 8443
# 期望同时看到 tcp LISTEN *:8443 与 udp UNCONN *:8443
```

---

### 3.3 服务 2：`Caddy`（端口 `443` 统一 HTTPS 反向代理）

* **它是做什么的？**
  轻量级现代 Web 服务器与反向代理。它独占 VPS 的 `443` 端口，根据请求的域名（Host）将流量安全分发到本机 `127.0.0.1` 或 Tailscale 内网的不同内部服务（Memos、WebDAV 以及未来经 Tailscale 反代的家庭内网服务），并对直接用 IP 或未知域名访问的请求统一返回 `403`。

#### 安装与放置 15 年 Origin CA 证书

```bash
# 从 GitHub Releases 安装最新官方 Caddy .deb（比系统默认源版本新得多）
CADDY_URL=$(curl -s https://api.github.com/repos/caddyserver/caddy/releases/latest \
  | jq -r '.assets[] | select(.name | test("caddy_.*_linux_amd64\\.deb$")) | .browser_download_url' | head -n1)
curl -fsSL "$CADDY_URL" -o /tmp/caddy.deb
sudo dpkg -i /tmp/caddy.deb && rm -f /tmp/caddy.deb

# 放置从 Cloudflare 签发的 15 年 Origin CA 证书和私钥
sudo mkdir -p /etc/caddy/certs
# 将 Cloudflare 给的 Origin Certificate 写入 /etc/caddy/certs/origin.pem
# 将 Cloudflare 给的 Private Key 写入 /etc/caddy/certs/origin.key
sudo chown -R root:caddy /etc/caddy/certs
sudo chmod 750 /etc/caddy/certs
sudo chmod 640 /etc/caddy/certs/origin.pem /etc/caddy/certs/origin.key

# 校验公私钥确实匹配（两个 MD5 必须一致）
sudo openssl x509 -noout -modulus -in /etc/caddy/certs/origin.pem | openssl md5
sudo openssl rsa -noout -modulus -in /etc/caddy/certs/origin.key | openssl md5
```

#### 配置文件 `/etc/caddy/Caddyfile`

> **细节说明**：由于 80 端口未开放且使用 15 年 Cloudflare Origin CA 证书，全局关闭 `auto_https off` 与 `admin off` 可避免 Caddy 在后台做无意义的 ACME 申请重试，更加省资源。

```caddyfile
{
	auto_https off
	admin off
}

https://notes.example.com:443 {
	tls /etc/caddy/certs/origin.pem /etc/caddy/certs/origin.key
	encode zstd gzip
	reverse_proxy 127.0.0.1:5230
}

https://dav.example.com:443 {
	tls /etc/caddy/certs/origin.pem /etc/caddy/certs/origin.key
	reverse_proxy 127.0.0.1:5240
}

https://:443 {
	tls /etc/caddy/certs/origin.pem /etc/caddy/certs/origin.key
	respond 403
}
```

#### 校验并启动

```bash
sudo caddy fmt --overwrite /etc/caddy/Caddyfile
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl enable --now caddy
sudo systemctl restart caddy
```

---

### 3.4 服务 3：`Memos`（带数学公式的碎片化笔记、轻量书签与临时文件中转）

* **它是做什么的？**
  开源、极轻量的个人碎片化笔记系统（Go 单二进制 + SQLite），类似自托管版 Flomo/私密微博：
  * **原生支持 LaTeX 数学公式**（KaTeX 渲染，支持行内与块级公式）；
  * 支持 `#tag` 标签体系、全文检索、API 接入，用 `#bookmark` 即可兼顾轻量书签；
  * **兼作跨设备临时文件中转站**：选择默认存储模式 `Local file system`（`assets/{timestamp}_{uuid}_{filename}`）后，电脑上传文件、手机下载，随后在前端点击 **Delete（彻底删除）** 该笔记时，Memos 后端会直接调用 `os.Remove()` **立刻物理删除 `/var/lib/memos/assets/` 下的文件并归还磁盘空间**（注意：**Archive 归档不会删文件**；未发布或仅解绑的孤立附件可去前端 **Attachments → Unused** 一键清理）。

#### 安装与 systemd 配置

```bash
# 下载最新 Linux amd64 单二进制
MEMOS_URL=$(curl -s https://api.github.com/repos/usememos/memos/releases/latest \
  | jq -r '.assets[] | select(.name | test("memos_.*_linux_amd64\\.tar\\.gz$")) | .browser_download_url' | head -n1)
curl -fsSL "$MEMOS_URL" -o /tmp/memos.tar.gz
sudo tar -xzf /tmp/memos.tar.gz -C /tmp
sudo mv /tmp/memos /usr/local/bin/memos
sudo chmod +x /usr/local/bin/memos && rm -f /tmp/memos.tar.gz

# 创建专用非特权系统用户与数据目录
sudo useradd --system --home-dir /var/lib/memos --shell /usr/sbin/nologin memos
sudo mkdir -p /var/lib/memos
sudo chown -R memos:memos /var/lib/memos
```

创建 `/etc/systemd/system/memos.service`：

```ini
[Unit]
Description=Memos Note Service
After=network.target

[Service]
Type=simple
User=memos
Group=memos
ExecStart=/usr/local/bin/memos --addr 127.0.0.1 --port 5230 --data /var/lib/memos --instance-url https://notes.example.com
Restart=on-failure
RestartSec=5s
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/memos
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

启动服务：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now memos
```

**首次使用必做安全设置**：
1. 立即打开 `https://notes.example.com` 注册首个账号（自动成为管理员）。
2. 进入 **Settings → System**，勾选 **Disallow user registration（禁止公开注册）**。
3. 确认 **Settings → Storage** 保持为 **`Local file system`**。
4. 发布私密笔记或临时传文件时，保持可见性为 **Private（仅自己可见）**。

---

### 3.5 服务 4：`dufs`（Zotero WebDAV 附件同步服务）

* **它是做什么的？**
  Rust 编写的超轻量静态文件与 WebDAV 服务器（单二进制，仅占 `~5–10 MiB` 内存）。专门用来给桌面端与移动端 **Zotero** 提供私有 WebDAV 文献 PDF 附件同步，替代 Zotero 官方昂贵的云存储扩容。

#### 安装与 systemd 配置

```bash
# 下载最新 Linux x86_64 musl 静态二进制
DUFS_URL=$(curl -s https://api.github.com/repos/sigoden/dufs/releases/latest \
  | jq -r '.assets[] | select(.name | test("dufs-.*-x86_64-unknown-linux-musl\\.tar\\.gz$")) | .browser_download_url' | head -n1)
curl -fsSL "$DUFS_URL" -o /tmp/dufs.tar.gz
sudo tar -xzf /tmp/dufs.tar.gz -C /tmp
sudo mv /tmp/dufs /usr/local/bin/dufs
sudo chmod +x /usr/local/bin/dufs && rm -f /tmp/dufs.tar.gz

# 创建专用系统用户、Zotero 子目录与凭据文件
sudo useradd --system --home-dir /var/lib/zotero-webdav --shell /usr/sbin/nologin zotero
sudo mkdir -p /var/lib/zotero-webdav/zotero /etc/dufs
sudo chown -R zotero:zotero /var/lib/zotero-webdav

# 生成 24 位强随机密码并写入受保护的环境文件
WEBDAV_PASS=$(openssl rand -base64 24 | tr -dc 'A-Za-z0-9' | head -c 24)
echo "DUFS_AUTH=zotero:${WEBDAV_PASS}@/:rw" | sudo tee /etc/dufs/zotero.env >/dev/null
sudo chown root:zotero /etc/dufs/zotero.env
sudo chmod 640 /etc/dufs/zotero.env
echo "请保存你的 WebDAV 密码: ${WEBDAV_PASS}"
```

创建 `/etc/systemd/system/zotero-webdav.service`：

```ini
[Unit]
Description=Zotero WebDAV (dufs)
After=network.target

[Service]
Type=simple
User=zotero
Group=zotero
EnvironmentFile=/etc/dufs/zotero.env
ExecStart=/usr/local/bin/dufs --bind 127.0.0.1 --port 5240 --allow-all --auth "${DUFS_AUTH}" /var/lib/zotero-webdav
Restart=on-failure
RestartSec=5s
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/zotero-webdav
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

启动服务：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now zotero-webdav
```

**Zotero 客户端填写方式**（设置 → 同步 → 文件同步 → WebDAV）：
* **URL**：`https://dav.example.com`（Zotero 会自动在末尾拼接 `/zotero/`）
* **用户名**：`zotero`
* **密码**：上一步生成的 `<YOUR_WEBDAV_PASSWORD>`
* **边界提示**：经 Cloudflare 免费版橙云时，单次 HTTP 上传限制 **100 MB**（绝大多数单篇论文 zip 附件仅数 MB，不受影响）。

---

### 3.6 服务 5：`vnstat` + Shell + Cron + Telegram（流量与健康监控告警）

* **它是做什么的？**
  实时记录 VPS 网卡月度累计流量（`vnstatd` 持久化在本地 SQLite 中，**重启不归零**），由 Cron 定时触发极轻量 Shell 脚本向你的 Telegram 机器人推送日报与超额预警，严防超过 GCP 每月 **200 GiB 免费出站（TX）额度** 产生意外账单。

#### 步骤 A：2 分钟获取 Telegram Bot Token 与 Chat ID
1. 在 Telegram 搜索带蓝勾认证的官方 **`@BotFather`** → 点 **Start** → 发送 `/newbot`。
2. 按提示输入机器人显示名和以 `bot` 结尾的全局唯一用户名，拿到 **`TG_BOT_TOKEN`**（形如 `1234567890:AAHxxxx...`）。
3. **关键**：点开 `@BotFather` 回复中你的新机器人链接，点击 **Start** 并随便发一条消息（如 `hi`），激活对话。
4. 浏览器访问 `https://api.telegram.org/bot<YOUR_TG_BOT_TOKEN>/getUpdates`，找到 `"chat":{"id": 123456789}` 中的纯数字，即为 **`TG_CHAT_ID`**（或搜 `@userinfobot` 获取）。

#### 步骤 B：配置文件 `/etc/vps-monitor.env`（权限 `600`）

先用 `vnstat --iflist` 确认主网卡名（GCP Debian 通常为 `ens4`）：

```bash
sudo mkdir -p /var/lib/vps-monitor
sudo tee /etc/vps-monitor.env >/dev/null << 'EOF'
TG_BOT_TOKEN="<YOUR_TG_BOT_TOKEN>"
TG_CHAT_ID="<YOUR_TG_CHAT_ID>"
IFACE="ens4"
WARN_GIB=150
CRIT_GIB=185
LIMIT_GIB=200
# 设为 "true" 可在当月出站 >= CRIT_GIB 时自动停止 sing-box 硬熔断
AUTO_STOP_SINGBOX="false"
EOF
sudo chmod 600 /etc/vps-monitor.env
```

#### 步骤 C：监控脚本 `/usr/local/bin/vps-daily-report.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

MODE="${1:---daily}" # --daily | --check | --dry-run
source /etc/vps-monitor.env

IFACE="${IFACE:-ens4}"
WARN_GIB="${WARN_GIB:-150}"
CRIT_GIB="${CRIT_GIB:-185}"
LIMIT_GIB="${LIMIT_GIB:-200}"
STATE_DIR="/var/lib/vps-monitor"
mkdir -p "$STATE_DIR"

# 对齐 GCP 俄勒冈计费自然月（美国太平洋时间）
PT_YEAR=$(TZ="America/Los_Angeles" date +%Y)
PT_MONTH=$(TZ="America/Los_Angeles" date +%-m)
PT_MONTH_PAD=$(TZ="America/Los_Angeles" date +%Y-%m)
BJ_TIME=$(TZ="Asia/Shanghai" date "+%Y-%m-%d %H:%M CST")

# 从 vnstat JSON 读取当月累计出站 (TX) 与入站 (RX)
VNJSON=$(vnstat -i "$IFACE" --json m)
TX_BYTES=$(echo "$VNJSON" | jq -r --argjson y "$PT_YEAR" --argjson m "$PT_MONTH" \
  '(.interfaces[0].traffic.month[] | select(.date.year == $y and .date.month == $m) | .tx) // 0')
RX_BYTES=$(echo "$VNJSON" | jq -r --argjson y "$PT_YEAR" --argjson m "$PT_MONTH" \
  '(.interfaces[0].traffic.month[] | select(.date.year == $y and .date.month == $m) | .rx) // 0')

TX_GIB=$(awk "BEGIN {printf \"%.2f\", $TX_BYTES / 1073741824}")
RX_GIB=$(awk "BEGIN {printf \"%.2f\", $RX_BYTES / 1073741824}")
TX_PCT=$(awk "BEGIN {printf \"%.1f\", ($TX_BYTES / 1073741824) / $LIMIT_GIB * 100}")

MEM_USED=$(free -m | awk '/^Mem:/ {print $3}')
MEM_TOTAL=$(free -m | awk '/^Mem:/ {print $2}')
MEM_AVAIL=$(free -m | awk '/^Mem:/ {print $7}')
SWAP_USED=$(free -m | awk '/^Swap:/ {print $3}')
SWAP_TOTAL=$(free -m | awk '/^Swap:/ {print $2}')
DISK_INFO=$(df -h / | awk 'NR==2 {printf "%s / %s (%s)", $3, $2, $5}')

svc_state() {
  if systemctl is-active --quiet "$1"; then echo "✅"; else echo "❌"; fi
}
SVC_LINE="sing-box:$(svc_state sing-box) caddy:$(svc_state caddy) memos:$(svc_state memos) webdav:$(svc_state zotero-webdav) tailscale:$(svc_state tailscaled)"

LEVEL="OK"
ICON="📊"
if awk "BEGIN {exit !($TX_GIB >= $CRIT_GIB)}"; then
  LEVEL="CRIT"
  ICON="🚨"
elif awk "BEGIN {exit !($TX_GIB >= $WARN_GIB)}"; then
  LEVEL="WARN"
  ICON="⚠️"
fi

EXTRA_NOTE=""
if [ "$LEVEL" = "CRIT" ] && [ "${AUTO_STOP_SINGBOX:-false}" = "true" ]; then
  if systemctl is-active --quiet sing-box; then
    systemctl stop sing-box
    EXTRA_NOTE=$'\n🛑 已触发熔断：自动停止 sing-box 以防超额扣费'
  fi
fi

MSG="${ICON} *GCP VPS 状态报告* (${PT_MONTH_PAD})
时间: ${BJ_TIME}
出站流量 (TX): *${TX_GIB} / ${LIMIT_GIB} GiB* (${TX_PCT}%)
入站流量 (RX): ${RX_GIB} GiB
内存: 已用 ${MEM_USED}MiB / 可用 ${MEM_AVAIL}MiB (总 ${MEM_TOTAL}MiB)
Swap: ${SWAP_USED} / ${SWAP_TOTAL} MiB
磁盘: ${DISK_INFO}
服务: ${SVC_LINE}${EXTRA_NOTE}"

if [ "$MODE" = "--dry-run" ]; then
  echo "$MSG"
  exit 0
fi

# --check 模式下每个告警级别当月仅推送一次，避免每小时刷屏
if [ "$MODE" = "--check" ]; then
  [ "$LEVEL" = "OK" ] && exit 0
  STATE_FILE="${STATE_DIR}/alert_${PT_MONTH_PAD}"
  LAST_LEVEL=$(cat "$STATE_FILE" 2>/dev/null || echo "")
  [ "$LAST_LEVEL" = "$LEVEL" ] && exit 0
  echo "$LEVEL" > "$STATE_FILE"
fi

if [ -z "${TG_BOT_TOKEN:-}" ] || [ -z "${TG_CHAT_ID:-}" ]; then
  logger -t vps-monitor "TG_BOT_TOKEN or TG_CHAT_ID not configured in /etc/vps-monitor.env"
  exit 0
fi

curl -fsSL -X POST "https://api.telegram.org/bot${TG_BOT_TOKEN}/sendMessage" \
  -d "chat_id=${TG_CHAT_ID}" \
  -d "parse_mode=Markdown" \
  --data-urlencode "text=${MSG}" >/dev/null
```

#### 步骤 D：赋予权限、配置 Cron 并测试

```bash
sudo chmod 755 /usr/local/bin/vps-daily-report.sh

# 每日 01:00 UTC（北京时间 09:00）发送日报；每小时第 15 分检查阈值告警
sudo tee /etc/cron.d/vps-monitor >/dev/null << 'EOF'
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
0 1 * * * root /usr/local/bin/vps-daily-report.sh --daily
15 * * * * root /usr/local/bin/vps-daily-report.sh --check
EOF
sudo chmod 644 /etc/cron.d/vps-monitor

# 本地预览（不发 TG）与真实测试推送
sudo /usr/local/bin/vps-daily-report.sh --dry-run
sudo /usr/local/bin/vps-daily-report.sh --daily
```

---

### 3.7 服务 6：`Tailscale`（VPS 私有隧道管理面、收口公网 `22` 与停用 `fail2ban`）

**做什么的**：让 VPS 本身也加入你的 Tailnet（节点名如 `gcp-vps`），把 `ssh gcp` 管理流量迁入 Tailscale WireGuard 私有隧道，随后在 GCP VPC 防火墙中**彻底删除公网 `default-allow-ssh`**，仅保留 Google 官方 IAP 网段（`35.235.240.0/20 -> tcp:22`）供 GCP 控制台网页 SSH 作极端故障时的应急救援。这样公网扫描器完全触达不到 22 端口，原本专门守护 `sshd` 的 `fail2ban`（约占 `~20 MiB` 内存）也可以安全停用，基本抵消 `tailscaled` 的内存开销。

> **严格防失联四项门禁（缺一不可，全部满足前严禁删除 `default-allow-ssh`）**：
> 1. VPS 上 `tailscaled` 已设为开机自启（`systemctl is-enabled tailscaled` 为 `enabled`）且在线；
> 2. 已在 Tailscale 网页后台为 `gcp-vps` **禁用密钥过期（`Disable key expiry`）**，防止 180 天后静默断联；
> 3. 已关闭指向公网 IP 的旧 SSH `ControlMaster` 复用连接，并在本地 Clash Verge 运行状态下验通**全新**经 Tailscale IP 的 SSH 登录（确认 `$SSH_CONNECTION` 为 `100.x -> 100.y 22`）；
> 4. VPS 启动 Tailscale 时必须带 **`--accept-dns=false`**，确认 `/etc/resolv.conf` 仍指向 GCP 元数据 DNS `169.254.169.254`，不干扰 `sing-box`。

#### 步骤 A：在 VPS 上安装并静默接入 Tailscale

在本地电脑先将 Tailscale Admin 生成的 Reusable Auth Key 暂存为仅本人可读文件（如 `~/Documents/tmp-tailscale-key.txt`），通过管道写入 VPS 的 `chmod 600` 临时文件并由 `trap` 立刻销毁（避免密钥出现在终端输出、Shell 历史或进程参数中）：

```bash
# 1. 在 VPS 安装官方 Tailscale 包并设为开机自启
ssh gcp '
set -e
curl -fsSL https://tailscale.com/install.sh | sh
sudo systemctl enable --now tailscaled
tailscale version
'

# 2. 安全传输 Auth Key 并静默入网（全程不打印密钥，结束后立即删除 /run/ts.authkey）
python3 -c '
import os, subprocess
key = open(os.path.expanduser("~/Documents/tmp-tailscale-key.txt")).read().strip()
assert key.startswith("tskey-")
subprocess.run(
    ["ssh", "gcp", "sudo install -m 600 /dev/null /run/ts.authkey && sudo tee /run/ts.authkey >/dev/null"],
    input=key + "\n", text=True, check=True
)
' && ssh gcp '
set -e
trap "sudo rm -f /run/ts.authkey" EXIT
sudo tailscale up --auth-key="file:/run/ts.authkey" --hostname=gcp-vps --accept-dns=false
sudo rm -f /run/ts.authkey
tailscale ip -4
tailscale status
cat /etc/resolv.conf   # 确认仍为 nameserver 169.254.169.254
'
```

记下输出的 VPS Tailscale IPv4（下文记作 `<YOUR_VPS_TS_IP>`）。

#### 步骤 B：在 Tailscale 网页后台禁用密钥过期

打开 [Tailscale Admin Console → Machines](https://login.tailscale.com/admin/machines)：
1. 刷新列表确认 `gcp-vps` 已上线（若开启了 Device Approval 需先审批）；
2. 点击 `gcp-vps` 右侧 `...` 菜单 → **Disable key expiry**；
3. 确认节点下方已出现 **`Expiry disabled`** 标识。

#### 步骤 C：切换本机 `~/.ssh/config` 并通过切流前验收

将本机 `~/.ssh/config` 中的 `HostName` 从公网 IP 改为 `<YOUR_VPS_TS_IP>`（确保权限为 `600`、属主为当前普通用户）：

```sshconfig
Host gcp
    HostName <YOUR_VPS_TS_IP>
    User <YOUR_LINUX_USER>
    IdentityFile ~/.ssh/id_ed25519_gcp
    ServerAliveInterval 30
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 10m

# 备用公网地址参考（仅当临时重新放行公网 22 端口时可用）
# Host gcp-pub
#     HostName <YOUR_VPS_IP>
#     User <YOUR_LINUX_USER>
#     IdentityFile ~/.ssh/id_ed25519_gcp
```

退出指向旧公网 IP 的 `ControlMaster` 复用连接，并强制验证一条**全新的** Tailscale SSH 连接：

```bash
ssh -O exit -o ControlPath=~/.ssh/cm-<YOUR_LINUX_USER>@<YOUR_VPS_IP>:22 <YOUR_VPS_IP> 2>/dev/null || true
tailscale ping -c 3 <YOUR_VPS_TS_IP>
ssh -o StrictHostKeyChecking=accept-new gcp 'hostname && echo "SSH_CONNECTION=$SSH_CONNECTION"'
# 期望输出: SSH_CONNECTION=<YOUR_PC_TAILSCALE_IP> <随机端口> <YOUR_VPS_TS_IP> 22
```

#### 步骤 D：在 GCP Cloud Shell 用 `allow-iap-ssh` 替换 `default-allow-ssh`

确认上面四项门禁全部通过后，打开 GCP 控制台 **Cloud Shell（`>_`）** 执行：

```bash
gcloud compute firewall-rules create allow-iap-ssh \
  --direction=INGRESS \
  --priority=1000 \
  --network=default \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=35.235.240.0/20 && \
gcloud compute firewall-rules delete default-allow-ssh --quiet && \
gcloud compute firewall-rules list \
  --format="table(name,direction,sourceRanges.list(),allowed[].map().firewall_rule().list())"
```

* `35.235.240.0/20` 是 Google Cloud 官方的 Identity-Aware Proxy（IAP）TCP 转发网段。删掉 `default-allow-ssh` 后，公网对 `<YOUR_VPS_IP>:22` 的扫描会被 VPC 防火墙直接丢弃，但你在 GCP 控制台点击 VM 右侧的 **SSH** 按钮仍可应急登录。

#### 步骤 E：停用已冗余的 `fail2ban` 并验证监控日报

公网 22 端口关闭后，原仅监控 `sshd` 的 `fail2ban` 已无用武之地，停用可回收约 `~20 MiB` 内存；同时 3.6 节的 `/usr/local/bin/vps-daily-report.sh` 已包含 `tailscale:$(svc_state tailscaled)` 健康巡检：

```bash
ssh gcp '
sudo systemctl disable --now fail2ban
systemctl is-active fail2ban || true
free -h
sudo /usr/local/bin/vps-daily-report.sh --dry-run
'
```

*(最后别忘了删除本机不再需要的临时密钥文件 `~/Documents/tmp-tailscale-key.txt`。)*

---

## 四、桌面端配置：Linux + Clash Verge Rev + Tailscale

### 4.1 Clash Verge Rev 注入自建 VPS（Reality + Hysteria 2 弱网多模式）

许多场景下我们需要“纯净住宅/自建 VPS 出口 IP”（例如访问对 IP 纯净度敏感的域名注册商、AI 平台等），但晚高峰直连美西 Standard Tier 线路可能出现高丢包与抖动。利用 Mihomo 的多协议与 `dialer-proxy` 链式代理能力，可以在机场订阅里通过 **Profile Script** 一次性自动注入 **4 个自建节点**，按场景一键切换：
1. **`VPS-直连-Hy2(弱网)`**：Hysteria 2（UDP/QUIC + Brutal `20/50 Mbps` 温和上限），**晚高峰跨海高丢包与弱 Wi-Fi 首选**（不消耗机场流量，克制带宽避免浪费 GCP 200 GiB 免费出站，并用 `fingerprint` 钉扎 15 年 Origin CA 证书 SHA-256）。
2. **`VPS-直连-Hy2(BBR)`**：Hysteria 2（省略 `up`/`down` 自动协商 QUIC + BBR），当运营商对 Brutal 发包较敏感时的温和无损替代。
3. **`VPS-直连`**：VLESS + Vision + Reality（TCP `8443` 裸 IP 直连，抗探测最强，UDP 受限网络下的全天候压舱石）。
4. **`VPS-经机场中转`**：经由前置机场分组（`🔀机场中转前置`）拨号连接 `vps.example.com:8443`（**用自有灰云域名而非裸 IP**，完美兼容拦截裸 IP 出站的机场节点）。

在 Clash Verge Rev 对应订阅的 **扩展脚本（Profile Script）** 中写入：

```javascript
// 注入自建 VPS 的四模式节点：
// 1. VPS-直连-Hy2(弱网): Hysteria 2 (UDP/QUIC + Brutal 20/50 Mbps，抗跨海与弱 Wi-Fi 丢包)
// 2. VPS-直连-Hy2(BBR): Hysteria 2 (UDP/QUIC + BBR，温和拥塞控制备选)
// 3. VPS-直连: VLESS + Vision + Reality 直连 <YOUR_VPS_IP>:8443
// 4. VPS-经机场中转: 通过前置机场组中转连接 vps.example.com:8443（纯净落地 IP + 机场线路）

function main(config, profileName) {
  const RELAY_GROUP = "🔀机场中转前置";
  const VPS_DIRECT = "VPS-直连";
  const VPS_RELAY = "VPS-经机场中转";
  const VPS_HY2_WEAK = "VPS-直连-Hy2(弱网)";
  const VPS_HY2_BBR = "VPS-直连-Hy2(BBR)";
  const INJECTED_NAMES = [VPS_HY2_WEAK, VPS_HY2_BBR, VPS_DIRECT, VPS_RELAY];

  const vpsBase = {
    server: "<YOUR_VPS_IP>",
    port: 8443,
    type: "vless",
    uuid: "<YOUR_UUID>",
    tls: true,
    tfo: false,
    flow: "xtls-rprx-vision",
    "skip-cert-verify": true,
    "reality-opts": {
      "public-key": "<YOUR_REALITY_PUBLIC_KEY>",
      "short-id": "<YOUR_SHORT_ID>",
    },
    servername: "www.microsoft.com",
    "client-fingerprint": "chrome",
    network: "tcp",
    udp: true,
  };

  const vpsHy2Base = {
    server: "<YOUR_VPS_IP>",
    port: 8443,
    type: "hysteria2",
    password: "<YOUR_HY2_PASSWORD>",
    sni: "vps.example.com",
    "skip-cert-verify": true,
    fingerprint: "<YOUR_ORIGIN_CERT_SHA256>",
    alpn: ["h3"],
    udp: true,
  };

  if (!Array.isArray(config.proxies)) config.proxies = [];
  if (!Array.isArray(config["proxy-groups"])) config["proxy-groups"] = [];

  const airportProxyNames = config.proxies
    .map(function (p) { return p && p.name; })
    .filter(function (name) {
      return (
        name &&
        INJECTED_NAMES.indexOf(name) === -1 &&
        name.indexOf("剩余流量") === -1 &&
        name.indexOf("距离下次重置") === -1 &&
        name.indexOf("套餐到期") === -1
      );
    });

  config.proxies = config.proxies.filter(function (p) {
    return p && INJECTED_NAMES.indexOf(p.name) === -1;
  });

  const vpsDirectProxy = Object.assign({ name: VPS_DIRECT }, vpsBase);
  const vpsRelayProxy = Object.assign({}, vpsBase, {
    name: VPS_RELAY,
    // 使用自有灰云域名而非裸 IP，避免部分机场节点拦截裸 IP 出站
    server: "vps.example.com",
    "dialer-proxy": RELAY_GROUP,
  });
  const vpsHy2WeakProxy = Object.assign(
    { name: VPS_HY2_WEAK, up: "20 Mbps", down: "50 Mbps" },
    vpsHy2Base
  );
  const vpsHy2BbrProxy = Object.assign({ name: VPS_HY2_BBR }, vpsHy2Base);

  config.proxies.unshift(vpsHy2WeakProxy, vpsHy2BbrProxy, vpsDirectProxy, vpsRelayProxy);

  const existingGroupNames = config["proxy-groups"].map(function (g) {
    return g && g.name;
  });
  const regionGroups = ["♻️自动选择", "🇺🇸美国节点", "🇯🇵日本节点", "🇸🇬狮城节点"].filter(
    function (name) { return existingGroupNames.indexOf(name) !== -1; }
  );

  config["proxy-groups"] = config["proxy-groups"].filter(function (g) {
    return g && g.name !== RELAY_GROUP;
  });

  // 将自建多模式节点置顶到主选择组（按你的订阅实际分组名调整）
  const targetGroups = ["🚀节点选择", "🤖AI网站", "🎬媒体解锁", "🐟漏网之鱼"];
  for (var i = 0; i < config["proxy-groups"].length; i++) {
    var group = config["proxy-groups"][i];
    if (group && targetGroups.indexOf(group.name) !== -1 && Array.isArray(group.proxies)) {
      var filtered = group.proxies.filter(function (n) {
        return INJECTED_NAMES.indexOf(n) === -1;
      });
      group.proxies = [VPS_HY2_WEAK, VPS_HY2_BBR, VPS_DIRECT, VPS_RELAY].concat(filtered);
    }
  }

  var relayGroupObj = {
    name: RELAY_GROUP,
    type: "select",
    proxies: regionGroups.concat(airportProxyNames),
  };
  var insertIdx = 1;
  for (var j = 0; j < config["proxy-groups"].length; j++) {
    if (config["proxy-groups"][j].name === "🚀节点选择") {
      insertIdx = j + 1;
      break;
    }
  }
  config["proxy-groups"].splice(insertIdx, 0, relayGroupObj);

  return config;
}
```

> **提示**：如果你想在 Clash Verge 中单独保留一份不依赖机场的自建 VPS 兜底配置，**建议直接新建 `Local`（本地）类型的 Profile**，把上述 `VPS-Hy2(弱网)`、`VPS-Hy2(BBR)` 与 `VPS-Reality` 并列放进 `proxies`，再配合 Mihomo 原生 `GEOSITE,private / cn / geolocation-!cn` + `GEOIP,CN` 规则几十行即可搞定分流（全局 `Script.js` 会自动为其注入系统 DNS 和 Tailscale 防冲突规则），避免依赖第三方在线订阅转换短链导致自动更新覆写旧参数。

---

### 4.2 Clash Verge Rev 与 Tailscale 三层防冲突规则

Clash Verge Rev 在**系统代理模式**下与 Tailscale 几乎不冲突，但一旦开启 **TUN 模式**，默认会因 `Fake-IP` 劫持、双 TUN 路由抢夺以及 `tailscaled` 流量误走代理导致打洞失败或回环。

在 Clash Verge Rev 的**全局扩展脚本** `~/.local/share/io.github.clash-verge-rev.clash-verge-rev/profiles/Script.js` 中统一注入以下三层防冲突配置（同时兼容校园网/热点只放行系统 DHCP DNS 的场景，且对所有订阅持久生效）：

```javascript
// 全局扩展脚本：
// 1. 跟随系统当前网络 DHCP DNS（适配校园网屏蔽外部 UDP:53 的环境）
// 2. 三层 Tailscale 防冲突规则（Fake-IP 放行 + MagicDNS 分流 + TUN 排除 + 进程与网段直连）

function main(config, profileName) {
  config.dns = {
    enable: true,
    ipv6: false,
    "enhanced-mode": "fake-ip",
    "fake-ip-range": "198.18.0.1/16",
    "fake-ip-filter-mode": "blacklist",
    "respect-rules": true,
    "use-hosts": true,
    "use-system-hosts": true,
    "fake-ip-filter": [
      "*.lan",
      "*.local",
      "*.arpa",
      "time.*.com",
      "ntp.*.com",
      "+.market.xiaomi.com",
      "localhost.ptlogin2.qq.com",
      "*.msftncsi.com",
      "www.msftconnecttest.com",
      "*.ts.net",
      "*.tailscale.com",
      "tailscale.com",
      "*.tailscale.io",
    ],
    "default-nameserver": ["system"],
    "proxy-server-nameserver": ["system"],
    nameserver: ["system"],
    "direct-nameserver": ["system"],
    "direct-nameserver-follow-policy": false,
    fallback: [],
    "nameserver-policy": {
      "+.ts.net": "100.100.100.100",
    },
  };

  // 第 2 层：TUN 排除 Tailscale 虚拟网段与网卡
  if (!config.tun || typeof config.tun !== "object") {
    config.tun = {};
  }
  const excludeCidrs = ["100.64.0.0/10", "fd7a:115c:a1e0::/48"];
  const curExcludeAddr = Array.isArray(config.tun["route-exclude-address"])
    ? config.tun["route-exclude-address"].slice()
    : [];
  for (var i = 0; i < excludeCidrs.length; i++) {
    if (curExcludeAddr.indexOf(excludeCidrs[i]) === -1) {
      curExcludeAddr.push(excludeCidrs[i]);
    }
  }
  config.tun["route-exclude-address"] = curExcludeAddr;

  const curExcludeIf = Array.isArray(config.tun["exclude-interface"])
    ? config.tun["exclude-interface"].slice()
    : [];
  if (curExcludeIf.indexOf("tailscale0") === -1) {
    curExcludeIf.push("tailscale0");
  }
  config.tun["exclude-interface"] = curExcludeIf;

  // 第 3 层：置顶直连规则，确保 tailscaled 拿到本机真实公网 IP 做 P2P 打洞
  // 注意：不要把 DOMAIN-SUFFIX,tailscale.com / tailscale.io 设为全局 DIRECT，
  // tailscaled 自身流量已由 PROCESS-NAME,tailscaled,DIRECT 兜底，
  // 否则浏览器访问 tailscale.com 官网会被强制直连而在仅 IPv4 环境下打不开（详见第六章坑 8）。
  const tailscaleRules = [
    "PROCESS-NAME,tailscaled,DIRECT",
    "IP-CIDR,100.64.0.0/10,DIRECT,no-resolve",
    "IP-CIDR6,fd7a:115c:a1e0::/48,DIRECT,no-resolve",
    "DOMAIN-SUFFIX,ts.net,DIRECT",
    "IP-CIDR,<YOUR_VPS_IP>/32,DIRECT,no-resolve",
  ];
  const existingRules = Array.isArray(config.rules) ? config.rules : [];
  const filteredRules = existingRules.filter(function (r) {
    return tailscaleRules.indexOf(r) === -1;
  });
  config.rules = tailscaleRules.concat(filteredRules);

  return config;
}
```

同时建议在 Clash Verge 的基础配置 `~/.local/share/io.github.clash-verge-rev.clash-verge-rev/config.yaml` 的 `tun:` 段中也同步写上这两项，并将 `stack` 设为 **`mixed`**（TCP 走内核协议栈、UDP 走用户态，比纯用户态 `gvisor` 延迟更低、CPU 更省），确保在 GUI 里随时开关 TUN 模式都能继承排除项：

```yaml
tun:
  enable: false
  stack: mixed
  auto-route: true
  strict-route: false
  auto-detect-interface: true
  dns-hijack:
  - any:53
  route-exclude-address:
  - 100.64.0.0/10
  - fd7a:115c:a1e0::/48
  exclude-interface:
  - tailscale0
```

*(可选顺手优化)* Linux 本机桌面也建议一并开启 `BBR + fq` 改善上行 TCP 抗抖动能力：

```bash
printf "tcp_bbr\nsch_fq\n" | sudo tee /etc/modules-load.d/bbr.conf >/dev/null && \
printf "net.core.default_qdisc = fq\nnet.ipv4.tcp_congestion_control = bbr\n" | sudo tee /etc/sysctl.d/99-bbr.conf >/dev/null && \
sudo modprobe tcp_bbr sch_fq && sudo sysctl --system >/dev/null
```

---

### 4.3 Debian / Linux 本机安装并启动 Tailscale

```bash
# 安装官方包、开启后台服务并登录（注意 --accept-dns=false！）
curl -fsSL https://tailscale.com/install.sh | sh \
  && sudo systemctl enable --now tailscaled \
  && sudo tailscale up --accept-dns=false
```

> **为什么必须加 `--accept-dns=false`？**
> 在未启用 `systemd-resolved`、由 **NetworkManager 直接管理 `/etc/resolv.conf`** 的 Linux 桌面环境上，默认 `--accept-dns=true` 会把 `/etc/resolv.conf` 覆写为 `100.100.100.100`。而 Clash Verge 的 `nameserver: ["system"]` 正是读取 `/etc/resolv.conf`，这会在开启 TUN 或连接校园网时造成 **DNS 死循环/解析瘫痪**。加上 `--accept-dns=false` 后，`/etc/resolv.conf` 保持干净，而 `*.ts.net` MagicDNS 依然会通过上面配置的 Clash `nameserver-policy` 正常转发给 `100.100.100.100`。

#### 启动后验收命令与关键指标解读

```bash
tailscale status
tailscale ip
tailscale netcheck
cat /etc/resolv.conf   # 确认未被 Tailscale 篡改
```

重点关注 `tailscale netcheck` 中的 4 个指标：
* `UDP: true`：UDP 畅通，具备 P2P 打洞基础。
* `IPv4` / `IPv6`：显示的是你本地宽带/热点的**真实公网 IP**（而不是 VPS 的代理 IP），说明 `PROCESS-NAME,tailscaled,DIRECT` 生效。
* `MappingVariesByDestIP: false`：说明本地为 Endpoint-Independent NAT（锥形 NAT），最利于跨网 P2P 直连（特别是家宽或移动网有公网 IPv6 时，几乎 100% P2P 直连）。
* `Nearest DERP`：中国大陆常见最近官方节点为 Tokyo / Singapore / Hong Kong（延迟约 `60–110 ms`），远优于美西自建中继。

---

### 4.4 配置 Taildrop 双向文件互传（自动收件 + 免 `sudo` 推送）

Tailscale 内置的 **Taildrop** 可以在同一 Tailnet 的设备之间加密点对点传文件（走本地 P2P 直连，**不消耗 VPS 流量**）。但在 Linux 桌面上，默认有两个容易踩的坑：
1. `tailscaled` 以 `root` 运行，收到的文件会暂存在 `/var/lib/tailscale/files/` 收件箱，**不会**自动放进 `~/Downloads/`；
2. 普通用户直接运行 `tailscale file get` 会报 `Access denied: file access denied`，而用 `sudo tailscale file get` 取出的文件属主又会变成 `root:root`，后续桌面整理/删除非常不便。

按下面 3 步做一次永久配置，即可实现**全自动后台收件 + 普通用户免 `sudo` 发送**：

#### 第一步：一次性授权当前用户为 Tailscale Operator

```bash
sudo tailscale set --operator=$USER
```

授权后，普通用户无需 `sudo` 即可执行 `tailscale file get` / `tailscale file cp`，且收到的文件属主直接归当前用户所有。

#### 第二步：配置用户级 `systemd` 后台自动收件服务

创建专用收件目录与服务单元 `~/.config/systemd/user/taildrop-receiver.service`（使用 `%h` 自动展开为当前用户家目录）：

```bash
mkdir -p ~/Downloads/Taildrop ~/.config/systemd/user

cat <<'EOF' > ~/.config/systemd/user/taildrop-receiver.service
[Unit]
Description=Tailscale Taildrop Auto Receiver
After=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/tailscale file get --loop --conflict=rename --verbose %h/Downloads/Taildrop
Restart=on-failure
RestartSec=10

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now taildrop-receiver.service
```

关键参数说明：
* `--loop`：常驻监听收件箱（约占 `~10 MiB` 内存），启动时会立刻取出此前滞留的文件，之后手机发来文件自动秒级落盘到 `~/Downloads/Taildrop/`；
* `--conflict=rename`：遇到同名文件自动加序号重命名，避免跳过或覆盖；
* `--verbose`：将每次收件的文件名与大小写入用户日志，可用 `journalctl --user -u taildrop-receiver -n 20` 随时回看；
* *(可选)* 若希望电脑重启后在未登录桌面会话时也能后台收件，再执行一次 `sudo loginctl enable-linger $USER`。

#### 第三步：从 Linux 桌面主动推送文件到手机/平板

```bash
# 查看当前可用的 Taildrop 目标设备及在线状态
tailscale file cp --targets

# 推送单个或多个文件到目标设备（注意目标主机名末尾必须带英文冒号 :）
tailscale file cp --verbose ~/Downloads/example.pdf android-phone:
```

> **远程拉取电脑文件的实用技巧**：由于 Taildrop 协议本身是单向推送（Push），不支持在手机端直接浏览拉取电脑目录；但在完成 `--operator=$USER` 后，如果你在 Linux 桌面上常驻了 SSH 或远程 AI Agent（如 Antigravity），出门在外只需在手机上远程发一句指令，让桌面端免 `sudo` 执行 `tailscale file cp <路径> android-phone:`，即可把任意电脑文件秒推回手机。

---

## 五、移动端配置：Android `sing-box` 融合翻墙 + Tailscale 串流

### 5.1 为什么移动端用 `sing-box` 融合 Tailscale

Android 系统同一时间只允许**一个 VPN 服务**运行：如果同时装了代理 App 和官方 Tailscale App，开串流就得关梯子、开梯子就得断 Tailscale。

`sing-box`（1.12+，Android 官方客户端简称 **SFA**）原生内置了基于 `tsnet` 的 **`tailscale` Endpoint**，可以把“直连自建 VPS 翻墙”和“接入 Tailnet 做 Moonlight 串流 / 内网 SSH”无缝融合在**同一个 App、同一个 TUN 槽位**里：
* **外网流量** → 走 `VPS-直连`（`<YOUR_VPS_IP>:8443`）；
* **Tailnet 流量（`100.64.0.0/10`）** → 走内置 `ts-ep`，且**不挂代理 `detour`**，直接用手机/平板本地 Wi-Fi/5G 与家里电脑 P2P 打洞直连，低延迟且**零消耗 GCP 200 GiB 额度**；
* **国内与局域网流量** → 直连 `direct`。

*(使用分工建议：手机/平板上可以保留 Clash 专门走日常机场订阅，保留 `sing-box` 专门走自建纯净 VPS + Tailscale 串流，按场景一键切换。)*

### 5.2 完整移动端 `sing-box` 配置模板与 VLESS 分享链接

#### 第一步：在 Tailscale 网页后台生成 Auth Key
登录 [Tailscale Admin Console](https://login.tailscale.com/admin/settings/keys) → **Keys → Generate auth key**：
* 勾选 **`Reusable`**（方便在手机和平板同时或重复导入）；
* **不要勾选** `Ephemeral`（避免设备断开后节点被自动清理）。

#### 第二步：完整配置文件 `sing-box-mobile-8443.json`

> **务必注意以下 3 个经过实战验证的关键设计**（缺一不可，详见第六章踩坑 #4/#5/#6）：
> 1. `dns.strategy` 必须为 **`"ipv4_only"`**，且 `tun-in.address` 仅配 IPv4 `["172.19.0.1/30"]`（避免无外网 IPv6 的 GCP VPS 出现 `network is unreachable`）；
> 2. 路由表里 `100.64.0.0/10` → `ts-ep` 必须排在 **`ip_is_private: true` 之前**；
> 3. `geoip-cn.srs` 的仓库是 **`SagerNet/sing-geoip`**（不是 `sing-geosite`）。

```json
{
  "log": {
    "level": "info",
    "timestamp": true
  },
  "dns": {
    "servers": [
      {
        "tag": "dns-remote",
        "type": "https",
        "server": "1.1.1.1",
        "detour": "proxy"
      },
      {
        "tag": "dns-direct",
        "type": "udp",
        "server": "223.5.5.5"
      },
      {
        "tag": "dns-ts",
        "type": "tailscale",
        "endpoint": "ts-ep",
        "accept_default_resolvers": false
      }
    ],
    "rules": [
      {
        "domain_suffix": [
          "ts.net"
        ],
        "server": "dns-ts"
      },
      {
        "domain_suffix": [
          "tailscale.com",
          "tailscale.io"
        ],
        "server": "dns-direct"
      },
      {
        "rule_set": "geosite-cn",
        "server": "dns-direct"
      }
    ],
    "final": "dns-remote",
    "strategy": "ipv4_only"
  },
  "inbounds": [
    {
      "type": "tun",
      "tag": "tun-in",
      "address": [
        "172.19.0.1/30"
      ],
      "auto_route": true,
      "strict_route": true,
      "stack": "mixed"
    }
  ],
  "endpoints": [
    {
      "type": "tailscale",
      "tag": "ts-ep",
      "state_directory": "tailscale",
      "auth_key": "<YOUR_TS_AUTH_KEY>",
      "hostname": "android-singbox",
      "accept_routes": true,
      "ephemeral": false
    }
  ],
  "outbounds": [
    {
      "type": "selector",
      "tag": "proxy",
      "outbounds": [
        "VPS-直连-Hy2(弱网)",
        "VPS-直连-Hy2(BBR)",
        "VPS-直连",
        "direct"
      ],
      "default": "VPS-直连-Hy2(弱网)"
    },
    {
      "type": "hysteria2",
      "tag": "VPS-直连-Hy2(弱网)",
      "server": "<YOUR_VPS_IP>",
      "server_port": 8443,
      "up_mbps": 20,
      "down_mbps": 50,
      "password": "<YOUR_HY2_PASSWORD>",
      "tls": {
        "enabled": true,
        "server_name": "vps.example.com",
        "insecure": true,
        "alpn": [
          "h3"
        ]
      }
    },
    {
      "type": "hysteria2",
      "tag": "VPS-直连-Hy2(BBR)",
      "server": "<YOUR_VPS_IP>",
      "server_port": 8443,
      "password": "<YOUR_HY2_PASSWORD>",
      "tls": {
        "enabled": true,
        "server_name": "vps.example.com",
        "insecure": true,
        "alpn": [
          "h3"
        ]
      }
    },
    {
      "type": "vless",
      "tag": "VPS-直连",
      "server": "<YOUR_VPS_IP>",
      "server_port": 8443,
      "uuid": "<YOUR_UUID>",
      "flow": "xtls-rprx-vision",
      "packet_encoding": "xudp",
      "tls": {
        "enabled": true,
        "server_name": "www.microsoft.com",
        "utls": {
          "enabled": true,
          "fingerprint": "chrome"
        },
        "reality": {
          "enabled": true,
          "public_key": "<YOUR_REALITY_PUBLIC_KEY>",
          "short_id": "<YOUR_SHORT_ID>"
        }
      }
    },
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "default_domain_resolver": "dns-direct",
    "auto_detect_interface": true,
    "rules": [
      {
        "action": "sniff"
      },
      {
        "protocol": "dns",
        "action": "hijack-dns"
      },
      {
        "ip_cidr": [
          "100.64.0.0/10",
          "fd7a:115c:a1e0::/48"
        ],
        "outbound": "ts-ep"
      },
      {
        "domain_suffix": [
          "ts.net"
        ],
        "outbound": "ts-ep"
      },
      {
        "domain_suffix": [
          "tailscale.com",
          "tailscale.io"
        ],
        "outbound": "direct"
      },
      {
        "ip_is_private": true,
        "outbound": "direct"
      },
      {
        "rule_set": [
          "geosite-cn",
          "geoip-cn"
        ],
        "outbound": "direct"
      }
    ],
    "rule_set": [
      {
        "tag": "geosite-cn",
        "type": "remote",
        "format": "binary",
        "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-cn.srs",
        "download_detour": "proxy"
      },
      {
        "tag": "geoip-cn",
        "type": "remote",
        "format": "binary",
        "url": "https://raw.githubusercontent.com/SagerNet/sing-geoip/rule-set/geoip-cn.srs",
        "download_detour": "proxy"
      }
    ],
    "final": "proxy"
  },
  "experimental": {
    "cache_file": {
      "enabled": true
    }
  }
}
```

如果其他仅需纯翻墙（不需要内置 Tailscale）的移动端客户端要导入节点，可用标准 `vless://` 链接模板：

```text
vless://<YOUR_UUID>@<YOUR_VPS_IP>:8443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.microsoft.com&fp=chrome&pbk=<YOUR_REALITY_PUBLIC_KEY>&sid=<YOUR_SHORT_ID>&type=tcp#VPS-Reality-8443
```

### 5.3 手机/平板导入后的必做设置与 Moonlight 串流

1. **多设备区分 `hostname`**：手机和平板分别导入时，把 JSON 里的 `"hostname"` 改为不同名字（如 `phone-singbox`、`tablet-singbox`），避免 Tailscale 自动加 `-1` 后缀。
2. **停用官方 Tailscale App**：不要同时运行官方 Tailscale App；启动 `sing-box` 即可自动入网，在电脑端运行 `tailscale status` 看到新节点上线即成功。
3. **关闭密钥过期**：在 Tailscale 网页后台给对应移动节点点 `...` → **Disable key expiry**，避免 180 天后掉线。
4. **Android 系统保活与分应用代理**：
   * 电池优化中把 `sing-box` 设为**无限制 / 允许后台高耗电**，防止串流中途被系统杀后台；
   * 若启用了分应用绕过（Exclude Apps），**切勿排除 Moonlight**（Moonlight 必须经过 `sing-box` TUN 才能把 `100.x.y.z` 路由给内置的 `ts-ep`）；
   * 若系统“私人 DNS（Private DNS）”开启了严格自定义 DoT 导致解析异常，改为“自动”或“关闭”。
5. **Moonlight 串流配置**：
   * 保持 `sing-box` 开启 → 打开 Moonlight → 点 `+` 手动添加电脑的 Tailscale IPv4（`<YOUR_PC_TAILSCALE_IP>`）→ 首次连接在电脑 Sunshine 控制台完成 PIN 配对即可。
   * 手机从 Wi-Fi 切换到 5G 时，若 `tsnet` 偶发路径卡顿，在 `sing-box` 里关停再重开一次即可秒恢复。
6. **传输安全**：若用 Memos 或临时文件传输含 `auth_key` 的 JSON，导入成功后记得删除本地临时 key 文件，并在 Memos 中点击 **Delete** 彻底清除该条笔记。

### 5.4 手机端 `sing-box` 使用 Taildrop 双向互传文件

`sing-box` **1.14+** 的 `tailscale` endpoint 已原生支持 **Taildrop 收发**，且默认开启接收功能（`taildrop_directory` 默认指向应用工作目录下的 `"Taildrop"` 子目录），因此上面的 JSON 模板**无需追加任何字段**即可直接双向互传。

1. **前置条件**：确认 [Tailscale Admin Console](https://login.tailscale.com/admin/settings/general) → **General Settings** 中的 **Send Files (Taildrop)** 开关处于开启状态。
2. **明确区分多台移动设备名称**：将手机和平板配置里的 `hostname`（或在 Tailscale 后台 Machines 页面）分别命名为 `android-phone`、`android-tablet` 等易分辨的名称，避免电脑端推送时发错设备。
3. **手机 → 电脑**：
   * 在手机端打开 **sing-box (SFA)** → **工具（Tools）→ 端点（Endpoints）→ 进入 `ts-ep` → Taildrop**；
   * 选择要发送的图片/文件与目标电脑节点，发送后电脑端的 `taildrop-receiver.service` 会自动将其保存到 `~/Downloads/Taildrop/`。
4. **电脑 → 手机**：
   * 先确保手机端 `sing-box` 处于**运行（在线）状态**（离线设备无法接收推送）；
   * 在电脑端执行 `tailscale file cp <文件路径> android-phone:`（也可在手机上远程通过 SSH 或桌面端 AI Agent 触发）；
   * 发送完成后，在手机端 **sing-box (SFA) → 工具 → 端点 → `ts-ep` → Taildrop** 页面即可看到收到的文件，支持直接打开、分享或导出到系统下载目录。
5. **Android 存储路径避坑**：**不要**在 Android 的 `sing-box` JSON 中把 `taildrop_directory` 强行改为 `/sdcard/Download`——受 Android 11+ 分区存储权限限制，直接写入公共目录容易失败；保持默认配置并通过 SFA App 内的 Taildrop 界面导出最为稳妥。

---

## 六、实战踩坑与排错全记录（11 个核心坑）

以下是整个搭建过程中**真实踩过并彻底定位解决**的 11 个高价值坑，强烈建议提前规避：

### 坑 1：切换 Cloudflare NS 前未关 DNSSEC，导致全网 `SERVFAIL` 与注册商死锁
* **现象**：在域名商把 NS 改成 Cloudflare 后，Cloudflare 长时间停留在 Pending 且拒绝签发 Origin CA 证书（报错 `This zone is either not part of your account`）；用 `1.1.1.1` / `8.8.8.8` 查询域名全部返回 `SERVFAIL`；同时原注册商的 DNSSEC 界面提示“等待 NS 传播完成”而锁定无法关闭。
* **根因**：用 `curl -s https://rdap.verisign.com/com/v1/domain/example.com` 查得注册局仍保留原注册商的旧 DS 记录（`"delegationSigned": true`），而 Cloudflare 侧无对应签名密钥，所有支持 DNSSEC 校验的公共递归 DNS 均拒答 `SERVFAIL`，反向卡死了原注册商的 NS 传播检测。
* **解法**：
  1. 在原注册商将 NS 临时切回默认 NS 并保存；
  2. 等 ~1 分钟公共 DNS 恢复正常解析后，立刻进原注册商 **DNS Settings → 关闭/删除 DNSSEC**；
  3. 用 RDAP 确认 `"delegationSigned": false` 后，再把 NS 切回 Cloudflare，几分钟内即可 Active。

### 坑 2：机场出站封禁冷门高位端口（`24443`）且部分节点封禁裸 IPv4
* **现象**：`VPS-直连` 在 `24443` 端口正常（`~200 ms`），但经机场中转（`dialer-proxy`）无论选香港、日本、新加坡还是美国节点全部 `503/504 Timeout`；进一步排查发现部分机场节点即使放行 `8443`，访问裸 IPv4 依然超时，但访问域名 `8443` 畅通。
* **解法**：
  1. 将 `sing-box` 从 `24443` 迁移至各机场普遍放行的标准端口 **`8443`**；
  2. `VPS-经机场中转` 的 `server` 改为自有灰云域名 **`vps.example.com`**（`VPS-直连` 保持裸 IP 零 DNS 依赖）；
  3. **零中断滚动切流顺序**：先在 GCP 防火墙开 `8443` + `sing-box` 双监听 `24443 & 8443` → 更新客户端并实测直连与跨区中转全部验通 → 最后再移除 `24443` 监听与防火墙规则。

### 坑 3：GCP Standard Tier 经 Cloudflare 橙云回源不走 200 GiB 免费额度！
* **现象**：明明开了 Standard Tier（200 GiB 免费出站），账单里却出现了付费项 **`Network Data Transfer Out via Carrier Peering Network - Americas Based`（SKU `984A-1F27-2D1F`，约 `$0.08/GiB`）**。
* **根因**：Google 与 Cloudflare 之间有直连对等互联（Carrier Peering），GCP 发往 Cloudflare 节点的回源流量会自动走互联链路并计入独立 SKU，不抵扣 200 GiB 普通公网免费额度。
* **影响与应对**：
  * **大头流量（翻墙）完全不受影响**：因为我们的 `sing-box` 是直连 `8443`（不套 Cloudflare CDN/跳板），正常享受 200 GiB 免费额度；
  * **小头流量（Memos / Zotero WebDAV）**：上传 PDF 属于入站（免费），仅下载时触发该 SKU。纯文字笔记每月仅约 `$0.01–$0.03`，1 GB 文献全量同步约 `$0.08`；
  * **红线**：绝不要把翻墙、大文件下载或大流量内网穿透套进 Cloudflare 橙云。若追求严格 `$0.00`，可将 `dav.example.com`（或全部 Web 子域名）切回灰云直连，放开 GCP `80/443` 改由 Caddy 自动签发 Let's Encrypt 证书；对于 Zotero WebDAV，也可直接按 [8.2 节](#82-zotero-webdav-迁至-tailscale-内网) 迁至 Tailscale 内网，彻底绕开 Cloudflare 计费与公网暴露。

### 坑 4：Linux 桌面 NetworkManager 下运行 Tailscale 导致 DNS 冲突/回环
* **现象**：未启用 `systemd-resolved` 的 Debian/Ubuntu 桌面直接运行 `sudo tailscale up` 会覆写 `/etc/resolv.conf` 为 `100.100.100.100`，与 Clash Verge 的 `nameserver: ["system"]` 产生冲突或校园网解析失败。
* **解法**：始终使用 `sudo tailscale up --accept-dns=false`，并由 Clash Verge 的 `nameserver-policy: { "+.ts.net": "100.100.100.100" }` 专门接管 MagicDNS 域名解析。

### 坑 5：Android `sing-box` 报错 `geoip-cn: unexpected status: 404 Not Found`
* **根因**：`geoip-cn.srs` 的官方仓库是 `SagerNet/sing-geoip`，而不是 `SagerNet/sing-geosite`。
* **正确 URL**：
  * `https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-cn.srs`
  * `https://raw.githubusercontent.com/SagerNet/sing-geoip/rule-set/geoip-cn.srs`

### 坑 6：Android `sing-box` 路由顺序错误导致连不上 Tailnet
* **根因**：在 `sing-box` 中，`100.64.0.0/10`（RFC 6598 CGNAT）会被 `ip_is_private: true` 命中。如果把 `ip_is_private: true -> direct` 放在前面，访问电脑 `100.x.y.z` 会被截胡发往 `direct` 而无法进入 `ts-ep`。
* **解法**：必须把 `ip_cidr: ["100.64.0.0/10", "fd7a:115c:a1e0::/48"] -> ts-ep` 放在 `ip_is_private: true` **之前**。

### 坑 7：平板导入带 Tailscale 的 `sing-box` 后 Tailscale 上线但无法翻墙
* **现象**：平板上 Tailscale 节点正常在线，但浏览器/App 全部无法翻墙；查 VPS 日志 `journalctl -u sing-box` 满屏报错：
  `dial tcp [2607:f8b0:...]:443: connect: network is unreachable`。
* **根因**：GCP VPS 没有外网 IPv6，而客户端配置一旦使用 `prefer_ipv4` 且 TUN 开启了 IPv6 地址，Android 应用会解析出 Google/YouTube 的 IPv6 地址（AAAA 记录）并通过代理直发 IPv6 字面量给 VPS，VPS 无法拨通 IPv6 导致断网。
* **解法**：**客户端 + 服务端双重锁死 IPv4**——移动端 JSON 中 `dns.strategy` 必须设为 `"ipv4_only"` 且 `tun-in.address` 设为纯 IPv4 `["172.19.0.1/30"]`；同时 VPS 服务端 `/etc/sing-box/config.json` 也配置 `dns.strategy: "ipv4_only"`。（不影响 Tailscale `100.x.y.z` 与底层 P2P 打洞。）

### 坑 8：Clash Verge 全局置顶 `DOMAIN-SUFFIX,tailscale.com,DIRECT` 导致浏览器打不开 Tailscale 官网
* **现象**：YouTube（代理）和 Bilibili（直连）均正常，唯独浏览器打不开 `https://tailscale.com`（通过 Clash 系统代理报 `TLS connect error: unexpected eof while reading`）。
* **根因**：在 Clash Verge 全局脚本里把 `DOMAIN-SUFFIX,tailscale.com,DIRECT` 放在规则顶部，会命中**所有进程**（包括浏览器），强制浏览器直连 `tailscale.com`；而 Mihomo 默认关闭 IPv6（`ipv6: false`），直连时只会拨号 `tailscale.com` 的 IPv4 地址（Vercel Anycast），该 IPv4 在国内网络下直连被阻断/重置，导致官网打不开。
* **解法**：从 `Script.js` 和运行时配置中移除 `DOMAIN-SUFFIX,tailscale.com,DIRECT` 与 `DOMAIN-SUFFIX,tailscale.io,DIRECT`，只保留 **`PROCESS-NAME,tailscaled,DIRECT`**（以及 `100.64.0.0/10`、`fd7a:115c:a1e0::/48`、`DOMAIN-SUFFIX,ts.net,DIRECT`）。这样 `tailscaled` 守护进程自身打洞与控制面流量继续直连，而浏览器访问 `tailscale.com` / 管理后台自动走代理，互不干扰。

### 坑 9：Linux 桌面 Taildrop 找不到收到的文件，且 `tailscale file get` 报 `Access denied`
* **现象**：手机端 `sing-box` 通过 Taildrop 成功把图片发给 Debian，但 `~/Downloads/` 里找不到文件；直接运行 `tailscale file get ~/Downloads/` 报错 `Access denied: file access denied`；改用 `sudo tailscale file get` 后，取出来的文件又变成 `root:root` 属主。
* **根因**：Linux 版 `tailscaled` 以 `root` 身份将收到的文件暂存在 `/var/lib/tailscale/files/` 收件箱中，不会自动移动到用户下载目录，且默认未授权普通用户操作。
* **解法**：执行一次 `sudo tailscale set --operator=$USER` 授权当前用户，再按 [4.4 节](#44-配置-taildrop-双向文件互传自动收件--免-sudo-推送) 启用用户级 `systemd` 服务 `tailscale file get --loop --conflict=rename`，即可实现自动落盘、正确属主与免 `sudo` 反向推送。

### 坑 10：Clash Verge 开启 TUN 后，在本机用裸 `socket.connect()` / `nc -vz` 测试已封堵的公网 `22` 端口出现“假连通”
* **现象**：明明已在 GCP 防火墙删除了 `default-allow-ssh`，但开启 Clash Verge TUN 的 Linux 本机执行 Python `socket.connect(("<YOUR_VPS_IP>", 22))` 或 `nc -vz <YOUR_VPS_IP> 22` 依然瞬间返回连接成功，容易误以为防火墙没生效。
* **根因**：Clash Verge（Mihomo）的 TUN 协议栈会**先在本地拦截并立即回复 TCP SYN-ACK**，随后再异步向远端或代理节点建连；即使远端端口被防火墙丢包，本机应用层的 `connect()` 也已经返回成功。
* **解法**：验收端口封堵时不要只测 TCP `connect()`，必须**等待应用层握手/Banner** 或从 VPS 自身访问公网 IP：
  * 本机执行 `ssh -o ControlMaster=no -o ControlPath=none -o ConnectTimeout=4 -o BatchMode=yes <USER>@<YOUR_VPS_IP>`，期望报 **`Connection timed out during banner exchange`**；
  * 或在 VPS 内用 Python 对自身公网 IP `<YOUR_VPS_IP>:22` 建连，直接确认 `TimeoutError: timed out`。

### 坑 11：晚高峰跨海高丢包（17%–22%）叠加默认 TCP `CUBIC`，导致直连吞吐塌缩至十几 KB/s
* **现象**：家庭 5 GHz Wi-Fi 到路由器完全零丢包（`~2 ms`），VPS 自身出网带宽也高达 `61.6 MB/s`（`~493 Mbps`），但晚高峰通过自建 VLESS Reality 下载 Cloudflare 10 MB 测试文件 20 秒超时仅下 `351 KB`（**`17.6 KB/s`**），网页首包动辄 1–5 秒甚至握手超时。
* **根因**：
  1. 晚高峰家宽（如中国移动 CMI）经国际 Transit（如 Tata）直连 GCP Standard Tier 俄勒冈存在约 **17%–22% 的跨海丢包**与 ~216–244 ms 高 RTT；
  2. GCP Debian 镜像默认使用 **`tcp_congestion_control = cubic`** 且内核 Socket 缓冲区仅 `208 KB`。传统丢包型 TCP CUBIC 面对 17%–22% 高丢包与长 RTT 会反复将拥塞窗口减半，导致吞吐断崖式塌缩；同时单路 TCP 在丢包时会触发队头阻塞与 RTO 握手重试。
* **解法与同晚高峰实测对比**：
  1. **底盘升级（零副作用）**：按 [3.1 节](#31-基础准备日志瘦身与内核网络调优bbr) 在 VPS 启用 **`BBR + fq` + 16 MiB Socket 缓冲区 + `tcp_mtu_probing=1`**；
  2. **同进程叠加 Hysteria 2（零额外内存）**：按 [3.2 节](#32-服务-1sing-boxvless-reality--hysteria-2-双协议代理端口-8443) 在同一 `sing-box` 进程保留 `tcp:8443`（VLESS Reality）的同时新增 `udp:8443`（Hysteria 2），并在客户端同时配置 **Brutal 温和上限版（`20/50 Mbps`）** 与 **无上限 BBR 温和版**（克制带宽可防误烧 200 GiB 免费额度，也方便在遇 UDP QoS 时一键退回 BBR）。

  | 节点模式 | 协议与拥塞控制 | 10 MB 下载耗时 | 实测吞吐 | 相对改造前 |
  | :--- | :--- | :---: | :---: | :---: |
  | 改造前基线 | VLESS Reality (`TCP CUBIC`) | 20s 超时（`351 KB`） | `17.6 KB/s` | `1×` |
  | 仅开 VPS BBR | VLESS Reality (`TCP BBR`) | `13.56 s` | `738 KB/s` | **`42×`** |
  | 新增 `VPS-直连-Hy2(BBR)` | Hysteria 2 (`QUIC + BBR`) | `4.91 s` | `2.03 MB/s` | **`115×`** |
  | 新增 `VPS-直连-Hy2(弱网)` | Hysteria 2 (`QUIC + Brutal 20/50M`) | **`3.06 s`** | **`3.26 MB/s`** | **`185×`** |

---

## 七、全链路验收清单

完成全部部署后，按下面 7 项逐一验收：

1. **VPS 服务、内核调优与资源健康**：
   ```bash
   ssh -O exit gcp 2>/dev/null || true
   ssh gcp 'echo "SSH_CONNECTION=$SSH_CONNECTION" && systemctl is-active sing-box caddy memos zotero-webdav vnstat tailscaled && (systemctl is-active fail2ban || true) && cat /proc/sys/net/core/default_qdisc /proc/sys/net/ipv4/tcp_congestion_control /proc/sys/net/core/rmem_max && ss -tulpn | grep 8443 && grep -v "^#" /etc/resolv.conf | grep -v "^$" && free -h && sudo /usr/local/bin/vps-daily-report.sh --dry-run'
   ```
   期望：全新 `ssh gcp` 走 Tailscale 隧道（`100.x -> 100.y 22`）；6 个核心服务全部 `active`、`fail2ban` 为 `inactive`；内核拥塞控制为 `fq` + `bbr`、缓冲区 `16777216`；`sing-box` 同时监听 `tcp:8443` 与 `udp:8443`；`/etc/resolv.conf` 仍为 `169.254.169.254`；已用内存约 `450–490 MiB`；日报预览中 `sing-box`、`caddy`、`memos`、`webdav`、`tailscale` 全部 `✅`。
2. **公网严格 HTTPS 验收（不加 `-k`）**：
   ```bash
   curl -sS -I https://notes.example.com/ | head -n 5
   # 期望: HTTP/2 200
   ```
3. **Zotero WebDAV 协议读写删闭环验收**：
   ```bash
   # 未认证期望 401
   curl -sS -I https://dav.example.com/zotero/ | head -n 3
   # 认证 PROPFIND 期望 207，PUT 期望 201，DELETE 期望 204
   curl -sS -X PROPFIND -H "Depth: 1" -u "zotero:<YOUR_WEBDAV_PASSWORD>" -o /dev/null -w "PROPFIND %{http_code}\n" https://dav.example.com/zotero/
   curl -sS -X PUT -u "zotero:<YOUR_WEBDAV_PASSWORD>" --data "ok" -o /dev/null -w "PUT %{http_code}\n" https://dav.example.com/zotero/.test.txt
   curl -sS -X DELETE -u "zotero:<YOUR_WEBDAV_PASSWORD>" -o /dev/null -w "DELETE %{http_code}\n" https://dav.example.com/zotero/.test.txt
   ```
4. **GCP 防火墙隔离与公网 `22` 封堵验收**：
   * 从非 Cloudflare IP 直接请求 `https://<YOUR_VPS_IP>/` 必须超时被拦（`443` 仅允许 Cloudflare 回源）；
   * 直连公网 SSH `ssh -o ControlMaster=no -o ControlPath=none -o ConnectTimeout=4 <USER>@<YOUR_VPS_IP>` 必须超时（`Connection timed out during banner exchange`），且 VPS 内测试 `<YOUR_VPS_IP>:22` 超时被拦；GCP 仅保留 `allow-iap-ssh`（`35.235.240.0/20`）作控制台网页应急救援；
   * 旧端口（如 `24443`、`54321`）超时不可达，`tcp:8443`（`allow-singbox-8443`）与 `udp:8443`（`allow-singbox-hy2-8443`）均正常连通。
5. **桌面端代理与 Tailscale 共存验收**：
   * Clash Verge 中 `VPS-直连-Hy2(弱网)`、`VPS-直连-Hy2(BBR)`、`VPS-直连` 与 `VPS-经机场中转` 测速均正常，且访问 `https://api.ipify.org` 出口均为 `<YOUR_VPS_IP>`；
   * `tailscale status` 可见本机与 `gcp-vps` 均在线（Tailscale 后台均已 `Expiry disabled`）、`tailscale netcheck` 探测到真实本地 IP 且本机 `/etc/resolv.conf` 未被篡改。
6. **移动端双栈融合验收**：
   * 手机/平板仅开启 `sing-box`（不开官方 Tailscale App），同时验证：访问外网正常、国内直连正常、`tailscale status` 可见移动设备、Moonlight 可通过 `<YOUR_PC_TAILSCALE_IP>` 串流电脑。
7. **Taildrop 双向文件互传验收**：
   * 桌面端 `systemctl --user is-active taildrop-receiver.service` 为 `active`，从手机 `sing-box` 发文件后自动落盘至 `~/Downloads/Taildrop/` 且属主为当前普通用户；
   * 桌面端免 `sudo` 执行 `tailscale file cp --targets` 可见在线移动设备，执行 `tailscale file cp <testfile> android-phone:` 秒级返回 `sent`，且手机 SFA 的 Taildrop 页面可见该文件。

---

## 八、远期扩展路线图

在当前 1C1G（已接入 VPS Tailscale 并停用 `fail2ban`）仍有 `~470–510 MiB` 充裕物理可用内存的前提下，未来可按需低成本扩展以下方向：

### 8.1 家庭内网服务公网反代（VPS Tailscale + Caddy，取代 Rathole）

* **方案变更**：**不再计划部署 Rathole（或 FRP）**。由于 VPS 现已常驻 `tailscaled` 并与家里主力机组成私有 Tailnet，Tailscale 原生即可替代内网穿透隧道。
* **实现方式**：未来需要把家里高性能主力机的 Web/开发服务通过公网子域名（如 `dev.example.com`）暴露出来时，无需在 VPS 和家里额外维护穿透守护进程或新开公网端口，直接在 VPS 的 `/etc/caddy/Caddyfile` 中配置 `reverse_proxy <YOUR_PC_TAILSCALE_IP>:<PORT>` 即可经 WireGuard 加密隧道回源。
* **计费提醒**：大流量业务不要套 Cloudflare 橙云，以免触发 GCP Carrier Peering（约 `$0.08/GiB`）独立计费（见 [坑 3](#坑-3gcp-standard-tier-经-cloudflare-橙云回源不走-200-gib-免费额度)）。

---

### 8.2 Zotero WebDAV 迁至 Tailscale 内网

* **为什么迁移**：
  1. **规避 Cloudflare 回源计费**：直连 Tailscale 内网绕开 Cloudflare 橙云，不再触发 GCP Carrier Peering（SKU `984A-1F27-2D1F`，约 `$0.08/GiB`），流量正常计入 GCP Standard Tier 每月 `200 GiB` 免费出站额度；
  2. **解除 `100 MB` 单文件限制**：绕开 Cloudflare Free 套餐的单次请求上传体积上限，同步超大 PDF/附件不受阻；
  3. **零公网暴露 + 传输加密**：彻底收回 WebDAV 的公网入口，传输层已由 Tailscale WireGuard 端到端加密（无需再单独维护 TLS 证书）。
  * *(前提：同步附件时，客户端设备需处于 Tailscale 在线状态——桌面端已常驻 `tailscaled`，移动端已通过 `sing-box` 内置 Tailscale Endpoint 自动在线。)*

* **实施步骤（直接绑定 VPS 的 Tailscale IP）**：
  1. **修改 VPS 的 `zotero-webdav.service`**：
     编辑 `/etc/systemd/system/zotero-webdav.service`，在 `[Unit]` 中补充 `tailscaled.service` 依赖顺序，并将 `--bind 127.0.0.1` 改为绑定 VPS 的 Tailscale IP（过渡期也可并列传两个 `--bind` 兼容旧入口）：
     ```ini
     [Unit]
     Description=Zotero WebDAV (dufs)
     After=network.target tailscaled.service
     Wants=tailscaled.service

     [Service]
     Type=simple
     User=zotero
     Group=zotero
     EnvironmentFile=/etc/dufs/zotero.env
     ExecStart=/usr/local/bin/dufs --bind <YOUR_VPS_TS_IP> --port 5240 --allow-all --auth "${DUFS_AUTH}" /var/lib/zotero-webdav
     ```
     重载并重启服务：
     ```bash
     sudo systemctl daemon-reload
     sudo systemctl restart zotero-webdav
     ```
     完成后，仅 Tailnet 内设备可访问 `http://<YOUR_VPS_TS_IP>:5240`。
  2. **更新各端 Zotero 客户端配置**（桌面端 / 平板 / 手机）：
     进入 **设置 → 同步 → 文件同步（WebDAV）**：
     * 协议选择 **`http`**（底层 Tailscale WireGuard 隧道已加密）；
     * URL 填写 **`<YOUR_VPS_TS_IP>:5240`**（Zotero 会自动在末尾拼接 `/zotero/`）；
     * 用户名保持 `zotero`，密码仍为 `/etc/dufs/zotero.env` 中的 `<YOUR_WEBDAV_PASSWORD>`；
     * 点击 **验证服务器** 确认同步正常。
  3. **收尾清理（全部设备验通后可选执行）**：
     * 从 VPS `/etc/caddy/Caddyfile` 中移除 `https://dav.example.com:443` 反代块并执行 `sudo systemctl reload caddy`；
     * 在 Cloudflare DNS 中删除 `dav.example.com` 的 `A` 记录。

---

### 8.3 公网浏览器串流完整版 Zotero（`linuxserver/zotero` + VPS Caddy）

* **使用场景**：在借用电脑、公共设备或不方便安装客户端/Tailscale 的场合下，通过任意公网浏览器直接触达自己完整版开源 Zotero 桌面界面——完整保留 PDF 高亮标注、侧边栏笔记、全文检索与复制粘贴。
* **核心架构**：
  ```mermaid
  flowchart LR
      B["任意公网浏览器"] -->|"HTTPS"| CF["zotero.example.com (Cloudflare Zero Trust Access)"]
      CF -->|"443 回源"| CADDY["GCP VPS Caddy (仅做轻量反代)"]
      CADDY -->|"Tailscale 加密隧道 (无需 Rathole)"| HOME["家里主力机 Docker: lscr.io/linuxserver/zotero (Selkies/KasmVNC 仅串流 Zotero 窗口)"]
  ```
  * **优势**：单应用容器级隔离（公网只暴露 Zotero 窗口，不暴露家里主机的完整桌面与本地文件）；GUI 渲染与约 `1 GiB` 内存开销全部留在家里主力机，1C1G VPS 零算力压力。

* **部署前需注意的 4 个要点**：
  1. **数据同步（严禁直接挂载宿主机正在使用的 `~/Zotero` 目录）**：
     Zotero 底层为 SQLite，两个 Zotero 实例同时打开同一数据目录会导致锁死甚至数据库损坏。正确做法是给容器分配独立数据卷，在容器内登录同一个 Zotero 账号 + 同一个自建 WebDAV，由 Zotero 原生机制自动完成文献条目、标注与 PDF 附件的双向同步。
  2. **公网安全加固（双重门禁）**：
     在 `zotero.example.com` 前端开启 **Cloudflare Zero Trust Access**（免费版支持最多 50 个用户，推荐配置邮箱一次性验证码或 GitHub/Google OAuth），让未通过身份验证的请求在 Cloudflare 边缘直接拦截、根本不触达源站 VPS；同时在容器侧配置 `CUSTOM_USER` 与 `PASSWORD` 作为第二道防护。
  3. **流量、计费与在线前提**：
     Selkies/KasmVNC 对静态阅读画面采用增量帧传输，轻度查阅 PDF 与笔记约消耗数十 MB 至 `~150 MB/小时`；在 Cloudflare 橙云回源触发 GCP Carrier Peering（约 `$0.08/GiB`）的情况下，每小时约 `$0.01`，适合偶尔外出应急查阅（避免长时间高频滚动/高帧率会话）。此外需保持家里主力机在线（或配合路由器/内网设备 WOL 远程唤醒）。
  4. **中文字体、输入法与容器稳定性配置**：
     部署镜像 `lscr.io/linuxserver/zotero:latest`（Caddy 反代容器 HTTP 端口 `3000`）时，需显式配置共享内存与中文字体，避免中文文献/笔记显示乱码方块：
     * 设置 `shm_size: "1gb"`（保证 Zotero 与渲染进程稳定不崩溃）；
     * 设置环境变量：`LC_ALL=zh_CN.UTF-8`、`DOCKER_MODS=linuxserver/mods:universal-package-install`、`INSTALL_PACKAGES=font-noto-cjk`；
     * 网页端输入中文笔记时，打开 KasmVNC / Selkies 左侧边栏的 **IME（输入法）模式** 即可调用本地中文输入法。

---

### 8.4 其他按需扩展项（公网实验沙盒 / CrossDesk）

1. **真实公网网络沙盒**：使用独立灰云子域名（如 `lab.example.com`）+ 临时高位端口或按需启停的 Docker 隔离容器做公网协议实验，避免改动宿主机 `443`/`8443` 主力业务与防火墙。
2. **免 Tailscale 临时远程协助（CrossDesk，低优先级备选）**：日常自己设备用 `Sunshine + Moonlight + Tailscale` 已完全足够；仅当需要临时协助他人或从无 Tailscale 环境的公共电脑远程完整桌面时，再按需启停 `crossdesk-server + Coturn`。
