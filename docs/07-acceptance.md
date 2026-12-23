[首页](../README.md) / 07

# 怎样才算搭好了

**[复制验收表](../checklist/acceptance.md)** · [把测试交给 Agent](../prompts/accept.md)

每份结果至少带上时间、网络、设备、软件版本、配置版本和所选模式。服务商的测试地址、VPS 本机、电脑、手机分别记录。自己的实测与智能体在模拟环境的结果分开。

## A. 买到的地址符合承诺吗？

| 查什么 | 怎么查 | 判定 |
| --- | --- | --- |
| 实际出口 | VPS 本机、客户端经代理分别访问 [IPv4 回显](https://api4.ipify.org/) | 与预期公网 IPv4 一致。不同先查 NAT 或串联代理 |
| 网络归属 | [ARIN 注册资料](https://www.arin.net/resources/registry/whois/)与 [RIPEstat](https://stat.ripe.net/) 路由来源 | 记录持有方和宣告网络。与商家承诺有差异就问清楚 |
| 地区、类型 | 用两个不同数据来源看国家、ISP、托管或代理标签 | 以购买时约定字段为准。冲突写待核，缺数据不填“住宅已证实” |
| 历史信誉 | [Spamhaus](https://check.spamhaus.org/)、[AbuseIPDB](https://www.abuseipdb.com/) 看列表含义、最近时间与原因 | 存在与需求冲突的近期记录，在售后窗口内申请调查或更换 |

测试网站会知道发起请求的地址。只向可信站点提交需要核对的公网地址，绝不粘贴含令牌的订阅、截图或密钥。

## B. 订阅、节点和客户端都正常吗？

1. 从设备实际使用的网络下载。主机名匹配、链受信任、有效期正确，不关闭验证。有效 GET 和 HEAD 均为 200，根路径、假令牌、POST 均为 404。
2. 比较 gzip 解压后与未压缩版本的 SHA-256，均须等于本次私有发布文件。响应是 HTML 或错误页就判失败。摘要只留在本地。
3. 用客户端对应内核解析下载件，真机点更新、选中、启动，再看当前配置与选择组。**收到 200、解析成功、实际启用是三条证据。**
4. 用新连接各测一次 HTTPS 和真正的 UDP 请求，例如使用受控 STUN 或 UDP 回显，核对对端看到的源地址。只开了 UDP 端口不算通过。另用错误密钥在隔离环境做一次拒绝对照。
5. 两台真机同时请求同一个代理回显站，再各自打开国内站。两台应能同时使用，切换手机选择时观察电脑的出站是否保持。

## C. 访问的是哪个出口？

在手机和电脑上分别做第五章的三项对照。判断以**命中规则、最终出站、对端看到的地址**为依据。国内直连模式下，国内网站能看到本地公网 IP 符合预期。国外站点看到本地出口则要调查。

Windows 可用以下命令检查**显式通过本机代理**的请求。示例端口 `7890` 先换成当前客户端的混合端口。测试全系统接管时再用不显式指定代理的新进程复测，同时核对系统设置及应用环境变量。

```powershell
curl.exe -4 --proxy http://127.0.0.1:7890 --noproxy "localhost" --max-time 12 https://api4.ipify.org
```

需要 TUN 的设备另测普通应用、非系统代理应用、WSL 和容器。宿主机通过不能替代容器测试。内网和手机异地远控分别新建连接验证，不能依赖切换前留存的会话。

## D. DNS、IPv6、WebRTC 如何验？

| 项目 | 具体操作 | 通过条件 |
| --- | --- | --- |
| DNS | 每种模式用未缓存域名测试，用 [DNS Leak Test](https://www.dnsleaktest.com/) 初筛，再核内核日志和物理接口的 DNS 连接 | 解析请求只走本模式允许的路径。解析器的地址不必等于 VPS 地址 |
| IPv6 | 用已知支持 IPv6 的目标做正常对照，再查系统路由、物理网卡新连接和浏览器 | 仅 IPv4 方案中不应看到本地公网 IPv6 对外直连。缺少可用 IPv6 对照或只有超时就记未验 |
| WebRTC | 用同一浏览器同一配置打开 [IPPure 检测页](https://ippure.com/Browser-WebRTC-Leak-Detect.html)，记录公网候选与常规 HTTP 出口 | 全部代理时，不应出现未经允许的本地公网地址。仅有私网地址或 mDNS 名称不能据此认定公网泄露 |
| 故障状态 | 在隔离环境停止节点、退出客户端，再建立全新 TCP、UDP 和 DNS 请求 | 若目标是故障时断网，三者均应失败且物理接口无新增直连。要验证启动前和退出后，需另测系统级限制 |

浏览器页面只覆盖该浏览器这一次测试。详见 [WebRTC 地址处理标准](https://www.rfc-editor.org/rfc/rfc8828.html)。Windows 的 [IPv6 设置](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/configure-ipv6-in-windows)与[防火墙规则](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules)需要独立核对。**本仓库 YAML 没有安装系统级断网保护。**

## E. 延迟高不高？先说量的是什么

节点按钮、网络往返、HTTPS 首字节、整页加载测的是不同过程。有人问我“200 毫秒正常吗”，我的做法是把同一网站、同一网络、相邻时段的几组实测放在一起。

下面的 [curl 计时](https://curl.se/docs/manpage.html)只做新请求，输出状态、首字节与总耗时，单位为秒。切换模式后原样再跑一次。

```powershell
$proxy = 'http://127.0.0.1:7890'
foreach ($site in @('https://www.taobao.com/', 'https://github.com/')) {
    foreach ($trial in 1..3) {
        curl.exe --proxy $proxy --noproxy "localhost" --http1.1 --max-time 15 -sS -o NUL -w "site=$site n=$trial http=%{http_code} first=%{time_starttransfer} total=%{time_total}\n" $site
    }
}
```

- **初验**　每组 3 次，单列失败数，成功样本取中位数。三次里有超时就补测，不能只挑最快值。
- **稳定性**　选白天与晚高峰，分别记录 20 次请求的失败次数、成功样本中位数和最慢一次。以业务能接受的响应时间为准。
- **链路质量**　对允许测试的同一目标记录 ICMP 或 UDP 往返与丢包，禁回显就记无法测。另用同一可控文件比吞吐。HTTP 失败率和网络丢包率分开。
- **我的放行条件**　预期路径全部命中，正常场景不出现未批准的公网出口，订阅和两台设备的必用功能都通过。稳定性目标单独写进表，不设一条对所有线路通用的毫秒线。

[← 上一章](06-troubleshooting.md) · [下一章 · 本次实测记录 →](08-case.md)
