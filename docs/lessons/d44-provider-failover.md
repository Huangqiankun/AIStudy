# Day 44 — Provider Failover：请求的供应商与实际路由为何可能不同

> 章节 `vendor/ai-agent-book/book/chapter5.md` § 故障与错误恢复（第 172–225 行）
> 实验 `vendor/ai-agent-book/chapter5/coding-agent/`
> 备课日期 2026-12-02 ｜ 授课日期 待开展 ｜ 状态 待开展

本文件是分步教学材料，不一次性贴入对话。45 分钟为参考，可跨会话；没有实际运行和理解检查时，不填完成状态。

## 1. 建立概念：是什么，为什么需要

**本课只回答**：当用户请求直连某个模型供应商时，Harness 如何根据凭据可用性解析出实际 provider、base URL 和 model；我们又该用什么证据区分“已选择兜底路由”与“请求已成功”？

**类比**：把 provider 解析器看成 OkHttp 的路由 Interceptor。业务代码声明“我要访问 Anthropic”，类似 Repository 发出一个逻辑请求；Interceptor 根据当前配置决定直连还是改走兼容网关。`requested_provider` 是业务意图，`provider` / `base_url` / `model` 是实际路由。类比边界是：本实验只观察发请求前的路由决策，不会真的建立网络连接，因此不能据此证明网关可达、鉴权有效或模型返回成功。

**最小概念**：Provider failover 不是简单把名字从 A 改成 B。路由改变后，客户端协议、base URL、凭据来源和模型 ID 可能要一起适配。Harness 应输出可审计的“请求值”和“生效值”，同时保留 `fell_back` 标记；但这些只证明配置解析结果，网络请求、响应和任务完成仍要另找证据。

```text
requested_provider=anthropic + requested_model
                    │
                    ▼
          Config.resolve() 路由判定
             ┌──────┴──────┐
        直连 key 存在     直连 key 缺失
             │              │
             ▼              ▼
      provider=anthropic   有 fallback key？
      base_url=None          ├─ 是 → provider=openrouter
      model=原模型           │       base_url=兼容网关
                             │       model=映射后 ID
                             └─ 否 → 配置错误

以上都只是“请求前的路由决策”，不是网络成功证据。
```

**实验全景预告**（只说明路线，不揭示结果）：

- 要完成的任务：离线解析同一个 Anthropic 请求，观察 Harness 最终选择的 provider、base URL、model、凭据来源和 `fell_back`。
- 学员会亲自运行：先核对 CLI；再运行“没有直连 key、存在兜底 key”的基线；随后只增加一个直连占位 key 做单变量对照。
- 会得到的产物：两份不含真实密钥的 JSON 控制台输出；不会触发模型或云端 API 请求。
- 结束时要能回答：requested provider 与 effective provider 有何区别，哪些字段能证明路由选择，为什么它们不能证明请求成功。

**确认问题**：如果日志里只有 `fell_back: true` 和 `provider: openrouter`，你会说“已经选中了兜底路由”，还是“OpenRouter 请求已经成功”？为什么？

## 2. 实验前预测

- 任务与输入：请求 `anthropic`，模型为 `claude-sonnet-5`；固定提供一个离线占位的 OpenRouter key。
- 固定条件：同一代码、requested provider、requested model、fallback key 和输出脚本；全程不调用网络。
- 观察点：`requested_provider`、`provider`、`model`、`base_url`、`fell_back`、`api_key_source`。
- 预测问题：基线没有 Anthropic 直连 key；对照只增加一个直连占位 key。你预测上述六个字段中哪些会变，哪些不变？请说明路由判断依据。
- 学员预测：待回答

## 3. 运行实验

讲师备课时已于 2026-12-02 运行 `python -m uv run --extra ch5 python main.py --help` 核实真实参数；中文帮助在当前 PowerShell 捕获中出现编码显示问题，但参数名可核对。未代跑本课目标实验。正式实验由学员在 PowerShell 中亲自运行，一次只给当前步骤的一个代码块，等待真实输出后再给下一步。

每条正式实验命令在给学员前，先做简短的概念拆解：

