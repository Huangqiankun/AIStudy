# Day 43 — 最小 Coding Agent Harness 如何形成可验证闭环

> 章节 `vendor/ai-agent-book/book/chapter5.md` § Coding Agent 的整体流程、Harness 工程在 Coding Agent 中的实践（第 84–170 行）
> 实验 `vendor/ai-agent-book/chapter5/coding-agent/`
> 备课日期 2026-12-01 ｜ 授课日期 2026-12-01 ｜ 状态 ✅ 已完成

本文件是分步教学材料，不一次性贴入对话。45 分钟为参考，可跨会话；没有实际运行和理解检查时，不填完成状态。

## 1. 建立概念：是什么，为什么需要

**本课只回答**：为什么 Coding Agent 不能只会生成代码，而必须由 Harness 把“理解任务 → 调工具改代码 → 执行验证 → 根据反馈纠正 → 满足条件后停止”连成闭环？

**类比**：Coding Agent 像 Android 的 `Looper.loop()` 加一组受控的 `Handler`。Model 决定下一条消息该做什么；Harness 像 Looper、消息分发和运行时边界，负责提供可调用动作、真的执行动作、把结果送回去，并决定何时继续或停止。类比边界是：真实 Coding Agent 的下一步不是固定回调代码，而是模型基于上下文动态选择。

**最小概念**：代码生成器只产出文本；Coding Agent 还必须能观察仓库、修改文件、运行命令，并把测试或错误反馈带回下一轮。工具让它“能做事”，迭代循环和验证信号让它有机会“知道刚才是否做对并纠正”。最终回答本身不是完成证据。

```text
任务 + 项目上下文
       │
       ▼
     Model ──提出工具调用──▶ Harness ──执行──▶ 文件 / Shell / 测试
       ▲                         │                    │
       └────下一轮上下文─────────┴────工具结果────────┘
                    │
          无工具调用或达到迭代上限
                    ▼
               停止 / 报告
```

**实验全景预告**（只说明路线，不揭示结果）：

- 要完成的任务：在系统临时目录创建一个很小的 Python 折扣计算模块和 `unittest`，并由 Agent 运行测试验证。
- 学员会亲自运行：先离线核对工具集，再用本机 Ollama 的 `qwen2.5-coder:14b` 跑基线；随后只把最大迭代轮数改为 1，运行同任务的对照。
- 会得到的产物：终端中的模型文本、工具调用、工具执行结果、迭代计数与停止状态，以及两个隔离临时目录里的代码和测试文件。
- 结束时要能回答：工具“存在”、工具“被调用”、验证“被执行”、结果“回到下一轮”、任务“真正完成”分别要看什么证据。

**确认问题**：如果模型一次就写出了看起来正确的 `discount.py`，但 Harness 没有执行测试，你会把它归为“代码已经生成”还是“任务已经验证完成”？为什么？

## 2. 实验前预测

- 任务与输入：创建 `discount.py`，实现 `discounted_price(total, rate)`；创建 `test_discount.py` 覆盖正常值、零折扣和非法折扣率；实际运行 `python -m unittest -v`，仅在通过后报告完成。
- 固定条件：provider=`openrouter`（只借用 OpenAI 兼容客户端）、base URL=`http://localhost:11434/v1`、model=`qwen2.5-coder:14b`、同一任务文本；不使用真实云端 API Key。
- 观察点：模型提出了哪些工具调用；文件是否真的写入；测试命令是否真的执行；测试结果是否作为 tool message 进入下一轮；最终停止是模型不再调用工具还是达到轮数上限。
- 预测问题：基线允许 6 轮、对照只允许 1 轮时，你预测两边会分别停在哪个证据阶段？理由是什么？
- 学员预测：最初预测 6 轮可能走到代码生成、验证和后续流程；1 轮可能只到工具请求，“肯定不会走到最后”。经提示后补充：一轮响应可能提出并执行多个工具，但通常没有下一轮就无法让模型读取结果并收尾。看到基线第一轮即结束后，进一步预测把上限改为 1 不会改变轨迹，因为相同的无结构化 `tool_calls` 分支会主动 `done`。

## 3. 运行实验

