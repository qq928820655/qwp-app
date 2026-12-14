# 07 凭据管理

目标：机器能重建，凭据不丢；仓库能公开，凭据不泄。

## 规则

1. **仓库里只写位置，不写值**
2. 所有令牌/密码文件权限 `600`
3. 应用启动参数注入，不写进源码
4. 脚本从环境变量读，不硬编码（如 `APP_ADMIN_PWD`）
5. 换机器时按清单重新发一套，不复用旧值

## 当前凭据位置

| 凭据 | 位置 | 用途 |
|---|---|---|
| 隧道 token | `/root/.cf_tunnel_token` | cloudflared 连接 |
| Cloudflare API token | `/root/.cf_token` | 批量建 DNS / ingress / Access |
| GitHub token | `/root/.github_token` | 推送仓库 |
| WorkBuddy API Key | `/root/.wb_api_key` | 网关调用 |
| 应用面板密码 | 环境变量（示例 `APP_ADMIN_PWD`） | 脚本登录各实例 |
| opsbox 面板密码 | `/opt/opsbox/.env` | 工作台登录 |
| fxproxy 面板密码 | `projects/fxproxy/config.json`（PBKDF2 哈希） | 面板登录 |
| mailweb Token | `deploy/mail.sh` 的 `MAILWEB_TOKEN` | 访问邮件查看器 |
| wk-switch 口令 | `projects/wk-switch/config/auth.json` | 登录 |

## 代码里的写法

```python
# 好：环境变量 + 占位默认值
PWD = os.environ.get("APP_ADMIN_PWD", "change-me")

# 坏：硬编码
PWD = "OiYk..."
```

```sh
# 好：600 文件
token=$(cat /root/.cf_tunnel_token)

# 坏：写进脚本
TOKEN=eyJhIjoi...
```

## 检查有没有泄露

```sh
# 仓库里搜常见凭据形态
grep -rniE 'eyJ[a-zA-Z0-9]{20,}|sk-[a-zA-Z0-9]{20,}|password\s*=\s*["'"'"'][^"'"'"']{8,}' \
  --include='*.py' --include='*.sh' --include='*.json' --include='*.md' .
```

## 轮换

| 场景 | 做法 |
|---|---|
| 换机器 | 重新创建隧道 token、重新生成 UUID/密码，不复用 |
| 怀疑泄露 | 先撤 token，再换；订阅 UUID 换了要重发 `pg.yaml` |
| 人员变动 | 换 opsbox/fx 面板密码 + Access 白名单 |

## 坑

| 现象 | 原因 |
|---|---|
| 新机器隧道连不上 | token 是旧隧道的，或隧道已被删 |
| 订阅能用但面板登录不了 | 面板密码在 `.env`，和启动参数不一致 |
| 公开仓库后节点被人白嫖 | UUID / 订阅域名写进了仓库或 README |
| `chmod` 之后还是能读 | 文件在 NFS 上，权限位不生效（少见，需确认挂载参数） |
| 隧道 token 出现在 `ps` 里 | 用 `cloudflared tunnel run --token <token>` 传参，命令行对所有用户可见 | 改用 `TUNNEL_TOKEN=$(cat /root/.cf_tunnel_token) cloudflared tunnel run`，token 只留在 `/proc/<pid>/environ`（仅 root 可读） |
