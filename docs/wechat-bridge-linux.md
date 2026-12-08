# 在 Linux 服务器上接入微信

微信 **ClawBot** ↔ Linux 服务器上的 **wechat2dot** ↔ 你选定的 **dot 主对话**。服务器持续收微信消息和回传 dot 回复，dot 在云端处理任务。桥接保持运行时，Mac 合盖或关机后微信入口也能用；需要 Mac 文件的任务仍取决于 Mac 是否可连接。

这是实时消息入口。微信历史导入、个人库权限和历史资料的本地脱敏仍按原来的选择执行。绑定完成后，所选 dot 主对话里的新回复也会同步到微信，包括从 ChatGPT 发起的对话产生的回复。

## 先选用哪种方式

- **已经有一个绑定了目标 dot 的 Linux 服务**：初始化选「沿用已有桥接」。保留原容器、网络和数据卷，用原来的部署命令查状态，然后按本文的双向验收核对实际收发。
- **第一次接入**：初始化选「在 Linux 部署」。准备一台常在线的 `linux/amd64` 服务器、Docker Engine 和 `docker compose`，并确认容器能出站访问微信与 ChatGPT，包含 HTTPS 和 WebSocket。桥接发起出站连接，Compose 省去端口映射。
- **从 Mac 或另一台服务器迁移**：安排切换时间，先停止原桥接，再用新服务器绑定同一个 dot。微信同一绑定由一个进程收取。原运行目录和数据卷留作备用；这套首次绑定流程从新服务器开始保存队列。

## 首次部署

1. 把仓库里的 [compose.yaml](../deploy/wechat-bridge/compose.yaml) 放到服务器。下面从本机的项目根目录执行，`my-linux` 换成你已能登录的 SSH 别名：

   ```bash
   ssh my-linux 'mkdir -p ~/personal-agent-wechat'
   scp deploy/wechat-bridge/compose.yaml my-linux:~/personal-agent-wechat/
   ssh my-linux
   cd ~/personal-agent-wechat
   ```

   初始化 Agent 可在已授权的服务器连接上协助准备。扫码和设备码登录留在本人终端处理。
2. 进入 `compose.yaml` 所在目录，运行：

   ```bash
   docker compose pull bridge
   docker compose run --rm bridge setup --no-browser --no-service --file-credentials
   ```

   向导会在终端显示微信二维码和 ChatGPT 设备码。用本人微信扫码绑定 ClawBot，再按设备码页面登录已有 dot 的账号，按提示选择本项目实际使用的 dot。设备码登录授权的 ChatGPT 访问范围大于单个对话，桥接的同步目标由向导所选的主对话限定。

3. 向导返回 `configured: true` 后启动常驻容器：

   ```bash
   docker compose up -d bridge
   docker compose ps bridge
   docker compose exec -T bridge /app/.venv/bin/wechat2dot status --json
   ```

   绑定、登录凭据和收发状态保存在 Compose 的 `state` 数据卷。向导与常驻服务使用同一个卷。Docker 服务随系统启动时，容器也会按 `unless-stopped` 策略恢复。现有容器运行期间继续用状态命令查看；重新绑定时先停原容器。

## 双向验收

1. 在手机微信的 ClawBot 会话发送 `/status`，确认手机收到回执。
2. 仍在同一个会话发送一条带标记的短任务，例如 `接入测试 WX-01：计算 19×23，回复请带 WX-01`。在 ChatGPT 的目标 dot 主对话查看来信，在手机查看带相同标记的 `437`。

容器启动、微信回执和 dot 双向同步分别以 `ps`、手机回执和两端看到的消息为准。

## 常用维护

| 情况 | 操作 |
| --- | --- |
| `waiting_context` | 在已绑定的 ClawBot 会话发 `/ping`，刷新微信回复窗口。 |
| 服务已启动，DOT 读取异常 | 在原 Compose 目录运行 `docker compose exec -T bridge /app/.venv/bin/wechat2dot doctor --live`，看 DOT 是否可读；同时检查容器出站的 DNS、HTTPS 和 WebSocket。已有代理或网络出口时，沿用实际可用的网络配置。 |
| 微信需要重新登录 | 执行 `docker compose stop bridge`，再运行 `docker compose run --rm bridge login --weixin --no-browser`，用原账号扫码，然后 `docker compose up -d bridge`。 |
| 临时停用 | 在微信里发 `/pause`，发 `/resume` 恢复；需要停进程时用 `docker compose stop bridge`，用 `docker compose up -d bridge` 恢复。 |

暂停、重启或更新时保留原数据卷。更新镜像前先保存私有卷备份；如果使用非 `amd64` 主机、迁移旧版 MCP 模式或接入自定义网络，按 [wechat2dot 的 Docker 指南](https://github.com/AndreLYL/wechat2dot/blob/v2.0.0a3/docs/DOCKER.md)和[运行指南](https://github.com/AndreLYL/wechat2dot/blob/v2.0.0a3/docs/NATIVE.md)选择部署方式。仓库的 Compose 使用上游发布的 [`2.0.0a3` 镜像](https://github.com/AndreLYL/wechat2dot/releases/tag/v2.0.0a3)。
