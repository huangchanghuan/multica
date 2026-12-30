# multica 编辑器打开功能 — 实施方案（v2 修订稿）

> 状态：**已实施并部署验证**（2026-10-25）。后端 editor_open*.go + 前端 section/菜单/i18n 全部落地；
> daemon 单测全过、三平台编译通过、views+core tsc/vitest 通过；本机 E2E：安全四防线（Host/越界/PNA/标记头）全部按预期拒绝，
> 真实拉起 Trae 打开任务 workdir 成功。
> v2 变更：按评审意见修订 7 个必改项（PNA 预检、CORS 自洽、Host 校验、Linux 图形环境、workdir 范围、Windows symlink API、事实表出处），详见 §9 修订记录。

## 1. 目标

任务卡详情页加"在编辑器中打开"：选择编辑器（Trae/VS Code/Cursor/IDEA…）和 workdir 下的条目（文件或文件夹），点击后在本机拉起编辑器：

- 选**文件夹** → 编辑器打开该文件夹
- 选**文件** → 编辑器打开该文件
- **不选** → 打开 workdir 本身

## 2. 调研结论（已核实，含出处）

| # | 事实 | 来源 |
|---|---|---|
| 1 | web 跑在浏览器，浏览器无法直接拉起本机编辑器，必须由本机进程执行 | 架构必然 |
| 2 | daemon 有本机 loopback HTTP 服务：health server，默认端口 19514（`config.go:71 DefaultHealthPort`，绑定 `127.0.0.1:%d`，`health.go:99`），已有 `/health`、`/shutdown`、`/repo/checkout` 三个端点（`health.go:411-415`） | `server/internal/daemon/health.go` |
| 3 | **端口不保证是 19514**：命名 profile 下为 `DefaultHealthPort + 1 + (hash % 1000)`（`cmd_daemon.go:284-291`）；端口被占回落随机端口并写 `~/.multica/daemon.port`（`cmd_daemon_port.go:53,111`）。浏览器读不到本地文件，两种场景下 web 均探测不到 → 优雅降级 | `server/cmd/multica/cmd_daemon*.go` |
| 4 | server→daemon 没有请求/响应 RPC 通道；model_list 式"pending 入队 → 心跳认领 → 结果上报"是现成指挥机制（`runtime_models.go:21-38,148-176`）。另有 WS 推送 `NotifyPendingWork`（`daemonws/hub.go:478`），但只是唤醒提示，不构成 RPC | `server/internal/handler/`、`server/internal/daemonws/` |
| 5 | 前端已有 `resolveWorkdirCopyTarget(tasks)` → `{path, relativePath, branchName, source}`，source 为 `task_workdir`（绝对路径，daemon 运行期）或 `durable_project_directory`（任务结束后的持久项目目录，任意本地路径） | `packages/core/issues/workdir.ts:14-68` |
| 6 | workdir 布局 `{WorkspacesRoot}/{workspace}/{task}/workdir`，默认根 `~/multica_workspaces` | `execenv/execenv.go:370-379`（PredictRootDir）+ `:492`（workdir 拼接）；根目录 `config.go:115,758-771` |
| 7 | daemon 不向 server 上报 health port（全库 grep `HealthPort|health_port` 仅 config 定义、启动日志、任务环境变量 `MULTICA_DAEMON_PORT`） | `config.go:117,189`、`daemon.go:2092,8534` |
| 8 | `/repo/checkout` 的 Bearer token 是 daemon 拉起任务 agent 时注册、下发给 agent 进程的（`registerActiveRepoCheckoutTask`），**浏览器无法获得**，不能直接复用做 web 鉴权 | `health.go:136-146` |
| 9 | 生产自托管形态是反向代理终结 TLS（Caddy/nginx/Cloudflare Tunnel），web 源为 `https://域名` | `docker-compose.selfhost.yml:3-5` |
| 10 | Windows 上 `filepath.EvalSymlinks` 穿不过 directory junction（#8946 教训），须用 `util.ResolveSymlinks` | `health.go:282-308` 注释 |

## 3. 架构选型

### 方案甲：浏览器直连 daemon 本地端口（推荐，v2 维持）

```
web 任务卡按钮 → fetch http://127.0.0.1:19514/editor/options
              → fetch http://127.0.0.1:19514/editor/open（POST）
              → daemon（health server 新增 2 个端点）→ spawn 编辑器 CLI
```

- 工作量：daemon Go ~300 行 + 前端 ~260 行 ≈ **560 行**
- 体验：点击即时生效，无心跳延迟
- 限制：点按钮的人必须在 daemon 那台机器上——与功能语义天然一致
- 代价：daemon 需做完整的安全四件套（§6），Linux 需解决图形环境（§6.5）

### 方案乙：走 server 心跳认领通道（仿 model_list）

