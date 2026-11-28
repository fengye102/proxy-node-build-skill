---
name: proxy-node-build
description: Use when 从零搭自建代理节点或排障（VLESS+Reality/面板/机场）。
version: 1.0.0
author: Hermes Agent
license: MIT
category: devops
platforms: [linux]
metadata:
  hermes:
    tags: [proxy, vless, reality, xray, 3x-ui, xboard, v2bx, 自建节点, 机场]
    related_skills: [vps-ip-quality-route-audit, vps-proxy-healthcheck, proxy-subscription, cf-worker-node-relay]
---

# 自建代理节点搭建 SOP

来源：由博客「误差之外」`自建节点` 分类 9 篇转载教程提炼（Lancet、heylong、E4y、stalk 等作者），清单见 `references/blog-sources.md`。该分类文章全部 PRIVATE，本 skill 仅供内部参考，不要把配置细节公开到博客 PUBLIC 文章。

**一句话结论**：个人自用 90% 的场景 = Ubuntu 小机 → 一键脚本或 3x-ui → VLESS+Reality 独占 443 → 扫码导入，十几分钟完事。只有做机场/拼车才需要 Xboard+V2bX 那一套；不要一上来手搓 Xray JSON。

## When to Use

- 用户要「搭个节点 / 自建梯子 / 换台机重搭」，或问某台机能不能当节点
- 已有节点连不上、被墙、速度慢，要按症状定位
- 要搭机场 / 拼车面板（Xboard+V2bX）或给节点套 CDN
- 整理复盘节点搭建教程（博客转载、论坛帖提炼）

不适用：只提取订阅链接 → `proxy-subscription`；只测新机 IP 质量 → `vps-ip-quality-route-audit`；日常巡检已有节点 → `vps-proxy-healthcheck`。

## 0. 先决策

| 需求 | 选择 |
|---|---|
| 只是备用、便宜翻墙 | 直接买机场（自建一年 30–50$ 的机不如 20 块/月的二线机场） |
| 注册账号 / GPT / Claude 不降智 | 轻度自建或家宽拼车（2$/月伪家宽方案） |
| 私家机场：独享线路与 IP、给朋友用 | 一键脚本自建（本文主线） |
| 拼车回血、要流量和用户控制 | Xboard 面板，见 `references/airport-xboard-v2bx.md` |

红线：自建自用是一回事；**在国内向他人提供、售卖代理服务属非法经营**（已有多起判例）。机场教程只作技术了解，不要做成生意。

## 1. 选机与线路

线路优先级（按运营商，跨运营商易被 QoS）：

- 电信：CN2GIA≈CN2CTG > CN2GT > 163（AS4134）
- 联通：9929 > 4837（169）
- 移动：CMIN2 > CMI（AS58453）
- IEPL/IPLC 专线不过墙，速度和延迟最好，但贵一档；中转玩法=专线转发+落地机

选机要点：地区 US / HK / SG 足够，JP/TW 贵且线路复杂；RackNerd/CC 这类量大管饱但线路 IP 都一般，不适合新手第一次搭节点；搬瓦工 CN2GIA 选 LA DC6/DC9，支持支付宝。

**买完先测，不行立刻退（注意测速脚本耗流量）**：

```bash
ping 服务器IP                      # 或 ping.pe；100% 丢包=IP 被封，换 IP

# 融合怪（选 1，约 6-7 分钟；流量超总配额 10% 部分商家不给退）
curl -L https://gitlab.com/spiritysdx/za/-/raw/main/ecs.sh -o ecs.sh && chmod +x ecs.sh && bash ecs.sh

# 网络质量
bash <(curl -Ls Net.Check.Place) -4

# IP 质量
bash <(curl -Ls IP.Check.Place)
```

判据：家宽=双 ISP+原生 IP+风控<30；IDC 日常用<50；显示「代理 IP」或风控>90 直接别用。ping0/ipdata/scamalytics 只当纸面参考，真正决定体验的是实际网站风控。

**ping 通 ≠ TCP 通**：GFW 可以只封某 IP 的 TCP 而放行 ICMP。服务器上 `tcpdump -i eth0 port 443 -c 20`，客户端发起连接而服务器一个包都没收到 → 换 IP，别去改配置。

## 2. 基础加固（所有方案通用，先做）

```bash
apt update && apt upgrade -y && apt autoremove -y && apt autoclean
apt install -y ufw fail2ban

# 铁律：先放行 22 再 enable，否则把自己锁在外面
ufw allow 22/tcp
ufw default deny incoming
ufw default allow outgoing
ufw enable && ufw status verbose

# BBR
echo "net.core.default_qdisc=fq" | tee -a /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" | tee -a /etc/sysctl.conf
sysctl -p

# 普通用户，别 root 裸奔
adduser ops && usermod -aG sudo ops
```

`/etc/ssh/sshd_config.d/10-hardening.conf`（文件名数字必须小于厂商自带的 `50-cloud-init.conf`）：

```
PermitRootLogin no
PasswordAuthentication yes
MaxAuthTries 3
LoginGraceTime 20
```

```bash
sshd -t && systemctl reload ssh     # 别关当前连接，新窗口 ssh ops@IP 验证 sudo whoami
# 确认普通用户可用后再把 PasswordAuthentication 改 no（密钥登录）

# fail2ban：/etc/fail2ban/jail.local
# [DEFAULT]
# bantime  = 1y
# findtime = 10m
# maxretry = 10
# [sshd]
# enabled = true
systemctl enable --now fail2ban && fail2ban-client status sshd
```

## 3. 搭节点：三条路

### A. 一键脚本（最省事）

233boy sing-box：

```bash
bash <(wget -qO- -o- https://github.com/233boy/sing-box/raw/main/install.sh)
sb        # 菜单：18 = VLESS+Reality，3 = Hysteria2；端口填 10000-60000
```

