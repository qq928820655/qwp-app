# 02 隧道与域名

适用于「无公网 IP，但能出网」的机器。目标：把本机 `127.0.0.1:<port>` 暴露成
`https://<name>.<domain>`，并且能批量增删。

## 组成

```
客户端 → Cloudflare 边缘（443/TLS）
        → cloudflared（本机出站长连接）
        → ingress 规则：hostname → http://127.0.0.1:<port>
        → 应用
```

三个东西要分开记：

| 东西 | 在哪 | 作用 |
|---|---|---|
| 隧道（tunnel） | Cloudflare Zero Trust | 一条长连接，有 tunnel-id |
| DNS 记录 | 域名 zone | `<name>` CNAME → `<tunnel-id>.cfargotunnel.com`，proxied |
| ingress 规则 | 隧道配置 | hostname 与本地端口的映射 |

**DNS 和 ingress 必须成对**：只加 DNS 会 502，只加 ingress 会 NXDOMAIN。

## 一条隧道只属于一台服务器

**每个服务器建自己的 tunnel，不复用别人的 token 或 tunnel-id。**

原因：

| 问题 | 后果 |
|---|---|
| ingress 是隧道级全局配置 | 两台机器共用一条隧道，谁后改配置谁覆盖对方，规则会莫名消失 |
| DNS 指向同一个 tunnel-id | 流量随机落到其中一台，表现为「时好时坏」「偶发 502」 |
| 连接来自多个 origin_ip | 排障时分不清是哪台机器在服务 |
| 共用 token | 一台机器泄露等于整条隧道泄露，无法单独吊销 |

正确做法：

```
服务器 A：tunnel-a + 自己的 token → CNAME a.example.com → tunnel-a
服务器 B：tunnel-b + 自己的 token → CNAME b.example.com → tunnel-b
```

- 域名 zone 可以共用一个，但每条 CNAME 必须指向**本机自己的** tunnel-id
- 新机器上线：先建 tunnel，再改 CNAME，最后下线旧 tunnel
- token 只写本机 `/root/.cf_tunnel_token`（600），不进仓库、不发给其他机器

### 判断当前隧道是不是专属的

```sh
# 1) 看这条隧道有哪些连接，origin_ip 应该只有本机
GET /accounts/<acc>/cfd_tunnel/<tunnel-id>/connections

# 2) 或者用 cloudflared 自带命令
cloudflared tunnel info <tunnel-id>

# 3) 本机公网 IP 对照
curl -s ifconfig.me
```

`origin_ip` 出现别的机器 → 说明隧道被复用，按上面的做法新建专属隧道。

## 起隧道

```sh
# token 放 600 文件，不要写进仓库
echo '<token>' > /root/.cf_tunnel_token && chmod 600 /root/.cf_tunnel_token

# 前台验证
/opt/cf-router/cloudflared tunnel --no-autoupdate run --token "$(cat /root/.cf_tunnel_token)"
```

用 systemd / supervisor / 自带启动脚本让它常驻，并保证进程退出后自动重启。

## 批量绑域名（API）

令牌放 `/root/.cf_token`（600），需要 `Zone.DNS:Edit` + `Account.Tunnel:Edit`。

```python
import json, urllib.request
TOKEN = open("/root/.cf_token").read().strip()
ZONE  = "<zone-id>"
ACC   = "<account-id>"      # 隧道所属账户
TUN   = "<tunnel-id>"

def api(method, url, body=None):
    req = urllib.request.Request(
        url, data=json.dumps(body).encode() if body else None, method=method,
        headers={"Authorization": "Bearer " + TOKEN, "Content-Type": "application/json"})
    return json.load(urllib.request.urlopen(req, timeout=30))

# 1) DNS
api("POST", "https://api.cloudflare.com/client/v4/zones/%s/dns_records" % ZONE,
    {"type": "CNAME", "name": "ops", "content": TUN + ".cfargotunnel.com", "proxied": True})

# 2) ingress（务必保留末尾的 404 兜底）
url = "https://api.cloudflare.com/client/v4/accounts/%s/cfd_tunnel/%s/configurations" % (ACC, TUN)
cfg = api("GET", url)["result"]["config"]
ing   = [r for r in cfg["ingress"] if r.get("hostname")]
catch = [r for r in cfg["ingress"] if not r.get("hostname")]
ing.append({"hostname": "ops.<domain>", "service": "http://127.0.0.1:8002"})
cfg["ingress"] = ing + catch
api("PUT", url, {"config": cfg})
```

