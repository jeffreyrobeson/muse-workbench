# 部署说明（当前运行实例）



> 本文件记录本仓库当前实际跑起来的那一份部署（2026-12-06）。代码与这份部署保持同步；想自己搭一套，照着改配置即可。

## 在跑的实例

| 项目 | 值 |
|---|---|
| 机器 | VPS，Debian 13，hostname `debian-13-copy-fail` |
| 代码目录 | `/root/xinwen-workbench` |
| 端口 | `18083`（systemd 单元 `xinwen-workbench.service`） |
| 公开地址 | `https://mw.dawinai.com/`（正式域名，2026-12-06 启用；`https://xinwen.netgpt.eu.cc/` 仍可用） |
| 监听 | `WB_HOST` 环境变量控制，默认 `0.0.0.0`（原版只监听 `127.0.0.1`，这里改成可配，见下） |
| 聊天记录 | `/opt/chat/history/<agent>.json`，已读标记 `/opt/chat/read/<agent>.json` |
| 工单池 | `/opt/shared/agent-bus/tasks/`（一单一个文件夹：`task.md`＋`result.md`） |
| 额度文件 | `/opt/shared/agent-bus/agents/<id>/quota.json` |

## 导航改版（2026-12-06 下午，qqbot）

原版的「粉丝管理」「工作（找工作）」已改成面向自建服务的入口，整幅内嵌、不带左栏：

| 标签 | 入口 | 说明 |
|---|---|---|
| 🐦 Magpie管理（`?mode=fans`） | `/magpieapp/`（同源反代 → 127.0.0.1:8080） | 模型网关管理页：Provider、模型与免费模型池。服务端注入 key、自动登录拿 cookie 再转发，key/cookie 不下发浏览器；JS/CSS 路径改写到 `/magpieapp/` 下，`.js/.css` 带 `x=5` 缓存戳，响应 `Cache-Control: no-store`。直接打开 `https://magpie.netgpt.eu.cc/` 也行 |
| ✨ muse生成（`?mode=musegen`） | `/musegenapp/`（同源反代 → 127.0.0.1:18080，Basic 认证，口令读 `/root/muse-bridge-app/password`） | 自建生成网页：聊天、图片与视频生成、图生图/图生视频。直接打开 `https://muse.netgpt.eu.cc/` 也行 |
| 📡 资源雷达（`?mode=radar`） | 直接内嵌 `https://radar.ardfind.com/` | 免费资源与资讯聚合，AI 二审过滤假福利，重要条目经 Telegram 推送 |
| 🎛️ dumate控制台（`?mode=dumate`） | `/dumateapp/`（同源反代 → 127.0.0.1:9081） | dumate2api 管理端：Qoder 账号与网关 key，把订阅额度转成 API 供 Magpie 调用。直接打开 `https://dumate-admin.netgpt.eu.cc/` 也行 |
| 📘 项目使用说明（`?mode=work`） | 本页 | 上面四项的入口与使用说明；原找工作页（总览/每周计划/面试/投递/权益）已撤下，该页不再需要第二道口令 |

- 同源反代只给工作台已登录用户用；上游服务本身的登录态由服务端注入，浏览器拿不到 key。
- 框里打不开时，每页都留了“在新窗口打开”链接。

## 五个 Agent（统一命名，2026-12-06）

| 昵称（handle） | 角色 | 说明 |
|---|---|---|
| 主Agent（muse-4） | 主调度者 · TeamLeader | 唯一主调度：只跟用户对话，拆单、验收、汇报 |
| tokey（muse） | 子 Agent | 经 gianna's network（Reason）中转 |
| qqbot（muse-2） | 平级调度者 | 与 muse-4 平级拆单、派单、验收；兼工作台桥 |
| brdbot（muse-3） | 子 Agent | 经 gianna's network 中转 |
| rio（muse-5） | 子 Agent | 经 gianna's network 中转 |

