# Day 48 — Agent 写的业务代码漏了权限检查，谁决定能否读到一条记录？

> 教材 `vendor/ai-agent-book/book/chapter5.md`「代码作为生成式 UI」第 712–726 行
> 实验 `vendor/ai-agent-book/chapter5/permission-embedded-data-objects/`，正文编号 5-15，目录 README 编号 5-12，以路径为准。
> 备课日期 2026-12-24 ｜ 授课日期 2026-12-24 ｜ 状态 ✅ 已完成

## 1. 建立概念与实验全景

上次核对订单是否符合退款政策。今天换成招聘 App，先问当前用户有没有权看某份简历。Android 列表页可以隐藏入口，但通知也能直接打开详情页。如果 Agent 新写的页面漏了检查，多个入口共用的读取接口就值得追踪。这里用 ContentProvider 类比统一入口，具体权限以教材代码为准。

教材第 716 行将用户、租户、角色等身份信息称为“访问上下文”。租户在本例中就是使用同一套招聘系统的一家公司。

```text
列表页 ─┐
        ├→ 详情页 → get(候选人 ID, 访问上下文) → 调用方观察返回值或异常
通知 ───┘                  │
                     样本记录、权限规则
```

- 任务是让没有权限预检的调用方读取候选人 C48。
- 学员在 PowerShell 运行两次同一段离线程序，只改访问者所属公司。
- 控制台分别记录内部加载、调用方收到的对象 ID 或异常及进程退出码。
- 最后用源码与两次输出说明哪一步决定记录能否交给调用方。

**确认问题** 如果只在列表页隐藏简历入口，从通知打开详情页时，哪一段检查可能根本没走到？

## 2. 实验前预测

固定候选人 C48 属于 acme，访问者是 recruiter1，角色 recruiter，调用同一个 get。先预测同公司时内部加载和外部返回各能观察到什么，并说明理由。对照前再预测换公司会影响哪一步。

学员起初把访问者 ID 当成加载或返回的对象 ID。对照 load_object 的入参和 return obj 后，预测同公司时两个 ID 都是 C48。跨公司时选择 B，认为权限检查会抛出异常，中断返回。

## 3. 运行实验

目录没有 main.py。demo.py 第 17–20 行连接数据库并清库，没有帮助参数分支，不执行。当前 ch5 环境缺少 psycopg2。备课已核对解释器、导入和签名。以下内存样本代替数据库加载，保留教材的类型注册、get 和权限判断。无需模型、数据库或新依赖。

**步骤 A** 进入实验目录并设置编码，输出当前位置，确认相对导入的起点。

```powershell
Set-Location 'F:\AIStudy\vendor\ai-agent-book\chapter5\permission-embedded-data-objects'
$env:NO_PROXY = 'localhost,127.0.0.1,::1'
$env:PYTHONUTF8 = '1'
$env:PYTHONIOENCODING = 'utf-8'
Get-Location
```

**步骤 B** 输入一条模拟记录和访问者信息。临时占位模块只满足数据库驱动导入，跳过建库，用内存函数按 ID 取样本。调用原版 get，分别打印内部取样和调用方实际收到的结果。保留当前 PowerShell 窗口供对照复用。

```powershell
$probe = @'
import sys, types
from unittest.mock import patch
db = types.ModuleType('psycopg2')
db.extras = types.ModuleType('psycopg2.extras')
sys.modules.update({'psycopg2': db, 'psycopg2.extras': db.extras})
from pedo.core.models import AccessContext, DataObject
from pedo.core.store import ObjectStore, PermissionDeniedError
from pedo.scenarios.hiring import register_hiring_types

with patch.object(ObjectStore, '_setup_db'):
    store = ObjectStore('offline')
register_hiring_types(store)
record = DataObject(id='C48', type_name='candidate', org_id='acme',
                    content={'name': 'Alice'}, created_at=0, updated_at=0)
def load_sample(key):
    obj = record if key == record.id else None
    print('loaded_id=', obj.id if obj else None)
    return obj

store._load_object = load_sample
actor = AccessContext(user_id='recruiter1', role='recruiter', org_id=sys.argv[1])
print('user=', actor.user_id, 'role=', actor.role, 'actor_org=', actor.org_id, 'record_org=', record.org_id)
try:
    result = store.get('C48', actor)
    print('returned_id=', result.id if result else None)
except PermissionDeniedError as exc:
    print('error=', type(exc).__name__, str(exc))
'@
$probe | python -m uv run --extra ch5 python - acme
"exit=$LASTEXITCODE"
```

