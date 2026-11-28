# 机场全流程：Xboard + V2bX + Caddy + Cloudflare

来源：博客转载《手把手教你搭建机场》《零帧起手！小白如何从0开始开一家机场》两篇。⚠️ 向他人提供/售卖代理服务在国内属违法（非法经营），本条仅作技术了解。

## 机器与组件

- VPS：2c2g 起（Xboard 生产用 mysql+redis，2G 内存必须有），地区海外
- Xboard（V2board 停更后的分支，master/开发版）
- V2bX（wyx2685 修改版，原版停更）或 XrayR
- Caddy 可选，用于域名 TLS 反代
- 实测参考版本：Xboard master(2026-05)、V2bX v0.4.0、Caddy v2.11.3、mysql 5.7、redis 8.6.3、docker 26.1.4

## 1. 装 Xboard

```bash
curl -sSL https://get.docker.com | bash
systemctl enable docker && systemctl start docker
git clone -b compose --depth 1 https://github.com/cedar2025/Xboard
cd Xboard
docker compose run -it --rm web php artisan xboard:install   # 测试可先 sqlite
docker compose up -d
```

访问 `http://IP:7001/路径` 进管理面板，登录凭据务必保存。

## 2. 域名（二选一）

**方案 A：CF 端口回源（最简）**：域名 A 记录指向 VPS 并开橙云 → 规则 → Origin Rules 新建规则，把目标端口改写为 7001，SSL 模式「灵活」。

**方案 B：Caddy 反代**：Caddy 监听 8443 做 TLS，反代到 127.0.0.1:7001；CF Origin Rule 把 443 改写 8443；`ufw allow 8443/tcp`。可用 `caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile` 校验后 `systemctl restart caddy`，`ss -lntp 'sport = :8443'` 确认监听。

## 3. 面板内配置（顺序不能乱）

1. 系统管理 → 系统配置 → 节点配置：设置**通讯密钥**（后面 V2bX 的 ApiKey）
2. 节点管理 → 权限组管理：新建权限组
3. 订阅管理 → 套餐管理：建一个 0 元套餐用于测试
4. 用户端注册测试账号并购买 0 元套餐
5. 节点管理 → 节点管理：新建节点（以 Reality 为例）——nodeID、VPS IP、伪装域名（如 www.python.org）、流控 vision、生成公私钥与 shortId

## 4. 对接后端 V2bX

```bash
wget -N https://raw.githubusercontent.com/wyx2685/V2bX-script/master/install.sh && bash install.sh
# 安装时问是否自动生成配置 → 选 n，手工写
```

`/etc/V2bX/config.json` 关键字段（ApiHost / ApiKey / NodeID / NodeType 按面板填写）：

```json
{"Log":{"Level":"info"},"Cores":[{"Type":"sing","Log":{"Level":"info"},"OriginalPath":"/etc/V2bX/sing_origin.json"}],"Nodes":[{"Core":"sing","ApiHost":"https://你的域名","ApiKey":"面板通讯密钥","NodeID":1001,"NodeType":"Vless","Timeout":30,"ListenIP":"0.0.0.0","SendIP":"0.0.0.0","SniffEnabled":true}]}
```

```bash
systemctl restart V2bX
journalctl -u V2bX.service -f     # 出现 Nodes started 才算成功；面板节点随后变绿
```

## 5. 备选后端 XrayR

```bash
wget -N https://raw.githubusercontent.com/XrayR-project/XrayR-release/master/install.sh && bash install.sh
```

`/etc/XrayR/config.yml` 必改：`PanelType: NewV2board`、ApiHost、ApiKey、NodeID、`EnableVless: true`、`VlessFlow: "xtls-rprx-vision"`、`EnableREALITY: true`，以及 REALITYConfigs 里的 `Dest`（如 www.cloudflare.com:443）、`ServerNames`、`PrivateKey`、`ShortIds`。改完 `XrayR restart`。

## 6. 验收

用户端登录 → 一键订阅复制到 Clash → 真连接延迟 + 测速 → 回后台看节点是否变绿。晚高峰再复测一次。
