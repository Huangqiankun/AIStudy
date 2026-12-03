# Day 45 — 日志诊断：怎样把可疑轨迹变成可重放的证据

> 章节 `vendor/ai-agent-book/book/chapter5.md` § Agent 执行日志自动分析和问题诊断（第 614–627 行）
> 实验 `vendor/ai-agent-book/chapter5/log-diagnosis/`
> 备课日期 2026-12-03 ｜ 授课日期 2026-12-03 ｜ 状态 ✅ 已完成

本文件是分步教学材料；课堂一次只展开一小步。以下命令已核对入口与参数，正式实验及对照已由学员运行。

## 1. 建立概念与实验全景

**本课只回答**：日志里发现可疑现象后，怎样用需求约束、具体轨迹和回归重放来检验诊断？

**类比**：Android 崩溃日志提示发生了什么；复现步骤和 Espresso / UiAutomator 断言才让修复能够反复检查。Agent 轨迹、PRD 和重放用例分别扮演这三个角色。类比边界：本课的被测系统是确定性仿真，不代表已经修复真实生产服务。

**最小概念**：诊断先用轨迹定位异常，再与 PRD 的预期行为比较，形成可检验的假设；用例引用轨迹 ID 和输入，由重放框架执行，并对新轨迹求值断言。文字报告、测试定义、重放结果分别提供不同层次的证据。

```text
历史轨迹 + PRD + 架构 ──► 可疑行为和假设
       │                       │
       └── 轨迹 ID / 输入 ──► 重放被测系统 ──► 新轨迹 ──► 断言结果
```

**实验全景预告**（不预告结果）：

- 要完成的任务：检查退款和库存轨迹中的三个候选问题，观察相应的回归断言。
- 学员会亲自运行：核对 CLI 后，固定输入、用例和代码，分别重放一个基线和只改变 `fixed` 的对照。
- 会看到的证据：控制台里的 `test_id`、`trajectory_id`、`replay_mode`、`passed` 和 `detail`；必要时再回读原始轨迹与源码。
- 结束时要能回答：哪一层只能提出诊断，哪一层能证明用例实际执行，以及重放结果的适用边界。

**确认问题**：如果报告写着“退款前漏了资格校验”，要验证这个判断，至少还需要哪两样东西？

## 2. 实验前预测

- 任务与输入：`data/trajectories.jsonl` 中的 `T-1001`、`T-1002`、`T-1003`；三条内置回归用例 `_CANNED_TEST_CASES`。
- 固定条件：同一份轨迹输入、用例、断言框架与本机 Python 环境；不调用 LLM，也不创建 GitHub Issue。
- 观察点：用例引用的轨迹 ID、重放模式、断言是否通过和具体执行细节。
- 预测问题：只把 `fixed=False` 改成 `fixed=True`，各用例的 `passed` 和 `detail` 可能怎样变化？理由应落在“重放的新轨迹”上。
- 学员预测：起初预测 `fixed=False` 断言失败、`fixed=True` 断言成功；经提示修正工具顺序为“先资格校验、后执行退款”。对照前进一步指出：`fixed=True` 只是切换实现，三条断言能否通过仍须看实际修复行为和新轨迹，不能凭模式名保证。

## 3. 运行实验

讲师备课时已于 2026-12-03 运行 `python -m uv run --extra ch5 python demo.py --help`，核对 `--smoke`、`--data-dir`、`--output`、`--no-github` 等真实参数。帮助文字在当前捕获环境有乱码，参数名可核对。未代跑目标重放。

每条正式命令给出前，先说明读取什么、如何比较、哪些字段用于判断；学员贴回当前步骤输出后再继续。

**步骤 A：环境准备**

```powershell
Set-Location 'F:\AIStudy\vendor\ai-agent-book\chapter5\log-diagnosis'
$env:NO_PROXY = 'localhost,127.0.0.1,::1'
$env:PYTHONUTF8 = '1'
$env:PYTHONIOENCODING = 'utf-8'
```

**步骤 B：核对 CLI**

```powershell
python -m uv run --extra ch5 python demo.py --help
```

**步骤 C：基线重放**（完成预测后才给）

```powershell
@'
import json
import demo
import replay

for result in replay.run_suite(demo._CANNED_TEST_CASES, fixed=False):
    print(json.dumps(result, ensure_ascii=False))
'@ | python -m uv run --extra ch5 python -
```

