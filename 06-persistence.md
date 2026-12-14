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

## 应用放哪：三层模型

| 层 | 位置 | 放什么 | 丢了会怎样 |
|---|---|---|---|
| **资产层** | `projects/<app>/`（持久工作区） | 源码、配置模板、账号数据、数据库备份 | 要重新 clone / 重新配置 |
| **运行层** | `/opt/<app>/` | 二进制、venv、构建产物、pid | 可重建（脚本重新解压/下载） |
| **数据层** | `/var/lib/<app>/` | 运行期 SQLite、上传缓存 | 从资产层的备份恢复 |

一句话判断：**能不能用一条命令重新生成？**

- 能 → 放 `/opt`（运行层）
- 不能 → 放 `projects/`（资产层）
- 需要快但不能丢 → 放 `/var/lib/` + 定期同步回 `projects/`

## 为什么很多应用装在 /opt

这不是随便选的，有三个原因：

1. **网络盘上跑不起来/太慢**：venv、二进制、`node_modules` 放在网络盘上，
   启动和查询都慢一个数量级
2. **容器重建会清空**：`/opt` 被清掉反而是一种保护 —— 运行副本永远来自
   「重新解压/下载」，不会出现半新半旧的二进制
3. **FHS 惯例**：`/opt` 就是给第三方附加软件用的

代价是：`/opt` 里的东西**默认当作可丢弃**。所以有两条硬规矩：

- **配置不能只放 `/opt`**：`.env`、`config.json` 这类必须在持久区留一份，
  或者写清「怎么重新生成」
- **唯一数据库不能放 `/opt`**：用 `/var/lib/<app>/`，并定期同步回持久区

## 例外：普通 VPS（`/opt` 本身是持久的）

如果机器不是会被回收的容器，`/opt` 在重启/升级后仍然存在，可以简化：

```
应用装 /opt/<app>/
数据放 /opt/<app>/data/
```

但仍建议保留三件事：

- 代码能 `git pull`（不要只留一份手改过的副本）
- 配置有备份（至少 `config.example` + 实际值的差异记录）
- 升级脚本不碰 `data/`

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

参考实现：一个管理脚本，提供 `start` / `stop` / `sync` / `sync-restore` 四个子命令。

## 备份

| 数据 | 位置 | 备份方式 |
|---|---|---|
| 业务数据库 | `/var/lib/<app>/app.db` | 停止时 sync 回持久区 |
| 上传/素材 | `projects/*/backend/data/` | 已在 NAS |
| WorkBuddy 账号 | `projects/workbuddy2api-hub/accounts/` | 已在 NAS |
| fxproxy 配置 | `projects/fxproxy/config.json`（600） | 已在 NAS，升级时不要 `--purge` |
| 邮箱凭据 | `projects/mailweb/config/mailbox.enc.json` | 加密，需 `MAILWEB_TOKEN` |
| wk 账户库 | `projects/wk-switch/data/` | SQLite，定期复制 |
| ProxyGate 实例库 | `/opt/pg/inst-*/data/proxygate.db` | 可重建（节点缓存），不必备份 |

## 验收

```sh
# 1) 数据库不在 NFS 上
lsof -p $(pgrep -f <app>) 2>/dev/null | grep -E '\.db$'
# 或看进程环境
tr '\0' '\n' < /proc/<pid>/environ | grep DATABASE_URL

# 2) 停止后 NAS 有副本
sh deploy/<app>.sh stop && ls -l projects/<app>/data/app.db

# 3) 重启后数据还在
sh deploy/<app>.sh start && sh deploy/<app>.sh status
```

## 坑

| 现象 | 原因 |
|---|---|
| 容器重启后数据全没了 | 写在 `/opt` 或 `/tmp` |
| 数据库文件在但打不开 | WAL 文件没一起拷，或拷的时候正在写 |
| 升级后配置丢了 | 升级脚本带 `--purge`，把 config 删了 |
| 备份是 0 字节 | 备份时进程还开着，拷到一半 |
