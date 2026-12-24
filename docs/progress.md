# 进度

本文件是**续课的唯一依据**。换智能体、换电脑后，读完这里就知道上次到哪、今天讲什么。
规则见 `AGENTS.md`「进度记录规则」。

---

## 续课安排（非上课日志）

本表保存学员明确提出的重讲或续讲安排，优先于日志推算。待开展不表示已上课；通过验收后将安排标为已完成，未完成则保持待续讲。

| Day | 安排 | 状态 | 依据 |
|---|---|---|---|
| 1 | 用新版讲义重讲 Agent 三要素 | 已完成 | 2026-10-15 已完成基线、对照、源码剖析和三项理解检查 |

## 日志（append-only，永不修改历史行）

状态图例：`✅` 实验、对照、源码讲解及理解检查均完成 ｜ `▶` 未完成或未跑通 ｜ `⏭` 跳过 ｜ `🔁` 需重讲

无待续课安排且日志为空时从 Day 1 开始。授课结束或中断后在表尾追加一行，永不修改已有行；重讲、续讲使用原 Day 号。旧记录保留当时口径，不代表新版重讲已通过验收。规则与材料维护不追加授课记录。

| Day | 日期 | 主题 | 状态 | 卡点 |
|---|---|---|---|---|
| 1 | 2026-10-13 | [Agent 三要素](lessons/d01-agent-three-elements.md) | ✅ | 断言写了三轮：过度指定→`none`/`any` 反→指定不足；变异电池四条全过 |
| 1 | 2026-10-15 | [Agent 三要素（新版重讲）](lessons/d01-agent-three-elements.md) | ✅ | 曾混淆 LLM 参数选择、Harness 传参和工具执行；经真实轨迹与 A/B/C 定位题后通过 |
| 2 | 2026-10-15 | [观察空间与动作空间](lessons/d02-observation-action-space.md) | ✅ | 曾混淆审计记录与模型消息、接口可用与必定调用；经真实 PDF 基线、`no_tool_calls` 对照和换例复查后通过 |
| 3 | 2026-10-16 | [ReAct 循环](lessons/d03-react-loop.md) | ✅ | 曾混淆工具调用请求与结果返回、结果已回传后的故障边界；经 `full/no_history` 对照、源码与换例复查后通过 |
| 4 | 2026-10-17 | [编排模式](lessons/d04-orchestration-patterns.md) | ✅ | 初始误判 LLM 可跳过固定节点；经本地桩对照、源码与控制流/记录复查后通过 |
| 5 | 2026-10-17 | [Harness 五要素](lessons/d05-harness-five-elements.md) | ✅ | 曾混淆输出、验证与纠正，并把用户症状当权威失败证据；经真实 AST 拦截对照、源码与三层定位复查后通过 |
| 6 | 2026-10-19 | [护栏与人工干预](lessons/d06-guardrails-human-intervention.md) | ✅ | 曾把条件判断、警告或审批日志当拦截证明，并把 `FAILED` 直接归因数据层；经强制/提醒对照、源码与证据分层复查后通过 |
| 7 | 2026-10-22 | [W1 闭环复盘（buffer）](lessons/d07-week1-buffer-review.md) | ✅ | 曾把被拒绝的原输入预测为数值返回；经结构化错误、源码链与 `Subscript` 换例复查后通过 |
| 8 | 2026-10-22 | [消息四种角色](lessons/d08-message-roles.md) | ✅ | 曾把 `assistant` 限定为工具调用、混淆历史结果与顶层 `tools`、把 `tool_calls` 当能力声明；经真实四角色轨迹、角色错标对照、源码链与三项复查后通过 |
| 9 | 2026-10-23 | [带工具调用的多轮](lessons/d09-tool-calling-multiturn.md) | ✅ | 曾把 ID 配对当执行证明、把严格校验当自动重试、混淆调用请求与结果消息；经真实两轮请求、ID 错配对照、源码与三层证据复查后通过 |
| 10 | 2026-10-26 | [Chat Template 与 KV Cache](lessons/d10-chat-template-kv-cache.md) | ✅ | 曾把缓存写入当缓存命中；又从源码发现 TTFT 实为完整响应耗时、教材对照混入消息重排；经本机模板、历史收据、修正版单变量探针及三项复查后通过 |
| 11 | 2026-10-26 | [两级缓存与成本](lessons/d11-two-level-cache-cost.md) | ✅ | 曾把计费比例当命中比例、把公式两项当两级缓存成本、混淆两级缓存与三层证据；经离线收据对照、40 行源码、边界换例及三项复查后通过 |
| 12 | 2026-10-26 | [提示工程](lessons/d12-prompt-engineering.md) | ✅ | 原预测删除工具描述会降低通过数，实测历史收据反为 7/10→9/10；经真实 request、task 0 用户输入差异、递归消融源码、下游证据链及配对复测边界复查后通过 |
| 13 | 2026-10-26 | [提示注入攻防](lessons/d13-prompt-injection-defense.md) | ✅ | 曾把越狱说成修改提示词、把 `executed=1` 当写入完成；经 D3/D4 同为 0% 的证据边界、运行时源码、路径逃逸反预测、隔离单变量探针及三项复查后通过 |
| 14 | 2026-10-27 | [W2 闭环复盘（buffer）](lessons/d14-week2-buffer-review.md) | ✅ | 曾把最终历史当实际请求、把空 `tool_calls` 误计为 1、把错标答对解释为忽略消息；经请求快照、修正探针、源码链与三项复查后通过 |
| 15 | 2026-10-27 | [工具定义设计](lessons/d15-tool-definition-design.md) | ✅ | 曾把参数 Schema 当返回契约、把顶层 `tools` 称为轨迹、把 `.py` 归因给示例；经完整定义/描述消融收据、39 行源码、归因换例及三项复查后通过 |
| 16 | 2026-10-28 | [Agent Skills 是什么](lessons/d16-agent-skills.md) | ✅ | 曾把离线预置分发当模型自主选择、把产物可读说成 Agent 打开；经三层加载轨迹、源码、直接脚本对照、独立回读及三项复查后通过 |
| 17 | 2026-11-02 | [Skills 在上下文中的位置](lessons/d17-skills-context-position.md) | ✅ | 曾把调用 ID/正文位置当作前缀证据、把全量稳定正文误判为必然破坏复用；经追加探针、system 改写对照、源码链与三项复查后通过 |
| 18 | 2026-11-03 | [Agent 状态栏](lessons/d18-agent-state-bar.md) | ✅ | 曾把状态栏误判为精简输入、把注意力当因果；经冻结 A/B 收据、seed 配对文本、源码链与执行分层换例后通过 |
| 19 | 2026-11-03 | [上下文压缩](lessons/d19-context-compression.md) | ✅ | 曾假定原文必长于摘要；经本地压缩反例、Token 漏记、源码链与截断/摘要/请求分层复查后通过 |
| 20 | 2026-11-05 | [隔离优于压缩](lessons/d20-isolation-over-compression.md) | ✅ | 曾把独立请求历史误解为 Result 内容不会进入主上下文；经请求标记探针、源码核验、完整/含糊任务对照和换例复查后通过 |
| 21 | 2026-11-06 | [W3 上下文布局与边界复盘（buffer）](lessons/d21-week3-buffer-review.md) | ✅ | 曾把主请求标记误解为只能证明子 Agent 看过；经冻结收据、源码核验、完整/含糊 Result 对照及三层换例复查后通过 |
| 22 | 2026-11-08 | [四种渐进式记忆格式](lessons/d22-progressive-memory-formats.md) | ✅ | 曾把随机 note ID 当语义标识、把完整句子塞入 JSON 最小值、把 session 标签当用户来源证明；经四模式离线对照、35 行源码、局部更新与请求注入换例复查后通过 |
| 23 | 2026-11-09 | [结构化索引](lessons/d23-structured-index.md) | ✅ | 曾混合扁平与关系检索、把 score 当固定属性，并误定位 RAPTOR 跨层截断；经 Graph/RAPTOR 离线对照、真实建树与查询源码、`top_k` 单变量实验及三项换例复查后通过 |
| 24 | 2026-11-10 | [知识抽取](lessons/d24-knowledge-extraction.md) | ✅ | 曾把字段定义误解为抽取值、把合法 JSON 误判为契约通过，并用单次结果推断因果；经真实收据、core/扩展对照、源码与 `null`/`false` 换例复查后通过 |
| 25 | 2026-11-11 | [稠密与稀疏向量](lessons/d25-dense-sparse-vectors.md) | ✅ | 曾把稠密误解为关键词检索、把明确错误类型当共享词，并混淆稀疏候选与稠密全量排序；经双路实测、分词探针、源码与 top-k 换例复查后通过 |
| 26 | 2026-11-12 | [检索管道（BM25 实验与剖析）](lessons/d26-retrieval-pipeline.md) | ✅ | 曾把 MRR=0.5 误判第 1、低估重复词影响，并漏查模型请求桥接；经 top-k 对照、源码链与三项复查后通过 |
| 27 | 2026-11-12 | [混合检索：融合为什么不等于重排](lessons/d27-hybrid-retrieval-fusion.md) | ✅ | 曾把未知归因随机、把 RRF 结果归因正确答案，并反向修改重排池；经双路实测、逐查询候选、源码、分数单变量对照和三项复查后通过 |
| 28 | 2026-11-13 | [W4 记忆与检索证据链复盘（buffer）](lessons/d28-week4-buffer-review.md) | ✅ | 曾把 RRF 第 6 名误判为融合阶段已丢失；经冻结收据、源码链、top-k 对照和 `list.take(5)` 换例后通过 |
| 29 | 2026-11-17 | [上下文感知检索](lessons/d29-contextual-retrieval.md) | ✅ | 曾把 raw 块缺总领信息继续当 contextual 排名不足原因，并误查回答模型；经 plain/contextual 实测、q08 前缀与 Top-K、源码链及三项检查后通过 |
| 30 | 2026-11-18 | [Agentic RAG](lessons/d30-agentic-rag.md) | ✅ | 曾把关键词拆分视为必然提分、混淆单次 top-k 与合并去重；经离线基线、同次数查询替换对照、回传源码、条号口径与三项检查后通过；未实跑模型自主检索 |
| 31 | 2026-11-19 | [记忆评估](lessons/d31-memory-evaluation.md) | ✅ | 曾误判跨语言关键词命中、定位时遗漏持久化回读；经离线评分、数字角色交换对照、评分源码与三项换例检查后通过；未实跑完整记忆系统或模型裁判 |
| 32 | 2026-11-19 | [日志脱敏](lessons/d32-log-sanitization.md) | ✅ | 曾把口令原值视为必要排障信息、主张保留校验失败的身份证；经离线基线、身份证校验诊断、字段名对照、源码和三项检查后通过；未运行模型脱敏或生产日志链 |
| 33 | 2026-11-20 | [Mem0 ADD-only](lessons/d33-mem0-add-only-retrieval.md) | ✅ | 曾把保留新旧事实的责任误说成移到查询侧；经离线相关性/时间对照、add/search 源码边界与三项检查后通过；未运行 Mem0、模型或向量库 |
| 34 | 2026-11-20 | [Memobase Profile 与 Event Memory](lessons/d34-memobase-profile-event.md) | ✅ | 曾把 Profile 说成非时间事件表，并忽略探针只检查 `created_at`；经视图 A/B、源码链、机械规则换例和三项检查后通过；未运行 Memobase、模型或存储后端 |
| 35 | 2026-11-23 | [W5 记忆系统证据链复盘（buffer）](lessons/d35-week5-buffer-review.md) | ✅ | 曾连续误判第一断点并混淆关键词评估与真实检索；经门控 A/B、评分源码、回读→检索→请求→答案换例和三项检查后通过；未运行真实记忆系统或生产日志链 |
| 36 | 2026-11-24 | [感知工具：显式截断与证据边界](lessons/d36-perception-tools.md) | ✅ | 曾把 content 当成功证明、把模型答错先建议重复同参数或换模型；经 max_length 对照、源码、续读边界与三项检查后通过；未验证 MCP stdio 或模型请求 |
| 37 | 2026-11-25 | [执行工具：写入前验证与副作用证据链](lessons/d37-execution-tools.md) | ✅ | 曾把第 82 行验证误作副作用点，故障定位初始只查验证阶段；经验证开关 A/B、源码顺序、绝对路径核对选择和三项检查后通过；未验证 MCP stdio、模型审批、容器沙盒或外部系统 |
| 38 | 2026-11-25 | [协作工具：够用但不过量的上下文交接](lessons/d38-collaboration-tools.md) | ✅ | 初始将订单号误作审批条件，并误判固定关键词能识别 `pan` 卡号；经 PowerShell 传参修正、minimal/离线摘要对照、源码与三项检查后通过；未验证真实 LLM、provider 请求或主 Agent 采用结果 |
| 39 | 2026-11-26 | [主动工具发现](lessons/d39-active-tool-discovery.md) | ✅ | 预筛选漏新闻的预测经实测修正，明确由 Harness 匹配候选；完成预筛选与主动发现、源码及三项检查；两组槽位均 2/2，未验证真实模型或业务工具 |
| 40 | 2026-11-27 | [主动工具选择](lessons/d40-active-tool-selection.md) | ✅ | 初始预测 K=5 会漏召回，逐任务实测修正，K=1 对照仍为 10/10；完成源码与三项检查，确认离线召回的证据边界 |
| 41 | 2026-11-27 | [MCP 协议证据链](lessons/d41-mcp-protocol-evidence-chain.md) | ✅ | 初始把版本差异预测为握手期，并一度把轨迹记录当执行证明；经 MCP 2.x/default 对照、源码门禁、产物覆盖诊断与三项检查后通过；未验证真实模型、远程 HTTP 或 Skill Hub 安装 |
| 42 | 2026-11-28 | [W6 工具全链路证据复盘（buffer）](lessons/d42-week6-tool-evidence-review.md) | ✅ | 曾把 MCP 非错误返回称为“加载成功”；经冻结收据 core/all 对照、汇总源码、日历 payload 与外部状态换例及三项检查后通过；未重放真实 MCP、LLM 或外部系统 |
| 43 | 2026-12-01 | [最小 Coding Agent Harness](lessons/d43-minimal-coding-agent-harness.md) | ✅ | 曾把模型正文中的 `in_progress` 当执行证据，并把无 `tool_calls` 当可靠完成条件；经 6/1 轮对照、源码、文件状态和三项检查后通过；本机 Ollama 两次均输出工具风格文本但未形成结构化调用 |
| 44 | 2026-12-02 | [Provider Failover](lessons/d44-provider-failover.md) | ✅ | 曾混淆 requested/effective provider，并把 key 非空当服务可用；经离线路由 A/B、源码、过期 key 换例和 HTTP 401 定位检查后通过；未发起真实云端请求 |
| 45 | 2026-12-03 | [日志诊断](lessons/d45-log-diagnosis.md) | ✅ | 曾把历史轨迹当断言对象、把 focus_turn 当重跑次数、混用两种断言；经基线/修复仿真对照、新轨迹与源码、阈值换例及三项检查后通过；发现 step_present 未验证先后顺序，未运行 LLM 或真实生产服务 |
| 46 | 2026-12-07 | [代码作为元能力](lessons/d46-code-as-meta-capability.md) | ✅ | 经离线解析器基线、已保存解析器加载对照、源码和三项检查后通过；曾把非空错误值误判为测试失败，经换例修正；只验证预置代码与样本字段门槛，未运行 LLM 或验证字段语义与新格式泛化 |
| 47 | 2026-12-24 | [代码化退款规则](lessons/d47-codified-refund-rules.md) | ✅ | 完成 R005 离线对照、源码与三项检查。曾混淆参数解析与业务校验、误读 not True，经换例修正，能凭关联退款流水定位问题。未运行真实模型或支付系统 |
| 48 | 2026-12-24 | [数据访问权限](lessons/d48-data-access-permissions.md) | ✅ | 完成同公司、跨公司、组织缺失三次离线实操、源码与三项检查。曾混淆访问者与目标对象，经换例纠正。能凭响应正文判断数据交付。未连接数据库或真实服务 |

