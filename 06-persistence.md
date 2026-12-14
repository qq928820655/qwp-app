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

## 备份：成本与保留策略

| 任务 | 频率 | 内容 | 保留 |
|---|---|---|---|
| 数据库热备 | 每小时 | SQLite 在线 `.backup` | 48 份 |
| 全量打包 | 每天 | 账号、配置、应用数据 | 7 份 |

实测成本（示例数据量）：

```
数据库        384 KB
单份热备      384 KB（无变化时跳过）
每日压缩包    285 KB
```

资源消耗：

| 项 | 实测 |
|---|---|
| CPU | 热备 < 50 ms，打包 < 1 s |
| 写入 | 每小时约 400 KB（仅变化时） |
| 内存 | 忽略不计 |

容量估算：

```
占用 ≈ 48 × 数据库大小（仅变化时写）+ 7 × 压缩包
```

数据库到 100 MB 时，应改为「每日全量 + 增量」或减少保留份数。

**异地副本**：备份与原数据在同一存储上只防误删，不防存储故障，
需要每天同步到对象存储并保留 30 天。

### 异地副本（S3 兼容存储）

备份和原数据在同一块盘上只能防误删，防不了存储故障。每天同步一份到对象存储。

以 rclone + S3 兼容存储（R2 / OSS / MinIO）为例：

```ini
[remote]
type = s3
provider = Cloudflare
access_key_id = <key>
secret_access_key = <secret>
endpoint = https://<account>.r2.cloudflarestorage.com
acl = private
```

每日打包后：

```sh
rclone sync backups remote:bucket/backups --max-age 30d
```

- 只上传 30 天内的文件，远端自动清理
- 未配置时自动跳过，不影响本地备份
- 成本：每天约 1 MB，免费额度足够

### 过渡：还没建 R2 时

对象存储没准备好，不等于没有异地。最省事的过渡：把备份推到另一台机器。

```
tar czf - backups | ssh 目标机 "tar xzf - -C /opt/backup/qwp"
```

目标端保留 30 天（`find -mtime +30 -delete`）。目标机不可达时只记日志，
不影响本地备份；目标机休眠也不影响磁盘上的文件。

等 R2 建好，这条继续跑就是第三份副本。两份异地永远比一份稳。

## 快速重建：一条命令

重建后要「马上能用」，持久区必须包含三样东西：**配置、二进制、应用本身**。

```
projects/                  ← 持久区
├── infra/                 ← 配置与令牌
├── bin/                   ← 二进制冷备份（压缩）
│   ├── cloudflared.tgz
│   ├── proxygate.tgz
│   └── VERSIONS           sha256 + 时间戳
├── app-a/                 ← 应用源码（git 仓库）
└── app-b/
```

恢复脚本按顺序做五件事：

```
1. 恢复令牌与配置
2. 从缓存恢复二进制（不重新下载）
3. 起底座：工作台、隧道、内存守护
4. 起应用
5. 自检：本地端口状态码
```

维护约定：

| 动作 | 频率 |
|---|---|
| 存配置 | 改配置后 |
| 存二进制 | 升级组件后 |
| 重建演练 | 每月一次 |

**演练要求**：删掉 `/opt/<app>` 再 restore，能起回来才算合格。
没演练过的恢复流程，真出事时大概率缺东西。

## 性能与存储的平衡

原则：**热的放本地，冷的放持久区**。

| 内容 | 运行位置 | 持久区 | 说明 |
|---|---|---|---|
| 二进制 | `/opt`（本地盘） | `.tgz` 冷备份 | 解压一次，之后直接执行 |
| 配置 / 令牌 | 持久区 | 原件 | 启动读一次，延迟无感 |
| 数据库 | `/var/lib`（本地盘） | 定期同步副本 | 查询性能优先 |
| 源码 | 持久区 | 原件 | 体积小 |
| 依赖目录（venv/node_modules） | 本地盘 | 默认不缓存 | 见下 |
| 日志 | 本地盘 | 不存 | 写放大 |

压缩收益（实测）：

```
cloudflared  39M → 20M
proxygate    31M → 13M
```

缓存时记录 sha256，恢复前比对，防止恢复出旧版本。

**依赖目录要不要缓存？**

| 方案 | 持久区占用 | 重建耗时 |
|---|---|---|
| 重新安装 | 0 | 1–3 分钟 |
| 打包冷备 | 约 150 MB | 约 10 秒 |

只有「重建必须在 1 分钟内」时才值得。

## 基础配置的可恢复性（重建演练）

`/opt` 和 `/root` 会随容器回收。如果隧道 token、API token、工作台 `.env`、
多实例的清单与配置只放在那里，重建一次就要重新配一遍。

规则：**配置与令牌放持久区，二进制留 `/opt`**。

