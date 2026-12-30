# OmO (oh-my-openagent) 运行时集成 — 实施方案

> 状态：待评审。
> 目标：把本地已安装的 OmO CLI（5.1.51，senpi 引擎）作为新运行时接入 multica，复用 pi 协议后端，走 BuiltinRuntime 描述符机制。

## 1. 背景与结论

OmO（github.com/code-yeongyu/oh-my-openagent）是 pi 的 fork（引擎 senpi）。multica 已有 pi 系 fork 接入先例 **omp（Oh-My-Pi）**：`BuiltinRuntimes` 注册表一条描述符接入，复用 pi 后端全部逻辑。代码注释明确该机制为"新增兼容 fork = 描述符条目，而非跨栈改动"而设计。

**结论：OmO 按 omp 模式接入，`ProtocolFamily: "pi"`，新增描述符一条。**

## 2. 已验证事实（全部实测，2026-10-30，omo 5.1.51）

1. **事件流兼容**：`omo -p --mode json "<prompt>"` 输出与 pi 协议一致——`agent_start`/`turn_start`/`message_start`/`message_update`（`assistantMessageEvent.type: thinking_delta/text_delta` + `usage`）/`message_end`。pi 后端事件循环对未知事件类型静默忽略（switch 无 default 报错分支、坏行 `continue`），omo 扩展事件（`session_lifecycle`、`entry_appended`、`senpi-task.usage` 等 custom 消息）无碍。
2. **会话语义与 pi 相同**：`omo --session <新路径>` 会创建 JSONL 文件（实测 6660 字节落盘）。**不是** omp 的 resume-only 语义 → 复用 pi 标准会话路径逻辑（`newPiSessionPath` + 文件锁），**不需要** omp 式临时目录分支。
3. **argv 契约**：pi 后端构建的 `-p --mode json [--session <path>] [--model <id>] [--thinking <level>]` omo 全部原生支持（`omo --help` 逐项核对）。
4. **skills 目录**：用户级 `~/.omo/agent/skills`（已确认存在）；项目级 `.omo/skills`（按 omo 约定推断，实施时金丝雀验证）。
5. **模型发现**：`omo --list-models` 输出表格（表头 `provider/model/context/max-out/thinking/images`），`--mode json` 对其无效 → 需写表格解析器，解析失败降级为手动输入（框架已支持该降级路径）。
6. **thinking 词表**：`omo --help` 声明固定词表 `off/minimal/low/medium/high/xhigh/max`，与 pi 家族完全一致。

## 3. 改动清单

### 3.1 后端（Go，server/）

1. **`server/pkg/agent/builtin_runtimes.go`**：`BuiltinRuntimes` 追加描述符：
   ```go
   {
       ID:                "omo",
       ProtocolFamily:    "pi",
       DefaultCommand:    "omo",
       EnvPrefix:         "MULTICA_OMO",
       DisplayName:       "OmO",
       SkillsDir:         ".omo/skills",
       UserSkillsDir:     ".omo/agent/skills",
       LaunchHeader:      "omo (json mode)",
       DefaultExecutable: "omo",
       ProviderLabel:     "omo",
       ModelDiscovery:    discoverOmoModels,
   }
   ```
2. **`server/pkg/agent/models.go`**：新增 `discoverOmoModels`——执行 `omo --list-models`，按行解析表格（跳过表头 `provider model ...`，≥2 列即取前两列 provider/model；列间为多空格分隔，禁用 split 空白时需容错 provider/model 含空格的边界——以"从右侧按固定列数回切"或表头定位列边界实现，解析失败返回错误走手动输入降级）。
3. **MCP 一期决策——不接，fail-fast**：omo 的 MCP 配置体系（`~/.omo/agent/mcp.json` 存在，但项目级路径与格式、与 pi extension 的兼容性均未验证）。一期：
   - `pi.go` `preparePiMcpExtension`：`providerLabel == "omo"` 时跳过生成 pi extension（对齐 omp 分支），且当 `McpConfig` 非空时返回明确错误"OmO 暂不支持托管 MCP 配置（一期）"——宁可报错不可静默注入无效配置（mobilecoder 二期的教训：静默失败最难排查）。
   - `server/internal/daemon/runtime_mcp.go`：两个 MCP switch 暂不加 `case "omo"`（保持 default 空 inventory），前端 MCP 标签页不放开。二期再评估 omo 原生 mcp.json。