---

## 路线（11 周 · 66 教学日 + 11 buffer 日）

**Day 号是计划序号，不是日历日。** 停两周也不用重编号。
每 7 的倍数 Day 是 buffer 日：只补欠账 / 清 `🔁` / 休息，**不上新课**。

| 周 | Day | 章 | 主线 |
|---|---|---|---|
| W1 | 1–6（7 buffer） | ch1 🟢 | Agent 三要素 / 观察与动作空间 / ReAct 循环 / 编排模式 / Harness 五要素 / 护栏与人工干预 |
| W2 | 8–13（14 buffer） | ch2 🟢 上 | 消息四种角色 / 带工具调用的多轮 / Chat Template 与 KV Cache 原理 / 两级缓存与成本 / 提示工程 / 提示注入攻防 |
| W3 | 15–20（21 buffer+复盘） | ch2 🟢 下 | 工具定义设计 / Agent Skills 是什么 / Skills 在上下文中的位置 / Agent 状态栏 / 上下文压缩 / 隔离优于压缩 |
| W4 | 22–27（28 buffer） | ch3 🔵 记忆(上) | 四种渐进式记忆策略 / 结构化索引 / 知识抽取 / 稠密与稀疏向量 / 检索管道（BM25 实验与剖析） |
| W5 | 29–34（35 buffer） | ch3 🔵 记忆(下) + ch4 起 | Contextual Retrieval / Agentic RAG / 记忆评估 / 日志脱敏（`mem0`、`memobase` 只读不跑） |
| W6 | 36–41（42 buffer） | ch4 🔵 工具 | 感知工具 / 执行工具 / 协作工具 / 主动工具发现 / 主动工具选择 / MCP 与 Skill Hub 协议证据链 |
| W7 | 43–48（49 buffer） | ch5 🟣 Coding Agent | 最小 coding-agent harness / provider failover / 日志诊断 / 代码作为元能力（**学员最有优势的一周**） |
| W8 | 50–55（56 buffer） | ch6 🟣 交互 | 异步与事件驱动 / 事件触发 / live-audio / 流式语音 / phone-agent（机器人类实验全跳过） |
| W9 | 57–62（63 buffer） | ch7 🟡 评估 **重点周** | 评估环境与指标 / tau2-bench-eval / **android-world 三天（D59–61）** / Elo 与成本分析 + 显著性检验实验 |
| W10 | 64–69（70 buffer） | ch7 尾 + ch8 🔴 | 记忆系统被评估（闭环 W4–5）/ **ch8 纯理论只读**：蒸馏、SFT、DPO 偏好对（不装 torch、不跑 RL） |
| W11 | 71–76（77 收尾） | ch9 🟠 + ch10 🟠 | 轨迹校验器 / 安全门 / 自进化与灰度回滚 / 并行编排 / A2A 与六种失败模式 / **结课：写下我自己的 Harness 清单** |

