# 一段提示词，让 AI 帮你自建「纯净」美国住宅 IP 节点

**一台 VPS · 一条私有订阅 · 两种上网模式**

[直接复制提示词](#prompt) · [选购验货](#buy) · [搭建节点](#server) · [配置分流](#rules) · [终端导入](#clients) · [生成订阅](#sub) · [真机验收](#test) · [故障排查](#fix)

**电脑要固定美国出口，手机刷国内网站又不想绕远路，得买两个节点吗？**

一台就够。把分流放在客户端，电脑和手机共用同一条订阅，各自选路。电脑关机，手机照用。

| 在客户端选哪一项 | 国内网站 | 国外及未识别的网站 | 获准的局域网设备 |
| --- | --- | --- | --- |
| **国内直连·国外代理** | 当前宽带或蜂窝网络 | VPS | 本地访问 |
| **全部公网走代理** | VPS | VPS | 本地访问 |

> [!IMPORTANT]
> **住宅属性靠选购，IP 信誉靠核查，流量走向靠配置。** 软件可以改变出口，无法把机房线路变成真实入户宽带。“纯净”没有统一分数。先把独享、归属、网络类型和近期滥用记录写成购买条件，再对实配地址逐项验货。

### 先看懂三条路

```text
电脑 / 手机
    │
    ├─ 打开网页  →  本机 Mihomo 判断规则
    │                  ├─ 内网设备  →  局域网
    │                  ├─ 国内直连  →  当前网络  →  国内网站
    │                  └─ 代理访问  →  互联网  →  VPS 的 sing-box  →  目标网站
    │
    └─ 更新配置  →  HTTPS 订阅  →  VPS 的 Caddy  →  下载一份 YAML

管理员          →  SSH 或服务商控制台  →  维护 VPS
```

**节点负责转发流量，订阅负责送配置，规则由每台设备执行。** 没有域名也能先导入本地文件。多台设备需要同步更新时，再开通私有订阅。

**怎么用这份指南**　还没买机器，从第 1 节开始。已有 VPS，复制第 2 节整段提示词给能操作 SSH 的 Agent。已有节点，只想解决国内网站慢，直接看第 4 节。

<a name="buy"></a>

## 01　先选对 VPS，再花时间部署

### 付款前，用这张表筛掉不合适的产品

| 看什么 | 具体问法 | 影响决定的答案 |
| --- | --- | --- |
| 地址 | 固定独享公网 IPv4 吗？重启会换吗？有其他用户共用出口吗？ | 需要固定出口时，排除共享 NAT 或重启换地址的方案 |
| 住宅属性 | 是实际住宅接入，还是托管服务器使用运营商地址段？“双 ISP”依据哪家数据库的哪些字段？ | 硬性要求物理住宅接入时，单凭 ISP 标签无法验收 |
| 线路 | 有同地区、同线路的测试地址或测速文件吗？ | 用常用宽带和蜂窝网分别测，至少补一轮晚高峰 |
| 端口 | 允许自用代理、入站 TCP 和 UDP、自定义 HTTPS 端口吗？ | 核对服务条款、上游过滤和控制台防火墙 |
| 救援 | SSH 连不上时，有独立的网页控制台吗？ | 远程改网络前要有另一条可用的恢复路径 |
| 总成本 | 续费、流量、独享 IP、换 IP 分别怎么计费？ | 按续费价算月成本，确认流量按单向还是双向累计 |
| 售后 | 实配地址与宣传不符，多久内可换或退款？ | 保留书面答复和截止时间，先短租验货 |

**入门规格**　单人轻量使用可从 1 核、1 GB 内存、20 GB 磁盘、Ubuntu 24.04 LTS 起步。先比较线路、流量和售后。带宽标称值不能替代你所在地的实际测速。

### 开机后，先用十几分钟决定这台机器留不留

在服务商已认证的控制台核对实例与 SSH 主机指纹，再登录新机。以下命令只读，最后一条向 [ipify](https://www.ipify.org/) 查询服务器的 IPv4 出口。

```bash
cat /etc/os-release
nproc
free -h
df -h /
timedatectl status
sudo ss -lntup
curl -4fsS --noproxy '*' --max-time 10 https://api4.ipify.org
echo
```

| 验货项 | 到哪里查 | 怎么判 |
| --- | --- | --- |
| 实际出口 | 对照面板 IPv4 和命令返回值 | 不同先查 NAT、多出口或现有代理。相同也不能单独证明独享 |
| 地址归属 | [ARIN](https://www.arin.net/resources/registry/whois/) 查持有者，[RIPEstat](https://stat.ripe.net/) 查当前宣告网络及 ASN | 持有者与路由运营者可不同，按商家承诺的字段核对 |
| 地区和类型 | 对照 [IPinfo](https://ipinfo.io/) 与 [MaxMind](https://www.maxmind.com/en/geoip-demo) 可见结果 | 分别记国家、运营商、托管及代理标记。未提供的字段记为未知 |
| 历史信誉 | [Spamhaus](https://check.spamhaus.org/) 看名单类型，[AbuseIPDB](https://www.abuseipdb.com/) 看最近报告 | 区分邮件策略限制与近期滥用。没有报告也不能证明从未被使用 |

自动查询若返回 403 或要求验证，请用浏览器打开查询页。查不到就记「未核」，不能据此判断 IP 信誉。

**决定点**　硬条件不满足，趁售后期处理。数据库结论冲突，保留日期和原字段，要求商家说明。确认地址值得保留，再绑定域名和部署节点。

<a name="prompt"></a>

## 02　把这一段交给你的 Agent

适用于能执行终端命令、通过 SSH 管理你自己服务器的智能体。把这份 README 和下面这段话一起交给它。方括号里只填环境信息，凭据通过本地密钥或凭据管理器提供。

```text
请在我有权管理的 VPS 上实际部署一套自用网络，按随附 README 操作并验收。

我的环境
- VPS 的 SSH 别名 [填写]，目标地区 [填写]，独立救援控制台 [可用/不可用]。
- 终端 [系统、客户端名和版本]，需要保留的局域网服务、私有 DNS、远控 [填写]。
- 数据端口 [默认 34567，TCP 和 UDP]，私有订阅端口 [默认 8443，TCP]。
- 可控域名与 DNS 服务商 [没有就写无]。授权范围 [新机部署/另含指定终端]。
- 其他限制 [例如不得停用旧配置、不得新增费用]。

执行顺序
1. 先只读核对服务器身份、出口、时钟、端口、现有业务和防火墙。列出与购买条件不符的地方。
   备份将修改的文件和权限，保留现有 SSH 会话，验证第二条密钥登录和独立恢复方式。
2. 用官方稳定版 sing-box 部署一个 Shadowsocks 2022 节点。生成专用随机密钥，
   只开放必要端口，保护服务器内网和管理地址。先检查配置，再启动并核对监听。
3. 先交付私有本地 YAML。在隔离客户端验证真实 IPv4 出口、TCP、UDP 和错误密钥。
   只保留“上网模式”一个选择组。国内目标跟着选择走，国外和未命中固定走代理。
   保留必要内网，明确 DNS、IPv6 和无代理应用的处理。按两端实际内核检查兼容性。
4. 本地文件通过后，有域名才开私有 HTTPS 订阅。用 DNS-01 验证，设置续期与换证后部署，
   仅允许随机路径下载单一文件。对照正确链接、错误路径、压缩与原文，检查两端更新。
   没有域名时交付本地文件即可，不使用明文链接或关闭证书校验。
5. 用新连接分别验证两种模式。报告国内站、国外站、内网、DNS、IPv6、WebRTC 的预期与实测。
   区分真机、模拟和未验。需要我在手机操作时，给出具体按钮与预期现象。

只在授权范围内执行。会中断唯一远控、覆盖现有业务、改管理权限、重启整机或产生费用时，
先说明影响和恢复方式，等待确认。不要把密码、私钥、订阅原文或二维码写入聊天或公开仓库。
失败时保留可用的上一步，不要自动改成全局直连。
交付私有文件位置、版本与端口表、验收记录、回退步骤和下次维护日期。
```

**判断 Agent 做到哪一步**　先看它能否交付一份可用的本地 YAML，再看订阅能否反复更新，最后用自己的手机验证。只拿到“服务已启动”这句话，还缺客户端的证据。

<a name="server"></a>

## 03　搭建节点，先让一台设备连通

下面给出 Agent 应交付的关键配置。手动部署也能按同一顺序检查。命令以**全新 Ubuntu 主机、systemd 和独立服务**为前提。已有业务的机器先查现状，不要直接覆盖。

### 3.1　先记住三个端口

| 用途 | 位置 | 允许范围 |
| --- | --- | --- |
| SSH 管理 | VPS 现有管理端口 | 保留已验证的管理路径 |
| 节点数据 | VPS 的 `34567/TCP` 和 `34567/UDP` | 客户端连接节点，两种协议分别放行 |
| 订阅下载 | VPS 的 `8443/TCP` | 需要自动订阅时才开放 |

客户端的 `127.0.0.1:7890` 只供本机应用连接，**不用在 VPS 上开放 7890**。所有示例端口都可以换，服务端、客户端和防火墙须同步。

- 保留现有 SSH 窗口，用第二个窗口重新登录。验证救援控制台后再动防火墙。
- 分别核对控制台安全组和[系统防火墙](https://ubuntu.com/server/docs/how-to/security/firewalls/)。保留原规则，不要清空重建。
- 核对 [SSH 配置](https://ubuntu.com/server/docs/how-to/security/openssh-server/)时先执行 `sudo sshd -t`。如果本次只部署节点，通常无需更改 SSH 登录方式。

<details>
<summary>在 Ubuntu 上使用 UFW 时，如何只补需要的端口？</summary>

先执行 `sudo ufw status verbose`。仅当 UFW 已启用、SSH 规则正确且端口未被其他应用占用时，才按需添加。若机器用 nftables 或其他管理器，沿用现有管理方式。

```bash
sudo ufw allow 34567/tcp
sudo ufw allow 34567/udp
# 下面这条等到需要 HTTPS 订阅并完成服务配置后再加
sudo ufw allow 8443/tcp
sudo ufw status numbered
```

记录本次新增的规则。回退时仅撤销本次新增项。

</details>

### 3.2　安装并准备密钥

按 [sing-box 官方安装说明](https://github.com/SagerNet/sing-box/blob/v1.14.10/docs/installation/package-manager.md)核对软件源。以下适用于尚未配置该软件源的新机。已安装时先检查版本。

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl openssl
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSL https://sing-box.app/gpg.key -o /etc/apt/keyrings/sagernet.asc
sudo chmod 0644 /etc/apt/keyrings/sagernet.asc
sudo tee /etc/apt/sources.list.d/sagernet.sources >/dev/null <<'REPO'
Types: deb
URIs: https://deb.sagernet.org/
Suites: *
Components: *
Signed-By: /etc/apt/keyrings/sagernet.asc
REPO
sudo apt-get update
sudo apt-get install -y sing-box
sing-box version
systemctl cat sing-box
```

查看 `ExecStart` 使用的目录和服务账户。以下按 `/etc/sing-box/config.json` 说明。旧配置先备份到配置目录外，避免服务同时加载两份 JSON。

在 VPS 的私有 Bash 终端生成两个互不相同的值。下面的命令新建一个仅自己可读的目录，仅打印目录位置。

```bash
(
umask 077
private_dir="$(mktemp -d "$HOME/node-private.XXXXXXXX")" || exit 1
openssl rand -base64 32 > "$private_dir/node.key"
openssl rand -hex 32 > "$private_dir/sub.token"
printf '%s\n' "$private_dir"
)
```

| 占位符 | 换成什么 |
| --- | --- |
| `__SS2022_KEY__` | `node.key` 中的一整行，填入服务端和客户端，保留末尾的 `=` |
| `192.0.2.10` | VPS 实配公网 IPv4 |
| `sub.example.com` | 自己控制的域名，仅订阅使用 |
| `__RANDOM_TOKEN__` | `sub.token` 中的一整行，仅订阅路径使用 |

[SS2022 的 AES-256 密钥](https://github.com/SagerNet/sing-box/blob/v1.14.10/docs/configuration/inbound/shadowsocks.md)需要 32 个随机字节再做 Base64 编码。不要用手输的 32 个字符代替。私有副本放在仓库外，通过 SSH 等已认证通道传递。

### 3.3　服务端配置

把以下 JSON 写到私有配置文件并替换密钥。这个版本使用 IPv4 出站，域名经加密 DNS 解析。拒绝常见私网和特殊地址后，还应按实际环境补充服务器自己的公网管理地址、云元数据端点和专用管理网段。

```json
{
  "log": {"disabled": true},
  "dns": {
    "servers": [
      {
        "type": "https",
        "tag": "encrypted",
        "server": "1.1.1.1",
        "server_port": 443,
        "path": "/dns-query",
        "tls": {"enabled": true, "server_name": "cloudflare-dns.com"}
      }
    ],
    "final": "encrypted",
    "strategy": "ipv4_only"
  },
  "inbounds": [
    {
      "type": "shadowsocks",
      "tag": "personal",
      "listen": "0.0.0.0",
      "listen_port": 34567,
      "method": "2022-blake3-aes-256-gcm",
      "password": "__SS2022_KEY__"
    }
  ],
  "outbounds": [{"type": "direct", "tag": "internet"}],
  "route": {
    "default_domain_resolver": "encrypted",
    "rules": [
      {"action": "resolve", "strategy": "ipv4_only"},
      {"ip_is_private": true, "action": "reject"},
      {"ip_cidr": ["0.0.0.0/8", "100.64.0.0/10", "169.254.0.0/16", "224.0.0.0/4", "240.0.0.0/4", "::/0"], "action": "reject"}
    ],
    "final": "internet"
  }
}
```

将配置权限限制为管理员和实际服务账户可读，先检查，再启动。服务如果已在运行，`enable --now` 不会重新加载配置。在确认可以切换后用 `sudo systemctl restart sing-box` 应用新配置。

```bash
sudo sing-box check -C /etc/sing-box
sudo systemctl enable --now sing-box
systemctl is-active sing-box
sudo ss -lntup | grep ':34567'
```

**这一关的通过条件**　配置检查退出码为 0，服务是 `active`，目标端口同时有 TCP 和 UDP 监听。监听正常后，仍要从客户端验证公网可达性。

<a name="rules"></a>

## 04　一个选择框，控制两种分流

**关键在最后一条规则。** 国内域名和国内 IP 规则才交给「上网模式」。国外与未识别请求固定走代理。把最后一条也交给选择组，用户一选国内直连，未识别的国外请求就可能跟着直连。

### 4.1　先跑这个自包含的小配置

保存为 `client.yaml`，替换地址、端口和密钥。它不需要先下载外部规则库，适合首次连通和排错。**小清单只覆盖列出的目标**，完成对照后按下一节扩充。

```yaml
mode: rule
mixed-port: 7890
allow-lan: false
bind-address: 127.0.0.1
ipv6: false
log-level: warning
profile:
  store-selected: true

proxies:
  - name: 全部公网走代理
    type: ss
    server: 192.0.2.10
    port: 34567
    cipher: 2022-blake3-aes-256-gcm
    password: "__SS2022_KEY__"
    udp: true
  - name: 国内直连·国外代理
    type: direct
    udp: true

proxy-groups:
  - name: 上网模式
    type: select
    proxies: [全部公网走代理, 国内直连·国外代理]

dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter-mode: whitelist
  fake-ip-filter:
    - "rule-set:cn-domains"
  use-system-hosts: false
  default-nameserver:
    - "https://1.1.1.1/dns-query#全部公网走代理"
  nameserver:
    - "https://1.1.1.1/dns-query#全部公网走代理"
  direct-nameserver:
    - "https://223.5.5.5/dns-query#上网模式"
  direct-nameserver-follow-policy: true
  fallback: []
  nameserver-policy:
    "+.lan": "rcode://name_error"
    "+.local": "rcode://name_error"
    "+.home.arpa": "rcode://name_error"

rule-providers:
  cn-domains:
    type: inline
    behavior: domain
    payload:
      - +.cn
      - +.baidu.com
      - +.bdstatic.com
      - +.taobao.com
      - +.alicdn.com
      - +.jd.com
      - +.360buyimg.com
      - +.qq.com
      - +.bilibili.com
  cn-ipv4:
    type: inline
    behavior: ipcidr
    payload: [223.5.5.5/32, 223.6.6.6/32]

rules:
  - DST-PORT,53,REJECT
  - DST-PORT,853,REJECT
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - IP-CIDR6,::1/128,DIRECT,no-resolve
  - IP-CIDR6,fc00::/7,DIRECT,no-resolve
  - IP-CIDR6,fe80::/10,DIRECT,no-resolve
  - IP-CIDR6,::/0,REJECT,no-resolve
  - DOMAIN-SUFFIX,github.com,全部公网走代理
  - DOMAIN-SUFFIX,githubusercontent.com,全部公网走代理
  - DOMAIN,api4.ipify.org,全部公网走代理
  - RULE-SET,cn-domains,上网模式
  - RULE-SET,cn-ipv4,上网模式
  - MATCH,全部公网走代理
```

有 Mihomo 命令行时，在独立的测试目录运行 `mihomo -t -f client.yaml`。通过后再在客户端导入。用到自定义私网、公司网络或者其他 VPN 时，先把直连网段收窄到实际需要的范围。

### 4.2　扩展国内网站覆盖面

如果内核支持 [MRS 规则集](https://wiki.metacubex.one/config/rule-providers/)，可以将上一段 YAML **从 `rule-providers:` 开始到 `rules:` 之前**的内容整体替换为下面这一段。保留原来的 `rules:` 及后续所有行。不要在同一个文件里写两次 `rule-providers:`。

```yaml
rule-providers:
  cn-domains:
    type: http
    behavior: domain
    format: mrs
    path: ./rules/cn-domains.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geosite/cn.mrs
    proxy: 全部公网走代理
    interval: 86400
  cn-ipv4:
    type: http
    behavior: ipcidr
    format: mrs
    path: ./rules/cn-ipv4.mrs
    url: https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/meta/geo/geoip/cn.mrs
    proxy: 全部公网走代理
    interval: 86400
```

这两份列表来自 [MetaCubeX 规则项目](https://github.com/MetaCubeX/meta-rules-dat)，分别匹配域名和 IP。采用远程更新意味着接受上游后续变动。初次使用确认两项加载成功、条目非空，再抽查常用网站。需要固定版本时，将 URL 中分支名 `meta` 换成核准的提交 ID 并保留上一份缓存。

- **手机第一次更新失败**　先用小配置恢复。让 Agent 核对安卓内核的 MRS 支持、规则下载链和缓存权限。若必须离线导入，让它把核验过的域名、IPv4 清单分别写进两个 `inline` 的 `payload`。
- **只有某个国内站漏掉了**　在连接页找到实际请求域名。要让 `img.shop.example` 跟随选择，在两条 `RULE-SET` 前加 `- DOMAIN,img.shop.example,上网模式`。确认主域及子域都应按国内处理后，才用 `DOMAIN-SUFFIX`。
- **只有 IP 没有域名**　IP 清单可以补一部分。`no-resolve` 会跳过专为这条规则发起的解析，因此不能指望 IP 清单补齐所有漏收域名。详见 [Mihomo 规则顺序](https://wiki.metacubex.one/config/rules/)。

### 4.3　DNS 和 IPv6，最容易误判的两项

默认域名查询经代理使用 DoH，国内直连拨号单独指定国内 DoH。`whitelist` 让国内域名集合使用 Fake IP，内核可以把临时地址和原始域名关联起来，再按域名选路。**国内直连时使用预先允许的国内解析器属于预期行为。**

示例假设通过 IP 访问内部服务，对三个私有后缀在内核返回名称不存在。依赖内网主机名时，在 `nameserver-policy` 中为自己的后缀指定可信内网 DNS，并配套验证解析和访问路径。[DNS 配置说明](https://wiki.metacubex.one/config/dns/)

> [!WARNING]
> YAML 只约束进入内核的流量。53、853 拒绝规则用于拦截进入路由层的普通 DNS 和常见加密 DNS 端口。若开启 TUN，要先确认客户端的 DNS 接管已生效。浏览器自带 DoH、应用排除项和物理网卡 IPv6 仍要单测。配置本身不会安装系统级断网保护。

<a name="clients"></a>

## 05　电脑和手机先导入本地文件

| 设备 | 导入并启动 | 选择模式 |
| --- | --- | --- |
| Windows · [Clash Verge Rev](https://www.clashverge.dev/guide/profile.html) | 订阅 → 本地导入 `client.yaml` → 选中配置 → 启用系统代理 | 代理模式选「规则」，在「上网模式」里选择需要的选项 |
| Android · [Clash Meta for Android](https://github.com/MetaCubeX/ClashMetaForAndroid) | 配置 → 新建或导入文件 → 选中 → 启动并允许 VPN | 确认规则模式，再到代理组选择。检查应用排除列表 |

**三个开关分别管什么？**

1. **系统代理、TUN 或 VPN** 决定哪些请求进入客户端。Windows 只开系统代理时，一些应用会直接连接。需要更广覆盖时启用 [TUN](https://wiki.metacubex.one/config/inbound/tun/)，先保留现场恢复方式，再看路由和 DNS。
2. **规则模式** 决定是否执行这套规则。客户端的「全局」会改变选路逻辑。
3. **上网模式** 决定国内目标走哪条路。两台设备可以不同，更新和重启后各自核对一次。

**现在就能验证**　先选「全部公网走代理」，打开 [IPv4 出口回显](https://api4.ipify.org/)，结果应与 VPS 回显一致。再切到「国内直连·国外代理」，用新连接访问国内网站，在连接详情看最终出站。

两项都通过，再继续配置订阅。只需要一台设备、接受手动更新时，可以直接跳到[验收](#test)。

<a name="sub"></a>

## 06　让多台设备共用一条私有 HTTPS 订阅

**一次发布，多端更新。** 以后修改规则，只需校验并替换服务器上的一份 `config.yaml`。每台设备更新后仍应独立选择模式。

### 6.1　域名和证书

1. 用自己能控制 DNS 的域名或子域名。添加 A 记录指向 VPS 公网 IPv4。仅用 IPv4 时不发布指向失效入口的 AAAA。
2. 确认终端在**尚未装订阅**时也能解析域名，并能连接 HTTPS 下载端口。代理本身不能成为首次下载的唯一前提。
3. 用 [DNS-01](https://letsencrypt.org/docs/challenge-types/) 验证域名。证书机构查询 TXT 记录。`8443` 只承担文件下载，改下载端口不会改变 HTTP-01 的验证端口要求。

<details>
<summary><strong>展开操作示例 · DNS 托管在 Cloudflare，使用 Certbot 自动验证</strong></summary>

适用于使用 Ubuntu 软件包安装 Certbot 的新机。若已有其他安装方式，沿用原安装渠道。此处的记录设为 [DNS only](https://developers.cloudflare.com/dns/proxy-status/)。只授予目标区域所需的 DNS 编辑权限。

```bash
sudo apt-get install -y certbot python3-certbot-dns-cloudflare
sudo install -d -m 0700 /etc/letsencrypt/private
sudoedit /etc/letsencrypt/private/dns.ini
```

在编辑器中填入这一行后保存，令牌通过本地安全入口提供。

```ini
dns_cloudflare_api_token = __DNS_API_TOKEN__
```

```bash
sudo chmod 600 /etc/letsencrypt/private/dns.ini
sudo certbot certonly --dns-cloudflare \
  --dns-cloudflare-credentials /etc/letsencrypt/private/dns.ini \
  --cert-name private-sub -d sub.example.com
sudo certbot certificates
```

按提示完成首次注册，核对域名和证书保存位置。换 DNS 服务商时要用对应插件。[Cloudflare 插件文档](https://certbot-dns-cloudflare.readthedocs.io/en/stable/)

</details>

### 6.2　Caddy 只提供一份文件

按 [Caddy 官方文档](https://caddyserver.com/docs/install)安装。以下假设为独立订阅服务，账户为 `caddy`。已有网站共用 Caddy 时，不要覆盖原配置或套用全局选项。

| 私有文件 | 存放位置 |
| --- | --- |
| 验证通过的 `client.yaml` | `/srv/private-sub/config.yaml` |
| 证书链和私钥的部署副本 | `/etc/private-sub/tls/fullchain.pem`、`/etc/private-sub/tls/privkey.pem` |
| 下面这份服务配置 | `/etc/caddy/Caddyfile` |

目录只允许必要账户遍历，文件可用 `root:caddy` 和 `0640`。下载目录中只放一份 YAML，证书私钥、SSH 密钥和 DNS 令牌放在目录外。

用 SSH 把核验过的 `client.yaml` 和替换好域名、随机令牌的 `Caddyfile` 送到服务器的私有目录。新机备份默认配置后，从这个目录执行以下命令。

```bash
sudo install -d -o root -g caddy -m 0750 /srv/private-sub
sudo install -o root -g caddy -m 0640 client.yaml /srv/private-sub/config.yaml
sudo install -o root -g caddy -m 0640 Caddyfile /etc/caddy/Caddyfile
```

**Caddyfile 内容**

```caddyfile
{
    admin off
    persist_config off
    auto_https off
    servers {
        protocols h1 h2
    }
    log default {
        output discard
    }
}

https://sub.example.com:8443 {
    bind 0.0.0.0
    tls /etc/private-sub/tls/fullchain.pem /etc/private-sub/tls/privkey.pem
    header {
        -Server
        Cache-Control "private, no-store, max-age=0"
        Referrer-Policy "no-referrer"
        X-Content-Type-Options "nosniff"
        X-Robots-Tag "noindex, nofollow"
    }
    @download {
        path /v1/__RANDOM_TOKEN__/config.yaml
        method GET HEAD
    }
    handle @download {
        root * /srv/private-sub
        rewrite * /config.yaml
        header Content-Type "text/yaml; charset=utf-8"
        header Profile-Update-Interval "12"
        encode gzip
        file_server
    }
    handle {
        respond 404
    }
}
```

此模板限制到指定路径的 GET 和 HEAD，并按客户端请求进行 [gzip 压缩](https://caddyserver.com/docs/caddyfile/directives/encode)。为避免记录带令牌的路径，模板关闭默认运行日志。排错时优先查看服务状态和脱敏的请求计数。

### 6.3　让续期后的证书真正生效

若采用上面的 Certbot 方案，证书名为 `private-sub`。将下面的脚本保存为 `/etc/letsencrypt/renewal-hooks/deploy/50-private-sub`，属主为 root，权限 `0700`，并把 `sub.example.com` 换成自己的域名。首次启动时也执行一次。其他签发工具可使用同样的部署逻辑。

```sh
#!/bin/sh
set -eu
src=/etc/letsencrypt/live/private-sub
[ "${RENEWED_LINEAGE:-$src}" = "$src" ] || exit 0
host=sub.example.com
cur=/etc/private-sub/tls
new=$cur.new
old=$cur.old

# 上次若在切换途中断电，先把旧的一对放回去
if [ ! -d "$cur" ] && [ -d "$old" ]; then mv "$old" "$cur"; fi

# 1. 新的一对先放到旁边，检查全过才往下走，此时在用的文件没动过
rm -rf "$new"
install -d -o root -g caddy -m 0750 "$new"
for file in fullchain.pem privkey.pem
do
  install -o root -g caddy -m 0640 "$src/$file" "$new/$file"
done
openssl x509 -in "$new/fullchain.pem" -noout -checkend 86400
openssl x509 -in "$new/fullchain.pem" -noout -checkhost "$host" | grep -q 'does match'
cert_key=$(openssl x509 -in "$new/fullchain.pem" -noout -pubkey)
file_key=$(openssl pkey -in "$new/privkey.pem" -pubout)
[ "$cert_key" = "$file_key" ]

# 2. 两个文件一起换。后面任何一步失败，都换回旧的一对并重启
ok=0
finish() {
  [ "$ok" = 0 ] || return 0
  echo '换证失败' >&2
  if [ -d "$old" ]; then
    rm -rf "$cur"
    mv "$old" "$cur"
    systemctl restart caddy && echo '已恢复旧证书' >&2
  fi
}
rm -rf "$old"
trap finish EXIT
trap 'exit 1' HUP INT TERM
if [ -d "$cur" ]; then mv "$cur" "$old"; fi
mv "$new" "$cur"
runuser -u caddy -- caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
systemctl restart caddy
systemctl is-active --quiet caddy
ok=1
```

第一次执行前确认域名、令牌和私有文件已就绪。脚本先检查新证书的有效期、域名和私钥是否配对，再把两个文件一起换上。配置检查或重启失败时，自动换回上一对，旧的一对留在 `/etc/private-sub/tls.old`。看到「换证失败」要去查原因，旧证书到期前必须修好。模板关闭管理接口，换证仅重启独立订阅服务。

```bash
sudo /etc/letsencrypt/renewal-hooks/deploy/50-private-sub
sudo systemctl enable caddy
systemctl is-active caddy
sudo certbot renew --cert-name private-sub --dry-run
systemctl list-timers --all | grep certbot
```

[续期演练](https://eff-certbot.readthedocs.io/en/stable/using.html)验证申请流程。实际换证后还要从外部网络复查在线证书的序列号和到期日。

### 6.4　先验证下载，再导入订阅

```text
https://sub.example.com:8443/v1/__RANDOM_TOKEN__/config.yaml
```

在 VPS 上执行 `sudo sha256sum /srv/private-sub/config.yaml`，记下本地摘要。换到另一台能使用 Bash 和 curl 的设备，在订阅服务所在网络之外运行以下测试。命令只显示摘要和错误路径的 HTTP 状态。

```bash
(
  set -eo pipefail
  read -rsp '粘贴自己的完整 HTTPS 订阅链接，然后按回车 ' sub_url
  echo
  [[ "$sub_url" =~ ^https://[a-zA-Z0-9.-]+:[0-9]+/v1/[a-f0-9]{64}/config\.yaml$ ]] || exit 1
  printf 'url = "%s"\n' "$sub_url" |
    curl -q --config - --fail --silent --show-error --compressed --max-time 30 |
    sha256sum
  curl -q -sS -o /dev/null -w '错误路径 HTTP %{http_code}\n' \
    "${sub_url%/v1/*}/v1/wrong/config.yaml"
)
```

**通过标准**　命令无报错，两个 SHA-256 完全相同，错误路径为 404。输入校验按本篇的端口、路径和 64 位十六进制令牌编写，自定义格式需同步修改。

在客户端新增 **URL 订阅**，粘贴替换后的链接，更新、选中、启动。保留能用的本地文件直到两端都验证通过。确认导入的是完整配置，能看到「上网模式」选择框。

> [!CAUTION]
> 拿到链接的人可以下载节点密钥。别把链接交给在线转换器，也别将二维码发到公开仓库。要撤销已经下载的配置，必须处理节点密钥。共享一个密钥时，所有设备都要更新。若需要单独撤销某台设备，就分别发放凭据和订阅。

<a name="test"></a>

## 07　怎么证明两种模式真的不同

**两次查国外 IP，很可能得到完全相同的答案。** 因为两种模式都把国外请求送到 VPS。最有用的对照是同一台设备、同一个国内网站、两次全新连接。

### 第一轮　看连接详情

关闭测试网页的旧连接，切换模式后重新请求。不要为了清连接而中断远控。依次查看客户端中的目标域名、命中规则和最终出站。

| 测试对象 | 国内直连·国外代理 | 全部公网走代理 |
| --- | --- | --- |
| `www.taobao.com` 及其图片域名 | 命中国内集合，直连 | 命中国内集合，代理 |
| `api4.ipify.org` | VPS 的公网 IPv4 | VPS 的公网 IPv4 |
| 未命中其他规则的公开站点 | `MATCH`，代理 | `MATCH`，代理 |
| 自己获准访问的局域网 IP | 本地访问 | 本地访问 |

在国内直连模式下，国内目标能看到当前网络的公网 IP。若希望所有网站都看到代理出口，选「全部公网走代理」，然后做第二轮测试。

### 第二轮　查还有谁绕过客户端

| 检查 | 如何做 | 通过条件 |
| --- | --- | --- |
| DNS | [DNS Leak Test](https://www.dnsleaktest.com/) 初筛，再看内核和物理接口的解析连接 | 仅使用本模式允许的解析路径。解析器的 IP 不必和 VPS 一样 |
| IPv6 | 在确有 IPv6 连通能力的网络，对比开启前后新建连接及物理网卡出站 | 目标为仅 IPv4 出口时，未观察到未经批准的本地公网 IPv6 直连。只有超时就记未验 |
| WebRTC | 在实际浏览器打开 [WebRTC 检测页](https://ippure.com/Browser-WebRTC-Leak-Detect.html) | 全部代理时没有额外的本地公网地址。内网 IP、mDNS 名称及公网候选分开看 |
| 独立应用 | 浏览器、未指定代理的程序、虚拟机、容器分别查出口 | 需要接管的每个环境都单独符合预期 |
| UDP | 用受控 UDP 回显或 STUN 测试，记录对端看到的来源 | 代理目标的来源符合预期，不能只凭网页连通判定 |
| 内网和远控 | 在同一局域网新连一次，再换手机蜂窝网重连 | 需要保留的路径能重新建立，旧会话不能代替重连 |
| 故障时断网 | 在隔离环境分别停节点、退出客户端，重新测 TCP、UDP 和 DNS | 若要求故障时不直连，三类请求都应失败且物理接口无新增直连 |

浏览器检测只代表那个浏览器和那次连接。[WebRTC 地址处理](https://www.rfc-editor.org/rfc/rfc8828.html)和[系统 IPv6](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/configure-ipv6-in-windows)应分开核实。需要系统级断网保护时，必须单独设计可恢复的出站限制，不能只凭一份 YAML 宣称已经实现。

### 第三轮　测用户真正关心的速度

在 Windows PowerShell 运行，端口换成客户端的实际混合端口。每种模式各跑一遍。这里只测显式经过客户端的请求。

```powershell
$proxy = 'http://127.0.0.1:7890'
foreach ($site in @('https://www.taobao.com/', 'https://github.com/')) {
    foreach ($n in 1..3) {
        curl.exe --proxy $proxy --noproxy "localhost" --http1.1 --max-time 15 -sS -o NUL -w "site=$site run=$n code=%{http_code} first=%{time_starttransfer} total=%{time_total}\n" $site
    }
}
```

- `code` 是 HTTP 状态码。先看是否收到可比的正常响应，超时、错误页和重定向分开记。
- `first` 是到首字节的秒数，乘 1,000 得毫秒。`total` 是本次 HTTP 请求总耗时，不含浏览器随后加载的图片和脚本。[curl 计时参数](https://curl.se/docs/manpage.html)
- 三次成功值排序取中间值。有失败就单列失败次数并补测。再在晚高峰复测。节点列表里的延迟、首字节和整页加载不能混在一起比较。

### 最后打勾

- [ ] 实配地址符合约定，定位、网络类型和信誉都有日期和依据。
- [ ] 正确密钥能用，错误密钥无法转发。TCP、UDP 分别通过。
- [ ] 两端同时使用，手机切换模式不影响电脑。重开客户端后各自选择仍正确。
- [ ] DNS、IPv6、WebRTC 和必用应用按预期工作，未验证的范围已列出。
- [ ] 若启用订阅，证书受信任。正确 GET、HEAD 为 200，假令牌、根路径、POST 为 404。解压后文件与发布原件摘要一致。
- [ ] 已找到上一版文件和恢复入口。生产重启、自然换证、异常断网按实际验证情况单列。

<a name="fix"></a>

## 08　四种常见故障，直接这样问 Agent

| 现象 | 可以直接复制的问题 |
| --- | --- |
| SSH 正常，订阅连不上 | 请从获准的外部网络访问订阅端口，同时核对监听、入站计数、TLS 和 HTTP 状态。指出第一个失败步骤。若 80 和 443 无法使用，核对 DNS-01 与备用 HTTPS 端口是否可行。 |
| 国内站点还是慢 | 请分别检查主站与图片域名，给出命中规则、最后出站、DNS 和 CDN 地址。两种模式各发三次新请求，区分代理绕路、远端解析和复用旧连接。 |
| 网页 IP 对了，检测仍出现本地公网地址 | 请把普通 HTTPS、IPv6 和 WebRTC 的地址类型分开。检查哪些应用没有被 TUN 或 VPN 接管，先给出可撤销的最小修复，再用同一浏览器复测。 |
| 手机更新失败或报 `invalid mode` | 请核对下载状态、解压后摘要和手机内核版本。若旧内核不支持 `fake-ip-filter-mode: rule`，改用 `whitelist` 配合 `rule-set:cn-domains`，保持顶层 `mode: rule`。用同版内核重新解析并在手机更新。 |

遇到其他故障，在问题后追加这一句。

> 先只读定位，一次只改一个变量。告诉我哪一步失败、有什么证据、怎样回退。修复后用原失败请求和一个本来正常的请求分别验证，未测到的地方写未验。

## 09　以后只需记住这几件事

| 发生什么 | 应该做什么 |
| --- | --- |
| 加网站、改规则 | 私有副本改好 → 两端内核检查 → 同目录原子替换 `config.yaml` → 更新一台试用 → 其他设备跟进 |
| 更新失败但旧配置还通 | 保留旧配置。先排下载和解析，再决定是否改动节点 |
| 换 VPS 或 IP | 先验新地址，再改客户端节点地址和订阅域名记录。验证两个入口后再退旧机 |
| 订阅泄露、设备丢失 | 撤销旧路径，必要时轮换节点密钥。验证旧链接取不到文件、旧密钥也不能使用 |
| 定期维护 | 分别检查主机续费、流量、系统更新、域名保留期限、证书续期和线上证书有效期 |

**留一张私有恢复卡**　记录控制台入口、SSH 别名、上一个可用配置的位置、当前模式、证书到期日和回退步骤。凭据存放在受控工具中。能独立恢复，才算真正掌握了这套网络。
