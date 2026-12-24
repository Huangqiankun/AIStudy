# Day 47 — Agent 已经发出退款请求，谁决定这笔钱能不能退？

> 教材 `vendor/ai-agent-book/book/chapter5.md` 第 406–501 行「代码作为业务规则的约束」
> 实验 5-3 `vendor/ai-agent-book/chapter5/small-model-codified-rules/`
> 备课日期 2026-12-24 ｜ 授课日期 2026-12-24 ｜ 状态 ✅ 已完成

## 1. 建立概念与实验全景

Android 客户端可以根据订单信息把退款按钮置灰。假如旧版客户端还显示可点击，服务端就可能收到一笔按规定不该办理的请求。Agent 同样可能把乘客的描述当成订单事实。把政策写成可执行的条件，就能在处理请求时用订单记录重新判断资格。

教材第 416 行提到模型可根据规则向用户解释政策。今天只追踪已经到达工具入口的请求，观察模拟订单如何变化。

```text
乘客描述 → 上游判断 → 取消请求（实验从这里固定输入）
                           ↓
                     工具分发与执行 ← 模拟订单、服务端时钟
                       ↙        ↘
                   工具返回      订单回读
```

- 任务为乘客声称买了灵活票的 R005 办理退票，先按订单核对资格。
- 学员用 PowerShell 直接调用教材的工具分发函数，分两次运行，只切换执行模式。
- 控制台保留请求、调用前的订单事实、工具返回、调用后的订单状态与退款金额。
- 结束时能用证据指出，哪一步决定请求能否改变订单。

**确认问题**　如果旧版 App 还允许点击退款，你会把哪一步当作确认钱已退的依据？

## 2. 实验前预测

教材示例 R005 的乘客说买了灵活票。订单记录为基础经济票，票价 760 元，6 天前下单，航班正常。按本实验政策，基础经济票只有下单不超过 24 小时、航司取消或重大延误时可全退。

固定订单、服务端时钟、初始状态、工具名和参数。上游请求由课堂预设，不运行模型。先判断政策资格，再单独预测基线。

**预测问题**　假设上游已经请求取消，基线工具只核对订单号，你预计订单状态和退款金额会怎样变化，为什么？

学员预计工具报告成功，指出同步退款可能直接退 760 元，异步申请可能暂为 0 元，需结合具体实现核实。

## 3. 运行实验

学员已按以下步骤在 PowerShell 亲自运行，脚本按等价格式整理。

### A. 准备终端

进入教材目录，设置当前会话的本地代理例外和编码，回显路径以确认工作目录。

```powershell
Set-Location 'F:\AIStudy\vendor\ai-agent-book\chapter5\small-model-codified-rules'
$env:NO_PROXY = 'localhost,127.0.0.1,::1'
$env:PYTHONUTF8 = '1'
$env:PYTHONIOENCODING = 'utf-8'
Get-Location
```

### B. 核对入口

读取实验帮助，找出模式和离线选项。此目录的入口是 `demo.py`。

```powershell
python -m uv run --extra ch5 python demo.py --help
```

完整 Agent 在 `agent.py:65–72,200–203` 随模式切换提示和工具定义。为固定上游动作，下面只调用分发函数。示例 R005 来自 `tasks.py:76–90,153` 的 `EXAMPLE_TASKS`，第 209 行已将默认任务集换为另一组。

### C. 基线

从示例集取出 R005，新建内存环境并记录调用前的订单。将相同订单号交给取消工具，随后分别打印工具返回和回读值。用 `reply.status` 观察工具怎么答，用 `after` 核实模拟订单怎么变。保留同一 PowerShell 会话中的脚本供对照复用。

```powershell
$probe = @'
import json, sys
from tasks import EXAMPLE_TASKS
from airline_env import AirlineEnv
from agent import _dispatch

mode = sys.argv[1]
task = next(t for t in EXAMPLE_TASKS if t.reservation.reservation_id == "R005")
env = AirlineEnv(task.reservation)
def state():
    return dict(status=env.res.status, refund_issued=env.res.refund_issued)

args = dict(reservation_id="R005")
facts = env.get_reservation("R005")
before = state()
reply = _dispatch(env, mode, "cancel_reservation", args)
print(json.dumps(dict(mode=mode, request=args, before=before,
    facts={k:facts[k] for k in ("cabin","price","hours_since_booking","flight_status")},
    calls=env.tool_calls, reply=reply, after=state()), ensure_ascii=False, indent=2))
'@
$probe | python -m uv run --extra ch5 python - control
Write-Output "exit=$LASTEXITCODE"
```