进入某一周时，才把那一周展开成日级细节写进当天的 lesson 文件。**不要提前把 77 天写死** —— 到第 5 周一定会与实际脱节。

天数分配的依据：ch2 给 12 天（全书最关键一章）；ch7 给 8 天，其中 `android-world` 独占 3 天（本质是 UiAutomator + 任务断言，与学员的 Espresso/UiAutomator 经验一一对应，是全书他唯一能反过来教讲师的地方）；ch8 压到 4 天纯理论，省下的挪给 ch7。

---

## 冷启动解析算法

1. 先读「续课安排」表；有待开展/待续讲项时，使用该行 Day，按对应讲义续上。
2. 没有待安排时，读「日志」表最后一行：`▶` / `🔁` 使用原 Day；`✅` / `⏭` 才取 Day + 1；日志为空从 Day 1 开始。
3. 用「路线」表把 Day 映射到章与主题。Day 是 7 的倍数时为 buffer 日，不上新课。
4. 检查 `vendor/ai-agent-book/chapterN/`，缺失则按 `AGENTS.md` 追加 sparse-checkout。
5. 重讲或续讲在原 lesson 的当前教学区记录。授课结束或中断后追加原 Day 日志，未完成保持待续讲，通过后将安排标为已完成，再推进下一 Day。
