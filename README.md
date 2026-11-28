# proxy-node-build · 自建代理节点搭建 Skill

从零搭建自建代理节点（VPS → VLESS+Reality）的可执行 SOP，整理成一个 Agent Skill（Hermes / Claude Code 等支持 `SKILL.md` 的 agent 都能直接用）。

不是教程合集，是**干活时照着走的流程**：先决策该不该自建，再选机测 IP，然后加固、搭节点、验证、排障。

## 内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | 主流程：决策表 → 选机线路 → 基础加固 → 三种搭法（一键脚本 / 3x-ui / 进阶）→ Reality 参数速查 → 验证 → 12 条坑位表 → 客户端与订阅 |
| `references/airport-xboard-v2bx.md` | 机场全流程：Xboard + V2bX + Caddy + Cloudflare，面板配置顺序与后端 JSON |
| `references/xhttp-cdn-split.md` | XHTTP + CDN 上下行分离：单 443 五种模式、xpadding/ECH 版本门槛 |
| `references/blog-sources.md` | 来源清单：9 篇教程的作者、日期与要点对照 |

覆盖的命令都是原文照录，未补编；有争议或原作者未复现的部分（如 XHTTP 脚本）在对应文件里明确标注。

## 安装

Hermes：

```bash
git clone https://github.com/fengye102/proxy-node-build-skill.git \
  ~/.hermes/skills/proxy-node-build
```

Claude Code / 其他 agent：把本仓库放到该 agent 的 skills 目录（保持 `SKILL.md` + `references/` 结构），或直接把 `SKILL.md` 作为系统上下文注入。

## 适用场景

- 新买 VPS 要搭节点，或换机器重搭
- 节点连不上 / 被墙 / 速度慢，需要按症状定位
- 要搭机场/拼车面板（Xboard + V2bX），或给节点套 CDN
- 复盘、整理节点搭建教程

不适用：只提取订阅链接、只做新机 IP 质量检测、日常巡检已有节点——这些有各自的专项 skill。

## 来源与致谢

内容提炼自公开社区教程（linux.do、IDC Flare 等），作者包括 Lancet、heylong、E4y、stalk、Yulinanami、ZeroDeng、@002、@worenbudaoni 等，明细见 `references/blog-sources.md`。原始教程版权归各作者所有，本仓库只做流程归纳与命令整理。

## 免责声明

仅供技术学习与个人自用参考。在中国大陆，向他人提供、售卖代理服务属违法行为（非法经营罪已有多起判例）；请遵守所在地法律法规与服务商条款。

## License

MIT，见 [LICENSE](LICENSE)。