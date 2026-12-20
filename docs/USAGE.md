# 安装与使用

当前 `0.1.0a3` 为源码交付的 alpha；未发布 PyPI 包。验证环境为 Linux / Python 3.12。当前功能和限额见[公共接口](INTERFACE.md)。

## 连接已有实例

使用已有知识时，先从该实例的部署或接续配置确认运行环境、数据目录和原成功回执。它们与代码仓库分别管理：

| 对象 | 保存什么 | 怎样选择 |
| --- | --- | --- |
| K 代码仓库 | 程序、接口与通用说明 | 用于开发和构建；拉取代码不等于更新运行安装 |
| Python 虚拟环境 | 已安装的 K、Ledger 及依赖 | 使用该机器、该项目或运行角色已选定的解释器；目录不必叫 `.venv` |
| K 数据目录 | 知识版本、审查、使用、反馈和原请求记录 | 从当前实例配置取得，作为 `--store`；不是源码目录或虚拟环境目录 |
| Ledger 材料库 | 知识依据及反馈原文的准确版本 | 由既有 K 实例绑定；普通查询不需要重新指定或创建它 |

同名项目在不同机器上可以使用不同路径。下面均为占位路径，须替换为本机已核实的选择。若数据在另一台机器或 VM 内，先通过已有获准连接到数据所在环境，再调用那里的库或 CLI；K 本身没有网络服务，宿主机的同名路径不自动指向 VM。运行资料与凭据留在私有配置中。

```sh
K_PYTHON=/absolute/path/to/selected-runtime/bin/python
K_STORE=/absolute/private/existing-knowledge
K_CONTEXT=/absolute/private/task-context.json
```

`K_STORE` 要填已核对的知识库绝对路径。CLI 会将空路径解析为当前目录，恰好位于知识库内时可能读写该库。下文的 `${K_STORE:?}` 在变量未设置或为空时让 Shell 停止执行这条命令。非空路径仍需核对实例身份。