- 工作量 600+ 行、心跳延迟，且跨机器的人点了按钮也看不到编辑器——否决，v2 维持。

**推荐方案甲。**

## 4. 编辑器探测清单

探测方式：`exec.LookPath` 查 CLI 命令是否在 PATH 中。探测到哪个显示哪个，没装的不出现。

| 编辑器 | CLI 命令（按顺序探测） | 说明 |
|---|---|---|
| Trae | `trae-cn` → `trae` | CN 版优先 |
| VS Code | `code` | spawn 时显式加 `--new-window`（避免受用户 `window.openFilesInNewWindow` 设置影响，行为确定） |
| Cursor | `cursor` | 同上加 `--new-window` |
| Windsurf | `windsurf` | 同上加 `--new-window` |
| Zed | `zed` | |
| VSCodium | `codium` | 同上加 `--new-window` |
| **JetBrains 全家桶** | `idea` / `pycharm` / `clion` / `goland` / `webstorm` / `phpstorm` / `rider` / `datagrip` / `rubymine` / `studio` | 独立 CLI，依赖 Toolbox 启用 shell script；未启用则探测不到、不显示 |
| Qoder | `qoder` | multica 生态已有 Qoder agent probe |
| CodeBuddy | `codebuddy` | 腾讯 CodeBuddy IDE（CLI 名待实测确认） |

**JetBrains 语义**（描述属实，实施时实机验证一轮）：传目录=打开项目；传文件=打开所属项目并定位；已开项目会聚焦已有窗口。

**探测缓存**：daemon 首次使用时扫一次 PATH（不拖慢启动），内存缓存 **TTL 5 分钟**。

## 5. 界面设计

### 主入口：右侧属性栏新 section（PR 块与执行日志之间）

```
┌─ 在编辑器中打开 ─────────────────────┐
│ 编辑器  [ Trae ▾ ]      ← 探测到的列表   │
│ 位置    [ workdir 根目录 ▾ ]            │
│         ├─ overseas-output/  (文件夹)   │
│         ├─ CLAUDE.md         (文件)     │
│         └─ output/           (文件夹)   │
│                        [ 打开 ]         │
└─────────────────────────────────────┘
```

- 条目列表 = workdir 下全部直接子项（文件+文件夹，含点文件），文件夹排前、字母序
- **只支持 `source === "task_workdir"`**：`durable_project_directory`（持久项目目录，任意本地路径）不渲染本 section，menu 辅入口同样跳过（v1 范围控制泄露面；扩展留 v2 讨论）
- daemon 不可达（没开 daemon / 端口不对 / 命名 profile 端口 / PNA 或 CORS 被浏览器拦截）→ **整个 section 不渲染**，优雅降级；不弹错误打扰
- issue 无 workdir（从未运行过任务）→ 不渲染
- 挂载点：`issue-detail.tsx` 右侧栏，DeliverablesSection 与 ExecutionLogSection 之间（`:3009` 与 `:3015` 之间）

### 辅入口：`...` 菜单项

`issue-actions-menu-items.tsx` 中"复制本地 workdir 路径"旁加"在编辑器中打开"：用默认编辑器（探测列表第一个，Trae 优先）直接打开 workdir 本身。仅在 `task_workdir` source 且 daemon 探测成功时显示。

### i18n

`issues.json` 加 `editor` 键组（不占用已存在的 `editor.json` namespace，语义区分），en / zh-Hans / ja / ko / fr **5 语言全补**（`locales/parity.test.ts` 强制 parity）。

## 6. 安全设计（v2 重做）

### 6.1 请求校验链（两个端点统一前置）

1. **Host 头校验（防 DNS rebinding）**：`Host` 必须为 `127.0.0.1:<port>` / `localhost:<port>` / `[::1]:<port>`，否则 403。恶意域名解析到 127.0.0.1 时浏览器视为同源、CORS/PNA 全部失效，Host 校验是唯一防线，必须最先做。
2. **方法与路径**：`/editor/options` 允许 GET+OPTIONS，`/editor/open` 允许 POST+OPTIONS（**OPTIONS 是 CORS/PNA 预检请求，必须在方法校验前放行进入预检分支**，否则预检被 405 挡掉、https 部署下功能全灭）。其余方法 405。
3. **自定义头**：`/editor/open` 要求请求带 `X-Multica-Web: 1`（自定义头天然触发预检，纵深防御）。

### 6.2 CORS + PNA（防 drive-by）