4. **thinking.go**：实施时确认 builtin runtime ID 到 thinking 词表的解析链路——若走 pi 家族默认固定词表则零改动；若需显式声明，将 `"omo"` 加进 `thinking.go:979` 的 map（与 omp 同 key 集，omo 词表已实测相同）。`ThinkingRequiresExplicitModel`/`ThinkingLevelRejectedWithoutModel` 不加 omo（omo 与 pi 一样有默认模型解析，行为待 E2E 验证后如需收紧再补）。
5. **自动派生、零改动**（代码已确认按描述符派生）：`agents_probe.go`、`config.go:972`、`daemon.go` 显示名覆盖、`execenv/context.go:330`、`execenv/runtime_config.go:202`、`local_skills.go:135`、`models.go:197` 派生点。
6. **`pi.go` 其余分支**：无改动预期——omo 走标准 pi 路径，`label == "omo"` 不命中任何 omp 专属分支（`label == "omp"` 判断均严格相等）。

### 3.2 单测

7. `builtin_runtimes_test.go`（或就近文件）：描述符字段断言、`BuiltinRuntimeByID("omo")`、probe 命令列表含 "omo"。
8. `discoverOmoModels` 表格解析单测：正常表格、表头跳过、provider/model 含特殊字符、空输出、非零退出。
9. `preparePiMcpExtension` 对 "omo" 的跳过 + MCP fail-fast 单测。

### 3.3 前端（packages/）

10. `packages/core/runtimes/display.ts`：`omo: "OmO"`。
11. `packages/views/runtimes/components/provider-logo.tsx`：OmO logo（首期字母 fallback 可接受）。
12. `packages/views/runtimes/components/runtime-profile-catalog.ts` 与 `packages/core/types/agent.ts`：对照 omp 出现处补条目。
13. `packages/views/agents/components/inspector/thinking-prop-row.tsx`：对照 omp 出现处确认是否需要加 omo。
14. `packages/core/agents/mcp-support.ts`：**不加**（一期无 MCP）。

### 3.4 文档（5 语言 × 2 文件）

15. `apps/docs/content/docs/providers.{,zh.,ja.,ko.,fr.}mdx`：加 OmO 行（runtime 键 `omo`、skills 目录 `.omo/skills`、MCP ✗）。
16. `apps/docs/content/docs/install-agent-runtime.{,zh.,ja.,ko.,fr.}mdx`：加 OmO 行 + 安装段落（官方安装：`curl -fsSL https://get.omo.dev/install.sh | bash`，或 `npm i -g omo-ai`；注意 npm 上同名 `omo` 包是无关包，文档需提醒）。

## 4. E2E 验证计划

1. 重建宿主 daemon 二进制（**必须带版本 ldflags**，版本号 `0.9.0-omo`）+ 重启，确认 runtime 列表出现 OmO。
2. 建 OmO 智能体跑最小任务：事件流（text/thinking delta）、usage 统计、任务完成状态。
3. 指定模型（`--model alibaba-token-plan/glm-5.2` 形态）+ thinking level 传递验证。
4. 会话 resume（二次任务续写）。
5. 模型选择器 catalog 展示（`--list-models` 解析）。
6. MCP fail-fast：给 OmO 智能体配 mcp_config → 保存/运行应得明确报错。
7. 自建 server + 前端重建部署后页面可见性验证（对照 editor-open 的教训：代码完成 ≠ 页面可见）。

## 5. 风险与边界

| 风险 | 应对 |
|---|---|
| omo 迭代极快（5.1.x 每周多版），上游协议漂移 | pi 协议由 senpi 上游维护，兼容性风险同 omp；MinVersion 不设卡（描述符机制无版本门控先例） |
| `--list-models` 表格格式变化 | 解析失败自动降级手动输入 |
| MCP 一期未接 | fail-fast 明确报错，二期评估 omo 原生 mcp.json（`~/.omo/agent/mcp.json` 已存在可参考） |
| 项目级 `.omo/skills` 路径是推断 | 实施时金丝雀验证，不符则修正 SkillsDir |
| omo 特有 RPC host 守护进程（`omo host` 共享 RPC daemon） | 非交互 `-p` 模式不依赖常驻 host；若实测发现孵化常驻进程，参照 mobilecoder reap 经验处理 |
