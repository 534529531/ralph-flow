# 工作原理


本文档解释 ralph-flow 的内部工作机制。

---

## 核心循环

每个工作流都遵循同一个基本循环：

```mermaid
flowchart TD
    Start(["运行 /ralphflow-start"]) --> State["插件创建一个工作流实例"]
    State --> DoPrompt["工具返回 DO 阶段提示词"]
    DoPrompt --> AI["会话执行任务"]
    AI -->|"检测到 done 标记"| DoneTag["session.idle 触发<br/>驱动器检测 done 标记"]
    DoneTag --> HasCheck{"步骤配了<br/>check / check_voting？"}
    HasCheck -->|"否"| Manual2{"手动步骤？"}
    HasCheck -->|"是"| CheckPrompt["创建独立验证会话"]
    CheckPrompt --> AICheck["独立会话验证结果"]
    AICheck -->|"true"| Pass
    AICheck -->|"false"| Fail["引擎递增 fail_count"]
    AICheck -->|"基础设施故障"| Infra["在 check 阶段暂停<br/>continue 只重跑验证"]
    Manual2 -->|"是"| Review2["停下——用户审查"]
    Manual2 -->|"否"| Pass
    Pass -->|"手动步骤"| Review["停下——用户审查<br/>（已通过验证）"]
    Review -->|"批准放行"| Next{"on_pass"}
    Review2 -->|"批准放行"| Next
    Pass -->|"普通步骤"| Next
    Next -->|"on_pass: done"| Complete["实例完成<br/>归档报告，删除实例目录"]
    Next -->|"下一步 id"| DoPrompt
    Fail -->|"未达上限"| DoPrompt
    Fail -->|"达到上限"| Pause["工作流暂停<br/>等待 /ralphflow-continue"]
    Pause -->|用户继续| DoPrompt
```

普通步骤验证是**自动**的：DO 输出 `<promise>done</promise>` 后，idle 驱动自动拉起验证会话，模型不需要调用 `ralphflow_continue`。步骤不配 `check` / `check_voting` 时直接跳过验证（见下方阶段细节）。`ralphflow_continue` 只用于批准手动审查、恢复暂停、接管实例。

### 阶段细节

**DO 阶段**（工作会话）：
1. 工具返回步骤的 DO 提示词（第一步由 `ralphflow_start`，后续步骤由驱动器自动注入）
2. 会话执行任务（写代码、跑命令、产出指定输出）
3. 完成后在最后一行输出 `<promise>done</promise>`
4. 驱动器通过 `session.idle` 事件检测标记

**CHECK 阶段**（独立会话）：
1. 驱动器构建步骤的检查提示词，拉起一个全新的验证会话（`ralph-check` agent：`edit: deny` + `shell`/`bash`: `allow`）
2. 验证者自主探索项目，按检查依据评估工作成果 —— 它完全没看过 DO 阶段的对话
3. 在最后一行返回 `<promise-check>true</promise-check>` 或 `<promise-check>false</promise-check>`
4. 引擎处理结果，要么推进（`on_pass`），要么带失败原因重试（`on_fail`）
5. 验证会话被删除

**跳过验证**：步骤不配 `check` / `check_voting` 时，DO 完成后直接按 `on_pass` 推进，不创建验证会话，通过头显示"跳过对抗性验证"。`manual_step` 默认就走这条路（人工审查即验证）；只有在手动步骤上显式写了 `check` 时，才先跑独立验证、通过后再停下请你审查。

---

## 独立会话验证

CHECK 阶段用**独立会话**验证任务完成情况，杜绝自我审查偏差。

```mermaid
sequenceDiagram
    participant Main as 工作会话
    participant Driver as 驱动器（idle 驱动）
    participant Check as 验证会话

    Main->>Driver: DO 完成（done 标记）
    Driver->>Check: 用检查提示词创建全新会话
    Check->>Check: 独立验证
    Check->>Driver: 返回 通过/失败 + 原因
    Driver->>Main: 注入下一步提示词（或带原因重试）
    Driver->>Check: 自动删除会话
```

### 为什么用独立会话？

- **无自我审查偏差** —— 检查者对实现过程毫无记忆
- **严格验证** —— 只对照检查依据，不迁就 AI"本来想做什么"
- **干净上下文** —— 没有累积上下文软化判断

### 验证者权限

CHECK 阶段默认用 `ralph-check` agent：

