# Day 43 — 最小 Coding Agent Harness 如何形成可验证闭环

> 章节 `vendor/ai-agent-book/book/chapter5.md` § Coding Agent 的整体流程、Harness 工程在 Coding Agent 中的实践（第 84–170 行）
> 实验 `vendor/ai-agent-book/chapter5/coding-agent/`
> 备课日期 2026-12-01 ｜ 授课日期 待开展 ｜ 状态 待开展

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
- 学员预测：待回答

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

**真实证据**：待学员运行并贴回输出。记录时间、完整命令、退出状态、实际模型与临时产物位置；占位 Key 不是云端凭据。必要真实摘录写回讲义，临时目录只作运行现场。

## 4. 逐段读真实轨迹

每次只展示一个片段，等学员解释后继续。以下区域只在实际运行后填写；自造例子必须单独标为“示意”。

| 片段 | 真实摘录 / 证据字段 | 模型看见什么或决定什么 | 程序执行什么 | 学员解释 |
|---|---|---|---|---|
| 请求 | 待运行 | 待观察 | 待观察 | 待回答 |
| 工具执行 | 待运行 | 待观察 | 待观察 | 待回答 |
| 下一轮请求 | 待运行 | 待观察 | 待观察 | 待回答 |
| 最终回答 | 待运行 | 待观察 | 待观察 | 待回答 |

分别核对工具是否执行、结果是否实际送入模型、答案是否符合任务。缺少工具调用或发生错误也按真实轨迹分析，不编造预期过程。

## 5. 追到关键源码

**源码锚点**：

- `vendor/ai-agent-book/chapter5/coding-agent/agent.py:122-180` 的 `CodingAgent.run`：保存任务、逐轮注入状态、选择 provider 迭代器、处理完成信号和最大轮数。
- `vendor/ai-agent-book/chapter5/coding-agent/agent.py:304-409` 的 `_run_openai_iteration`：把消息和工具交给模型，拼接流式工具调用，执行工具，并生成与调用 ID 配对的结果消息。

关键片段总量控制在 20–40 行，课堂分小段读取。

- 输入 → 处理 → 输出：用户任务与当前历史 → 模型响应、工具调用、真实执行、结果消息 → 下一轮或停止事件。
- 与轨迹连接的关键行：`142` 开始轮询，`149-153` 注入动态状态，`167-171` 只在收到 `done` 时正常停止；`317` 把工具定义交给模型，`392-404` 执行并产出工具结果。
- 如果改变这一行负责的行为：把最大迭代数改为 1，先预测哪一段证据可能来不及形成，再通过对照验证；不手改 vendor。
- 学员解释：待回答

## 6. 单变量对照

- 唯一改变的条件：`--max-iterations 6` 改为 `--max-iterations 1`。
- 保持不变：同一任务、provider、base URL、模型、工具集和其他 CLI 参数；使用另一个空临时目录只是隔离产物。
- 对照前预测：待回答
- 对照命令：待基线完成后逐步给出；先创建 `%TEMP%\AIStudy-d43-one-iteration`，再运行与基线相同命令，仅改 `--max-iterations 1`。
- 真实轨迹与结果：待运行

| 实测观察 | 解释假设 | 待验证判断 |
|---|---|---|
| 待运行后填写 | 待根据证据讨论 | 待提出验证方法 |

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

卡住时记录具体缺口，换小例子补讲，再检查。三项通过且实验、对照、源码讲解实际完成，才记 `✅`。

## 8. 可选 AI 代码演示

默认不布置额外编程作业。本课目标实验已经包含由 Agent 生成的最小 Python 模块和测试；学员负责预测、运行、核对证据与解释，不要求手写 Python。

## 9. 卡点（课堂后共同记录）

- 已理解到哪：待开展
- 尚未理解及证据：待开展
- 下次从哪一小步继续：待开展
- 状态：待开展（授课后才选 `✅` / `▶` / `🔁`）

## 10. 讲师备注

- 实际授课日期、用时、停在哪一步：待开展
- 实验命令、模型、证据位置与必要真实摘录：待运行
- 学员的原始预测与后续解释：待回答
- 三项理解检查：概念 待检查 / 预测 待检查 / 定位 待检查
- 是否采用代码演示及原因：目标实验本身为 AI 生成最小代码，不另设练习
- 本次观察、假设、待验证点：CLI 与本机 Ollama 兼容路由已预检；目标任务尚未运行
- 对应备课 skill：`vendor/ai-agent-book/skills/coding-agent-harness/SKILL.md`
- 进度处理：授课结束或中断后追加 Day 43 日志；仅备课不追加上课日志。