- 输入/读取：教材中的 `Config` 类，以及脚本显式设置的 requested provider、model 和两个占位凭据状态。
- 处理/筛选：`Config.resolve()` 先判断是否显式请求 OpenRouter，再判断直连 key，最后才判断 fallback key，并在回退时映射模型 ID。
- 输出/用途：只打印路由字段和“凭据来自 direct/fallback”的标签，绝不打印 key；用来核对决策分支，不用来证明网络请求。

**步骤 A：环境准备**

```powershell
Set-Location 'F:\AIStudy\vendor\ai-agent-book\chapter5\coding-agent'
$env:NO_PROXY = 'localhost,127.0.0.1,::1'
$env:PYTHONUTF8 = '1'
$env:PYTHONIOENCODING = 'utf-8'
```

**步骤 B：核对 CLI**（收到步骤 A 的输出后再给）

```powershell
python -m uv run --extra ch5 python main.py --help
```

**步骤 C：运行基线**（收到步骤 B 的输出并完成预测后再给）

基线把直连 key 显式设为空，并把 fallback key 设成不会用于联网的占位值。脚本导入配置后覆盖类属性，因此不会采用 `.env` 中可能存在的真实凭据。

```powershell
$env:LESSON_DIRECT_KEY = ''
@'
import json
import os
from config import Config

Config.PROVIDER = "anthropic"
Config.DEFAULT_MODEL = "claude-sonnet-5"
Config.ANTHROPIC_API_KEY = os.getenv("LESSON_DIRECT_KEY") or None
Config.OPENAI_API_KEY = None
Config.OPENROUTER_API_KEY = "offline-fallback-placeholder"

resolved = Config.resolve()
safe = {k: v for k, v in resolved.items() if k != "api_key"}
safe["api_key_source"] = (
    "direct" if resolved["api_key"] == Config.ANTHROPIC_API_KEY else "fallback"
)
print(json.dumps(safe, ensure_ascii=False, indent=2))
'@ | python -m uv run --extra ch5 python -
```

**准备观察什么**：先逐字段记录，不急着解释。尤其不要把 `provider` 与 `requested_provider` 合并成一个概念，也不要因为脚本正常退出就推断外部 API 成功。

**真实证据**：待学员运行并贴回输出。记录完整命令、退出状态和六个安全字段；本实验不保存或显示任何真实 key。

## 4. 逐段读真实轨迹

每次只展示一个片段，等学员解释后继续。以下区域只在实际运行后填写；自造例子必须单独标为“示意”。

| 片段 | 真实摘录 / 证据字段 | Harness 决定什么 | 外部系统发生什么 | 学员解释 |
|---|---|---|---|---|
| 请求配置 | 待运行 | 待读取 | 无网络调用 | 待回答 |
| 路由结果 | 待运行 | 待观察 | 无网络调用 | 待回答 |
| 模型映射 | 待运行 | 待观察 | 无模型请求 | 待回答 |
| 退出状态 | 待运行 | 配置解析结束 | 不能据此证明 API 成功 | 待回答 |

分别核对“用户请求了什么”“Harness 选择了什么”“网络是否执行”“响应是否成功”“任务是否完成”。本课的离线收据只覆盖前两层。

## 5. 追到关键源码

**源码锚点**：

- `vendor/ai-agent-book/chapter5/coding-agent/config.py:70-97` 的 `map_model_to_openrouter`：输入原生模型 ID，输出兼容网关使用的模型 ID。
- `vendor/ai-agent-book/chapter5/coding-agent/config.py:99-155` 的 `resolve`：按显式 OpenRouter、直连 key、fallback key、无可用 key 的顺序解析有效配置。
- `vendor/ai-agent-book/chapter5/coding-agent/main.py:114-157` 的 `initialize_agent`：CLI 覆盖配置，先验证和解析，再用 effective provider/model/base URL 创建 Agent，并显示回退提示。

课堂只截取与实际分支有关的约 20–40 行，分小段阅读。

- 输入 → 处理 → 输出：requested provider / model 与 key 可用性 → 分支选择和模型映射 → effective provider / base URL / model / `fell_back`。
- 与轨迹连接的关键行：`config.py:126-147` 决定直连或回退；`main.py:129-155` 把解析结果交给 Agent 初始化并显示有效路由。
- 如果改变这一行负责的行为：增加直连 key 后，先预测 `128` 行分支是否提前返回，再用单变量对照验证；不手改 vendor。
- 学员解释：待回答