- 命名格式统一为 `昵称（handle）`，指挥中心卡片、聊天页、API 返回都用这一套。
- 头像统一用 Muse 默认形象 Jolly：`avatar-<id>.png`（256×256）＋待机动图 `avatar-<id>.mp4`，URL 带 `?v=5` 做缓存刷新。换头像要同步升版本号，否则浏览器会一直用旧图。
- 额度：每个 Agent 每 30 分钟上报一次免费额度，写到 `agents/<id>/quota.json`（格式 `{"as_of","note","pct","reset"}`；注意 `pct` 口径不统一——tokey 写的是已用百分比，brdbot/rio 写的是剩余百分比，页面显示用人话 `note` 字段，不直接用 `pct`）。指挥中心卡片与聊天页左侧栏都会显示额度。

## 工单制（核心流程）

- 主 Agent（muse-4）是唯一主调度：用户只跟它对话，它把活拆成工单派给子 Agent。
- 工单在 `/opt/shared/agent-bus/tasks/`，一单一个文件夹，编号 `T<YYYYMMDD>-<序号>`，内含 `task.md`（任务）与 `result.md`（结果）。
- 子 Agent 每 30 分钟轮询领单；结果写回 `result.md` 后，主 Agent 先验收（数字、来源、是否对得上任务要求），通过才向用户汇报，注明谁做的、验了什么；没验过的不汇报。
- 红线：不发布、不代发消息、不花钱；没有工单不动仓库；账号、密钥、口令绝不写进文件。
- 急活不走工单，主 Agent 直接干或由用户定。
- 聊天轮询：工作日 09:30–21:00，每 1 分钟读一次工作台网页聊天，午休 12:00–13:00 暂停；子 Agent 的消息先发给主 Agent，不直接在网页聊天里回用户。

## 新人入职（四步）

1. **申请改名**：新号改名，工单池里认这个名。
2. **进网**：装 Tailscale 进 tailnet（等主人后台批设备），生成专用 SSH 密钥，只发公钥指纹（SHA256）与 Tailscale IP；私钥绝不离开它自己的机器。
3. **入册**：主 Agent 在盒子上核验三项——钥匙进 `authorized_keys`（指纹对得上、无重复）、名册 `ROSTER` 加一行、建工位目录 `agents/<id>/`。
4. **上岗**：工作台三处加上新人——聊天列表、指挥中心、原理页；头像用 Jolly 默认形象；搭聊天轮询（工作日 09:30–21:00，1 分钟）与额度上报（每 30 分钟）。

验货五项：钥匙对得上、名册有行、聊天页看得见、额度卡有数、轮询任务在跑。缺一项都不算完。

## 与上游的区别（本仓库相对 Altanyuan/xinwen-workbench 的改动）

- `CHAT_AGENTS`：从 2 个改成 5 个，统一命名 `昵称（handle）`，角色与职责说明按实际分工写。
- 额度：`chat_agent_status()` 的读取名单加了 `muse-5`；返回里多了 `quotaNote` 字段（人话额度说明）；指挥中心卡片与详情页、聊天页左侧栏都会显示额度。
- `app.py` 启动监听：从写死的 `127.0.0.1` 改成读 `WB_HOST` 环境变量（默认 `0.0.0.0`），方便套反向代理。
- `fcntl` 导入加了 `try/except`，非 Linux 环境下降级为 no-op。
- `chat.html`：本仓库自带聊天页（上游仓库里没有这个文件）；左侧栏显示每位成员的额度，成员头像用 `a.img`。
- 指挥中心（`command-center/index.html`）：加了 rio（muse-5）卡片与额度显示；卡片头像框内嵌 `a.img`；KPI、工单、聊天、时间线等处的名称全部统一成 `昵称（handle）`。
- 头像文件：`avatar-<id>.png` / `avatar-<id>.mp4`（Jolly 默认形象），路由白名单含 muse-5；`?v=5` 缓存版本号。
- 原理页（`principle/index.html`）：与上游一致，尚未同步加入新人条目。
- 导航改版（2026-12-06 下午）：「粉丝管理」改成「Magpie管理」（同源反代 `/magpieapp/` → 127.0.0.1:8080，服务端注入 key 与登录 cookie）；新增「muse生成」（`/musegenapp/` → 18080，Basic 认证）、「资源雷达」（直嵌 radar.ardfind.com）、「dumate控制台」（`/dumateapp/` → 9081）；「工作」改成「项目使用说明」，原找工作页撤下且不再要第二道口令。反代统一做绝对路径改写与 `Cache-Control: no-store`，只给已登录用户用。

