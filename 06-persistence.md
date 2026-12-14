# 06 持久化与备份

目标：分清「容器回收就没了」和「真的会留下来」，别把数据库放在会消失的地方。

## 三类位置

| 位置 | 会保留吗 | 适合放什么 |
|---|---|---|
| `projects/`（NAS/工作区） | ✅ 保留 | 代码、配置、账号数据、SQLite 的备份副本 |
| `/var/lib/`（本地盘） | ❌ 容器重建即丢 | 运行期数据库、上传临时文件 |
| `/opt/`（本地盘） | ❌ 容器重建即丢 | 二进制与运行副本（可从仓库/上游重建） |
| `/tmp` | ❌ | 日志、pid |

原则：

```
代码 → projects/（可 git pull）
运行副本 → /opt/（可重建）
数据库 → /var/lib/（快），并定期 sync 回 projects/（持久）
```

## SQLite 不要放 NFS

实测同一张表：

| 位置 | 单次查询 |
|---|---|
| 本地盘 `/var/lib` | 0.04 ms |
| NAS 工作区 | 11 ms（慢 280 倍） |

5 个并发直接串行化到 32 秒。所以：

- 运行时 `DATABASE_URL` 指向 `/var/lib/<app>/<db>`
- 停止时 `sync` 回 `projects/<app>/backend/data/<db>`
- 启动时如果本地没有，先从 NAS 恢复

参考实现：`deploy/cpa.sh`（`LOCAL_DB` / `NAS_DB` / `sync` / `sync-restore`）。

## 备份

| 数据 | 位置 | 备份方式 |
|---|---|---|
| CPA 数据库 | `/var/lib/cpa/cpa.db` | 停止时 sync 回 NAS |
| 上传/素材 | `projects/*/backend/data/` | 已在 NAS |
| WorkBuddy 账号 | `projects/workbuddy2api-hub/accounts/` | 已在 NAS |
| fxproxy 配置 | `projects/fxproxy/config.json`（600） | 已在 NAS，升级时不要 `--purge` |
| 邮箱凭据 | `projects/mailweb/config/mailbox.enc.json` | 加密，需 `MAILWEB_TOKEN` |
| wk 账户库 | `projects/wk-switch/data/` | SQLite，定期复制 |
| ProxyGate 实例库 | `/opt/pg/inst-*/data/proxygate.db` | 可重建（节点缓存），不必备份 |

## 验收

```sh
# 1) 数据库不在 NFS 上
lsof -p $(pgrep -f cpa) 2>/dev/null | grep -E '\.db$'
# 或看进程环境
tr '\0' '\n' < /proc/<pid>/environ | grep DATABASE_URL

# 2) 停止后 NAS 有副本
sh deploy/cpa.sh stop && ls -l projects/cpa-standard/backend/data/cpa.db

# 3) 重启后数据还在
sh deploy/cpa.sh start && sh deploy/cpa.sh status
```

## 坑

| 现象 | 原因 |
|---|---|
| 容器重启后数据全没了 | 写在 `/opt` 或 `/tmp` |
| 数据库文件在但打不开 | WAL 文件没一起拷，或拷的时候正在写 |
| 升级后配置丢了 | 升级脚本带 `--purge`，把 config 删了 |
| 备份是 0 字节 | 备份时进程还开着，拷到一半 |
