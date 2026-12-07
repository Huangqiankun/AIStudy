# Day 46 — 代码作为元能力：新日志格式怎样变成可复用的解析能力

> 章节 `vendor/ai-agent-book/book/chapter5.md` § 代码作为系统适配器（第 589–610 行）
> 实验 `vendor/ai-agent-book/chapter5/adaptive-log-parser/`（教材实验 5-10；该目录 README 仍写旧编号 5-7）
> 备课日期 2026-12-07 ｜ 授课日期 2026-12-07 ｜ 状态 ▶ 进行中

本文件是分步教学材料。课堂一次只展开一小步；未实际运行、读源码和通过理解检查前不标完成。

## 1. 建立概念与实验全景

**本课只回答**：系统遇到未见过的日志格式时，一段代码如何成为新能力，什么证据能说明它已被系统采用？

**类比**：Android 应用只认识既有的 `ContentProvider` 数据格式；上游改了字段结构后，可以增加一个转换适配器，把新输入变回应用能处理的结构。这里的解析器就是适配器。类比边界：动态加载生成的 Python 代码有额外执行风险，样本测试只覆盖给定输入，不能证明普遍正确或安全。

**最小概念**：代码作为元能力，是让系统用代码创建原先工具箱里没有的处理能力。本实验把失败样本交给代码生成接口，得到候选 `parse(line)`，先测试，再注册到解析引擎，最后持久化供新引擎加载。离线模式用预置代码替代真实模型生成，只检验后半段机制。

```text
新日志 → 已注册解析器尝试 → 失败样本 → 候选 parse(line)
                                      ↓
                   新引擎复用 ← 持久化 ← 注册 ← 样本测试
```

**实验全景预告**（不揭示运行结果）：

- 任务：让只内置 JSON 解析器的系统处理一条竖线分隔日志。
- 学员会亲自运行：核对 CLI；运行离线快速演示；再用同一条日志对照“只注册内置解析器”和“额外加载已保存解析器”。
- 会得到的证据：控制台的首次解析、候选代码、测试报告、注册与重载信息；`parsers/pipe_parser.py` 和 JSONL 产物。
- 结束时要能回答：生成代码、通过测试、进入运行中的解析器列表、重启复用分别由什么证据支持。

**确认问题**：如果候选解析代码已经写入文件，但系统还没有调用它，你认为系统算“学会新格式”了吗？为什么？

## 2. 实验前预测

- 输入：`demo.py` 内的三条竖线分隔日志；对照固定使用第一条。
- 固定条件：同一份样本、`--offline --quick`，不请求 LLM 或云服务；离线生成接口从预置表取代码。
- 观察点：首次解析、`run_tests` 报告、注册前后解析器列表、另建引擎重载和输出记录。
- 预测问题：候选文件出现后，如果只改变新引擎是否加载 `parsers/`，同一条日志的解析会怎样变化？先说理由，再看输出。
- 学员预测：仅内置 JSON 的新引擎预计无法解析竖线日志；额外加载保存的解析器后，若加载、选择、执行逻辑正常，预计能够解析。学员也指出文件写出后仍只是候选，未经过测试与实际调用，不能算系统已学会。

## 3. 运行实验

备课核对：`python demo.py --help` 已确认 `--offline`、`--quick`、`--model`、`--log-file`、`--output`。当前 Codex 沙盒的 Python 3.10.6 未安装 `uv`，因此未代跑本课目标实验；学员 PowerShell 仍按仓库约定使用 `python -m uv run --extra ch5`。`parsers/` 当前仅有 `.gitkeep`。

每条正式命令给出前，说明读取/输入什么、如何处理、输出哪些字段与证据用途。一次只给当前步骤的一个 PowerShell 代码块，等真实输出。

**步骤 A：环境准备**

```powershell
Set-Location 'F:\AIStudy\vendor\ai-agent-book\chapter5\adaptive-log-parser'
$env:NO_PROXY = 'localhost,127.0.0.1,::1'
$env:PYTHONUTF8 = '1'
$env:PYTHONIOENCODING = 'utf-8'
```

**步骤 B：核对 CLI**

```powershell
python -m uv run --extra ch5 python demo.py --help
```

**步骤 C：离线基线**（完成预测后才给）

```powershell
python -m uv run --extra ch5 python demo.py --offline --quick --output lesson-d46-baseline.jsonl
```

输入是内置日志样本；程序尝试解析、取得预置候选代码、运行字段测试、注册并另建引擎重载。关注每步的解析器名、测试报告和 JSONL 记录数。`--offline` 的输出不得写成真实模型生成证据。

**真实证据（2026-12-07，学员 PowerShell 实跑并贴回）**：

- 环境准备后报告 `uv 0.12.0`，提示符位于本实验目录；`demo.py --help` 显示 `--offline`、`--quick`、`--output` 等参数。备课时讲师没有代跑目标实验。
- 正式命令为 `python -m uv run --extra ch5 python demo.py --offline --quick --output lesson-d46-baseline.jsonl`。控制台返回提示符且未报告错误；未单独采集 `$LASTEXITCODE`。
- 初始仅注册 `builtin_json`；3 条竖线日志首次解析均失败。离线代码生成接口显示为 `offline-canned`，从预置表取得候选 `parse(line)`，不是 LLM 现场生成。
- `run_tests` 对 3 条样本均报告必需字段存在；随后控制台报告注册并持久化 `pipe_parser`。同一批日志的后续解析均显示 `_parser=pipe_parser`。
- 新建引擎报告从 `parsers/` 加载 `['pipe_parser']`；混合输入解析得到 2 条记录，分别标记 `builtin_json` 和 `pipe_parser`。讲师只读核对 `parsers/pipe_parser.py`（304 字节）与 `lesson-d46-baseline.jsonl`（291 字节）确实存在，JSONL 两行与控制台对应。
- 这只支持已给样本和离线机制的观察；字段测试未核对字段值是否语义正确，也未验证真实模型生成、安全性或新格式泛化。