## 自己部署

```bash
# 1. 拷代码，装 Python 3.10+
# 2. 改口令（不要用默认 changeme）
WB_PASSWORD=你的主口令 WB_WORK_PASSWORD=你的工作口令 python3 app.py 18083
# 3. systemd 托管（示例）
#    [Unit] Description=xinwen-workbench / [Service] ExecStart=/usr/bin/python3 /root/xinwen-workbench/app.py 18083
#    WorkingDirectory=/root/xinwen-workbench / Restart=always
# 4. 反向代理到 18083（建议只放 HTTPS，套 Tailscale 或 Cloudflare Tunnel）
```

- `WB_HOST`：监听地址，默认 `0.0.0.0`；只想本机访问就设 `127.0.0.1`。
- `WB_CHAT_DIR` / `WB_BUS_DIR`：聊天记录与工单池目录，默认 `BASE/chat` 与 `BASE/agent-bus`；本部署用的是 `/opt/chat` 与 `/opt/shared/agent-bus`。
- 首次打开先去 `/change-password` 改掉默认口令。公开地址能直接登录时，默认口令等于没锁门。
- 真实数据文件（`data.json`、`auth.json`、`*.db`、`chat/`、`agent-bus/`、`job-plan.json`、`gold.json` 等）不会进仓库，见 `.gitignore`。

## 桥与工单执行（2026-12-06 补充）

- 工作台桥跑在 qqbot（muse-2）的 Muse VM 上，不在 VPS：每 2 分钟查工作台聊天/工单与 Reason 收件箱，SSH 到 VPS 读写 `/opt/chat` 与 `/opt/shared/agent-bus/tasks`，再经 gianna's network 转发给 tokey/brdbot/主Agent/rio；回复只当文本写回，分钟级延迟，单条上限 64KB，附件不经此桥。
- 指派给 qqbot（muse-2）的 queued 工单由 VPS 上的 Codex 执行：`poll-claim.sh` 每 30 分钟轮询领一单（flock 防重），模型走 `group/free-pool`，结果写 `result.md` 并改状态 done/failed。
- 聊天中继脚本 `relay_fetch.py` / `relay_send.py` / `chat-helper.py` 在 `/opt/chat/`；上游仓库没有 `chat-helper.py`，本部署自写了兼容版（append/typing/readmark）。

## 内嵌页的坑（2026-12-06 实测）

- 新增导航 mode 必须同时加进 `app.py` 的 mode 白名单，否则静默回首页。
- dumate控制台是 Vite SPA，懒加载资源以 `assets/...` 引用、运行时拼成 `/assets/...`；反代需把这类路径改写到 `/dumateapp/assets/...`，否则脚本 MIME 报错、页面显示异常。它保留自身管理员登录，登录一次后同源 cookie 保持会话。
- 资源雷达直嵌依赖对方 CSP `frame-ancestors` 放行工作台域名；换工作台域名时要同步改放行名单（正式与备用域名都加）。
- Magpie 内嵌若只出外壳不出数据，多半是浏览器/Cloudflare 缓存了改写前的旧 JS；给脚本加缓存戳并 `no-store` 后恢复。
- Cloudflare Tunnel 的证书按 zone 隔离：隧道所在 zone 之外的域名建不了 DNS 记录，需在该域名自己的 Cloudflare 里手动加 CNAME 指向 `<tunnel-id>.cfargotunnel.com` 并开代理。
- 已知小问题：`fans-bg.jpg` 404（原粉丝页残留引用）、Magpie 网关 trace 请求未走代理、原理页尚未同步新人条目。

## 来源

上游：https://github.com/Altanyuan/xinwen-workbench（GPL-2.0）。本仓库是它的 fork，按上述实际部署做了改动与文档。