```
infra/                     ← 持久区
├── secrets/               ← 令牌，600
├── <component>/.env
├── <component>/instances.json
└── layout.env             ← 当前布局选择
```

用一个脚本管理三个动作：

```sh
infra.sh save      # 当前配置 → 持久区
infra.sh restore   # 持久区 → /opt 与 /root
infra.sh status    # 对比差异
```

重建流程：

```
1. 重新拿到工作区（持久区还在）
2. infra.sh restore
3. 安装脚本重新下载二进制 / 建 venv
4. 启动隧道与各组件
5. 按 10-checklist 验收
```

要点：

- 只存配置，不存数据库（数据库另有同步机制）
- restore 后令牌权限重置为 600
- 每次改完配置都跑一次 save，并纳入变更流程

## 部署目录约定（按机器类型）

脚本里的目录都有默认值，**默认值是按沙箱设计的**，所以在一台普通 VPS 上直接跑，
基础组件会全部落在 `/opt`。这不是错，但不利于备份和迁移。

| 组件 | 变量 | 沙箱默认 | VPS 建议 |
|---|---|---|---|
| 运维工作台 | `OPS_DIR` | `/opt/opsbox` | `/srv/apps/opsbox` |
| 本地路由 | `ROUTER_DIR` | `/opt/cf-router` | `/srv/apps/cf-router` |
| 代理单实例 | `PROXY_DIR` | `/opt/proxy` | `/srv/apps/proxy` |
| 代理多实例 | 硬编码 | `/opt/<tool>` | 需改脚本（见下） |
| 业务应用 A | `APP_A_DIR` | `projects/app-a` | `/srv/apps/app-a` |
| 业务应用 B | `APP_B_DIR` | `projects/app-b` | `/srv/apps/app-b` |
| memory-guard 状态 | `MG_STATE_DIR` | `/var/lib/memory-guard` | 同左（本地盘） |

用法：

```sh
. deploy/layout.example.sh vps      # 全部落到 /srv/apps
. deploy/layout.example.sh sandbox  # 恢复沙箱默认（projects + /opt）
```

规则：

- **一台机器只用一种布局**，不要一半 `/opt` 一半 `/srv`
- `/srv` 必须在持久盘上（`df -h /srv` 确认）
- 多实例代理的路径如果写死（如 `/opt/<tool>`），要迁到 `/srv` 需要同时改
  启动脚本、定时任务表、以及各实例配置里的数据库路径

## 应用放哪：三层模型

| 层 | 位置 | 放什么 | 丢了会怎样 |
|---|---|---|---|
| **资产层** | `projects/<app>/` | 源码、配置模板、账号数据、数据库备份 | 要重新 clone / 重新配置 |
| **运行层** | `/opt/<app>/` | 二进制、venv、构建产物、pid | 可重建（脚本重新解压/下载） |
| **数据层** | `/var/lib/<app>/` | 运行期 SQLite、上传缓存 | 从资产层的备份恢复 |

一句话判断：**能不能用一条命令重新生成？**

- 能 → 放 `/opt`（运行层）
- 不能 → 放 `projects/`（资产层）
- 需要快但不能丢 → 放 `/var/lib/` + 定期同步回 `projects/`

## 为什么很多应用装在 /opt

这不是随便选的，有三个原因：

1. **NFS 上跑不起来/太慢**：venv、二进制、node_modules 放在网络盘上，
   启动和查询都慢一个数量级（同类问题：SQLite 在 NFS 上慢 280 倍）
2. **容器重建会清空**：`/opt` 被清掉反而是一种保护 —— 运行副本永远来自
   「重新解压/下载」，不会出现半新半旧的二进制
3. **FHS 惯例**：`/opt` 就是给第三方附加软件用的

代价是：`/opt` 里的东西**默认当作可丢弃**。所以有两条硬规矩：

- **配置不能只放 `/opt`**：`.env`、`config.json` 这类必须在 `projects/` 留一份，
  或者写清「怎么重新生成」（如 `install.sh` 会重新生成 `.env`）
- **唯一数据库不能放 `/opt`**：用 `/var/lib/<app>/`，并定期同步回 `projects/`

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
| 上传/素材 | `projects/*/backend/data/` | 已在持久区 |
| 账号数据 | `projects/<app>/accounts/` | 已在持久区 |
| 应用配置 | `projects/<app>/config.json`（600） | 已在持久区，升级不要 `--purge` |
| 加密凭据 | `projects/<app>/config/*.enc.json` | 加密，需对应 Token |
| 账户库 | `projects/<app>/data/` | SQLite，定期复制 |
| 实例缓存 | `/opt/<tool>/inst-*/data/*.db` | 可重建（节点缓存），不必备份 |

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