## 4. 逐段读真实轨迹

| 片段 | 真实摘录 / 证据字段 | 程序动作 | 学员解释 |
|---|---|---|---|
| 初始解析 | `['builtin_json']`，3 条竖线日志均显示解析失败 | 内置 JSON 解析器不能返回结果 | 待回答 |
| 候选与测试 | `offline-canned`；3 条样本字段测试报告通过 | 预置候选函数被加载并喂给 `run_tests` | 待回答 |
| 注册后解析 | 3 条结果都带 `_parser=pipe_parser` | 通过后注册，系统用该解析器返回结构化字段 | 待回答 |
| 新引擎重载 | 加载 `['pipe_parser']`；JSONL 两行 | 新引擎重载持久化文件并解析混合输入 | 待回答 |

分别核对候选文件是否写入、测试是否通过、解析器是否注册、日志是否真的被该解析器解析。样本测试只检查非空字段，不保证字段语义或新样本泛化。

## 5. 追到关键源码

- `demo.py:109–171` 的 `self_heal`：失败检测、候选代码写入、加载、`run_tests`、通过后 `register`；课堂分小段读，总摘录控制在 20–40 行。
- `engine.py:64–85, 90–115` 的注册、逐个尝试和持久化加载。
- `tester.py:17–57` 的样本断言；只摘关键条件。
- `agent.py:177–198` 的离线查表桩，明确它不调用模型。
- 输入 → 处理 → 输出：日志行 → 解析器与测试 → 结构化字段或 `ParseError`；学员解释待回答。

## 6. 单变量对照

唯一改变的条件：新引擎是否从 `parsers/` 加载已保存解析器。保持同一条竖线日志、内置解析器和 Python 环境。先确认步骤 C 的候选文件确实出现，再预测。

```powershell
@'
import demo
from engine import LogParserEngine, ParseError, builtin_json_parser

line = demo.PIPE_LOGS[0]
for load_saved in (False, True):
    engine = LogParserEngine()
    engine.register("builtin_json", builtin_json_parser)
    if load_saved:
        engine.load_persisted(demo.PARSERS_DIR)
    try:
        result = engine.parse_line(line)
        print(f"load_saved={load_saved}, parsers={engine.parser_names}, result={result}")
    except ParseError as exc:
        print(f"load_saved={load_saved}, parsers={engine.parser_names}, error={type(exc).__name__}")
'@ | python -m uv run --extra ch5 python -
```

比较两个分支的 `parsers`、`result` 或 `error`，确认变化来自注册列表。真实结果待运行；不把一次样本成功推广为所有日志格式都能解析。

## 7. 理解检查：每次只问一题

1. **概念复述**：这里的“元能力”新建了什么能力，候选代码到可用能力之间经过哪些门槛？
2. **结果预测**：如果测试只检查字段存在，却把 `level` 的值填错，现有测试和实际业务使用可能分别怎样？
3. **故障定位**：候选文件存在、控制台显示测试通过，但新引擎仍报 `ParseError`，先查哪两处证据？

<details><summary>讲师核对要点（学员回答后再展开）</summary>

1. 新增 `parse(line)` 解析器；区分代码文件、样本测试、运行时注册与新进程加载。
2. 当前测试可能放行非空错误值；需内容断言或新样本验证，不能凭字段存在保证语义。
3. 查 `load_persisted` 返回的解析器名和 `engine.parser_names`，再查该函数对同一日志的实际返回；文件存在不等于已注册。

</details>

## 8. 可选 AI 代码演示

默认不安排编程作业。若需要换例，先在讲义提供最小示意，不修改 vendor 源码。

## 9. 卡点（课堂后共同记录）

- 已理解到哪：能区分候选文件与已测试、已调用的解析能力；实验前能按解析器注册条件预测两种结果。
- 尚未理解及证据：真实轨迹分段解释、源码、单变量对照和三项检查尚未完成。
- 下次从哪一小步继续：先让学员指出哪条实测输出证明运行中的系统实际选择了 `pipe_parser`。
- 状态：▶ 进行中

## 10. 讲师备注

- 实际授课日期、用时、停在哪一步：2026-12-07；已完成离线基线，停在轨迹第一段解释前；用时未统计。
- 实验命令、证据位置与必要真实摘录：见第 3、4 节；真实产物位于被忽略的教材实验目录。
- 学员预测与解释：见第 2 节；首次实验后解释待回答。
- 三项理解检查：概念 待检查 / 预测 待检查 / 定位 待检查
- 观察、假设、待验证点：待开展
- 对应备课 skill：`vendor/ai-agent-book/skills/coding-agent-harness/SKILL.md`
- 进度处理：授课结束或中断后追加第 46 课日志；仅备课不追加。