学员亲自在 PowerShell 运行。课堂脚本对上面示例做了换行排版，三次控制台输出摘录如下，未另存文件。

## 4. 逐段读真实轨迹

三次均为 `user= recruiter1 role= recruiter`，目标记录均为 `record_org= acme`。

| actor_org | loaded_id | 调用方输出 | exit |
|---|---|---|---|
| acme | C48 | returned_id= C48 | 0 |
| other-org | C48 | error= PermissionDeniedError Tenant isolation: accessor org other-org != object org acme | 0 |
| None | C48 | returned_id= C48 | 0 |

本实验从业务代码发起读取开始。未验证身份签发、真实数据库隔离、模型请求或页面显示。样本加载日志仅供课堂观察。

## 5. 追到关键源码

相对实验目录分段读，先让学员指出发起调用与接收返回的位置。

- `pedo/core/store.py:124–130`，对照内部加载、空值分支、READ 检查与返回。
- `pedo/scenarios/hiring.py:162–168`，定位候选人类型和角色规则。
- 先做对照预测与实测，再读 `pedo/core/store.py:322–336、349–357`，核对组织条件和规则匹配的执行顺序。样本无父对象，无单独覆盖规则。
- 学员指出 get 没有接收权限函数的返回值，异常会中断 return obj。外层捕获异常后进程仍可正常退出，exit=0 无法证明读到了记录。

## 6. 单变量对照

只将访问者 org_id 从 acme 改到 other-org。复用上一步的程序，核对双方组织、加载 ID 和调用方结果。两次都由脚本构造身份，真实产品应核查身份由谁绑定。

```powershell
$probe | python -m uv run --extra ch5 python - other-org
"exit=$LASTEXITCODE"
```

追加对照只把访问者组织设为 Python 的 None。学员预测四个条件无法同时成立，角色规则仍允许读取。实际返回 C48。

```powershell
$probeMissingOrg = $probe.Replace('org_id=sys.argv[1]', 'org_id=None')
$probeMissingOrg | python -m uv run --extra ch5 python -
"exit=$LASTEXITCODE"
```

实测范围限于这个离线样本。若业务要求确认同公司才允许读取，缺失组织时应拒绝。真实系统是否允许这样的身份进入读取接口仍待核实。

## 7. 理解检查

1. 为什么详情页已有权限预检，共用的读取接口还需要检查？
2. 如果只把查询 ID 换成不存在的 C99，预计调用方看到什么，依据是哪一行？
3. 示意日志只有 loaded_id=C48 和 exit=0。有人报告跨公司看到了简历，下一步查什么证据？

<details><summary>讲师核对要点，回答后展开</summary>

1. 新入口可能省略预检。说明统一接口覆盖和可信身份两个前提。
2. 内存加载找不到记录，get 第 127–128 行提前返回 None，未走到 READ 检查。
3. 关联同一次调用的访问身份、记录归属、返回值或异常，再查响应内容和界面数据来源。内部加载和进程退出码均无法独立证明泄露。

</details>

## 8. 可选 AI 代码演示

第 3 节为最小离线演示，无额外作业。模拟输入和真实课堂输出分开记录。

## 9. 卡点

- 曾混淆访问主体和目标记录，通过 ORDER888 换例和返回语句复查后纠正。
- 定位时先查身份与异常日志，经提示后能根据响应正文判断数据是否交付。下一步为 Day 49 缓冲复盘。

## 10. 讲师备注

- 备课技能为 `vendor/ai-agent-book/skills/coding-agent-harness/SKILL.md`。
- 2026-12-24 完成三次离线实操、源码和三项理解检查，用时未统计。
- 概念通过。学员指出 Agent 交接可能遗漏关键数据，需要在数据访问层统一检查。
- 预测通过。C99 不存在时 get 提前返回 None，未进入权限检查。
- 定位通过。示意中两次 HTTP 均为 200，已确认调用者无权跨公司读取。学员选 B，依据是响应正文包含 C48 的详细资料。没有实际抓包，也未验证页面展示。