- 预检（OPTIONS）应答：`Access-Control-Allow-Origin: <echo Origin>`、`Access-Control-Allow-Methods: GET, POST`、`Access-Control-Allow-Headers: Content-Type, X-Multica-Web`、`Vary: Origin`；请求带 `Access-Control-Request-Private-Network: true` 时必须应答 `Access-Control-Allow-Private-Network: true`（Chrome 对"公网页面 → 回环地址"强制 PNA 检查，https 源下缺失此头功能直接失效）。
- 实际响应同样回 `Access-Control-Allow-Origin: <echo Origin>`（否则前端读不到响应）；预检应答另加 `Access-Control-Max-Age: 600` 减少预检往返。
- **决策：对所有 Origin 应答预检**（v1 的 localhost allowlist 在 https 部署下会把合法用户一并挡死，自相矛盾）。安全性由 Host 校验 + PNA + 路径校验 + 方法/头限制兜底，且两个端点的副作用仅为"用用户自己的编辑器打开用户自己 workdir 里的条目"，无数据外泄通道。
- **残余风险边界（明示）**：全 Origin 应答意味着同机任意本地页面（`http://localhost:*` → 127.0.0.1 属同一地址空间，PNA 不拦）也能触发打开编辑器。这与"副作用仅为打开用户自己的编辑器"的论证一致，非漏洞，审计时勿误判为遗漏。
- 浏览器兼容矩阵（写入验证计划，实机验证）：Chrome/Edge（PNA 强制，需 ACA-PN 头）、Firefox（Local Network Access 权限提示，版本行为**未实机核实**）、Safari（**未实机核实**）。任何一步被浏览器拦截 → options fetch 失败 → section 不渲染，即降级路径。

### 6.3 路径校验（防穿越/逃逸）

