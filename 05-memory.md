# 05 内存保护

目标：内存紧张时按优先级停掉次要应用，保住主服务，回落再自动拉起。

## 为什么需要

一台机器上塞了七八个应用，任何一个吃内存都可能把整机拖进 OOM，
而 OOM killer 不认优先级。守护脚本让「停谁」变成可控的。

## 机制

参考实现：`memory-guard.py` + `memory-guard.sh`（守护脚本约 300 行，逻辑见下）。

| 项 | 值 |
|---|---|
| 触发阈值 | 90% |
| 停到 | 78% 以下 |
| 恢复线 | 68% 且稳定 5 分钟 |
| 冷却 | 5 分钟，避免阈值附近反复触发 |
| 指标 | **工作集** = cgroup usage − inactive_file |
| 排序 | 按端口进程树 RSS，大的先停 |
| 永不触碰 | QwenPaw、supervisord、守护自身 |

一次只停一个，停完重新采样 —— 很多时候停一个就够。

状态目录：`/var/lib/memory-guard/`（`state.json` / `guard.log` / `guard.pid`）。

## 用法

```sh
sh deploy/memory-guard.sh start|stop|restart|status|log [行数]
sh deploy/memory-guard.sh dry-run        # 只打印会停谁，不动手
```

阈值可用环境变量覆盖：

```sh
MG_TRIGGER=0.90 MG_TARGET=0.78 MG_RESUME=0.68 sh deploy/memory-guard.sh start
```

## 容器环境补充

如果应用跑在容器里，除了守护脚本，还要看 cgroup 限额：

```sh
cat /sys/fs/cgroup/memory.max        # 硬上限
cat /sys/fs/cgroup/memory.current    # 当前
cat /sys/fs/cgroup/pids.max          # 进程/线程上限（线程也算！）
cat /sys/fs/cgroup/pids.current
cat /sys/fs/cgroup/cpu.max           # 例：125000 100000 = 1.25 核
```

经验值：

- 每个 ProxyGate 实例约 30 MB + 8~9 线程
- 每个 Node 应用（wb/wk/mail）约 100 MB
- `pids.max` 比内存更容易先撞顶，实例数要按线程算

## 验收

```sh
sh deploy/memory-guard.sh status
sh deploy/memory-guard.sh dry-run     # 看排序是否符合预期
tail -5 /var/lib/memory-guard/guard.log
```

## 坑

| 现象 | 原因 |
|---|---|
| 缓存高的时候误杀 | 用了 cgroup usage 而不是工作集 |
| 停完内存没降 | 进程是 npm→tsx→node 链，只杀了父进程 | 按端口进程树算 RSS |
| 反复启停 | 没有冷却和恢复稳定期 |
| 重启后状态丢失 | state 放在 `/tmp` | 放 `/var/lib/`，启动时自动迁移 |
| 容器里 `pids.max` 打满，新进程起不来 | 线程也算 pids | 清理重复进程、控制实例数 |
