# 03 出口池（mihomo-pool）

> 基础配置：所有需要「换出口」的应用都通过它拿代理，而不是各自维护订阅。

## 为什么算基础配置

多应用同机时，出口是共享资源：

- wb / wk 的出口探测要能列出所有可用出口
- fx 的代理池要能被统一调度
- 新增应用不应该再单独导入一遍订阅

所以出口池和隧道、监控一样，属于底座。

## 上游与版本

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/qq928820655/mihomo-pool |
| 本机基线 | `add3ba8`（2026-12-13） |
| 依赖 | Python 3.10+、mihomo 二进制（`deploy.sh` 自动下载） |

## 端口约定

| 用途 | 端口 | 说明 |
|---|---|---|
| 控制面板 / API | 8006 | 绑 `127.0.0.1`，对外走 `mihomo.<domain>` |
| 固定出口 | 7890 | 选定的节点，不轮换 |
| 轮换出口 | 7891 | 每次请求换节点 |
| 粘性出口 | 7892 | 同一目标保持同一节点 |
| 逐节点端口 | 17901–17932 | 每个节点一个，供应用按名字选出口 |

## 部署

```sh
git clone https://github.com/qq928820655/mihomo-pool
cd mihomo-pool
bash deploy.sh      # 建 venv、装 pyyaml、下载 mihomo
./start.sh
./stop.sh
```

## 数据与持久化

| 内容 | 路径 | 升级时 |
|---|---|---|
| 导入的来源配置 | `configs/` | 保留 |
| 运行配置 | `runtime/` | 保留 |
| 面板 Token | `.env` | 保留 |

`configs/` 与 `runtime/` 在 `projects/`（持久），升级只换代码。

## 与应用层的契约

应用不直接读订阅，而是通过环境变量发现出口：

```
WB_PROXY_DISCOVER_HOST=127.0.0.1
WB_PROXY_DISCOVER_PORTS=7890-7892,8080,17901-17932
WB_PROXY_NODE_MAP_URL=http://127.0.0.1:8006
WB_PROXY_NODE_MAP_TOKEN=<面板 Token>
WB_PROXY_RTT_LIMIT_MS=1000
WB_PROXY_LATENCY_LIMIT_MS=1000
```

| 端口 | 含义 |
|---|---|
| 7890/7891/7892 | 共享出口，无节点名 |
| 17901+ | 逐节点，由 `/api/...` 翻译成节点名 |
| 8080 | 另一个代理面板的共享出口（可选，走同一套发现机制） |

延迟门禁统一 **1000 ms**：应用侧 `WB_PROXY_*_LIMIT_MS` 与池子的 `max_ms` 保持一致，
否则会出现「池子认为可用、应用认为超时」的假故障。

## 验收

```sh
# 面板
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8006/

# 三个共享出口
for p in 7890 7891 7892; do
  printf '%s ' $p; curl -x http://127.0.0.1:$p -s --max-time 8 https://ifconfig.me; echo
done

# 单节点出口
curl -x http://127.0.0.1:17901 -s --max-time 8 https://ifconfig.me

# 应用侧发现（以 wb 为例）
curl -s -X POST -H "X-Panel-Token: <wb token>" http://127.0.0.1:8788/proxy/discover | head
```

## 升级注意

- 升级前备份 `configs/`、`runtime/`、`.env`
- 导入新配置后要在面板「应用」，只保存不生效
- 端口分配会随节点数变化，应用侧的 `WB_PROXY_DISCOVER_PORTS` 要同步
- 换 mihomo 二进制版本后先跑一遍验收里的三个出口

## 坑

| 现象 | 原因 |
|---|---|
| 面板 401 | `.env` 的 Token 与调用方不一致 |
| 应用看到出口但连不上 | 池子节点已失效，面板没刷新 |
| 逐节点端口没有名字 | `WB_PROXY_NODE_MAP_URL` 没配或 Token 错 |
| 延迟门禁两边不一致 | 应用 1000ms、池子 `max_ms` 默认值不同 |
| 升级后配置空了 | 覆盖了 `configs/` 或 `runtime/` |