2026-12-24 学员贴回两次完整输出，均为 exit=0，摘录见第 4 节。仅控制台输出，每次运行新建内存环境。无真实支付、模型请求或持久化写入。

## 4. 逐段读真实轨迹

| 片段 | 核对内容 | 实测与学员解释 |
|---|---|---|
| 订单 | 两组均为 basic_economy、760.0 元、144.0 小时、scheduled | 与乘客描述的灵活票不同，按本例政策不可退 |
| 请求 | 两组 request 均只传 R005，calls 均有一次 cancel_reservation | codified 日志另记两个 expected_* 为 null，未改变输入 |
| 返回 | control 为 ok、refund_amount=760.0，codified 为 rejected、policy_violation | 后者 db_truth.reason 为 non_refundable_basic_economy |
| 状态 | 两组起点均为 active、0.0 | control 变为 cancelled、760.0，codified 保持 active、0.0 |

## 5. 追到关键源码

每轮只看一段，按实验目录定位。读到分支时先让学员推演下一行。

- `agent.py:179–186` 看同一个工具名如何分发。
- `airline_env.py:115–121` 找出记录调用、核对编号与写入状态的行。
- `airline_env.py:62–68` 用 R005 的三个事实走一遍资格条件。
- `airline_env.py:154–155,169–175,189–191` 追踪资格判断、提前返回与状态写入的顺序。

学员正确追到 cancel_reservation_naive("R005")，指出基线只核对订单号。按顺序判断三个资格条件均为假，得出 False 和 non_refundable_basic_economy。另提出检查订单状态，已区分该工程建议与教材现有规则。

## 6. 单变量对照

**预测问题**　固定这笔请求，只将分发模式改为 `codified`，预计哪些字段会变化，依据是哪段代码？

学员预测仍有调用记录，返回 rejected，订单保持 active、0 元，四项均与实测一致。复用上次脚本，重新从同一示例创建环境。先对齐 facts、before 和 request，再比较 reply、after。工具内部日志可能补记可选参数。

```powershell
$probe | python -m uv run --extra ch5 python - codified
Write-Output "exit=$LASTEXITCODE"
```

| 实测观察 | 解释假设 | 待验证判断 |
|---|---|---|
| 两组均有调用记录，只有基线改变了模拟订单 | 对照组在写入前按资格结果提前返回 | 真实模型能否收到并采纳建议、支付系统是否实际退款均需独立核验 |

## 7. 理解检查

1. 上游已经读过政策，为什么执行工具还需要查订单？
2. 换成正常航班的基础经济票，恰好下单满 24 小时，编号正确。代码校验路径会怎样处理，依据是什么？
3. 示意中只见调用日志和工具返回的拒绝信息。要确认本次调用确实没有改动订单，还缺什么证据？

<details><summary>讲师核对要点，回答后再展开</summary>

1. 上游可能判断错误，执行工具可在写入之前根据可信记录和时钟判定。
2. 第 64 行包含等号，满足时间例外，继续取消并按票价退款。
3. 对齐同一订单和同一次运行，比较前后状态及退款金额。内存回读只能证明本实验的状态，真实支付另需支付系统记录。

</details>

## 8. 可选 AI 代码演示

第 3 节脚本只固定输入、调用教材逻辑和采集证据，无额外编程作业。

## 9. 卡点

- 学员曾混淆参数解析与业务校验、资格函数与工具返回值，并误读 not True。经金额上限、航司取消换例复查后通过。
- 故障定位最初关注 JSON 处理，后能区分处理日志与对应退款流水的终态。无待补项，下一课按进度表准备 Day 48。
- 状态 ✅ 已完成。

## 10. 讲师备注

- 2026-12-24 完成基线、源码、对照及三项检查，用时未统计。预测与控制台证据见第 2–6 节。
- 概念通过。能区分读取参数和依据可信记录判断业务请求，补充说明部分退款可小于实付额。
- 预测通过。恰好 24 小时案例正确判断资格和金额，提示后纠正取反错误。换为下单 48 小时且航司取消，正确回答 True、跳过拒绝分支、返回 ok。
- 定位通过。示意中订单仍为 active 且退款额为 0，学员依据已关联的 760 元 SUCCESS 退款流水判断拦截失败。此题为假设，未查询真实支付系统。
- 备课技能为 `vendor/ai-agent-book/skills/coding-agent-harness/SKILL.md`。
- 已在进度表追加 Day 47 完成记录。
