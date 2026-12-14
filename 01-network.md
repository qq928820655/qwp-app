# 01 网络与端口

## 入口模型

先确认机器属于哪一类，后面的做法完全不同：

| 类型 | 特征 | 对外方式 |
|---|---|---|
| **有公网 IP** | `curl ifconfig.me` 返回自己的 IP | 防火墙放行端口，或前面挂 Nginx |
| **只有隧道** | 无公网 IP，出网正常 | cloudflared 隧道（见 02） |
| **平台托管** | 只有固定端口（如 8088）能出去 | 反向代理 + 路径前缀（见 04） |

判断命令：

```sh
ip -4 addr | grep inet          # 有没有非 10./172./192.168 的地址
curl -s --max-time 5 ifconfig.me
ss -lntp 2>/dev/null || cat /proc/net/tcp | head
```

## 端口段约定

同一台机器装多个应用时，按段分配，避免撞车：

| 段 | 用途 | 示例 |
|---|---|---|
| 8000–8099 | 应用 Web / API | 业务应用 8000、工作台 8002、探针 8005、出口池 8006、路由 8090 |
| 8100–8399 | 预留 | — |
| 8400–8499 | 本机直连出口 | 直连代理 8455 |
| 8500–8599 | 代理入站（vless/ws 等） | 每个实例一个 |
| 8700–8799 | 辅助服务 | 终端桥接 8790、邮件 8795 |
| 1090–1199 | SOCKS5 | 每个实例一个 |
| 18080–18199 | 应用管理面板 | 每个实例一个 |
| 8900–8999 | 静态/订阅 | 订阅 8902、名单 8901 |

规则：

- 所有应用**只绑 `127.0.0.1`**，对外一律经隧道或反代
- 新应用先在这一页登记端口段，再改代码
- 端口冲突排查：`ss -lntp | grep :端口`，没有 `ss` 就看 `/proc/net/tcp`

## 示例映射（换成你自己的）

### 服务与端口

| 服务 | 端口 | 目录 | 管理 |
|---|---|---|---|
| 平台宿主（如 QwenPaw） | 8088 | `/app` | supervisor |
| 运维工作台 | 8002 | `/opt/opsbox` | `manage.sh` |
| 链路探针 | 8005 | `/opt/opsbox/latency-test` | 同上 |
| 终端桥接 | 8790 | `/opt/opsbox/ai-terminal-bridge` | 同上 |
| 出口池面板 | 8006 | `projects/mihomo-pool` | `start.sh` |
| 业务应用 A | 8000 | `projects/app-a` | `deploy/app-a.sh` |
| 业务应用 B | 8788 | `projects/app-b` | `deploy/app-b.sh` |
| 路由（静态+API+上传） | 8090 | `/opt/cf-router` | `deploy/tunnel.sh` |
| cloudflared | — | `/opt/cf-router/cloudflared` | 同上 |

### 域名

```
app.<domain>       -> 8090（业务页面）
api.<domain>       -> 8090（业务 API，通常不加 Access）
ops.<domain>       -> 8002（工作台）
pool.<domain>      -> 8006（出口池面板）
sub.<domain>       -> 8902（订阅，必须匿名可取）
ws-1.<domain>      -> 8501（代理实例 1）
```

隧道：Cloudflare Zero Trust，DNS 为指向 `<tunnel-id>.cfargotunnel.com` 的 CNAME，proxied。
**每台服务器用自己的 tunnel**，不复用他人 token / tunnel-id（见 [02](02-tunnel.md)）。

## 验收

```sh
# 1) 应用只监听回环（平台指定端口除外）
ss -lntp | grep -v 127.0.0.1 | grep -v 0.0.0.0:8088   # 应为空

# 2) 域名可达（302 = Access 拦截，400 = ws 正常，200 = 页面正常）
for h in app api ops pool; do
  printf "%-6s " $h; curl -s -o /dev/null -w "%{http_code}\n" "https://$h.<domain>/"
done
```

## 坑

| 现象 | 原因 |
|---|---|
| 端口起了但外网访问不到 | 应用绑了 `127.0.0.1` 却没配隧道/反代 |
| 两个应用抢同一端口 | 后起的静默失败，`status` 显示 running 但实际没监听 |
| `ss` 不存在 | 精简镜像没装 iproute2，改用 `/proc/net/tcp` 或 `fuser` |