讲师已在 2026-12-01 运行 `python -m uv run --extra ch5 python main.py --help` 核实 CLI，并用 `--list-tools` 从系统临时目录完成离线预检；这不等于已运行目标实验。正式实验由学员在 PowerShell 中亲自运行，一次只给当前步骤的一个代码块，等待真实输出后再给下一步。

每条正式实验命令在给学员前，先做简短的概念拆解：

- 输入/读取：本机教材工程提供的 Agent 入口、临时工作目录、任务文本和模型连接参数。
- 处理/筛选：Harness 把 16 个工具定义发给模型，执行模型选择的工具，把结果加入消息，再决定是否进行下一轮。
- 输出/用途：观察工具调用、执行结果、迭代次数和文件/测试产物，分别核对“请求、执行、回传、使用、完成”。

**步骤 A：环境准备**

```powershell
$d43Root = Join-Path $env:TEMP 'AIStudy-d43-baseline'
New-Item -ItemType Directory -Force -Path $d43Root | Out-Null
Set-Location $d43Root
$env:NO_PROXY = 'localhost,127.0.0.1,::1'
$env:PYTHONUTF8 = '1'
$env:PYTHONIOENCODING = 'utf-8'
$env:OPENROUTER_API_KEY = 'ollama-local-placeholder'
```

这里的 `OPENROUTER_API_KEY` 只是本地兼容客户端要求的非空占位值；请求由 `--base-url` 指向本机 Ollama，不发送到 OpenRouter。

**步骤 B：核对 CLI 与工具集**（收到步骤 A 的输出后再给）

```powershell
python -m uv run --project 'F:\AIStudy\vendor\ai-agent-book' --extra ch5 python 'F:\AIStudy\vendor\ai-agent-book\chapter5\coding-agent\main.py' --list-tools
```

**步骤 C：运行基线**（收到步骤 B 的输出并完成预测后再给）

```powershell
python -m uv run --project 'F:\AIStudy\vendor\ai-agent-book' --extra ch5 python 'F:\AIStudy\vendor\ai-agent-book\chapter5\coding-agent\main.py' --provider openrouter --model 'qwen2.5-coder:14b' --base-url 'http://localhost:11434/v1' --max-iterations 6 --no-color -p '在当前目录创建 discount.py，实现 discounted_price(total, rate)：rate 必须在 0 到 1 之间，否则抛出 ValueError；再创建 test_discount.py，用 unittest 覆盖正常折扣、零折扣和两个非法边界。实际运行 python -m unittest -v；只有测试通过后才报告完成。'
```

**准备观察什么**：不预设固定工具顺序或轮数；记录 `Calling tool`、执行结果、真实测试输出、`Iterations`、`Tool calls`、是否出现 `max iterations`，并在目录中核对实际文件。

**真实证据（2026-12-01，学员 PowerShell 实跑）**：

- 临时目录：`C:\Users\Administrator\AppData\Local\Temp\AIStudy-d43-baseline-20261201-151017`。
- `--list-tools` 离线输出 16 个注册工具，包含 `Write`、`Bash`、`Read`、`Edit` 等；这只证明候选工具存在。
- 6 轮基线连接到本机 `http://localhost:11434/v1`，实际模型为 `qwen2.5-coder:14b`。
- 模型正文打印了两段 `Write`、一段 `Bash` 和一段 `TodoWrite` 风格 JSON，但 CLI 汇总为 `Iterations: 1`、`Tool calls: 0`，没有 `Calling tool`、工具执行结果或真实 `unittest` 输出。
- 独立文件系统检查为 `discount.py exists: False`、`test_discount.py exists: False`，因此没有写入副作用，也没有可核对的测试执行。
- CLI 虽显示 `Task completed`，但这只是程序走到无结构化调用的完成显示分支，不是业务完成证明。

## 4. 逐段读真实轨迹

每次只展示一个片段，等学员解释后继续。以下区域只在实际运行后填写；自造例子必须单独标为“示意”。

