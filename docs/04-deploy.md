[首页](../README.md) / 04

# 一段提示词，让智能体搭建节点

**[打开完整部署提示词 →](../prompts/deploy.md)**

把仓库下载到本地，打开上面的提示词，填写 SSH 别名、客户端版本、允许的端口、域名条件和必须保留的业务。交给能操作这台主机的智能体。纯聊天工具可以帮你审核命令，实际执行结果仍要从服务器和终端查回。

我要求 Agent 分两次交付。**第一份是一台设备可以导入的本地文件，第二份才是能更新的 HTTPS 订阅。** 如果第一份就连不上，先查数据端口和密钥。

## 第一关 · 能改，也能恢复

| 操作 | 我要求看到的证据 |
| --- | --- |
| 核对服务器身份 | 从已认证的供应商控制台核对 SSH 主机指纹，记录系统版本、时钟、占用端口和防火墙 |
| 保护管理入口 | 原会话保留，专用公钥通过第二个全新会话，独立控制台可用 |
| 备份和修改 | 只备份本次会改的内容，保留权限和恢复指令。涉及远控先布置限时回退 |
| 最小放行 | 保留原管理入口，按需加数据端口的 TCP 和 UDP，以及订阅的 TCP。分别核安全组和系统防火墙 |

改 SSH 配置后先做 `sshd -t` 检查，再重新加载并重连。只有已授权且新密钥与救援手段都可用时，才考虑关闭密码远程登录。不要把能做系统口令验证当作已经登录过供应商控制台。参考 Ubuntu [OpenSSH](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) 和[防火墙说明](https://documentation.ubuntu.com/server/how-to/security/firewalls/)。

## 第二关 · 先跑通一个节点

让 Agent 按系统架构选择 [sing-box 官方发行版](https://sing-box.sagernet.org/installation/package-manager/)，对照 [Shadowsocks 入站](https://sing-box.sagernet.org/configuration/inbound/shadowsocks/)生成私有配置。服务端和客户端的变量按下表对应。

| 要换的值 | 服务端 | 客户端 |
| --- | --- | --- |
| 公网地址 | 监听获准的网络接口 | 把 `192.0.2.10` 换成实配地址 |
| 数据端口 | `listen_port` | `port` 与之相同 |
| 算法 | `method` | `cipher` 与之相同 |
| 密钥 | `password` | 替换同一个 `__SS2022_KEY__` |

示例算法用 **32 个随机字节**做标准 Base64 编码。让 Agent 通过本地受限文件或凭据工具生成、注入，避免手打 32 个字符。服务端示例使用显式[域名解析与路由动作](https://sing-box.sagernet.org/configuration/route/rule_action/)，额外核对 VPS 自己的地址、管理网段和云服务元数据端点。

对私有副本做原生检查。下面假设当前目录已有替换后的文件，Windows 换成实际内核可执行文件名。

```sh
sing-box check -c sing-box.json
mihomo -t -f mihomo.yaml
```

检查通过后再启动服务器。让隔离客户端请求一个回显站，确认 IPv4，另测一次真实 UDP 往返，再用错误密钥对照。**客户端的延迟图标亮起，只完成了其中一小步。**

## 第三关 · 把本地文件做成私有订阅

1. 拿一个自己能改 DNS 记录的主机名。设置 A 记录指向实配服务器，IPv6 未提供服务时不要留下错误的 AAAA。支持 TXT 自动更新的子域名也可以用，案例用过 [myaddr.tools](https://www.myaddr.tools/)，使用前核对保留及更新条件。
2. 证书机构用 [DNS-01](https://letsencrypt.org/docs/challenge-types/) 验证指定 TXT 记录。由具备最小 DNS 权限的客户端完成写入、确认传播、验证和清理。只会改 A 记录的服务还不够。
3. 在本例里，80 和 443 的入站测试没成功，8443 可达。**8443 用来下载文件，证书验证走 DNS。** 不要把 HTTP-01 的地址改成 8443 来申请证书。
4. 为 URL 单独生成 32 个随机字节，做 URL 安全编码。替换 [Caddyfile](../examples/Caddyfile) 中的域名和令牌。仅把私有 YAML 放在 `/srv/private-sub/config.yaml`，证书链与私钥单独放在 `/etc/private-sub/tls/`。服务账户只读必要文件，DNS 凭据不得进下载目录。
5. 以实际运行账户验证 `caddy validate --config ./Caddyfile --adapter caddyfile`，再启动。用独立外部网络核验证书、文件内容和错误路径。模板关闭管理接口并使用外部证书，证书换新后需按[维护章节](09-maintenance.md)重新加载。

链接结构只用于识别字段。发布前替换所有占位值。

```text
https://sub.example.com:8443/v1/__RANDOM_TOKEN__/config.yaml
```

[Caddy 文件服务](https://caddyserver.com/docs/caddyfile/directives/file_server)仅交付指定文件，并按客户端能力启用 [gzip](https://caddyserver.com/docs/caddyfile/directives/encode)。模板关闭访问日志并丢弃默认运行日志。若排错需要日志，先确认请求路径和凭据可脱敏。

## 第四关 · 两台设备分别导入

- **Windows** 打开 [Clash Verge Rev 的订阅页](https://www.clashverge.dev/guide/profile.html)，先导入本地文件。确认后再添加私有链接，选中、切到「规则」，选「全部公网走代理」。需要接管不遵循系统代理的应用时再开 TUN，保留本地恢复方式。
- **Android** 在 [Clash Meta for Android](https://github.com/MetaCubeX/ClashMetaForAndroid) 添加 URL 配置，保存、更新、选中并启动 VPN。确认是「规则」模式，在「上网模式」选「国内直连·国外代理」。检查应用排除列表和其他 VPN。
- **两端** 分别更新一次并重新打开客户端，核对各自选择。若客户端导入时只保存节点，规则组与 DNS 不会一起生效，应导入完整配置。

[← 上一章](03-architecture.md) · [下一章 · 分流规则怎么写 →](05-rules.md)