确认所选环境已安装兼容的 K/Ledger，运行用户有权访问该实例。用配置中保留的原 `scope`、`operation` 和 `request_id` 调用 `operation`，按[中断后接续](#中断后接续)核对回执。恢复副本可能保留相同的 `store_id` 和相同的历史回执。还须[核对恢复点和后续决定](DATABASE_MAP.md#d4)，按切换记录确认当前实例。普通查询不会替用户完成切换。

已有实例无需运行 `init`、重新建库或重新建立材料锚点。位置尚未确定时，记录“未配置/未定位”；不要把一个新空目录当成原知识库。首次安装见[安装](#安装)，首次建库见[使用现有 Ledger](#使用现有-ledger)。

### 填写上下文并查询

将真实任务的上下文保存为私有 JSON 文件，例如：

```json
{
  "project": "example-component",
  "task_type": "component-documentation"
}
```

字段和值由调用者提供。查询要求 `kind` 相同，并且知识 `conditions` 中的每个键值都在 `context` 中精确匹配；上下文可以有额外字段。K 不从自然语言自动识别任务，也不做模糊语义匹配。例如，仅适用于 `component-documentation` 的知识不会匹配 `knowledge-entry-inspection`。这表示声明的适用条件未满足，不证明知识内容毫无参考价值；实际采用仍应核对原条件，不能仅为命中而改变任务标签。

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store "${K_STORE:?}" \
  query --kind feedback-attribution-guidance --context "$K_CONTEXT"
```

成功响应的 `data.versions` 包含知识文本、准确 `version_id`、适用条件、内容摘要、审查引用及已核对的材料来源。若 `data.next_after` 非空，使用同一类型和上下文，把游标传给 `--after` 继续读取；每页是一次观察，不构成跨页快照。

| 结果 | 含义与后续处理 |
| --- | --- |
| 尚未配置或定位实例 | 调用尚未发生；先确定环境和当前实例，不能记作查询无匹配 |
| 查询成功且 `data.versions` 为空 | 本次类型、上下文和分页位置没有匹配；不能推断整个库没有知识 |
| 查询失败 | 保留退出码和错误，例如权限、材料不可读或实例不一致；修复后可有界重试原只读查询，不解释为空结果 |
| 查询成功并命中 | 阅读内容、条件与来源，判断是否适用于实际工作；查询本身没有登记采用 |

**同一段正文出现多次时选哪条？** 不同谱系的有效版本可以同时命中。先核对每条的 `lineage_id`、适用条件、审查记录和依据，再选定 `version_id`。正文摘要相同也可能对应不同版本。结果按版本 ID 排序，第一条不代表最新或最适用。

用选定的版本 ID 和材料 ID 替换下面的示例值。

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store "${K_STORE:?}" \
  get --kind version --id version:returned-id
```

从版本记录的 `data.record.material_ids` 逐项选取材料 ID，读取对应原件。

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store "${K_STORE:?}" \
  read-material --id material:returned-id
```

`get --kind version` 中的 `version` 指记录类型。核对 `data.record.kind` 是否为任务需要的知识类型，尤其是直接使用既有版本 ID 时。`start_use` 按版本 ID 登记，不接收预期的 `kind`，也不要求先有查询记录。

`get` 退出 0 只说明本次取得了记录。检查 `data.record.state` 后，还要逐项检查 `data.materials[].status`。例如，旧材料库缺少某个原件时，知识版本可能仍是 `ACTIVE`，该项却是 `UNAVAILABLE`。遇到 `UNKNOWN` 也不能确认该材料可读。

`read-material` 成功时，`data.reference` 给出准确引用，`data.entries[].data` 是核验后的原件字节按 Base64 编码的结果。本次可读不证明已登记使用、实际执行或通过生产验收。

### 登记采用与真实结果

调用方确定要把知识用于后续实际工作后，通过 `write` 提交 `start_use`，在开始采用前取得回执。下面是请求字段示例：选择本任务自己的稳定请求/使用 ID，填入查询得到的准确版本，并保持真实任务上下文一致。

```json
{
  "schema": "operational-knowledge-v1",
  "scope": "example:independent-docs",
  "operation": "start_use",
  "request_id": "request:docs-start-001",
  "body": {
    "usage_id": "usage:docs-001",
    "consumer_ref": "example:local-agent",
    "task_ref": "task:docs-001",
    "version_id": "version:returned-id",
    "context": {
      "project": "example-component",
      "task_type": "component-documentation"
    }
  }
}
```

保存为私有的 `start-use.json` 后调用：

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store "${K_STORE:?}" \
  write --request /absolute/private/start-use.json
```

首次登记该使用时，K 核对版本仍为 `ACTIVE`、条件匹配且材料可读。原请求重放可返回历史回执。回执只证明当时登记成功，不授予行动权限。后续完成实际工作和核验后，使用同一 `usage_id` 提交 `complete_use`，其 `material.source_ref` 必须等于原 `consumer_ref`，`task_ref` 和 `context` 也必须与原使用一致。即使某个上下文字段未用于条件匹配，反馈时也要保留。

以下反馈仅示意字段。请按实际观察填写结果、检查、交付引用及知识的具体作用，保存为私有的 `complete-use.json`。不能照抄示例充当成功记录。

```json
{
  "schema": "operational-knowledge-v1",
  "scope": "example:independent-docs",
  "operation": "complete_use",
  "request_id": "request:docs-feedback-001",
  "body": {
    "usage_id": "usage:docs-001",
    "material": {
      "material_id": "material:docs-feedback-001",
      "source_ref": "example:local-agent",
      "task_ref": "task:docs-001",
      "context": {
        "project": "example-component",
        "task_type": "component-documentation"
      },
      "claimed_outcome": "UNKNOWN",
      "gaps": ["字段示例，尚未执行真实任务。"],
      "text": "请替换为实际观察、验证和交付依据，以及该准确知识版本在工作中的具体作用。"
    }
  }
}
```

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store "${K_STORE:?}" \
  write --request /absolute/private/complete-use.json
```

单独保存写入的退出码和响应。即使反馈写入失败，下面的使用查询仍可能成功。检查 `data.record.latest_feedback_id` 时要区分初始反馈和后续更正。写入结果不明时，按[该笔反馈的原请求](INTERFACE.md#接续一笔反馈)核对。

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store "${K_STORE:?}" \
  get --kind usage --id usage:docs-001
```

收到反馈回执后，可按 `receipt.result.feedback_id` 和 `receipt.result.material_id` 读取记录和实际材料，核对它们仍关联原使用与准确知识版本。方案形成、采用、修改、检查、提交与发布应按实际顺序描述；登记前已确定的方案不能归因为后来采用的知识。一次成功也不证明知识提高了成功率。反馈成为运行材料，是否据此修订或准入知识仍须明确审查。

响应丢失时先按原 `scope/operation/request_id` 查询回执或待决状态，再按[中断后接续](#中断后接续)处理。保留原请求，不换 ID 重做工作。上述流程可以由独立应用或本地 Agent 直接调用 K 公共接口完成，无需导入 P。


## 安装

以下步骤适用于首次安装、且尚无选定环境的情况。已有可用环境时，沿用该机器和运行角色的实际路径，先按[连接已有实例](#连接已有实例)核对；`.venv` 只是下面的新安装示例。

先确认 K 和 Ledger 各自要构建的源码提交。Ledger `0.2.0a1` 的[两个已核对提交](INTERFACE.md#准确材料引用与-ledger-绑定)包含不同的运行代码。建议从两份全新检出构建。切换提交后，即使 `git status` 干净，两个仓库各自忽略的 `build/` 也可能把旧模块带入新 wheel。

使用空的 `dist` 和尚不存在的虚拟环境目录。对已有的 `.venv` 重跑 `venv` 会保留已安装的包。即使换了 wheel，pip 也可能沿用满足版本要求的旧代码，且 `pip check` 仍通过。已有环境请保留，另选新路径并替换示例中的 `.venv`。

在 K 仓执行下面两步，将 `LEDGER_SRC` 换成所选 Ledger 仓的绝对路径。构建失败时先解决报错，保留原环境。

```sh
LEDGER_SRC=/absolute/path/to/infra-artifact-ledger
K_PYTHON="$PWD/.venv/bin/python"
(
    set -e
    unset PYTHONHOME PYTHONPATH
    python3.12 -m venv .venv
    "$K_PYTHON" -m pip install setuptools==84.0.0 wheel==0.48.0
    "$K_PYTHON" -m pip wheel --no-build-isolation --no-deps "$LEDGER_SRC" -w dist
    "$K_PYTHON" -m pip wheel --no-build-isolation --no-deps . -w dist
    "$K_PYTHON" -m pip install --no-index --find-links dist domain-operational-knowledge-core==0.1.0a3
)
```

在同一终端核对两仓源码、wheel 和安装目录中的 Python 文件清单与字节。只比较安装目录和 wheel 会漏掉构建时混入的文件。此检查只覆盖 `.py`，仍需确认选用的源码。若不一致，暂停连接实际知识库，先核对报错所指的构建或安装步骤。

```sh
"$K_PYTHON" -I -B - "${LEDGER_SRC:?请指定 Ledger 源码路径}" <<'PY'
import sys
from importlib.util import find_spec
from pathlib import Path
from zipfile import ZipFile

def sources(folder):
    return {p.relative_to(folder.parent).as_posix(): p.read_bytes()
            for p in folder.rglob("*.py")}

for name, repo in (("domain_operational_knowledge_core", Path.cwd()),
                   ("infra_artifact_ledger", Path(sys.argv[1]))):
    wheels = list(Path("dist").glob(f"{name}-*.whl"))
    if len(wheels) != 1:
        raise SystemExit(f"dist 中应有一个 {name} wheel，实际有 {len(wheels)} 个")
    wheel = wheels[0]
    expected = sources(repo / "src" / name)
    with ZipFile(wheel) as package:
        paths = [p for p in package.namelist() if p.endswith(".py")]
        packed = {p: package.read(p) for p in paths}
    if not expected or len(paths) != len(packed) or expected != packed:
        raise SystemExit(f"{wheel} 与 {repo} 的 Python 源文件不一致")
    spec = find_spec(name)
    if spec is None or not spec.origin:
        raise SystemExit(f"当前解释器找不到 {name} 的源文件")
    if sources(Path(spec.origin).parent) != packed:
        raise SystemExit(f"{name} 与 {wheel} 的 Python 源文件不一致")
    print(name, "OK")
PY
```

下文用 `"$K_PYTHON" -I -B -m domain_operational_knowledge_core` 调用与 `operational-knowledge` 相同的 CLI。`-I` 忽略继承的 `PYTHONPATH`，避免核对后又从其他源码目录加载旧版。即使直接指定 `.venv/bin/operational-knowledge`，也可能受 `PYTHONPATH` 影响。另开终端时，先将 `K_PYTHON` 设为已核对的解释器绝对路径。

运行时只依赖 Ledger 和 Python 标准库；无需 P、Local Hand、模型账户或网络服务。构建工具与 wheel 可以预先准备，安装后的本地调用可离线进行。

## 一个完整的合成示例

提供一个尚不存在的输出目录，其父目录应已存在：

```sh
"$K_PYTHON" -I -B examples/material_to_knowledge.py /absolute/private/new-knowledge-example
```

示例通过 Ledger 公共 API 创建独立合成材料库和锚点，然后：

1. 保存一份合成失败材料，取得精确制品版本。
2. 提出经验候选，确认待审候选不进入有效知识查询。
3. 由示例中明确的审查输入接受候选。
4. 重新打开知识库，查询匹配知识，按原材料版本取回字节并比较。

输出包含知识版本和材料引用。这验证库的独立调用，不表示真实生产效果或 Ledger A3 已完成。重复运行应选新目录；接续已有材料请求应使用 resume，不能覆盖示例目录。

## 完整生命周期示例

```sh
"$K_PYTHON" -I -B examples/knowledge_lifecycle.py /absolute/private/new-lifecycle-example
```

示例在独立目录发布合成材料、审查候选、登记使用、提交反馈，随后接受修订并退休新版。重开后，原使用仍指向已被替代的旧版（`SUPERSEDED`），退休的是新版（`RETIRED`）。示例保留各请求 JSON，数据和效果均为合成，不代表 P 或真实 Agent 已采用。

用示例的 `retirement.json` 中的请求标识查退休回执。将下列路径换成实际示例目录下的 `knowledge`。

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store /absolute/private/new-lifecycle-example/knowledge operation --scope example:operator --operation retire --request-id request:retirement
```

将下一条命令的 `retirement:returned-id` 换成上一步的 `data.receipt.result.retirement_id`。`get --kind version` 能查到版本状态，但不返回退休决定 ID。

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store /absolute/private/new-lifecycle-example/knowledge get --kind retirement --id retirement:returned-id
```

核对 `data.record.version_id` 与示例输出的 `revised_version` 一致，再查 `reviewer`、`reason` 和 `evidence_material_ids`。逐项检查 `data.materials[].status`。若依据来自反馈，还应[另查后续更正](DATABASE_MAP.md#d4)。

## 升级既有知识库

上面的合成示例使用新库，无需升级。若使用 0.1.0a1 创建的原知识库，先停用旧版调用者，保留一致性备份，再按[存储格式升级](INTERFACE.md#存储格式升级)核对目标目录。确认后对所选原库执行以下命令。

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store /absolute/private/knowledge upgrade
```

普通打开不会升级。升级保留原记录、回执、事件、待决请求和 Ledger 绑定；不要用复制活动主库或重新初始化代替升级。新建目录已是格式 2，无需该步骤。

## 使用现有 Ledger

选择调用方已确认的一个 Artifact 作为该逻辑材料域的锚点；ID 和其完整 metadata 会被保存及核对。建立新的知识目录：

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store /absolute/private/knowledge init \
  --ledger-db /absolute/private/ledger.sqlite \
  --anchor-artifact artifact:known-anchor
```

材料请求的完整 JSON 样例见[请求形状](INTERFACE.md#请求形状)。保存为私有普通文件后提交：

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store /absolute/private/knowledge write --request /absolute/private/material-request.json
```

新文本用 `publish_material` 发布。已有原件用 `register_material` 登记，提供[完整准确的 `reference`](INTERFACE.md#准确材料引用与-ledger-绑定)。两者都要填写 `source_ref`、`task_ref`、`context`、`claimed_outcome` 和 `gaps`。登记时从目标版本的 `external_source_refs` 核对 `task_ref`，不要根据文件名或最新版本猜测任务身份。

写入成功后，`replayed` 表示是否重放原请求，`receipt.result.reused` 表示该请求首次处理时是否复用了已有材料。重放一笔曾复用材料的请求，两项都为 `true`。另查 `observation.record_status`，记录可用时再看 `observation.materials[].status`，确认原件当前是否可读。

propose 引用已登记 material_id；review 使用 propose 返回的 candidate_id 和 candidate_sha256，明确 ACCEPT 或 REJECT、reviewer、reason 和材料依据。审查字符串用于归因，调用者必须位于受信本地权限边界内。

context.json 可写为 `{"platform":"linux"}`。查询与历史读取：

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store /absolute/private/knowledge query --kind build-guidance --context /absolute/private/context.json
```

若查询命中，选取返回的 `version_id` 替换 `version:returned-id` 后查版本。仅发布材料不会创建有效版本。

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store /absolute/private/knowledge get --kind version --id version:returned-id
```

可独立读取刚发布的材料。只有选定版本的 `material_ids` 包含此 ID 时，它才是该版本的依据。

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store /absolute/private/knowledge read-material --id material:build-001
```

query 返回知识文本、准确版本和材料来源。read-material 返回经校验的 Base64 字节；Manifest 的 entry_key 只是逻辑键，不应直接拼接为输出路径。查询不是实际使用登记；开始采用前调用 start_use，完成后调用 complete_use，字段见[使用与反馈接口](INTERFACE.md#使用反馈和版本变更)。

反馈说明应分别记录已有观察、实际采用和后续结果。材料可以在使用登记前取回；登记前已确定的方案，不能事后写成新知识带来的效果。登记后按准确版本执行并取得结果，也不自动证明该知识提高了成功率。若反馈的顺序或归因有误，用 `correct_feedback` 引用当前 `expected_feedback_id`，追加更正材料，保留原反馈和同一使用版本；不重做业务来修正文字记录。

## 中断后接续

初始化中断时先核对原目标目录，保留现场。升级中断时按[原库升级步骤](INTERFACE.md#存储格式升级)核对结果。`init` 和 `upgrade` 都没有业务请求 ID。

通过 `write` 提交的请求可以用原 `scope`、`operation` 和 `request_id` 核对成功记录。例如，下面的命令查询一次材料发布。

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store /absolute/private/knowledge operation \
  --scope example:operator --operation publish_material --request-id request:material-001
```

材料发布未完成或结果不明时，先查待决记录。

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store /absolute/private/knowledge pending --scope example:operator --operation publish_material --request-id request:material-001
```

**仅核对历史时，查到这里就停。** `resume` 会尝试写入。在 K 副本上接续待决发布，可能向[原绝对路径的 Ledger](INTERFACE.md#准确材料引用与-ledger-绑定)补写材料，成功回执却只记在发起接续的 K 副本中。不要用 `resume` 探测副本。

按下文核对原请求，确认当前 K 实例及其绑定的 Ledger 路径实际指向。确需接续时再运行下列命令。

```sh
"$K_PYTHON" -I -B -m domain_operational_knowledge_core --store /absolute/private/knowledge resume --scope example:operator --operation publish_material --request-id request:material-001
```

同一个请求 ID 不保证两份输入内容相同。`resume` 使用库内已保存的请求；若调用方持有完整原请求，也可通过 `write --request` 原样接续，让公共写入接口在事务内再次校验内容绑定。不要只比较反馈正文，结果字段、上下文及其他字段同样属于原请求。

`operation` 返回 NOT_FOUND 仅表示本次未查到已提交回执；材料发布或反馈还需检查对应 `pending`。本地 SSH 或调用进程超时、退出，不单独证明远端写入者已经停止；保留未知状态，核对原进程与原请求后再决定是否继续。不要将缺失回执解释为已经成功，也不要把它与知识查询的空匹配结果混用。

调用器应区分启动前失败和进程启动后的通信错误；后者保留执行状态待核对，不能记作“未派发”。退出码为零也需核对响应是否符合本次预期状态；失败、待核对或其他任务的状态不能作为本次成功依据。

响应编码损坏、存在重复 JSON 字段或无法完整解析时，保留原始输出并沿原请求核对，不能用替换解码后的文本或最后一个同名字段确认成功。诊断 stderr 与结构化 stdout 分别处理；诊断内容本身不替代回执和预期状态。

resume 使用原持久输入核对和接续，不需重新提供文本。propose/propose_revision/review/register_material/start_use/retire 均为单次 K 事务，丢响应后用原请求查询或原样重试。不要换请求 ID、改内容或重跑生产任务来猜测旧写入结果。身份冲突保留原件，核对所选库和原请求。

**材料 ID 已被占用时，接续哪笔请求？** 例如，`publish_material` 已保存待决请求，此时用同一材料 ID 调用 `register_material`，可能得到 `code=PENDING` 和 `commit_state=not_committed`。待决的是原发布请求。本次登记没有提交，也不能用 `resume --operation register_material` 接续。先按原发布的作用域、操作和请求 ID 核对 `pending`。原发布成功后，再用同一材料 ID 改做登记会返回 `CONFLICT`。

**调用前检查重复选项。** 调用器拼接命令时，应拒绝重复的 `--request`、`--scope`、`--operation`、`--request-id` 等单值选项。当前 CLI 对重复的有效值取最后一个。例如，同一作用域下有两笔待决材料发布请求，`resume --scope example:operator --operation publish_material --request-id req:one --request-id req:two` 会接续第二笔，第一笔仍待决。收到成功回执后仍要核对原请求身份。

**接续反馈时显式指定操作。** `pending` 和 `resume` 省略 `--operation` 时均使用 `publish_material`。同一作用域下，材料发布和反馈可以使用相同的请求 ID。此时省略操作名可能取回材料发布的成功回执，反馈仍待决。初始反馈用 `--operation complete_use`，更正用 `--operation correct_feedback`。

核对 CLI 输出时，先区分待决请求和已提交回执。

- `pending` 返回 `data.state=PENDING` 时，将 `data.request` 与完整原请求比对。此时还没有 K 的成功回执。
- `operation` 成功或 `pending` 返回 `data.state=COMMITTED` 时，回执在 `data.receipt`。`write` 和 `resume` 成功时，回执在顶层 `receipt`。若原响应丢失，对照可信配置和原请求核对 `store_id`、`scope`、`operation`、`request_id` 和 `fingerprint`，再检查返回的操作结果。
- 若已有可信原回执，逐字段比对[完整回执](INTERFACE.md#提交恢复与当前观察)，包括 `recorded_at` 和 `result`。即使 `usage_id` 相同，`result.reused` 不同也意味着回执有差异。发现差异时，保留两份记录，暂停接续并核对实例和历史。

如果 pending 只是读取失败诊断或生成报告失败，仍可使用原 scope/request_id 调用 resume；它会独立校验原意图及 Ledger 请求身份，不依赖诊断报告。原请求或成功回执绑定错误不会因此被绕过，已有失败记录保持原样。

写入报错时还须查看 `commit_state`。若错误明确为 `committed` 且标识原请求，保留这项提交声明，再通过原 `operation` 核对回执及指纹，不因响应生成失败而再次执行写入。当前回执读不出时，分别记录提交声明与读取错误；回执或所需材料尚未核对完成，就不能报告当前核验通过。

成功回执与材料当前可用性分开查看：历史已提交但 observation 显示 UNAVAILABLE/UNKNOWN 时，不据此认定旧操作失败或知识现在可以采用。缺库、损坏、权限或空间错误均不触发自动初始化。

当前记录无法完整观察时，operation 仍可返回已经核对的原 receipt；observation.record_status 为 UNAVAILABLE 或 UNKNOWN，record/materials 为 null，error 说明此次观察失败。不要把“历史提交已确认”当作“当前内容可以使用”。

STORE_INVALID 表示已定位的本地记录、索引或引用无法一致核对；保留原目录和请求调查原因，不能换请求 ID 绕过或自动重写记录。格式 1 的库可直接读取并接续原材料请求。需要登记使用时，先将选定原库显式升至格式 2。

SQLite 进程中断后若留下热回滚日志，打开原知识库会在 SQLite 明确要求时尝试一次原库回滚，再检查身份并读取。不要手工删除 `knowledge.sqlite-journal`，也不要复制仍在变化的单个数据库文件来绕过错误。忙错误先确认原写入者；恢复写权限或存储问题后沿原路径重开，再查询原 operation/pending。恢复未提交页面不会重做 Ledger 发布或生产任务，详见[公共接口](INTERFACE.md)。

## 验证与当前限制

安装依赖后，从源码测试：

```sh
PYTHONPATH=src .venv/bin/python -m unittest discover -s tests -v
```

单独检查编译结果，避免后续命令成功掩盖测试失败。

```sh
.venv/bin/python -m compileall -q src tests examples
```

验证安装包时，在 K 仓外的空目录执行以下命令。将 `K_PYTHON` 指向装有两个 wheel 的独立环境，替换测试目录路径。部分测试会另起 Python 进程，父进程的 `-I` 不会自动传给它们，因此要为整组测试移除继承的源码路径。

```sh
env -u PYTHONHOME -u PYTHONPATH "$K_PYTHON" -I -B -m unittest discover -s /absolute/path/to/this-repo/tests -v
```

再用同一解释器运行上面的两个合成示例。测试只使用临时数据，强制退出钩子只存在于测试脚本。

本版本不提供 P 自动接入、多租户鉴权或恢复副本自动启用。旧副本即使引用齐全，仍须核对恢复点和后续决定。[实施计划](IMPLEMENTATION_PLAN.md)记录了已验证的同机原路径切换和恢复后的实际使用，以及仍待验证的跨机切换。