| 片段 | 真实摘录 / 证据字段 | 模型看见什么或决定什么 | 程序执行什么 | 学员解释 |
|---|---|---|---|---|
| 请求 | 同一任务、16 个候选工具、`qwen2.5-coder:14b`；模型正文出现工具风格 JSON | 模型生成了想调用 `Write` / `Bash` / `TodoWrite` 的普通文本 | 尚未进入工具执行分支 | 起初用正文里的 `TodoWrite status=in_progress` 说明未完成；随后修正：它也是未执行的模型文本，不能作为 Harness 状态 |
| 工具执行 | `Tool calls: 0`，无 `Calling tool` / complete 事件 | 没有证据表明模型发出了协议级调用 | `tool_calls_data` 为空，`tool.execute()` 未运行 | 以 `Tool calls: 0` 和缺少执行结果作为更强证据 |
| 下一轮请求 | `Iterations: 1`，第一轮后直接结束 | 模型没有看到任何工具结果 | 无 tool result 可加入下一轮，也没有第二轮请求 | 能解释 `delta.tool_calls` 为空会触发 `done`，6 只是上限而非最低轮数 |
| 最终回答 | CLI 显示 `Task completed`；两个目标文件均不存在 | 模型正文并未基于真实测试结果收尾 | CLI 把无工具调用当正常完成显示 | 能区分程序循环结束、模型文本和业务验收完成 |

分别核对工具是否执行、结果是否实际送入模型、答案是否符合任务。缺少工具调用或发生错误也按真实轨迹分析，不编造预期过程。

## 5. 追到关键源码

**源码锚点**：

- `vendor/ai-agent-book/chapter5/coding-agent/agent.py:122-180` 的 `CodingAgent.run`：保存任务、逐轮注入状态、选择 provider 迭代器、处理完成信号和最大轮数。
- `vendor/ai-agent-book/chapter5/coding-agent/agent.py:304-409` 的 `_run_openai_iteration`：把消息和工具交给模型，拼接流式工具调用，执行工具，并生成与调用 ID 配对的结果消息。

关键片段总量控制在 20–40 行，课堂分小段读取。

- 输入 → 处理 → 输出：用户任务与当前历史 → 模型响应、工具调用、真实执行、结果消息 → 下一轮或停止事件。
- 与轨迹连接的关键行：`142` 开始轮询，`149-153` 注入动态状态，`167-171` 只在收到 `done` 时正常停止；`317` 把工具定义交给模型，`392-404` 执行并产出工具结果。
- 如果改变这一行负责的行为：把最大迭代数改为 1，先预测哪一段证据可能来不及形成，再通过对照验证；不手改 vendor。
- 学员解释：能说明 `tool_calls_data` 为空时源码产生 `done` 并 `return`，外层循环因此只运行一轮；也能指出 `tool.execute(tool_input)` 才是实际副作用点，只有 start 事件而无 complete 不能认定成功。

## 6. 单变量对照

- 唯一改变的条件：`--max-iterations 6` 改为 `--max-iterations 1`。
- 保持不变：同一任务、provider、base URL、模型、工具集和其他 CLI 参数；使用另一个空临时目录只是隔离产物。
- 对照前预测：基线已经在第一轮因无结构化 `tool_calls` 主动 `done`，所以若相同因素重现，把上限改为 1 不会产生明显变化。
- 对照命令：在新的 `%TEMP%\AIStudy-d43-one-iteration-20261201-161010` 目录运行与基线相同命令，仅改 `--max-iterations 1`。
- 真实轨迹与结果：再次出现普通文本中的两段 `Write` 和一段 `Bash` 风格 JSON；CLI 仍为 `Iterations: 1`、`Tool calls: 0`，两个目标文件仍不存在。第二次模型文本改成了不完整的 pytest 风格测试，却要求运行 unittest，显示模型输出存在波动，但这些文本均未执行。

| 实测观察 | 解释假设 | 待验证判断 |
|---|---|---|
| 两组均在第一轮结束，`Tool calls: 0`，文件均不存在；6→1 没有可见影响 | 两次都走了“普通正文、无结构化调用、主动 done”的同一路径，轮数预算没有被用到 | 只支持该路径下的本次配对观察；模型采样未固定，若要区分模型、Ollama 兼容层或 SDK 映射，需要保存原始 provider 响应并重复配对运行 |