> **账户 ID 必须用隧道所属账户**。用 token 能看到的第一个账户会报
> `Tunnel not found` / `Configuration for tunnel not found`。

## 访问控制（Cloudflare Access）

- UI 域名建议加邮箱白名单；`api.` / SDK 调用的域名不要加
- **路径级 bypass 不生效**：给 `fx/clash.yaml` 建 bypass 后实测仍 302，
  匿名订阅必须用独立域名（如 `fxsub.`）
- API 创建组织后要手动补 One-time PIN 身份源，否则登录页报
  `There are no login methods available for this account`：

```sh
POST /accounts/<id>/access/identity_providers
{"name":"One-time PIN","type":"onetimepin","config":{}}
```

## GitHub Actions 保活

平台有 Pause when idle 时，可以用一个定时 workflow 当外部看门狗：

- 每 5 分钟 curl 一次订阅：有流量就不容易触发空闲暂停
- 返回非 200 时用 `altr server start <名字>` 唤醒（需要仓库 secret `ALTARE_TOKEN`，
  变量 `ALTR_SERVER`，可选 secret `SUB_URL`）

workflow 在 `.github/workflows/keepalive.yml`。

注意：

- GitHub schedule 最小间隔 5 分钟，实际可能延迟几分钟
- 公开仓库 60 天没有提交活动会被自动停用 schedule
- 私有仓库按分钟计费，每次约 10 秒，一个月约 1440 分钟，接近免费额度
- 更根本的做法还是关掉控制台的 Pause when idle

## 隧道自愈：两道保险

机器重启后服务不会自己起来，表现为订阅返回 **530 / error code 1033**。

**第一层：平台启动命令**

在服务商面板的「启动命令」里填启动脚本：

```
bash /opt/<app>/start-all.sh
```

这是根因修复。PID1 的 entrypoint 通常在平台层，容器内改不到，必须走面板。

**第二层：外部看门狗**

平台没有这个字段时，用外部脚本定期探测：

```
订阅 200      → 什么都不做
530 / 超时    → SSH 到目标机执行启动脚本
25 秒后再探测 → 仍失败则记录「需要人工介入」
```

配置（600）包含订阅地址、SSH 账号、启动命令；失败与恢复都写日志。

排查顺序：**先看 uptime，再看进程，最后看日志** —— 重启过的机器，
九成是「进程没起来」而不是配置错。

## 验收

```sh
# 400 = 服务在，ws 端点正常；302 = Access 拦截（正常）；200 = 页面
curl -s -o /dev/null -w "%{http_code}\n" https://ops.<domain>/

# 502 = 隧道到了但本地端口没服务
# 1033 = 隧道本身没连上（cloudflared 挂了或 token 错）
```

## 坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 502 | ingress 指向的端口没监听 | 先 `curl 127.0.0.1:<port>` |
| 1033 | cloudflared 没连上 | 看 `cf.log` 有没有 `Registered tunnel connection` |
| 隧道堆了 10 个进程 | 守护脚本重复拉起 | 先数进程再启动，`flock` 锁单实例 |
| 大文件下载到 96–98MB 截断 | 空 chunked body 让上游提前断开 | 只有真有 body 时才流式发送 |
| >1KB 的 JSON 报 Network Error | gzip 双重解码 | `aiohttp` 用 `auto_decompress=False` |
| 长请求 524 | 免费版 100 秒超时 | 改 SSE 流式 + 心跳 |
| 上传 >100MB 失败 | 免费版请求体上限 | 分片上传到 `/var/lib/uploads` |
| 加了 ingress 却打到别的机器 | 复用了已有隧道，连接来自旧机 | 先看 `GET /accounts/<acc>/cfd_tunnel/<id>/connections` 的 `origin_ip`；不是本机就新建专属隧道 |
