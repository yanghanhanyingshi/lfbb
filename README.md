# lfbb — VPN Gate 家宽节点清单

自动检测 VPN Gate 的 SSTP(TCP) 节点可用性，用 Cloudflare Worker 实测出口 IP 与住宅/机房属性，筛选出**住宅出口**节点生成订阅清单，供 edgetunnel 之类项目当作「自定义优选 IP / 订阅」使用（链式代理走 SSTP，出口即志愿者家宽）。

> 本仓库复刻自 [hezhanleiok/gate](https://github.com/hezhanleiok/gate)，在其模板基础上按实际部署改了托管、调度、筛选规则与通知。当前线上部署见下文「当前部署」；想自己搭一套的看「快速开始（模板用法）」。

## 当前部署（2026-12-11 起）

- **清单地址（主）**：`https://sstp-check.xinlingmiyu520-99d.workers.dev/lfbb/nodes.txt`
  - 数据 JSON：`https://sstp-check.xinlingmiyu520-99d.workers.dev/lfbb/data.json`
  - 托管方式：本地流水线每 **3 小时**生成清单，写入 Cloudflare KV，由检测 Worker `sstp-check` 的 `/lfbb/*` 路由对外提供。
- **回退地址**：`https://yanghanhanyingshi.github.io/lfbb/nodes.txt`（本仓库 GitHub Pages，仅作回退，不再是主更新通道；GitHub fork 仓库的 schedule 不可靠，实测长期不触发）。
- **使用方式**：edgetunnel 后台（3.lfbb888.bond）自定义订阅模式，自定义优选第 1 行填上面的主清单地址，其余行是手动备用节点。
- **筛选规则**：所有国家；只保留住宅出口（机房不要）；每国最多 **30** 条最快住宅节点；节点名统一 `TG灵风-<国家>-住宅-NN`。国家数与条数随志愿者上下线浮动（典型：候选约 270 → 拨通约 127 → 住宅约 122 → 发布约 73 条）。
- **数据源**：三源合并去重（按出口 IP）——VPN Gate 官方 API（http）+ GeorgeXie2333/vpngate-list-mirror CSV 镜像（jsDelivr）+ fdciabdul JSON 镜像；单源只返回轮换的部分清单，合并后候选约 270 台。
- **通知**：Telegram 机器人 @lingfegjiedian_bot 私聊通知——清单更新失败、恢复时提醒；每次更新有增减时列出新增/移除的节点（节点名、出口 IP、城市）；无变化时安静。
- **检测 Worker**：`sstp-check`（Cloudflare，东京定向），`/check?sstp=vpn:vpn@<host>:<port>` 以 `vpn:vpn` 连入 SSTP，返回出口 IP / ASN / 机房标记 / 延迟。注意：Cloudflare 台北（TPE）机房执行时 `connect()` 会对这类目标误报 TCP Loop，检测必须避开 TPE。

## 特性

- 只用 VPN Gate 的 TCP 节点（其 TCP 端口即 SSTP 端口；注意 SSTP 端口 = 该服 OpenVPN **TCP** 配置的 remote 端口，不是 UDP 端口，也不是默认 443），并发检测；
- Cloudflare Worker 检测真实出口 IP、ASN、机房/住宅属性、延迟；
- 结果自动按国家/地区归类，住宅出口优先；
- 同时产出仪表盘 index.html、结构化数据 data.json、订阅文件 nodes.txt；
- 数据源三级回退/合并；检测整体失败时拒绝发布，不会用空结果覆盖上一份订阅；
- 拨号失败重试一次；上一轮可用节点跨轮保留一轮，减少抖动；
- 所有配置走环境变量 / GitHub Secret，不写死域名。

## 架构

```
定时任务（当前部署：本地每 3 小时；模板用法：GitHub Actions）
  → 三源合并抓取 VPN Gate 节点（官方 API + 两个镜像，按出口 IP 去重）
  → 解析 OpenVPN 配置，筛选 TCP(SSTP) 节点
  → 对每个节点调用检测 Worker：https://<DOMAIN>/check?sstp=vpn:vpn@<host>:<port>
  → Worker 以 vpn:vpn 连入 SSTP，返回出口 IP / ASN / 机房标记 / 延迟
  → 按出口 IP 所在国家/地区归类，只留住宅、每国取最快 N 条
  → 生成 public/nodes.txt + data.json + index.html
  → 发布（当前部署：Cloudflare KV + Worker 路由；模板用法：GitHub Pages）
```

## 快速开始（模板用法）

1. Fork 本仓库。
2. 打开 Settings → Secrets and variables → Actions，新增 Secret：Name 为 `DOMAIN`；Secret 只填检测 Worker 主机名（host），例如 `abc.workers.dev` 或 `check.example.com`；不要写 `https://`、不要写 `/check`，工作流会自动拼成 `https://<DOMAIN>/check?sstp=vpn:vpn@`。
3. 打开 Settings → Pages，把 Source 选成 GitHub Actions（工作流通常也会自动开启，失败时手动配置）。
4. 打开 Actions → VPN Gate Node Check → Run workflow，跑完可访问：订阅 `https://<你的用户名>.github.io/<仓库名>/nodes.txt`；仪表盘 `https://<你的用户名>.github.io/<仓库名>/`。
5. 把订阅地址填入 edgetunnel 后台的「自定义优选 IP / 订阅」。

### 自动更新（模板用法）

- 模板默认不配置定时任务，避免意外消耗。需要时在 `.github/workflows/check.yml` 取消注释：`on: schedule: - cron: '*/30 * * * *'`。
- 注意：GitHub 定时任务最小间隔约 5 分钟，实际通常延迟几分钟、不保证准点；**fork 仓库的 schedule 可能长期不触发**（本仓库实测 14 次运行 0 次 schedule），这正是当前部署改走本地定时 + Cloudflare 托管的原因；仓库连续 60 天没有提交，定时任务会被 GitHub 自动停用；固定时间需写 UTC，例如北京时间 08:00 = `0 0 * * *`。

## 配置项

全部通过环境变量传入。默认值一栏为代码默认；「当前部署」一栏为本仓库线上实际取值。

| 变量 | 默认值 | 当前部署 | 说明 |
| --- | --- | --- | --- |
| `CHECK_WORKER` | 无（必需） | `https://sstp-check.xinlingmiyu520-99d.workers.dev/check?sstp=vpn:vpn@` | 检测地址前缀，必须以 `sstp=vpn:vpn@` 结尾；工作流由 Secret `DOMAIN` 拼出 |
| `DOMAIN` | 无 | — | 仅工作流使用，Secret 形式，值为 Worker 的 host |
| `CHECK_CONCURRENCY` | 32 | 32 | 并发检测数，建议 16–32 |
| `CHECK_TIMEOUT` | 25 | 25 | 单节点检测超时（秒），不建议设太大 |
| `CHECK_DEADLINE` | 1200 | 1200 | 整轮检测总截止时间（秒），超时未完成的节点按失败处理 |
| `MAX_CHECK_NODES` | 0 | 0 | 最多检测多少个节点，0 表示全部，按 Ping 从低到高取 |
| `MIN_SUCCESS_RATIO` | 0 | 0 | 成功率低于该比例时拒绝发布（0–1），0 表示不启用 |
| `MAX_RESIDENTIAL_PER_COUNTRY` | 20 | **30** | 每个国家/地区写入 nodes.txt 的住宅节点上限 |
| `MAX_DATACENTER_PER_COUNTRY` | 10 | **0**（只留住宅） | 每个国家/地区写入 nodes.txt 的机房节点上限 |
| `EDGE_HOSTS / HOSTS_ENTRY` | 内置池 | `3.lfbb888.bond:443` | 自定义优选域名池，逗号分隔，可带端口，如 `a.com:443,b.com:8443` |
| `OPTIMAL_API` | `https://cf.090227.xyz/ct?ips=6&port=443` | 空（禁用） | 优选 API，返回每行一个 IP:端口 或 IPv6，支持逗号分隔多个 |
| `PUBLIC_DIR` | `./public` | `./public` | 产物目录 |
| `VPNGATE_API / VPNGATE_MIRROR` | 官方 API / 内置镜像 | 三源合并 | 数据源，一般不用改 |
| `NODES_URL` | 自动推导 | — | 仅用于日志展示，默认按 GITHUB_REPOSITORY 推导 |

## 产物说明

- **nodes.txt**：每行一个 edgetunnel 可识别条目，格式：`入口域名:端口#TG灵风-国家-住宅-01$sstp://vpn:vpn@节点域名:端口`。规则：备注中的 `#`、`$` 会被剔除以免破坏行格式；每个国家/地区有数量上限（见上表）避免订阅过大；同一链接不会重复出现。
- **data.json**（schema_version = 1）：含 `generated_at`、`source`、统计（`raw_nodes` / `checked` / `success` / `failed` / `countries` / `residential_est` / `datacenter_est`）与按国家归类的节点明细（host、port、出口 IP、城市、ASN、运营商、`is_datacenter`、延迟等）。
- **index.html**：仪表盘页面。

## 本地运行

```bash
python -m venv .venv && . .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
CHECK_WORKER='https://<DOMAIN>/check?sstp=vpn:vpn@' python vpngate.py
```

未设置 `CHECK_WORKER` 时会直接报错并提示如何配置，不会跑出一份坏数据。

## 测试

```bash
pip install -r requirements-dev.txt
pytest        # 含离线端到端测试：本地假数据源 + 假 Worker
ruff check .
```

## 常见问题

- **提示「未配置检测地址」**：没加 Secret `DOMAIN`，或名字写错（区分大小写）。
- **自动启用 Pages 失败（403）**：去 Settings → Pages 手动把 Source 选为 GitHub Actions，再重跑工作流。
- **所有节点检测失败**：先手动打开 `https://<DOMAIN>/check?sstp=vpn:vpn@www.iplocate.io:443`，能返回 JSON 才说明 Worker 正常；否则检查 Worker 是否部署、路由是否过期。若 Worker 执行落到 Cloudflare 台北（TPE）机房，会误报 TCP Loop detected——给 Worker 设定向放置（如东京）避开 TPE。
- **Worker 全部请求异常/节点全红**：流水线会拒绝发布并保留上一次结果，这是预期行为，避免订阅被清空。
- **成功数很少**：VPN Gate 免费节点本身不稳定，Cloudflare 免费套餐 CPU 配额可能不足以完成 SSTP 握手；可先用 `MAX_CHECK_NODES=10` 抽样确认，再考虑换自建检测机。
- **拨通了但发布条数少**：先看漏斗——候选 → 拨通 → 住宅 → 每国上限。机房出口整国会被排除（当前部署 `MAX_DATACENTER_PER_COUNTRY=0`），韩国、日本这类大池会被每国上限截断。
- **客户端批量测速全是 -1**：SSTP 建链约需数秒，批量测速的短超时测不出来，不代表节点不可用；以真实连接 + 出口 IP 查询为准。
- **edgetunnel 后台链式代理「可用性验证」报错**：后台验证接口可能返回 HTML 导致 JSON 解析错误，这是验证环节自身的问题，与节点无关；手动节点请走「自定义优选」加行，不要走链式代理添加。
- **data.json 住宅/机房准不准**：主要依据 Worker 返回的出口 ASN 与 `is_datacenter` 标记（来自第三方 IP 库），仅供参考；标记为「未识别」的节点两者都不满足。

## 已知限制

- VPN Gate 官方 API 单次只返回约 100 个节点的轮换子集；当前部署靠三源合并把候选提到约 270 个，覆盖量仍受源站限制；
- VPN Gate 没有 HTTPS 接口，只能走 http://，部分网络环境可能访问不了；
- 「proto tcp 即 SSTP」是基于 VPN Gate 行为推断的近似：官方 API 没有 SSTP 字段，TCP 端口即 SSTP 监听端口；
- 检测依赖第三方 Worker 与 IP 库，结果不代表节点长期稳定；志愿者节点随时上下线，清单条数会浮动。

## 免责声明

本项目仅用于学习网络协议与自动化流水线。使用者应遵守当地法律法规与 VPN Gate 使用条款，不得用于违法用途；节点由第三方无偿提供，可用性与安全性不做任何保证。