| 权限 | 配置 | 说明 |
|------|------|------|
| `edit` | `deny` | **唯一的硬约束**。验证者不能改代码/测试/配置——这条挡住"善意帮修"主路径 |
| `shell` / `bash` | `allow` | **全开**。测试、构建、lint、查看历史……用什么工具链都行（pnpm/bun/mvn/mix 不会被白名单挡），与 opencode 内置 `plan`/`explore` agent 同形。OpenCode 2.5 起工具动作名是 `shell`，旧版 `bash` 由 host 自动映射 |
| `external_directory` | `allow` | 可读取启动时声明的 `extra_dirs`（项目外的源材料） |

**为什么不靠 shell 白名单**：白名单覆盖不全生态（pnpm/bun/mvn/mix…），而且它根本防不住篡改——`npm test` 这种必然放行的命令里跑的脚本想改什么就改什么。真正能挡住篡改的是 `edit: deny`（直接编辑路径）+ 系统提示词（行为约束）。shell 子进程的副作用（缓存、构建产物）不算"验证者修改了文件"，不影响判定。

插件启动时把 `ralph-check` agent 写到全局 `~/.config/opencode/agent/` 并调用 `agent.reload()` 热加载（不碰你的项目）—— 无需手动配置。

如需覆盖，在工作流 YAML 中指定：

```yaml
adversarial_check:
  agent: build                 # 使用其他 agent
  model:                       # 使用特定模型
    providerID: anthropic
    modelID: claude-haiku-4-5
  system_prompt: |             # 给检查者的额外 system prompt
    你是一个严格的代码审查者。
  timeout_ms: 3600000          # 上限 1 小时
```

`model` 字段也接受 `"provider/model"` 字符串。裸模型名（如 `sonnet`）无法解析，会回退到 agent 的默认模型 —— `/ralphflow-doctor` 会警告。模型不存在/未授权时 CHECK 以基础设施故障暂停，失败信息带服务端返回的真实原因。

不配 `model` 时验证模型的解析顺序：验证 agent 的显式配置（如 `agent.ralph-check.model`）→ **工作会话当前使用的模型**（新建验证会话没有历史，不读它会错误地落到 opencode 全局默认）→ 全局默认。

