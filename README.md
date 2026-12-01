# BuyVM DDoS 防御怎么买：$3.00/月的防护 IP 能挡多大攻击？服务器不在 BuyVM 也能用吗？（含开通步骤与 GRE 隧道配置）

BuyVM 的 DDoS 防护按 IP 卖，**$3.00/月一个受保护 IPv4**，官方标称的清洗能力是 **3.5 Tbps+ / 每秒 7 亿+ 数据包**，所有在营机房都能开。它属于加购项，你必须先有一台在售的 VPS 才能买，防护 IP 不会自己变成你原来那条 IP。清洗能力由 Path Network（path.net）提供，不是 BuyVM 自建清洗中心。

多数介绍文章到这儿就结束了。下面要讲清两件更影响决策的事：这 $3 在什么情况下不顶用，以及服务器根本不在 BuyVM 的人怎么借这套防护。

> 赶时间的话：已经在 BuyVM 有 VPS，去结账页或升级页加购一个 Path.net 受保护 IP，$3.00/月，流量型攻击基本够用。服务器在别处，买一台最便宜的 KVM Slice 再配一个防护 IP，用 GRE 隧道把流量转过去，不用换机房也不用改 DNS。
>
> 👉 [加购 $3.00/月的 Path.net 受保护 IP](https://my.frantech.ca/aff.php?aff=7343)

## 能买的就这几项，VPS 本体另算

BuyVM 的防护体系里，真正需要单独付费的只有下面三项。VPS 本体是另一份账单，价格随套餐和机房变动，官方没有在防护页给出完整清单，下单前请在结账页确认实际金额。

| 可购买项 | 价格 | 计费单位 | 说明 | 入口 |
| --- | --- | --- | --- | --- |
| Path.net 受保护 IPv4 | **$3.00/月** | 每个 IP，月付 | 所有机房可开，需绑定一台在售 VPS | [ 加购受保护 IP](https://my.frantech.ca/aff.php?aff=7343) |
| 自带 IP 段纳管防护 | **$50.00/月** | 每个 /24，月付 | 段不能小于 /24，这条只在官方 Wiki 出现 | [ 咨询自带 IP 段防护](https://my.frantech.ca/aff.php?aff=7343) |
| VPS 本体（KVM Slice 等） | 以官网价格页为准 | 月付 | 防护 IP 必须绑在它上面 | [ 查看当前 VPS 套餐](https://my.frantech.ca/aff.php?aff=7343) |

KVM Slice 的具体配置和价格，不同目录站给出的数字互相矛盾。有站点写 256MB 档 $2.00/月、512MB 档 $3.50/月，也有站点写 512MB 档 $3.00/月、1GB 档 $5.00/月，还有页面把 512MB 标成 $24.00/年。官方 Wiki 那篇 GRE 教程里“$2.00 起”的说法最后修订于 2021 年，拿它当现价会出错。这些数字只能说明入门档长期在很低的价位，具体金额请以结账页显示为准。

## $3.00/月买到的是什么

你买到的是一条独立的受保护 IPv4 地址。外部流量先进入 Path.net 的清洗网络，过滤后剩下的干净流量才转发到你的 VPS。你的服务器不再直接面对攻击流量，源站 IP 也不暴露。

3.5 Tbps 和 7 亿 pps 这个量级，按官方 FAQ 的原话，是**每个机房里所有防护客户共享的资源池，不独享给单个客户**。这点值得展开说：你遭到 200 Gbps 攻击时，吃掉的是这个池子里的一部分带宽；同一时间该机房其他客户也在用同一个池子。共享池的做法在低价防护里很常见，代价是你无法预知攻击发生时池子里还剩多少余量。对绝大多数中小业务来说这不是问题，但如果你已经在别处被 T 级攻击反复光顾，$3 的池子就不是为你准备的。

官方列出的防护类型，压缩成四类看：

- **流量型洪水**：UDP Flood、UDP 分片攻击、ICMP 洪水、XORDDOS
- **反射放大**：NTP、DNS、Chargen、SSDP/UPnP、SNMP 响应
- **TCP 状态攻击**：SYN、伪造源 SYN、SYN-ACK、FIN、RESET、ACK、TCP 分片
- **应用层**：HTTP GET/POST Flood、Slowloris 与 RUDY 这类慢速请求、畸形 HTTP 头、SSL 重协商与 SSL 资源耗尽、HOIC/LOIC

KVM 产品页写的是 Layer 4 到 Layer 7 全覆盖，Wiki 那份更长的清单里还有 DNS 缓存投毒、SIP 请求洪水、Ping of Death、Smurf、Teardrop，以及 Blackenergy、Darkness、YoYoDDoS 这类僵尸网络和 Slowloris、Sockstress、ApacheKiller 这些常见工具。清单长不等于全自动生效，下一节讲的就是这件事。

## 三个容易踩的坑

### 坑一：99.9% SLA 不覆盖应用层洪水

官方有 99.9% 的 uptime 保障，但同一段话里紧跟着一句：**不覆盖应用层洪水造成的停机**。也就是说，攻击打的是四层以下的流量，属于保障范围；攻击打的是你的 PHP 页面、登录接口、搜索框，把 CPU 和数据库连接占满，服务器挂了不算违约。

这条限制决定了 $3 的定位。它挡的是带宽和包速率，不是帮你写 WAF 规则。业务以动态页面为主、又经常被 CC 的，买完还得自己配规则或另找应用层方案。

### 坑二：部分 L7 防护和游戏过滤器要开工单才启用

官方 Wiki 明确写着，某些防护需要提工单才能打开，指的主要是部分 HTTP 第七层防护。应用过滤器清单里，Minecraft 相关（走 RAKNET 的那部分）和 HTTP L7 都标注了需要工单。这意味着默认状态下你拿到的是一套通用的 L4 清洗，针对具体应用的精细规则要人工介入。

好消息是官方也接受自定义规则，遇到穿透的洪水可以报给他们配。坏消息是这件事有响应时间，攻击进行中再去开工单会很被动。用 Minecraft、FiveM、TeamSpeak 这类明确有专用过滤器的应用，建议提前把工单提了。

👉 [先把 $3.00/月的防护 IP 加上，再提工单开应用过滤器](https://my.frantech.ca/aff.php?aff=7343)

### 坑三：防护 IP 是另一条 IP，不是原 IP 自动变防护

这是最容易误解的一点。没买防护的 IP 被攻击，通常的处理是 nullroute，把整条 IP 的流量丢掉，直到攻击停止，可能是几小时，也可能拖到几个月。买了防护之后，你得到的是**一条新的受保护 IP**，原来的 IP 依然裸露。服务要真正受保护，得把业务迁到新 IP 上，或者在 DNS 里把解析切过去。

Stallion 面板里可以把受保护 IP 设成主 IP，DHCP 就会下发这一条，但已经写在配置文件、数据库连接串、客户端白名单里的旧 IP 不会自己改。

## 在 Stallion 里怎么开通和配置

下单时受保护 IP 会自动绑定，其他时间下单则要等 5 分钟到几小时，取决于当时是几点。账户本身的激活时间也在同一区间。

装好之后，在 Stallion 控制面板的 **Networking** 标签能看到它，类型一栏标着红色的 **DDoS Protected**。

配防火墙和应用过滤器的路径是：选中带这条 IP 的 VPS → Networking → 点 IP 旁边的齿轮 → 下拉里选 **Configure DDOS Protection**。进去有两个标签页，Firewall Rules 和 Application Filters。**防火墙只对 path.net 受保护 IP 生效，规则按 IP 逐条配置**，换一条 IP 就要重配一遍。

规则可以按源地址、协议、源端口、目的端口放行或阻断，还能写备注。更具体的规则优先于更宽泛的规则。官方推荐的做法是先拒绝所有协议的所有流量，再一条条放行你真正需要的端口，这比默认放行再补黑名单稳妥。

应用过滤器目前提供这些：TeamSpeak 3、OpenVPN（UDP）、Half-Life 2 / Source 引擎服务器、FiveM 服务器（BETA）、RAKNET（Rust、Minecraft Bedrock、Geyser 等）、TCP SYNPROXY（任意 TCP 应用）。其中 Minecraft 和 HTTP 第七层要开工单。

把受保护 IP 设成主 IP 的完整步骤：

1. 在 Stallion 里选中服务器，点 Networking
2. 启用 DDoS Protected IP，需要的话把非防护 IP 关掉
3. 在 “Main IP Address” 下拉里选择受保护 IP，点 Save Changes
4. 重启 VPS，或者重启网络服务
5. 跑 `curl ipinfo.io` 看返回的是不是防护 IP。Windows Server 2016 可以直接在命令提示符里跑，2012 可能得打开浏览器访问 ipinfo.io 看

## 服务器不在 BuyVM，也能用这套防护

GRE 隧道解决的就是这个场景：业务太大搬不过来，或者跑在别家的机器上，但想借 BuyVM 的清洗能力。原理不复杂，BuyVM 的受保护 IP 收到流量后，通过 GRE 隧道原样转给你的远程服务器，回程也走隧道。官方举的例子是游戏服务器、Java 应用、大型数据库驱动的应用。

跟 HTTP 反向代理比，GRE 放行的是**所有流量**，不限协议。音频流、FTP、SSH、SCP、视频都能过。

有一个坑必须提前说：**建隧道要用你的未过滤 IP 作为本地地址**。官方原话是 all GRE tunnels 都要用 unfiltered IP 来建，否则会遇到 MTU 问题，或者误触发 DDoS 防护把隧道自己打掉。这一点和直觉相反，很多人第一反应是拿防护 IP 去建隧道。

另一个是 OVH 的服务器通常内核不带 GRE 支持，得改用 IPIP 隧道。

前置条件就四样：iptables、iproute2、带 GRE 支持的内核（Linux 默认带 ip_gre 模块）、一份需要转发的端口清单。再加上一台 BuyVM KVM Slice 和一个 $3.00/月的防护 IP。官方说按教程走 20 分钟内能建好。

在 BuyVM 的 VPS 上建隧道：


echo 'net.ipv4.ip_forward=1' >> /etc/sysctl.conf
sysctl -p
iptunnel add gre1 mode gre local YOUR_UNFILTERED_IP remote DESTINATION_SERVER_IP ttl 255
ip addr add 192.168.168.1/30 dev gre1
ip link set gre1 up


远程服务器上对称地配一遍，本地和远程 IP 对调，地址用 192.168.168.2/30。之后在 BuyVM 这边加 SNAT，源地址改成你的防护 IP，远程那边加策略路由，保证从隧道进来的流量还从隧道出去。

只保护 Minecraft 的话，端口转发可以写成：


iptables -t nat -A PREROUTING -d YOUR_FILTERED_IP -p tcp --dport 25565 -j DNAT --to-destination 192.168.168.2
iptables -A FORWARD -d 192.168.168.2 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT


想全端口转发就去掉 `-p tcp --dport 25565`。重启后想保住配置，把这些命令写进 `/etc/rc.local` 的 `exit 0` 之前，Debian 一类发行版也可以在 `/etc/network/interfaces` 里挂钩子。

跑 Pterodactyl 或 Docker 的，官方还有一个专门讲容器场景的配置子页面。

👉 [用最便宜的 KVM Slice 加 $3.00/月防护 IP 搭 GRE 隧道](https://my.frantech.ca/aff.php?aff=7343)

## 200 Gbps 打过来是什么样

官方 DDoS 页面上挂了一个案例。一个运营热门 Minecraft 社区的 BuyVM 客户遭到接近 **200 Gbps** 的攻击，包速率达到 **5760 万 pps**。因为订阅了防护，这个社区在整个攻击期间保持在线，没有卡顿，也没有被 nullroute。

这个数字放在 3.5 Tbps 的池子里大约占 6%。它说明的是：对绝大多数独立游戏服、小型 SaaS、个人项目来说，真实会遇到的攻击量级和池子容量之间隔着很远的距离，$3 买到的余量是够的。反过来说，如果你的业务已经进入被 T 级攻击针对的层级，共享池的模型就需要重新评估。

## 什么情况下这 $3.00 不值得花

**主要威胁是应用层 CC。** 带宽打不垮你，但一个登录接口被刷爆就能让整站 502。L4 清洗对此无能为力，得靠工单申请 L7 规则，或者另外找带 WAF 的方案。

**不想碰命令行。** GRE 隧道那套要写 iptables、配策略路由、处理开机自启，出问题得自己排。没有 Linux 基础的话，这 $3 省下来的钱会以小时计的时间成本还回去。

**只是被扫端口。** 互联网上每台机器每天都被扫，扫描器碰几下不等于被 DDoS。先看监控里带宽和包速率有没有异常抬升，确认是真攻击再花钱。

## 按你的情况选

已经在 BuyVM 上跑着服务，直接加一个 $3.00/月的 Path.net 受保护 IP，把业务切过去，这是投入产出比最高的一步。

服务器在别处又不想搬，买最便宜的 KVM Slice 配一个防护 IP，按 GRE 教程搭隧道。记得用未过滤 IP 建隧道，OVH 的机器改走 IPIP。

刚被扫了几下、还没确认是不是攻击，先别下单，看一天监控再说。

下单前最后确认两件事：一是 VPS 本体的实际价格，第三方目录站的数据互相打架，以结账页为准；二是你的业务是不是以应用层为主，如果是，$3 的清洗只是第一层，工单和规则还得跟上。

👉 [从 BuyVM 结账页加购 $3.00/月的 DDoS 防护 IP](https://my.frantech.ca/aff.php?aff=7343)
