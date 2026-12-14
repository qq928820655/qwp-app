# 09 踩坑总表

跨应用的通用问题。应用自身的坑写在该应用的部署文档里。

## 平台与容器

| 现象 | 原因 | 处理 |
|---|---|---|
| OpenVPN / WireGuard 起不来 | 无 `/dev/net/tun`，`CAP_NET_ADMIN` 缺失，`mknod` 被拒 | 换 KVM；或改用用户态方案（SoftEther over HTTPS、sing-box） |
| `uid=0` 但 `mount`/`unshare` 被拒 | `CapPrm=0` | 不要依赖特权操作 |
| 没有 `ps` / `ss` / `cron` | 精简镜像 | 读 `/proc`，用常驻循环代替 cron |
| `awk: function strtonum never defined` | Debian 默认 mawk，不支持 gawk 扩展 | 端口解析改用 `python3`，或显式安装 gawk |
| 进程 `setsid nohup` 启动后几分钟就没了 | 会话结束被回收 | 用守护脚本（先数进程再拉起） |
| `pids.max` 打满，新进程起不来 | cgroup 把线程算进 pids | 清重复进程、控制实例数 |

## 网络与隧道

| 现象 | 原因 | 处理 |
|---|---|---|
| 502 | 隧道到了，本地端口没服务 | 先 `curl 127.0.0.1:<port>` |
| 1033 | cloudflared 没连上 | 看日志有无 `Registered tunnel connection` |
| `Tunnel not found` | 用了错误账户的 ID | 用隧道所属账户 |
| 路径级 Access bypass 无效 | CF 只按 hostname 匹配 | 匿名订阅用独立域名 |
| 长请求 524 | 免费版 100 秒 | SSE + 心跳 |
| 上传 >100MB 失败 | 免费版请求体上限 | 分片上传 |
| gzip 双重解码 | 反代解压后又转发 `Content-Encoding` | `auto_decompress=False` |
| 下载 96–98MB 截断 | 空 chunked body 让上游提前断开 | 有 body 才流式发送 |

## 存储

| 现象 | 原因 | 处理 |
|---|---|---|
| SQLite 慢 280 倍 | 库放在 NFS | 迁到 `/var/lib`，停止时 sync 回 NAS |
| 容器重启数据没了 | 写在 `/opt` 或 `/tmp` | 持久数据放 `projects/` |
| 删了日志空间不释放 | 进程还持有 fd | `truncate`，不要 `rm` |

## 进程与守护

| 现象 | 原因 | 处理 |
|---|---|---|
| cloudflared 堆到 10 个 | 守护只看日志关键字，重复拉起 | 先数进程 + `flock` 单实例 |
| 守护脚本自己起了两个 | 没加锁 | `flock` |
| `status` 说 running 但端口没监听 | 端口冲突，进程静默退出 | `fix_ports` 按清单对齐 |
| 健康检查输出 `000000` | `curl ... \|\| echo 000` 拼接 | 不要 `\|\| echo`，赋值加 `\|\| true` |
| 执行脚本的 shell 被自己杀掉 | `pkill -f <关键字>` 匹配到了当前命令行本身 | 用 pidfile + `ps -p` 判断，或精确匹配 `/proc/<pid>/cmdline` |

## 依赖与构建

| 现象 | 原因 | 处理 |
|---|---|---|
| 前端装依赖报缺包 | `NODE_ENV=production` + `omit=dev` | `NODE_ENV=development npm_config_global=false npm ci --include=dev` |
| 插件热更新后路由没变 | `plugin install --force` 只对新前缀生效 | 卸载重装 |
| 升级后本地补丁丢失 | 上游覆盖 | 重新跑补丁脚本，并维护一份「改了什么」的清单 |

## 时区

| 现象 | 原因 |
|---|---|
| 日志时间差 8 小时 | 容器 UTC，业务 UTC+8 |
| cron 在错误时间跑 | 同上 |