`adversarial_check` 沿子工作流链**逐字段继承**：子工作流里每个填了且有效的字段覆盖父工作流，没填/无效的字段回退到父工作流（再向外直到内置默认）。详见[自定义工作流 · 子工作流里的继承](custom-workflows.md#子工作流里的继承)。

### 基础设施故障 vs 工作故障

如果验证会话本身跑不起来（API 错误、超时、会话创建失败），这**不能**说明工作成果的质量。引擎**不**把它计入步骤失败，也**不**让工作会话回去重做已完成的工作。它在 check 阶段暂停；下一次 `/ralphflow-continue` **只**重跑验证。

---

## 手动审查门

工作流 `manual_step` 里列出的步骤在 **CHECK 通过后**暂停。驱动器和普通步骤一样先自动运行独立验证；通过后它**不**直接推进，而是用 🙋 消息停下会话，让你审查**已验证的产物**。你的 `/ralphflow-continue` 是放行——直接按 `on_pass` 推进（若该步骤未配置 `check`，人工审查即最终验证，`check` 跳过）。check 失败走 `on_fail` 自动重试，不打扰你；你要改，会话就改并再次输出 `<promise>done</promise>`，自动重新验证，通过后再停下等你审查。

---

## 多步骤流程与子工作流

检查通过时，引擎读取 `on_pass` 进入下一步的 DO 阶段。失败时读取 `on_fail` —— 要么带失败上下文重试当前步，要么跳到恢复步骤。

步骤可以用 `workflow:` 代替 `do`/`check` 委托给另一个工作流。父状态被压入每实例的栈；子工作流完成后引擎弹出并推进父级。嵌套上限 5 层，循环由 `/ralphflow-doctor` 检测。

### 失败上下文

步骤失败时，重试的 DO 提示词携带：
- 验证者给出的具体失败原因
- 当前重试次数和 `max_fail_count`

这帮助工作会话去修真正的问题，而不是重复失败的做法。

---

## 中途回退与上下文重置

`on_pass`/`on_fail` 是工作流**作者**预设的静态路由——只有当 CHECK 判定失败时引擎才按图跳。三个常用的运行时场景都不依赖它：

| 场景 | 命令 | 状态机 | 计数 | 换会话 | reason |
|------|------|--------|------|--------|--------|
| 当前步上下文脏了想原地重来 | `/ralphflow-reset` | 不动（停当前步） | **保留**——不赦免，自动刹车仍然真 | 默认换干净会话 | 可选 |
| 已经做到后期，发现前面某步方向错了，要回去重做 | `/ralphflow-rewind` | 倒退到一个**已通过 CHECK**的上游步骤 | 归零 + 清暂停 | 默认换干净会话 | **必填**，跨会话注入新会话首条 DO 提示前 |
| 整个推倒重来 | `/ralphflow-cancel` + `/ralphflow-start` | 销毁实例 | — | — | — |

"换干净会话"的载体由工作流级 `isNewOpen` 决定（v2.10.0，缺省 `false`）：`false`（默认）保持应用内换会话 + TUI 跳转，与 2.9.x 行为一致；`true` 物理新开终端窗口 attach 新会话，开窗失败自动降级为应用内跳转，工作流不断。

### 为什么 rewind 的 reason 必填

旧版 `/ralphflow-reset` 把用户跟 AI 说的"为什么重置"丢在旧会话——新会话冷启动只收到一句"步骤 X 将重新执行"，毫无方向感。rewind 的回退场景更吃这条断点：用户回退到第二步重做技术文档，对模型说"API 假设错了"，这才是第二步重做的关键输入。rewind 把它落到 `reason` 参数、跨会话注入新会话首条 DO 提示前，并随 idle keep-alive 重注入一直保留——新会话冷启动第一眼就带着用户给出的方向，几轮对话后也不会被冲掉。

`/ralphflow-reset` 也顺手补了可选的 `reason`：不传时行为与旧版字节级一致；传了就走同一条跨会话注入路径。

### rewind 的边界

- **目标限定为本工作流里已通过独立 CHECK 的步骤**（用 step records 里 `phase==="check" && status==="passed"` 判定）——回退到没通过过的步骤、未来步骤、当前步都被拒绝，且回退到当前步时指向 `/ralphflow-reset`。记录按产生时所在的工作流名隔离：子工作流里通过的同名步骤不会让父工作流的同名步骤变成可回退目标（2.7.1 之前的旧记录无工作流名，回退为仅按步骤 id 匹配）。
- **回环流程里的"回退"语义**：目标只要求"曾通过 CHECK 且非当前步"，不限在工作流数组里的顺序——带回环（`on_fail` 指回上游）的工作流跑几圈后，可回退目标可能在数组顺序上靠后，此时 rewind 实际是跳到那个步骤重做。这是用户显式发起、且必须给 reason 的操作，语义即"跳到任何曾通过的步骤"。
- **不动下游产物**：插件**不会自动删除**任何已落盘代码/文档/改动。回退说明里明确告诉新会话："按 reason 自行决定保留、调整还是让模型覆盖旧产出"。
- **不支持跨子工作流栈帧回退**：实例在子工作流里（state stack 非空）时一律拒绝——回到父工作流步骤需要决定弹栈到哪一层、把哪几层进度作废，第一版留白；更直接的做法是 `/ralphflow-cancel` 后重新 `start`。
- **paused 实例允许 rewind**：暂停时 `current_phase` 通常是 `do`，回退顺便清掉暂停 + 归零 fail_count——和"用户发现卡死之后决定换个方向重来"的旅程对齐。（对比：`/ralphflow-reset` 在暂停时会**拒绝**并指向 continue——paused 会随状态带进新会话，新会话的空闲驱动对暂停实例静默，看似"没反应"。）

设计细节与历史决策（parentID 撤回、abort 顺序、briefing 头部等）见 `docs/reset-gate-design.md`。

---

## 多实例模型

一个插件进程服务项目的所有会话。每次 `ralphflow_start` 创建一个隔离的**实例**：

```mermaid
flowchart LR
    S1["会话 A"] -->|拥有| I1["实例 loop-...-a1b2"]
    S2["会话 B"] -->|拥有| I2["实例 spec-...-c3d4"]
    I1 --- D1[".../instances/loop-...-a1b2/"]
    I2 --- D2[".../instances/spec-...-c3d4/"]
```

- 一个会话最多驱动一个实例；多个并行会话各驱动各的。
- 驱动器只作用于 `session_id` 与空闲会话匹配的实例 —— 并行会话和验证会话互不干扰。
- 任何会话的 `/ralphflow-continue` 都可接管某个实例（没有会话存活探测，所有权是建议性的）。见 [命令 → 实例模型](commands.md#实例模型)。

---

## 会话事件

插件挂接 opencode 的会话事件来驱动工作流：

| 事件 | 触发时机 | 动作 |
|------|----------|------|
| `session.idle` | 会话响应结束 | 检测 done 标记，驱动工作流 / 保活 |
| `session.compaction.ended` | 上下文压缩完成（2.1+；旧版 `session.compacted` 仍兼容） | 用缓存的 DO 提示词重新驱动 |
| `session.error`（aborted） | 用户中断了运行 | 暂停实例 |
| `session.deleted` | 会话被删除 | 暂停实例（变成孤儿） |

### 标记检测

- `<promise>done</promise>` —— DO 阶段完成（在最后一行或最后 100 字符内检测；代码围栏/行内代码里的忽略）
- `<promise-check>true|false</promise-check>` —— CHECK 结论（必须独占验证者的最后一行）

标记大小写不敏感，容忍空白差异。

---

## 状态管理

每个实例的状态存放在 `.opencode/ralph-flow/instances/<id>/state.json`：

```json
{
  "active": true,
  "workflow_name": "loop",
  "current_step": "loop",
  "current_phase": "do",
  "fail_count": 0,
  "user_task": "...",
  "paused": false,
  "session_id": "<属主会话 id>",
  "instance_id": "loop-260710120000-ab12"
}
```

写入是原子的（临时文件 + rename），损坏/非法文件会被备份而非信任。这些文件由插件管理 —— 不要手动编辑。

中断的 **1.x** 工作流（`ralph-flow.local.md`）会在首次启动时迁移到这个布局。

---

## 日志

每实例事件记录到 `.opencode/ralph-flow/instances/<id>/logs/execution.log`，JSON Lines 格式（10 MB 轮转）：

```jsonl
{"ts":"...","level":"info","event":"workflow_start","workflow":"loop","instance":"loop-...-ab12"}
{"ts":"...","level":"info","event":"step_start","step":"loop","phase":"do"}
{"ts":"...","level":"info","event":"done_detected","step":"loop"}
{"ts":"...","level":"info","event":"adversarial_check_result","stepId":"loop","passed":true}
{"ts":"...","level":"info","event":"workflow_end","workflow":"loop"}
```

完整事件列表见 [命令参考](commands.md#日志事件)。

---

## 文件结构

项目级状态在 `.opencode/ralph-flow/` 下；用户全局配置在 `~/.config/opencode/` 下。

```
<项目>/.opencode/
└── ralph-flow/
    ├── instances/
    │   └── <id>/                   # 每个工作流实例一个目录
    │       ├── state.json          # 工作流状态（勿手改）
    │       ├── state-stack.json    # 子工作流嵌套栈
    │       ├── artifacts-dir        # 本实例产出目录的名字
    │       ├── .do-prompt-cache     # 当前 DO 提示词（保活重注入）
    │       ├── .manual-gate         # 手动审查门已布防（CHECK 通过后停下等你）
    │       ├── .manual-gate-approved # 你已批准，等空闲驱动放行进入下一步
    │       ├── .done-tag-detected   # DO 已完成，等待放行
    │       ├── .adversarial-session # 运行中的验证会话 id（多验证者时是数组）
    │       ├── .check-voting-progress.json  # 多验证者投票进度
    │       └── logs/
    │           ├── execution.log
    │           └── step-records.json
    ├── artifacts/
    │   └── <任务摘要>-<后缀>/       # 交付物 —— 完成后保留
    ├── reports/
    │   └── <id>-final-report.md    # 完成/取消时归档
    └── workflows/                  # 仅本项目的自定义工作流（最高优先级）

~/.config/opencode/                 # 用户全局 —— 不在你的项目目录里
├── agent/
│   └── ralph-check.md              # 验证者 agent（edit: deny + bash 开放，自动写入，带 managed 标记）
├── skills/                         # 自带 skill 同步到这里（自动，带 managed 标记）
└── ralph-flow/
    └── workflows/                  # 全局自定义工作流（所有项目）
```

**工作流解析顺序**是 `项目 → 全局 → 插件内置`。内置工作流（`loop`、`spec`）从插件自己的 `workflows/` 目录解析，因此始终反映已安装版本 —— 绝不拷贝进项目或全局目录（拷贝会导致过期）。项目或全局目录里的同名工作流会遮蔽下层。

**Skill** 不由我们的引擎加载 —— opencode 原生的 `skill` 工具从固定文件位置发现它们。插件自带的 skill（若有）同步到全局 `~/.config/opencode/skills/`（每个带 `.ralph-flow-managed` 标记，你自己的同名 skill 绝不被动），这样你的项目目录保持干净。
