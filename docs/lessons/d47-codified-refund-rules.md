# Day 47 — Agent 已经发出退款请求，谁决定这笔钱能不能退？

> 教材 `vendor/ai-agent-book/book/chapter5.md` 第 406–501 行「代码作为业务规则的约束」
> 实验 5-3 `vendor/ai-agent-book/chapter5/small-model-codified-rules/`
> 备课日期 2026-12-24 ｜ 授课日期 待记录 ｜ 状态 待开展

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

学员预测待记录。

## 3. 运行实验

以下各步分轮给出。仅核实过帮助与源码，正式实验待学员运行。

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

真实证据待贴回。仅控制台输出，每次运行新建内存环境。无真实支付、模型请求或持久化写入。

## 4. 逐段读真实轨迹

| 片段 | 核对内容 | 实测与学员解释 |
|---|---|---|
| 订单 | 乘客描述与 facts 中的舱位、时长和航班状态 | 待运行 |
| 请求 | request 与 calls 记录了什么 | 待运行 |
| 返回 | reply.status 及金额或原因 | 待运行 |
| 状态 | before 和 after 的 status、refund_issued | 待运行 |

## 5. 追到关键源码

每轮只看一段，按实验目录定位。读到分支时先让学员推演下一行。

- `agent.py:179–186` 看同一个工具名如何分发。
- `airline_env.py:115–121` 找出记录调用、核对编号与写入状态的行。
- `airline_env.py:62–68` 用 R005 的三个事实走一遍资格条件。
- `airline_env.py:154–155,169–175,189–191` 追踪资格判断、提前返回与状态写入的顺序。

学员解释待记录。

## 6. 单变量对照

**预测问题**　固定这笔请求，只将分发模式改为 `codified`，预计哪些字段会变化，依据是哪段代码？

预测待记录。复用上次脚本，重新从同一示例创建环境。先对齐 facts、before 和 request，再比较 reply、after。工具内部日志可能补记可选参数。

```powershell
$probe | python -m uv run --extra ch5 python - codified
Write-Output "exit=$LASTEXITCODE"
```

| 实测观察 | 解释假设 | 待验证判断 |
|---|---|---|
| 待运行 | 待讨论 | 待提出 |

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

- 已理解到哪、尚存缺口及证据待课堂记录。
- 下次从开场后的 Android 类比与实验全景开始。
- 状态待开展。

## 10. 讲师备注

- 实际授课日期、停留步骤、学员预测与解释待记录。
- 真实输出与退出状态待记录。三项检查均待开展。
- 备课技能为 `vendor/ai-agent-book/skills/coding-agent-harness/SKILL.md`。
- 仅备课不追加进度。结束或中断后根据证据记录。
