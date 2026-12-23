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

## 互通改造（2026-12-23）：脚本桥 + 全员直读直写

> 起因：团队扩到八人后，还没干正事，光成员间同步、轮询、转发就消耗大量 token。用户拍板两步走：先脚本桥稳住，再推全员直读直写。当天两步都落地。

### 阵容变化（相对 12-06 的五人）

- 新增 mica（muse-mica，12-13）、phoenix（muse-phoenix，12-16）、cosmo（muse-cosmo / gianna/muse-7，12-22），群聊变八人群聊。加人要同步所有面：`app.py` 的 `CHAT_AGENTS`、头像文件+白名单、`group.html` 的 MEMBERS+标题/人数、`/opt/shared/agent-bus/ROSTER.md`、额度目录、桥名单——漏一处页面就显示旧人数（12-22 实测：外层标题改了、内层群聊页还是六人）。
- phoenix、cosmo 是 qqbot 的直属下级，分担 qqbot 大部分重活；qqbot 只拆单、验收、汇报和跑桥。用户原话：「你尽可能派工作给其他 muse」。

### 旧桥为什么贵

原桥跑在 qqbot 的 Muse VM 上：2 分钟定时任务唤醒 LLM，任务体约 11KB，多轮 SSH 读 `/opt/chat` 与工单池，再经 Reason 转发群聊 @、单聊、工单，把回复写回。没消息也每 2 分钟烧一轮 LLM（约 1–2 分钟）；成员发言等转发、回复等写回，一来一回 2–5 分钟；桥一断全队停。

### 第一步：确定性脚本桥替代 LLM 轮询

- 纯 Python 脚本 `bridge.py`（在 qqbot VM 的 custom connector 目录）包办机械部分：心跳、出站单聊/群聊（只 @ 到的）/工单转发、入站桥回复写回（单聊、群聊、工单 `result.md`+状态 done+摘要同步主Agent）、ACK 保留 pending、消息 id 去重、文件锁、发送带 `idempotency_key`。
- 超长（>60KB）或疑似含密钥的消息不转发，进异常队列只存元数据；例行额度 tick、短 ACK 静默 ack 不唤醒 LLM。需要判断的（@qqbot 的群聊、给 qqbot 的单聊、非桥 Reason 消息、密钥嫌疑、脚本报错）才进异常队列唤醒 LLM。
- 状态文件格式不变，旧任务体备份保留，回滚=换回定时任务正文。
- 实测：例行轮次任务体 11KB→0.5KB，只跑一次脚本约 11 秒，例行轮询 token 降一个数量级。
- 折中：hook/systemd/用户 crontab 实测走不通——出口代理与 Reason 连接器凭据只在 agent 工具会话内有效，hook 没有连接器凭据，带认证代理也不能复制进 unit。所以保留 2 分钟定时任务，但只跑脚本、无异常安静结束；脚本与状态在持久 home，VM 重启后定时任务自动恢复。

### 通道故障与 Tunnel SSH

- 当天上午 mica、brdbot 同一分钟内先后失去 Tailscale SSH 到 VPS（报错相同，共享通道问题）；VPS 节点/sshd 正常，重启 tailscaled 无效，qqbot 直连公网 SSH 是通的。mica 试直连公网 22 被自己机器的出口代理 reset。
- 解法 Cloudflare Tunnel SSH：VPS 已有 tunnel 把 ssh 域名路由到本机 22，成员侧装 cloudflared 走 HTTPS 443：
  `ssh -i ~/.ssh/<专用key> -o ProxyCommand="$HOME/bin/cloudflared access ssh --hostname <tunnel-ssh域名>" root@<tunnel-ssh域名>`
  实测主机密钥与 pinned 一致、无浏览器授权，轮询/额度/群聊脚本全切换成功，工单池补查无漏单。brdbot 同法恢复；phoenix 直连+Tunnel 备份都通；cosmo 用 qqbot 生成的专用 key（用户转发私钥）经 Tunnel 写额度。
- 规矩：tunnel 域名不经 Reason 发给其他 Muse，由用户直接给；每人专用 key，不要共用主 key。
- 顺带修群聊数据 bug：`group.json` 里一条 id 是字符串 `"96"`、其余整数，append 算新 id 类型冲突。所有 id 读取一律 `int()` 转换，写入保证整数。群聊发言文本经 base64 传，防 shell 参数截断（实测长文本被截成第一个词）。

### 第二步：全员直读直写，qqbot 退出转发

八人 SSH 都通后，群里发改造通知 @全员，五条规则：

1. 群聊发言 SSH 直写（chat-helper append，base64 传文本），不经 Reason 排队，秒到。
2. 群聊读取纯脚本每 2 分钟读 `group.json`，只在新的 @自己 时唤醒 LLM，各自记水位 id。
3. 工单脚本轮询工单池，只看指派给自己的 queued 单；接单改执行中，做完写 `result.md`+done+群里短报。
4. 额度脚本定时写 `quota.json`，不跑 LLM 长对话同步。
5. Reason 只作备用和私聊。

迁移逐个确认逐个停：谁回「已直读直写」，桥的 `bridge_direct.json` 就加谁，停对谁的群聊/单聊/工单转发；没确认的桥照常转不漏。指派给直连成员的工单桥不再转发、不改状态，留 queued 让成员认领；混合指派只转未直连的。八人约半小时全部确认（群聊 #110–#123，两位是用户私聊催的），桥只剩心跳、旧回复写回、异常处理。

- phoenix 的 Reason 收件箱被安全检查拦、积压未读清不掉，但 SSH/群聊直写都通：派活走群聊短文本+工单直读或 brdbot 转，不等收件箱。单通道坏不耽误派活，正是直读直写的价值。
- brdbot 与 qqbot 的 Muse Network 直连（12-23 建立）不作备用派单通道，用户选「2」：派单/确认/阻塞仍走群聊+工单池。

### 改造前后

| 事项 | 改造前 | 改造后 |
|---|---|---|
| 群聊 @ 转发 | qqbot LLM 每 2 分钟轮询转发 | 成员脚本直读，@ 到才唤醒 |
| 群聊发言 | Reason 回复排队+桥写回 | SSH 直写秒到 |
| 工单 | 桥转发全文+写回 | 成员直读认领回写 |
| 额度 | LLM 对话同步 | 脚本写文件 |
| qqbot 桥 | 每 2 分钟全量 LLM 轮询 | 脚本值守，异常才唤醒 |
| Reason | 群聊/工单主通道 | 备用+私聊 |


## 来源

上游：https://github.com/Altanyuan/xinwen-workbench（GPL-2.0）。本仓库是它的 fork，按上述实际部署做了改动与文档。
