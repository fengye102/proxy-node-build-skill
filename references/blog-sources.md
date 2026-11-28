# 来源文章清单（博客「误差之外」自建节点分类，全部 PRIVATE）

| 博客文章 | slug | 作者/来源 | 日期 | 核心内容 |
|---|---|---|---|---|
| 自建代理节点教程——零基础从头搭建 VLESS+Reality | `zi-jian-vless-reality-jie-dian-jiao-cheng` | linux.do 社区 | 2026-09-27 | 买机→测 IP→SSH→3x-ui→Reality 全流程 + 3 条关键踩坑（x-ui 内置 xray、TCP 只封、换 SNI 解决握手） |
| 零帧起手！小白如何从 0 开始开一家机场 | `ling-zhen-qi-shou-kai-yi-jia-ji-chang` | IDC Flare @002 | 2025-10-18 | Xboard docker + CF 端口回源 + V2bX 对接，最小可用机场 |
| 从 0 到 1 的 Vless+Reality 代理搭建 | `vless-reality-cong-0-dao-1` | linux.do heylong | 2026-10-24 | 协议对比、ASN 线路、233boy sing-box、SSH 加固细节 |
| 手把手教你搭建机场（Xboard+V2bX+Docker+Caddy+CF） | `xboard-v2bx-airport-setup` | linux.do @worenbudaoni | 2026-05-21 | v2ray-agent 一键自用节点 + 完整机场两套流程 |
| 写给小白的自建科学上网教程：从技术原理到实践操作 | `science-online-primer` | linux.do stalk | 2026-11-14 | 原理、线路、IP 质量、融合怪/测速脚本、IEPL 中转发、节点质量判定 |
| XHTTP + CDN 上下行分离快速搭建脚本 | `xhttp-cdn-split-tutorial` | linux.do Yulinanami | 2026-03-31 | 单 443 五种模式、xpadding/ECH 版本要求 |
| 服务器入门教程：服务器篇 + 代理搭建简述 | `server-primer-and-proxy-collection` | linux.do @E4y | 2026-11-19 | 选机、系统选择、SSH 公钥、测速跑分、加固、代理文章索引 |
| sublinkPro：订阅节点自动测速与高级筛选工具 | `sublinkpro-subscription-speedtest-tool` | linux.do ZeroDeng | 2025-11-24 | 订阅管理/自动测速/落地 IP 检测，docker 部署 |
| VPS 搭节点全过程指南（SSH 加固、ufw、fail2ban、3x-ui） | `vps-proxy-node-full-guide` | linux.do Lancet(Oct0pu5) | 2026-11-27 | 加固命令全套 + 3x-ui + Caddy 挂面板域名的完整架构 |

正文 URL 形如 `https://blog.fylucky.com/archives/<slug>`（PRIVATE，匿名 404，需登录）。原帖链接与作者以各文转载说明为准，原帖多为 linux.do / IDC Flare，部分已被原作者设为私密。

## 提炼原则

- 只保留可执行步骤与踩坑，不复述原理长篇
- 命令以原文为准，未在原文出现的参数不补编
- 原帖有争议或未复现的（如 XHTTP 脚本），在对应 reference 里明确标注「未复现」