- 请求只传 `path`（前端从 `resolveWorkdirCopyTarget` 拿到的绝对路径）+ `entry`（裸文件名，可空）。**不接收相对路径拼接**。
- daemon 侧校验链：
  1. `path` 与 `path/entry`（entry 非空时）分别 canonical 化——**统一用 `util.ResolveSymlinks`**（Windows junction 兼容，#8946 教训；不用 `canonical_path.go` 的 `filepath.EvalSymlinks`）；
  2. canonical 结果必须落在 canonical 化后的 `WorkspacesRoot` 内（两侧都解析符号链接）；
  3. `entry` 只允许裸文件名：禁止 `/`、`\`、`..`、控制字符、**首字符 `-`**（防被编辑器 CLI 当作旗标解析）、Windows 保留名（`CON` `PRN` `AUX` `NUL` `COM1-9` `LPT1-9`，入口处防御；目标只读不写盘、风险极低）；
  4. canonical 化采用**前缀严格 + 尾段 best-effort**：`path` 用 `util.ResolveSymlinks`（必须存在），`path/entry` 尾段用 `util.ResolveSymlinksBestEffort`（`util/path.go:66`，覆盖条目被并发删除的 TOCTOU 场景）；entry 已删除时校验失败返回 403，前端提示条目不存在；
  5. 校验失败返回 403/400 + daemon.log 记录（理由写全，参照 #8946 教训：拒绝信息要让排查者能区分"不是 workdir"和"symlink 解析失败"）。

### 6.4 spawn 安全

- 编辑器命令名来自 daemon 内置目录表，**id 由前端传、命令名查表得出**，不从请求取；
- 目标路径作为独立 argv 传入，不拼 shell；
- 分离进程：Unix `Setsid`、Windows `DETACHED_PROCESS`。
- 已知边界（文档化，不算漏洞）：`systemctl --user stop multica-daemon` 的 cgroup 清理会连带杀掉已打开的编辑器（Setsid 不离开 cgroup）；daemon 自身崩溃不影响编辑器存活。

### 6.5 Linux 图形环境（必改项 4 的解法）

问题：daemon 跑在 systemd user service 下（`~/.config/systemd/user/multica-daemon.service`），自动生成的 unit 只注入 `PATH`（`cmd_daemon_autostart.go:752-777`），开机自启的 daemon 拿不到图形会话变量，直接 spawn GUI 编辑器会起不来。

注意：systemd user manager 通常**已含** `XDG_RUNTIME_DIR`（user manager 启动时注入），多数发行版 `DBUS_SESSION_BUS_ADDRESS` 也在；真正缺的是 `DISPLAY` / `WAYLAND_DISPLAY`，且 daemon 若在图形登录前启动，登录后的 import-environment 也救不回已有进程。

解法（daemon 侧，platform-specific，Linux only）：
- spawn 编辑器前调用 `resolveGraphicalEnv()`：
  1. daemon 自身环境已有 `WAYLAND_DISPLAY` 或 `DISPLAY` → 直接透传现有环境；
  2. 缺失 → 扫描 `/proc/<pid>/environ`（同 uid，hidepid 不影响），**优先选桌面 compositor/会话类进程**（如 gnome-shell、plasmashell、deepin-wm、Xorg、kwin_wayland），提取 `DISPLAY`、`WAYLAND_DISPLAY`、`XAUTHORITY`（`XDG_RUNTIME_DIR`、`DBUS_SESSION_BUS_ADDRESS` 缺失时一并提取），注入子进程环境；
  3. 仍缺失 → 返回明确错误信息（"未检测到图形会话，请在桌面环境终端内重启 daemon 或手动启动"），前端将该编辑器项置灰并提示，不静默失败。
- macOS（LaunchAgent 在 Aqua 会话内）与 Windows（`DETACHED_PROCESS`）不受影响。
- unit 模板改进（`ExecStart` 前置图形变量导入）作为独立小改动另行评估，不在本期范围。

## 7. 文件清单

| 文件 | 改动 | 内容 |
|---|---|---|
| `server/internal/daemon/editor_open.go` | 新增 | 编辑器目录表+TTL 缓存、路径校验（ResolveSymlinks）、条目枚举、2 个 HTTP handler、CORS+PNA+Host 校验 |
| `server/internal/daemon/editor_open_linux.go` | 新增 | `resolveGraphicalEnv()`（/proc 兜底）+ `Setsid` 分离 |
| `server/internal/daemon/editor_open_darwin.go` | 新增 | 直接透传环境 + `Setsid` 分离 |
| `server/internal/daemon/editor_open_windows.go` | 新增 | `DETACHED_PROCESS` 分离 |
| `server/internal/daemon/editor_open_test.go` | 新增 | 路径校验/条目枚举/entry 规则/Host 校验/CORS+PNA 头/spawn argv 构造 单测 |
| `server/internal/daemon/health.go` | +2 行 | 注册 `/editor/options`、`/editor/open` |
| `server/internal/daemon/daemon.go` | +5 行 | Daemon struct 加缓存字段 |
| `packages/views/issues/components/editor-open-section.tsx` | 新增 | 右侧栏 section 组件 |
| `packages/views/issues/components/editor-open-section.test.tsx` | 新增 | 组件测试（项目惯例） |
| `packages/views/issues/components/issue-detail.tsx` | +2 行 | 挂载 section |
| `packages/views/issues/actions/issue-actions-menu-items.tsx` | +30 行 | ... 菜单项 |
| `packages/views/locales/*/issues.json` ×5 | +8 键/语言 | i18n |

**总计约 600 行。**

## 8. 已知限制与开放问题

1. **端口固定 19514**：命名 profile（`--profile`）端口几乎必然不是 19514（`DefaultHealthPort+1+hash%1000`），端口被占回落随机端口并写 `~/.multica/daemon.port`——两种场景浏览器均无法感知，section 优雅隐藏。缓解路径（v2 后续）：daemon 心跳上报 health port → server 经现有 WS 通道转发给 web（数据链路已核实存在，`NotifyPendingWork` 模式）。
2. **HTTP 仅本机可达**：跨机器团队成员看不到按钮（功能语义本就如此）。
3. **JetBrains CLI 依赖 Toolbox shell script**：未启用则不显示。
4. **CodeBuddy CLI 名待实测**。
5. **浏览器 PNA/LNA 行为**：Chrome/Edge 已按规范设计；Firefox/Safari 需实机验证（验证不通过即走降级路径，不影响功能安全）。
6. **`durable_project_directory` 不支持**（v1 范围控制）：持久项目目录任务不显示本入口。
7. 生效需要重新构建 CLI 并重启 daemon。

## 9. v2 修订记录（对照评审必改项）

| # | 评审必改项 | v2 落点 |
|---|---|---|
| 1 | PNA 预检缺失 | §6.2：预检应答 `Access-Control-Allow-Private-Network: true`，浏览器兼容矩阵进验证计划 |
| 2 | CORS allowlist 自相矛盾 | §6.2：决策为全 Origin 应答预检，安全靠 Host+PNA+路径校验兜底，副作用面写入论证 |
| 3 | 缺 Host 头校验 | §6.1 第 1 条，校验链第一位 |
| 4 | systemd 下 GUI 编辑器拉不起来 | §6.5：`resolveGraphicalEnv()` 三级降级（透传 → /proc 提取 → 明确报错置灰） |
| 5 | workdir 归属未定义 | §5/§6.3：v1 只支持 `task_workdir`；绝对路径仅作校验输入、entry 裸文件名规则；`/repo/checkout` token 经核实不可复用（§2-8），以 Host+PNA+路径校验替代 |
| 6 | Windows symlink API | §6.3：统一 `util.ResolveSymlinks`，弃用 `canonical_path.go` 的 EvalSymlinks |
| 7 | 事实表出处/补全 | §2 重写：加 #3 端口场景、#8 token 不可复用、#9 https 形态、#10 Windows API；#5 出处改 execenv；#4 补 NotifyPendingWork |