输入是历史轨迹文件和三条内置用例；`run_suite` 按轨迹 ID 取原任务输入，让 `sut.run_task` 重新运行，并在新轨迹上求值断言。输出逐行显示 `test_id`、`trajectory_id`、`replay_mode`、`passed`、`detail`，用来分清“报告里的结论”和“测试实际执行”。

**真实证据（2026-12-03，学员 PowerShell 实跑并贴回）**：

- 环境目录为 `F:\AIStudy\vendor\ai-agent-book\chapter5\log-diagnosis`；`demo.py --help` 正常打印当前参数。两条正式重放命令均正常返回，使用 `ch5` 环境、同一组内置用例和历史轨迹；无 LLM 或 GitHub 调用。
- `fixed=False`：`RT-001`、`RT-002`、`RT-003` 均为 `passed=false`。细节依次为资格校验工具缺失；`process_refund` 调用 3 次、失败 3 次、末次失败；`check_stock` 最大延迟 8300ms，高于 5000ms 阈值。
- 学员另行重放 `T-1001` 并打印工具事件：历史 ID `T-1001`，新轨迹 ID `REPLAY::A1001::buggy`；新轨迹工具顺序为 `query_order`（index 2）→ `process_refund`（index 3）→ `notify_user`（index 4），均返回 `success`，未出现 `verify_refund_eligibility`。
- `fixed=True`：三条用例均为 `passed=true`；细节依次为校验工具出现；`process_refund` 调用 2 次、失败 1 次、末次成功；`check_stock` 最大延迟 400ms，低于 5000ms 阈值。这些是教材确定性仿真器的本地重放收据，不证明真实生产服务已修复。

## 4. 逐段读真实轨迹

一次只读一小段，先请学员指出输入、程序动作与证据边界。

| 片段 | 真实摘录 / 字段 | 要核对的问题 | 学员解释 |
|---|---|---|---|
| 历史轨迹与需求 | `T-1001` 的退款任务；PRD R1 要求退款前资格校验 | 历史 ID 提供任务输入与诊断线索 | 能指出订单状态、退款权限是资格校验的业务条件，随后把问题缩到工具调用证据 |
| 测试定义 | `RT-001` 引用 `T-1001`，使用 `step_present` | 用例检查校验工具是否出现 | 起初把 `focus_turn=3` 误当重复运行次数；经源码复查，确认它只是返回的定位标签 |
| 重放的新轨迹 | `REPLAY::A1001::buggy`：`query_order` → `process_refund` → `notify_user` | `sut.run_task` 用历史 `task_input` 生成新轨迹 | 起初以为断言直接检查 `src`；经函数实参和新轨迹 ID 复查后，确认检查对象是 `replayed` |
| 断言结果 | `RT-001 passed=false`，细节为校验工具缺失；尽管 `process_refund` 返回 `success` | `step_present` 只按工具名检查是否出现 | 能说明退款工具成功不满足强制校验要求；进一步发现现有断言未检查调用顺序 |

尤其要分开：历史 `final_status`、重放时工具执行、断言求值、真实生产服务状态。

## 5. 追到关键源码

- `replay.py:33-43`：按 `trajectory_id` 加载历史轨迹。
- `replay.py:105-123`：取 `task_input` → 调 `sut.run_task` → 在新轨迹上求值断言 → 返回结果。
- `replay.py:126-138`：逐条运行用例，单条异常留在该条结果中。
- `replay.py:52-102`：四种断言的判定；课堂按实际结果选相关小段阅读。
- `sut.py:47-51`、`sut.py:54-76`、`sut.py:84-99`：固定输入下的模拟行为分支。
- `demo.py:54-64`：三条预置用例。`demo.py:122-134` 的 `--smoke` 使用预置诊断，不调用 LLM。

关键片段课堂合计约 20–40 行，分次读；不手改 vendor。

学员能从 `_tool_turns` 的工具名匹配和 `len(...) > 0` 解释 `step_present`；能从 `run_test_case` 区分历史 `src` 与新轨迹 `replayed`，并确认 `focus_turn` 只被回显；能从 `tool_succeeds` 的 `last_ok and n_err < 2` 解释 `RT-002` 为何允许一次失败后末次成功。发现 `step_present` 的覆盖缺口：若先退款后校验，它仍可能通过，但流程违反 PRD R1。

## 6. 单变量对照

