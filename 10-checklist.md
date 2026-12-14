# 10 上线验收清单

新机器或新应用部署完，逐项打勾。全部通过才算交付。

## A. 基础

```sh
[ ] uname -a && cat /etc/os-release
[ ] python3 -V            # >= 3.10
[ ] df -h /               # 剩余 > 20%
[ ] cat /sys/fs/cgroup/memory.max /sys/fs/cgroup/pids.max
[ ] 出网正常：curl -sI https://www.cloudflare.com | head -1
```

## B. 网络与隧道

```sh
[ ] cloudflared 进程只有 1 个
[ ] 隧道是专属的：connections 的 origin_ip 只有本机
[ ] 日志有 Registered tunnel connection
[ ] 每个域名返回预期状态码（200/302/400）
[ ] 新加的 DNS 与 ingress 成对存在
[ ] 应用只监听 127.0.0.1（除平台指定端口）
```

## C. 应用

```sh
[ ] sh deploy/<app>.sh status  返回 running
[ ] curl 127.0.0.1:<port>/     返回 200/302/401
[ ] 面板能登录
[ ] 数据目录在持久位置（projects/ 或 /var/lib）
[ ] 重建演练：`infra.sh restore` 后能恢复配置与令牌
```

## D. 监控与内存

```sh
[ ] opsbox 8002 可访问，服务列表完整
[ ] sh deploy/memory-guard.sh status  常驻
[ ] sh deploy/memory-guard.sh dry-run 排序合理
[ ] 当前内存 < 70%，pids < 70%
```

## E. 凭据与日志

```sh
[ ] 所有 token 文件权限 600
[ ] 仓库里搜不到 token/密码/UUID
[ ] 日志路径已确认，有轮转或清理
[ ] 磁盘增长可接受（一天 < 1GB）
```

## F. 交付物

```sh
[ ] 端口与域名已登记到 `01-network.md`
[ ] 应用改动已登记到该应用的部署文档
[ ] 本次踩的坑已补进 `09-pitfalls.md`
[ ] 变更记录已补进 `CHANGELOG.md`
```

## 一条命令跑完 B/C

```sh
for h in <你的域名列表>; do
  printf "%-10s " "$h"
  curl -s -o /dev/null -w "%{http_code}\n" --max-time 8 "https://$h/"
done
```