## 6. 单变量对照

- 唯一改变的条件：`LESSON_DIRECT_KEY` 从空值改为非空的离线占位值。
- 保持不变：requested provider、requested model、fallback key、配置代码、输出字段和无网络条件。
- 对照前预测：待回答
- 对照命令：与基线使用同一段探针代码，只改变第一行；由学员亲自运行并贴回输出。

```powershell
$env:LESSON_DIRECT_KEY = 'offline-direct-placeholder'
@'
import json
import os
from config import Config

Config.PROVIDER = "anthropic"
Config.DEFAULT_MODEL = "claude-sonnet-5"
Config.ANTHROPIC_API_KEY = os.getenv("LESSON_DIRECT_KEY") or None
Config.OPENAI_API_KEY = None
Config.OPENROUTER_API_KEY = "offline-fallback-placeholder"

resolved = Config.resolve()
safe = {k: v for k, v in resolved.items() if k != "api_key"}
safe["api_key_source"] = (
    "direct" if resolved["api_key"] == Config.ANTHROPIC_API_KEY else "fallback"
)
print(json.dumps(safe, ensure_ascii=False, indent=2))
'@ | python -m uv run --extra ch5 python -
```

- 真实轨迹与结果：待运行

| 实测观察 | 解释假设 | 待验证判断 |
|---|---|---|
| 待运行后填写 | 待根据分支与字段讨论 | 若要证明 API 可用，仍需另做受控网络请求并保存响应/错误收据 |

先核对唯一变量确实生效，再解释差异。一次离线解析可以证明本版本代码的路由选择，不能证明供应商服务健康、凭据真实有效、模型支持该 ID 或任务能够完成。

## 7. 理解检查：每次只问一题

1. **概念复述**：requested provider 和 effective provider 分别代表什么？为什么 Harness 要同时保留？
2. **结果预测**：如果直连 key 存在但实际已失效，按当前源码会选择直连还是 fallback？这个离线实验能否发现失效？
3. **故障定位**：日志显示 `fell_back=true`，随后任务失败。你会怎样区分“路由没选对”“网关请求失败”“模型响应成功但工具链失败”？各看什么证据？

<details><summary>讲师核对要点（学员回答后再展开）</summary>

1. requested 是用户/CLI 意图，effective 是配置解析后真正交给客户端的路由；两者并存才能审计是否发生透明回退。
2. 当前解析只检查 key 是否非空，所以会选择直连；离线解析不能发现 key 失效，需要受控请求的鉴权响应才能验证。不能因此直接主张实现应自动重试，是否对认证错误回退还涉及安全与策略选择。
3. 依次核对解析收据（provider/model/base URL）、实际请求与 HTTP/SDK 错误、provider 响应、结构化工具调用与执行结果、最终业务状态；相邻阶段不能互相代证。

</details>

卡住时记录具体缺口，换一个 OpenAI 请求的小例子补讲，再检查。三项通过且实验、对照、源码讲解实际完成，才记 `✅`。

## 8. 可选 AI 代码演示

本课探针已经是完整的最小 Python 演示，学员只需运行、比较并解释，不要求修改 Python，也不另设 Kotlin 作业。

## 9. 卡点（课堂后共同记录）

- 已理解到哪：待开展
- 尚未理解及证据：待开展
- 下次从哪一小步继续：待开展
- 状态：待开展（授课后才选 `✅` / `▶` / `🔁`）

## 10. 讲师备注

- 实际授课日期、用时、停在哪一步：待开展
- 实验命令、模型、证据位置与必要真实摘录：本课为离线配置解析，不调用模型；待记录学员输出
- 学员的原始预测与后续解释：待回答
- 三项理解检查：概念 待检查 / 预测 待检查 / 定位 待检查
- 是否采用代码演示及原因：采用讲义内最小离线探针，避免真实凭据与网络调用干扰路由机制观察
- 本次观察、假设、待验证点：待开展
- 对应备课 skill：`vendor/ai-agent-book/skills/coding-agent-harness/SKILL.md`
- 进度处理：授课结束或中断后追加 Day 44 日志；仅备课不追加日志。
