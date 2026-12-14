# 04 监控接入（opsbox）

目标：任何机器上都有一处能看到「哪些端口在跑、进程活着没、链路延迟多少」，
不依赖应用自己的面板。

## 组成

| 组件 | 默认端口 | 作用 |
|---|---|---|
| opsbox 工作台 | 8002 | 服务列表、启停、日志 |
| 链路探针 latency-test | 8005 | 定时测各出口延迟 |
| 终端桥接 ai-terminal-bridge | 8790 | 浏览器里开终端 |

部署：按所用工具链安装；参考实现是 opsbox 的一键安装脚本（见其仓库）。

## 接入规则

1. **每个应用都要有可执行的 status**：`deploy/<app>.sh status`（或等价命令）返回 0/1
2. **健康检查看端口，不看进程名**：进程可能僵尸，端口不会骗人
3. 应用面板通过插件挂到 `/api/<app>/` 下，和 Console 同源（平台只转发 8088 时必需）
4. 新增应用时在 opsbox 的菜单里登记，否则值班的人看不到

## 健康检查写法

```sh
# 正确：只看端口，返回码即结论
curl -s -o /dev/null -w '%{http_code}' --max-time 3 http://127.0.0.1:8002/

# 错误：|| echo 000 会输出 000000，且 set -e 下赋值直接退出
code=$(curl -s -o /dev/null -w '%{http_code}' ... || echo 000)
```

统一约定：

| 返回 | 含义 |
|---|---|
| 200 | 正常 |
| 302 | 活着，但被 Access 拦（正常） |
| 401/403 | 活着，需要认证（正常） |
| 000 | 端口不通 |
| 502 | 隧道到了，本地服务没起 |

## 端口/进程排查（没有 ss/ps 的精简镜像）

```sh
# 监听端口
awk 'NR>1{split($2,a,":"); print strtonum("0x" a[2])}' /proc/net/tcp | sort -n

# 某端口属于哪个进程
python3 - <<'PY'
import os
port = 8002
inodes = {l.split()[9] for l in open('/proc/net/tcp').read().splitlines()[1:]
          if int(l.split()[1].rsplit(':',1)[1], 16) == port}
for pid in os.listdir('/proc'):
    if not pid.isdigit(): continue
    for fd in os.listdir(f'/proc/{pid}/fd'):
        try: t = os.readlink(f'/proc/{pid}/fd/{fd}')
        except OSError: continue
        if t.startswith('socket:[') and t[8:-1] in inodes:
            print(pid, open(f'/proc/{pid}/cmdline','rb').read().replace(b'\0',b' ').decode())
PY
```

## 验收

```sh
sh /opt/opsbox/manage.sh status all
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8002/
```

## 坑

| 现象 | 原因 | 处理 |
|---|---|---|
| `manage.sh` 永远显示「已停止」 | 镜像没有 `ss`，`port_pids()` 失败 | 回退到 lsof/fuser（`install.sh` 已处理） |
| 菜单跳转 404 | `.env` 里的公开路径写死成绝对路径 | 改 `AITB_PUBLIC=/api/bridge`、`LATENCY_PUBLIC=/api/latency` |
| 终端桥接免登录失效 | `AITB_TOKEN` 与面板密码不一致 | 两者设成同一个值 |
| 插件更新后路由没变 | `plugin install --force` 只对新前缀生效 | 卸载重装，或确认路由已替换 |