- 唯一改变：`fixed=False` → `fixed=True`。
- 保持不变：轨迹文件、三条用例、断言、Python 环境；输出只进控制台。
- 对照前预测：学员没有把 `fixed=True` 当作成功保证，而是逐条给出“只有实际修复相应行为并满足断言时才会通过”的条件预测。

```powershell
@'
import json
import demo
import replay

for result in replay.run_suite(demo._CANNED_TEST_CASES, fixed=True):
    print(json.dumps(result, ensure_ascii=False))
'@ | python -m uv run --extra ch5 python -
```

- 对照结果：学员实跑 `fixed=True`，三条均 `passed=true`；见第 3 节真实证据。
- 解释边界：`fixed` 选择的是教材仿真器的两种实现；结果不能直接证明真实生产系统已修复，也不能证明 LLM 自动诊断正确。

| 实测观察 | 解释假设 | 待验证判断 |
|---|---|---|
| 同一组任务输入和用例下，`fixed=False` 三条失败，`fixed=True` 三条通过；RT-002 仍有一次失败但末次成功 | `fixed` 改变仿真器分支；断言分别检查工具出现、末次成功且错误数小于 2、最大延迟低于阈值 | 若用于真实系统，还需真实服务重放与更完整的断言；尤其 RT-001 应增加“校验早于退款”的顺序检查 |

## 7. 理解检查（每次只问一题）

1. **概念复述**：日志诊断报告、回归用例和重放结果各起什么作用？
2. **结果预测**：固定新轨迹最大延迟为 400ms，只改 `RT-003` 阈值为 300ms 或 500ms，断言分别怎样变化？
3. **故障定位**：若新轨迹先 `process_refund`、后 `verify_refund_eligibility`，但 `RT-001 passed=true`，先查什么逻辑、用什么轨迹证据验证？

<details><summary>讲师核对要点（学员回答后再展开）</summary>

1. 轨迹和需求支持提出假设；用例编码可检查条件；重放执行后才有本地仿真下的通过/失败证据。
2. 固定 400ms 时，`400 < 300` 为假，`400 < 500` 为真；若重新执行真实系统，要以新测得延迟判断。
3. 查 `step_present` 只检验工具是否出现的逻辑；比较新轨迹中校验与退款工具的 `index`，并设计顺序断言覆盖反序轨迹。

</details>

## 8. 可选 AI 代码演示

默认不安排编程练习；本课优先使用教材原有重放框架。

## 9. 卡点（课堂后共同记录）

- 已理解到哪：能区分诊断报告、用例定义与新轨迹上的断言结果；能解释 `src` / `replayed`、`focus_turn`、三种断言细节及仿真证据边界。
- 尚未理解及证据：无阻塞点。曾把历史轨迹当断言对象、`focus_turn` 当重跑次数、把 RT-001 的 `step_present` 套到 RT-002；经源码和换例复查后修正。
- 下次从哪一小步继续：Day 46 按路线准备“代码作为元能力”，以 `docs/progress.md` 当时状态为准。
- 状态：✅。

## 10. 讲师备注

- 实际授课日期、用时、停在哪一步：2026-12-03；完成基线、原始工具事件回读、源码、单变量对照和三项理解检查。
- 实验命令、模型、证据位置与必要真实摘录：第 3、6 节所列 PowerShell 命令；控制台输出由学员贴回本次对话，关键字段已摘录于第 3、4 节；离线重放不使用模型，不生成实验文件。
- 学员的原始预测与后续解释：见第 2、4、5、6 节。学员主动指出 `fixed=True` 不能自动保证通过，须检查修复行为与新轨迹。
- 三项理解检查：概念 通过（报告提出假设、用例编码条件、实际重放才有执行证据，并能指出仅有 fixed 通过缺少复现证据） / 预测 通过（固定 400ms 时阈值 300ms 判失败、500ms 判通过；经缩小条件与换例复查） / 定位 通过（面对断言通过但先退款后校验，先查顺序断言，再比较重放新轨迹的工具 index）。
- 本次观察、假设、待验证点：`step_present` 只检查出现，不验证 PRD 的先后顺序；本课未修改 vendor 或运行真实生产服务，若用于实际回归需补顺序断言并用错误顺序轨迹检验它。
- 对应备课 skill：`vendor/ai-agent-book/skills/error-recovery/SKILL.md`；并核对 `coding-agent-harness/SKILL.md`。
- 进度处理：本次授课完成后在 `docs/progress.md` 追加 Day 45 ✅ 日志。
