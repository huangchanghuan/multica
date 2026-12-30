# 方案：Agent 级 Prompt 前缀（让指定 agent 默认触发 OmO ultrawork）

状态：待评审
日期：2026-10-31

## 1. 背景与目标

omo 的 ultrawork（ulw / mass ulw / ulw research 等变体）靠**逐条 user message 的关键词检测**激活，没有"默认开启"的配置开关（二进制与 schema 均已确认）。

当前 multica 场景下的触发现状：

| 场景 | 触发层级 | 可靠性 |
|---|---|---|
| 直传任务，描述带 ulw | omo 引擎 directive 检测 | 可靠 |
| 指派任务（issue 全文经 `multica issue get` 运行中拉回） | agent 层技能路由（模型读到 ulw → 主动加载 ulw-research 技能） | 依赖模型判断，非引擎保证 |
| Agent 的 Instructions | 写入 AGENTS.md（运行时简报文件） | **不参与** user message 检测，无法触发 |

目标：给 agent 增加一个可选的 **prompt 前缀**，使绑定的 agent 在 multica 里发起的每条任务消息都带上 `ulw` 类关键词，实现引擎级、无需手打关键词的 ultrawork 触发。用户随后可建专用重活 agent（如"小天-ulw"）绑定该前缀，普通 agent 不受影响。

## 2. 方案选型

**采用：通用 `prompt_prefix` 字符串字段（agent 级）。**

- 备选 A（采纳）：`prompt_prefix string`，daemon 在 user message 前拼接。灵活（`ulw ` / `mass ulw ` / `ulw research ` 任意变体）、语义直白、所有 runtime 通用（对不认识该关键词的 runtime 就是一段无害的前缀文本）。
- 备选 B（否决）：布尔 `ultrawork` 字段仅对 omo 硬编码拼 `ulw `。语义窄，变体无法表达，每加一个 runtime 特性都要重新设计字段。
- 备选 C（否决）：bashrc 别名 `omou`。daemon 直接 exec 二进制不经过 shell；prompt 走 stdin，argv 拼接接不住。
- 备选 D（否决）：Instructions 里写"始终用 ultrawork"。简报进 AGENTS.md 文件，不进 user message 检测通道，形似神不似。

## 3. 字段设计

```
prompt_prefix text, default ''   -- agents 表新列
```

- 空串 = 不拼接，存量 agent 行为零变化
- 服务端校验：trim 后 ≤ 64 字符；允许任意文本（不限定关键词，避免硬编码业务词）
- 前端在 agent 设置页展示为"Prompt 前缀（高级）"，placeholder 提示：`如 "ulw " — OmO 运行时用于默认触发 ultrawork`

## 4. 链路改动（对照 custom_args 既有路径）

1. **DB migration**：`server/migrations/1XX_agent_prompt_prefix.{up,down}.sql`，agents 表加列。
2. **服务端**：
   - agent 实体/DTO 加 `PromptPrefix`，create/update API 透传并校验（长度、trim）
   - claim 端点的 AgentData 载荷（`server/internal/daemon/types.go` 的 `AgentData`）加 `prompt_prefix,omitempty`
3. **daemon**：
   - `types.go` `AgentData` 加字段
   - `internal/daemon/prompt.go`：在任务 prompt 的**统一出口**处拼接（见 §5 决策点），前缀与正文之间以换行分隔，避免破坏既有 prompt 开头语义（`You are running as a local coding agent...`）
4. **前端**：agent 创建/编辑表单 + 详情页展示字段（`packages/views` agents 设置 tab，紧邻 thinking_level / custom_args 等既有高级项）。
5. **文档**：agents 相关文档页补一句说明。

## 5. 关键决策点（需评审确认）

### D1：前缀拼在哪些消息上？

ulw 引擎检测是**逐条 user message** 的。一个任务的完整生命周期可能有多条 user message（首轮 + 评论触发 turn）：

- **P1（推荐先做）**：只拼任务首轮 prompt。若实测发现 resume 后的后续 turn 会"掉出"ultrawork 流程，再升级到 P2。
- **P2**：所有 user turn（含评论触发、handoff）都拼。保证持续，但评论区轻量交互也进重型流程，token 成本不可控。

**实施前置金丝雀**：手动验证 ultrawork 状态是否跨 turn 持久——同一会话首轮带 `ulw` 触发后，resume 并发一条普通消息，观察 ultrawork 流程（质量门/worker 派生）是否延续。结论决定 P1/P2。

### D2：指派模式下的效果边界

前缀拼在首轮指路 prompt 开头（`ulw\nYou are running as...`），引擎检测命中 → 引擎级 directive 激活。但**任务全文仍是运行中拉取的**，ulw 对任务内容的语义由 omo 侧的 ultrawork 流程自行消化——与用户手动在 issue 描述里写 ulw 相比，触发保证更强（引擎级 vs 技能路由级）。

### D3：多 runtime 行为

字段通用，但对不认识关键词的 runtime，前缀只是消息开头的一小段文本。为避免困惑：前端文案注明"主要用于 OmO 运行时"；不做 runtime 白名单校验（保持字段通用性，成本高于收益）。

## 6. 测试计划

- daemon 单测：prompt 出口拼接（有/无前缀、多任务类型：指派/直传/评论触发）、前缀含换行的防御
- 服务端单测：字段校验（超长、trim）、claim 载荷透传
- 端到端金丝雀（本机）：
  1. 建 test agent 绑定 `prompt_prefix = "ulw "`，直传普通任务（描述不带 ulw）→ 事件流应出现 ultrawork 激活特征（plan-consultant / 质量门）
  2. 同 agent 指派 issue 任务 → 同上
  3. 对照：无前缀 agent 同任务 → 无 ultrawork 特征
  4. D1 金丝雀：首轮触发后 resume 普通消息，观察持久性
- 本地部署验证后提交

## 7. 风险

- **成本**：ulw-research 级任务单次可达 2M+ tokens（已有实例）。缓解：字段是 agent 级 opt-in，重活专用 agent 与日常 agent 分离。
- **语义污染**：前缀文本会出现在 agent 看到的消息里；小前缀（≤ 64 字符）影响可忽略。
- **后续 turn 掉出 ultrawork**：见 D1，以金丝雀结论定 P1/P2。

## 8. 工作量

后端 migration + 字段 + daemon 拼接 ≈ 半天；前端表单 ≈ 2 小时；测试与金丝雀 ≈ 半天。合计约 1 天。