先核对参数确实生效，再解释差异。一次对照不证明所有模型都会以相同步骤完成或失败；即使一轮完成了多项工具调用，也要分别核对执行、回传与最终完成证据。

## 7. 理解检查：每次只问一题

1. **概念复述**：为什么“模型会写代码”还不等于“Coding Agent 能可靠完成工程任务”？Harness 至少补上哪几段闭环？
2. **结果预测**：如果测试工具执行成功，但最大轮数在结果回传后立即耗尽，哪些事实已经成立，哪些还不能成立？
3. **故障定位**：终端显示模型请求了 `Bash`，最后却声称测试通过；你先查调用请求、执行结果、下一轮消息还是最终文件？怎样组合证据？

<details><summary>讲师核对要点（学员回答后再展开）</summary>

1. 需要区分生成文本和工程闭环；应提到受控工具、真实执行、验证反馈、纠正/继续和停止条件中的关键部分。
2. 可确认测试命令已执行及其本地结果（若有完整输出）；若结果未进入新的模型请求，不能说模型看到了结果，也不能仅凭模型文本证明它基于结果完成判断。
3. 先沿证据链逐段核对：请求参数 → Harness 是否执行及退出码/输出 → tool result 是否进入下一轮请求 → 最终答案与文件/测试业务状态；任何一段都不能由相邻一段替代证明。

</details>

**学员实答与复查结果**：

1. 初答只提到测试执行；经“测试失败后怎么办”换例，补全为失败结果回传、允许模型修改重试、以测试退出码而非“无 tool calls”作为验收门，复查通过。
2. 能区分工具和测试已真实执行、退出码为 0，与模型是否在下一轮看见并采用结果，检查通过。
3. 能从 `Tool calls: 0`、文件不存在定位到结构化调用未进入执行分支，并提出检查 API `tool_calls`；补充边界：现有证据尚不能单独归因模型、Ollama 或 SDK，检查通过。

卡住时记录具体缺口，换小例子补讲，再检查。三项通过且实验、对照、源码讲解实际完成，才记 `✅`。

## 8. 可选 AI 代码演示

默认不布置额外编程作业。本课目标实验已经包含由 Agent 生成的最小 Python 模块和测试；学员负责预测、运行、核对证据与解释，不要求手写 Python。

## 9. 卡点（课堂后共同记录）

- 已理解到哪：能区分模型文本、协议级工具请求、真实副作用、结果回传、模型采用与业务验收；能按源码解释为何 6 轮上限只跑 1 轮。
- 尚未理解及证据：本课目标内无遗留理解缺口；真实结构化工具调用为何未形成尚未归因到模型、Ollama 兼容层或 SDK，留作后续 provider / 兼容性诊断，不影响本课机制验收。
- 下次从哪一小步继续：Day 44 按路线进入 provider failover；先重新核对当日讲义与实验材料。
- 状态：✅

## 10. 讲师备注

- 实际授课日期、用时、停在哪一步：2026-12-01，完成实验、对照、两段关键源码和三项理解检查。
- 实验命令、模型、证据位置与必要真实摘录：模型 `qwen2.5-coder:14b`，Ollama OpenAI 兼容地址；基线与对照临时目录见上文，核心摘录均为 `Iterations: 1`、`Tool calls: 0`、目标文件不存在。
- 学员的原始预测与后续解释：原预测 6 轮可走到验证、1 轮只到请求且肯定无法结束；实测后能用 `tool_calls_data` 空分支修正，并认识到一轮可包含多个调用但本次未形成结构化调用。
- 三项理解检查：概念 通过（经失败测试换例补全） / 预测 通过 / 定位 通过
- 是否采用代码演示及原因：目标实验本身为 AI 生成最小代码，不另设练习
- 本次观察、假设、待验证点：两次模型都把工具请求打印为普通 JSON 正文，Harness 均未执行；“兼容路由未产生结构化 tool calls”是观察，具体归因仍待原始 provider 收据与重复实验验证。
- 对应备课 skill：`vendor/ai-agent-book/skills/coding-agent-harness/SKILL.md`
- 进度处理：已追加 Day 43 `✅` 日志。
