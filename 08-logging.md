# 08 日志

目标：出问题能查，平时不撑爆磁盘。

## 位置约定

| 类型 | 位置 | 说明 |
|---|---|---|
| 应用日志 | `/tmp/<app>.log` | 随容器回收，够用 |
| 常驻服务日志 | `/opt/<app>/*.log` | 同上 |
| 实例日志 | `/opt/pg/inst-*/pg.log` | 每个实例一个 |
| 守护状态 | `/var/lib/<app>/` | 需要跨重启保留的才放这 |
| 隧道日志 | `/opt/cf-router/*.log` 或 `/opt/pg/cf.log` | 看 `Registered tunnel connection` |

原则：日志不写进 `projects/`（NAS），否则 git status 永远是脏的。

## 轮转

两种做法，按环境选：

**A. 有 cron / logrotate**

```
/opt/pg/inst-*/pg.log /opt/pg/*.log {
    size 100M
    rotate 2
    compress
    missingok
    notifempty
    copytruncate
}
```

`copytruncate` 很关键：进程以 `O_APPEND` 打开日志，rename 会让它继续写旧 inode。

**B. 没有 cron（容器里常见）**

用常驻调度器跑脚本：

```python
# log_clean.py（示例）
if os.path.getsize(path) > 100 * 1024 * 1024:
    with open(path, "r+") as fh:
        fh.truncate(0)
```

`truncate(0)` 配合 `O_APPEND` 是安全的：下一次写入从 0 开始，不会产生空洞。

## 该记什么

- 启动/停止、切换节点、失败重试（带原因）
- 定时任务的**结果摘要**，不是全过程
- 不要记录密码、token、完整请求头

## 排查顺序

```sh
# 1) 进程在不在
tr '\0' ' ' < /proc/<pid>/cmdline

# 2) 端口通不通
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:<port>/

# 3) 日志最后 50 行
tail -50 /tmp/<app>.log

# 4) 磁盘
df -h /
du -sh /opt/* /tmp/*.log 2>/dev/null | sort -h | tail
```

## 坑

| 现象 | 原因 |
|---|---|
| 日志文件很大但 `du` 不降 | 进程还持有 fd，删了文件空间不释放 | 用 truncate，不要 rm |
| 轮转后日志不写了 | rename 后进程写旧 inode | `copytruncate` |
| 时间差 8 小时 | 容器 UTC，业务时区 UTC+8 | 统一用 UTC 或显式转换 |
| 日志里有密码 | 启动命令带参数 | 改环境变量或配置文件 |
