# Day 45 — 日志诊断：怎样把可疑轨迹变成可重放的证据

> 章节 `vendor/ai-agent-book/book/chapter5.md` § Agent 执行日志自动分析和问题诊断（第 614–627 行）
> 实验 `vendor/ai-agent-book/chapter5/log-diagnosis/`
> 备课日期 2026-12-03 ｜ 授课日期 待开展 ｜ 状态 待开展

本文件是分步教学材料；课堂一次只展开一小步。以下命令已核对入口与参数，正式实验仍待学员运行。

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
- 学员预测：待回答。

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

**真实证据**：待学员运行并贴回。当前只有教材历史样例与源码核对，不把它们称为本次实测。

## 4. 逐段读真实轨迹

一次只读一小段，先请学员指出输入、程序动作与证据边界。

| 片段 | 真实摘录 / 字段 | 要核对的问题 | 学员解释 |
|---|---|---|---|
| 历史轨迹与需求 | 待运行 | 轨迹里发生什么，PRD 要求什么 | 待回答 |
| 测试定义 | 待运行 | 引用哪个轨迹 ID、哪种断言 | 待回答 |
| 重放的新轨迹 | 待运行 | `sut.run_task` 实际产生什么 | 待回答 |
| 断言结果 | 待运行 | `passed` 与 `detail` 支持什么结论 | 待回答 |

尤其要分开：历史 `final_status`、重放时工具执行、断言求值、真实生产服务状态。

## 5. 追到关键源码

- `replay.py:33-43`：按 `trajectory_id` 加载历史轨迹。
- `replay.py:105-123`：取 `task_input` → 调 `sut.run_task` → 在新轨迹上求值断言 → 返回结果。
- `replay.py:126-138`：逐条运行用例，单条异常留在该条结果中。
- `replay.py:52-102`：四种断言的判定；课堂按实际结果选相关小段阅读。
- `sut.py:47-51`、`sut.py:54-76`、`sut.py:84-99`：固定输入下的模拟行为分支。
- `demo.py:54-64`：三条预置用例。`demo.py:122-134` 的 `--smoke` 使用预置诊断，不调用 LLM。

关键片段课堂合计约 20–40 行，分次读；不手改 vendor。

## 6. 单变量对照

- 唯一改变：`fixed=False` → `fixed=True`。
- 保持不变：轨迹文件、三条用例、断言、Python 环境；输出只进控制台。
- 对照前预测：待回答。

```powershell
@'
import json
import demo
import replay

for result in replay.run_suite(demo._CANNED_TEST_CASES, fixed=True):
    print(json.dumps(result, ensure_ascii=False))
'@ | python -m uv run --extra ch5 python -
```

- 对照结果：待学员运行。
- 解释边界：`fixed` 选择的是教材仿真器的两种实现；结果不能直接证明真实生产系统已修复，也不能证明 LLM 自动诊断正确。

| 实测观察 | 解释假设 | 待验证判断 |
|---|---|---|
| 待运行 | 待讨论 | 待提出验证方法 |

## 7. 理解检查（每次只问一题）

1. **概念复述**：日志诊断报告、回归用例和重放结果各起什么作用？
2. **结果预测**：同一输入只改变 `fixed` 时，最先应检查哪段新轨迹，为什么？
3. **故障定位**：报告说“已修复”，但重放仍失败，先核对哪些 ID、输入、执行和断言证据？

<details><summary>讲师核对要点（学员回答后再展开）</summary>

1. 轨迹和需求支持提出假设；用例编码可检查条件；重放执行后才有本地仿真下的通过/失败证据。
2. 查 `sut.run_task` 产生的工具事件、状态或延迟，再看断言如何求值；不可凭预期断言结果替代实测。
3. 先核对轨迹 ID 是否存在、取到的 `task_input`、`fixed` 分支、重放轨迹和断言参数；本实验不覆盖真实服务状态。

</details>

## 8. 可选 AI 代码演示

默认不安排编程练习；本课优先使用教材原有重放框架。

## 9. 卡点（课堂后共同记录）

- 已理解到哪：待开展。
- 尚未理解及证据：待开展。
- 下次从哪一小步继续：待开展。
- 状态：待开展。

## 10. 讲师备注

- 实际授课日期、用时、停在哪一步：待开展。
- 实验命令、模型、证据位置与必要真实摘录：待运行；本课离线重放不使用模型。
- 学员的原始预测与后续解释：待回答。
- 三项理解检查：概念 待检查 / 预测 待检查 / 定位 待检查。
- 本次观察、假设、待验证点：待开展。
- 对应备课 skill：`vendor/ai-agent-book/skills/error-recovery/SKILL.md`；并核对 `coding-agent-harness/SKILL.md`。
- 进度处理：授课结束或中断后才追加 Day 45 日志；仅备课不追加。
