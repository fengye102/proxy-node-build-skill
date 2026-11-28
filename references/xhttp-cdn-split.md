# XHTTP + CDN 上下行分离（单 443 五种模式）

来源：博客转载《XHTTP + CDN 上下行分离快速搭建脚本》，作者 Yulinanami。原帖注明「本站未复现搭建过程」，脚本仅在 Ubuntu/Debian 系与 Amazon Linux 实测；下列为原文口径。

## 拓扑

客户端只连一个 443 端口；服务端只配 XHTTP+TLS 与 REALITY，靠 Xray 回落 + Nginx 转发实现「2 种直连 + CDN + 2 种上下行分离」，并可把主动探测请求回落伪装成大学官网（按 VPS 所在地选，推荐本地大学站）。

## 安装

```bash
sudo -i
curl -fsSL https://github.com/Yulinanami/my-xhttp-cdn-config/releases/latest/download/install.sh -o ~/install.sh
bash ~/install.sh
```

Alpine：`doas -s && apk add --no-cache bash curl` 后再跑同样 curl/bash。

带 xpadding + ECH（用于绕过 CDN 阻断）：

```bash
curl -fsSL https://github.com/Yulinanami/my-xhttp-cdn-config/releases/latest/download/install-xpadding.sh -o ~/install-xpadding.sh
bash ~/install-xpadding.sh
```

版本要求：普通模式 Mihomo ≥1.19.23；xpadding/ECH 需 Xray ≥26.2.6、Mihomo ≥1.19.24。

## 脚本做了什么

1. 交互读取：Reality 域名、CDN 域名、IPv4/IPv6、Reality 回落站、CDN 回落站
2. 装/更新依赖与 Xray
3. 自动生成：UUID1(Vision)、UUID2(XHTTP)、X25519 公私钥/shortId、XHTTP path、VLESS Encryption 密钥、本机 IP
4. 申请/复用双域名证书（`/etc/ssl/private/fullchain.cer`、`private.key`）并配置续期
5. 写 Nginx（`/etc/nginx/nginx.conf`）与 Xray（`/usr/local/etc/xray/config.json`），重启服务
6. 生成客户端文件与二维码

## 产物

- `~/client-config.txt`：V2rayN / 小火箭可用的 Xray URI
- `~/client-config-mihomo.yaml`：Mihomo 直接导入
- `~/subscription-links.txt`、`~/subscription-v2rayn.png`、`~/subscription-mihomo.png`

## 五种模式

1. Reality + Vision 直连
2. XHTTP + Reality 上下行不分离
3. 上行 XHTTP+TLS+CDN，下行 XHTTP+Reality
4. XHTTP + TLS 双向 CDN
5. 上行 XHTTP+Reality，下行 XHTTP+TLS+CDN

## 提示

- 建议全新机器，避免与旧服务隐形冲突
- XTLS 官方（XTLS/BBS）对 XHTTP 有公开争议，长期可用性自行评估
- 参考：XTLS/Xray-core discussions 4113、4118；Mihomo discussions 2669；Cloudflare ECH 文档