坑：随机 SNI 可能落到 Cloudflare 域名 → 手动改掉，否则容易被偷流量；要自己的域名就改 SNI。

mack-a v2ray-agent：

```bash
wget -P /root -N --no-check-certificate "https://raw.githubusercontent.com/mack-a/v2ray-agent/master/install.sh" && chmod 700 /root/install.sh && /root/install.sh
vasma     # 2 任意组合安装 → 1 Xray-core → 7 VLESS+Reality+uTLS+Vision
```

要套 CDN 选「1 VLESS+TLS+WS」：需域名 + Cloudflare API Token（编辑区域 DNS 模板），端口只能 443/2053/2083/2087/2096/8443，签发证书时先关橙云；该模式 nginx 会占 443，与现有 443 服务冲突就别硬上。

### B. 3x-ui 面板（可视化，适合多用户/长期）

```bash
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
x-ui settings      # 看 Access URL，默认端口 3814
ufw allow 3814/tcp
# 忘记面板密码
x-ui setting -username 新用户名 -password 新密码 && x-ui restart
```

入站配置：协议 VLESS / 传输 RAW(TCP) / 安全 Reality；dest 与 SNI 填一个可直连的 TLS1.3 站点（自己的站最好）；点「获取证书」生成 pbk 和 shortId；创建客户端时 **Flow 必须设为 xtls-rprx-vision**；`ufw allow 443/tcp`；二维码扫进 v2rayN。

可选挂域名（面板更安全）：CF 橙云 + Origin Rule 把端口改写到 8443 → VPS:8443 Caddy 做 TLS → 反代 127.0.0.1:3814，最后 `ufw deny 3814/tcp`。Reality 继续独占 443 全程不动。

### C. 进阶玩法

- 机场（Xboard+V2bX+Caddy）→ `references/airport-xboard-v2bx.md`
- XHTTP+CDN 上下行分离（单 443 跑五种模式）→ `references/xhttp-cdn-split.md`

## 4. VLESS+Reality 参数速查

| 参数 | 取值 | 说明 |
|---|---|---|
| 端口 | 443 | Reality 独占；面板/伪装站用别的端口 |
| flow | xtls-rprx-vision | 服务端入站与客户端必须一致，否则连不上 |
| dest / SNI | TLS1.3+H2 的境外可直连站 | 别用 Cloudflare 域名（随机到 CF 必须改）；自家域名+真站点最佳；选 VPS 所在地的大学/大厂站伪装度更高 |
| pbk | x25519 公钥 | 服务端生成，客户端填 |
| shortId | 随机 8–16 位 hex | 可多值 |
| fp | chrome | uTLS 指纹 |
| UUID | 每个客户端独立 | 不要多人共用一个 |

## 5. 验证（宣称可用前必须跑）

```bash
ss -lntp | grep -E 'xray|sing-box'              # 443 是否在听
/usr/local/x-ui/bin/xray-linux-amd64 version     # x-ui 实际用的是这个二进制
curl -k -I --max-time 8 https://127.0.0.1/       # 未命中的连接应回落出真实站点响应头
tcpdump -i eth0 port 443 -c 20                   # 客户端连接时应有包到达
```

客户端侧：先看真连接延迟（比 ping 有意义），再 speedtest（下行 50Mbps 以上日常够用），晚高峰复测稳定性（波动 20ms 内可接受；hy2 晚高峰常断）。

## 6. 坑位表（按踩坑频率排）

1. ufw enable 前没放行 22 → 直接锁死，只能厂商 VNC 救（搬瓦工 KiwiVM 之类务必提前记好）。
2. x-ui 有内置 xray：`/usr/local/x-ui/bin/xray-linux-amd64` 才是它在用的；系统 `/usr/local/bin/xray` 不被调用。换版本要 `x-ui stop && cp 新内核 /usr/local/x-ui/bin/xray-linux-amd64 && x-ui start`。
3. Reality 握手失败先换 dest/SNI（如 www.apple.com），不要急降版本——有案例仅靠换伪装目标解决。
4. 伪装域名撞车（一堆人用同一个 CF 站）→ 流量被偷、域名被墙。
5. v2ray-agent 的 TLS+WS 模式与 nginx 抢 443。
6. CF 签证书前忘关橙云 → 域名验证失败。
7. 机场节点状态黄/绿不对：`journalctl -u V2bX -f`，要看到 `Nodes started`；通讯密钥/NodeID 填错最常见。
8. Xboard 生产别用 sqlite，换 mysql+redis（面板机至少 2G 内存）。
9. hy2 走 UDP，晚高峰被运营商 QoS，别当主节点。
10. 订阅转换时同名节点会报错，先改结尾名字再转。
11. 测速脚本耗流量，退款窗口内注意别跑满。
12. 新买的 IP 可能出厂即被墙：先 ping + tcpdump 再装环境。

## 7. 客户端与订阅

- 桌面 v2rayN / Clash Verge Rev；macOS/iOS Stash、小火箭；订阅转换把 `vless://` 链接转成 clash 配置。
- XHTTP 版本要求：Mihomo ≥1.19.23（1.19.24 起支持 xpadding）、Xray ≥26.2.6（ECH）。
- 多节点统一管理/自动测速：sublinkPro（docker 一条命令，ZeroDeng01/sublinkPro）。

## 交叉 skill

- 新机 IP 质量/回国线路实测 → `vps-ip-quality-route-audit`
- 已有节点/V2bX 巡检 → `vps-proxy-healthcheck`
- 订阅提取与解析坑 → `proxy-subscription`
- CF 前置/中转加速 → `cf-worker-node-relay`、`cloudflare-fronted-reverse-proxy`
