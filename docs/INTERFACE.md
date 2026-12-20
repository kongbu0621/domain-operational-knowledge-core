# 公共接口：运行知识生命周期

`0.1.0a3` alpha，Linux / Python 3.12，单个受信本地数据域。已实现材料、候选、审查、查询、使用登记、反馈及更正、修订和退休；P 仓已通过这些公共接口实现知识查询、采用与反馈适配；本仓没有组合快照或副本启用接口。P 仓的五个安装态合成恢复窗口与操作规程见[组合恢复核对](https://github.com/kongbu0621/control-production-plane/blob/main/docs/COMBINED_RECOVERY.md)，不代表真实副本已切换。

## 库与 CLI

包名 `domain_operational_knowledge_core`，根导出 `initialize`、`open_store`、`KnowledgeError`。库不需要常驻服务；每次调用自行关闭数据库连接，不保留需要调用方关闭的连接句柄。

| 库入口 | CLI：`operational-knowledge --store DIR …` | 行为 |
| --- | --- | --- |
| `initialize(path, *, ledger_path, anchor_artifact_id)` | `init --ledger-db PATH --anchor-artifact ID` | 创建不存在的私有知识目录，绑定一个已有 Ledger；目标已存在则拒绝 |
| `open_store(path)` | 其他命令自动打开既有目录 | 检查知识库身份与格式，文件缺失不自动重建 |
| `store.execute(request_utf8)` | `write --request FILE` | 接收严格 UTF-8 JSON bytes；九种写操作见下表 |
| `store.get(kind, identity)` | `get --kind KIND --id ID` | 历史对象与当前材料观察；kind 为 material、candidate、review、version、usage、feedback、retirement |
| `store.query(kind, context, *, after="", limit=10)` | `query --kind KIND --context FILE [--after ID] [--limit N]` | 当前有效且条件匹配的知识；实际核对所需材料字节 |
| `store.read_material(identity)` | `read-material --id ID` | 校验准确材料版本并返回完整有界字节，JSON 中用 Base64 表示 |
| `store.get_operation(scope, operation, request_id)` | `operation --scope S --operation OP --request-id ID` | 原成功回执及本次状态/材料观察 |
| `store.pending(scope, request_id, *, operation="publish_material")` | `pending --scope S --request-id ID [--operation OP]` | 原材料/反馈发布待决输入与最近十条失败，或其已提交回执 |
| `store.resume(scope, request_id, *, operation="publish_material")` | `resume --scope S --request-id ID [--operation OP]` | 接续原发布请求；成功过则返回原回执 |
| `store.upgrade()` | `upgrade` | 原库格式 1 显式升级为 2，已是 2 时不新增状态 |

只读 CLI 成功为 `{"status":"OK","commit_state":"not_applicable","data":…}`。init/upgrade 成功使用同一形状，但 commit_state=committed，data 含 store_id；write/resume 直接返回提交 envelope。正常业务响应为一行 JSON。`--help` 提供普通帮助文本。输入文件无法打开或输出失败时可能没有 JSON，见[限额与错误](#限额与错误)。CLI 路径输入必须是有界普通文件，不接受 FIFO 或符号链接作为请求文件。

初始化在创建目标前失败为 not_committed；创建过程中结果未能完整确认时为 unknown，保留目录供核对；完成持久化后的重开检查失败仍为 committed，并在错误 details 中保留 store_id。失败后核对原目标，不能覆盖已存在的目录。只读命令的输出包装超限仍为 not_applicable。

初始化在创建目录前检查路径和完整身份的 JSON 表示，再把同一份已验证字节保存到数据库及身份文件。路径不能包含 NUL；Ledger 的解析后路径会进入 UTF-8 JSON 绑定，不能包含无法以 UTF-8 表示的文件名字节。这类输入返回 INVALID_INPUT / not_committed，不留下新知识目录；完整身份还须满足 256 KiB 及严格 JSON 结构限额。修正输入后可使用原目标继续初始化，既有 Ledger 不会因此被迁移或改名。

路径解析或目标探测遇到权限拒绝、文件名超过文件系统限制、符号链接循环，或相对路径的当前工作目录已消失时，初始化返回 IO_ERROR / not_committed；已有库打开时无法解析相对路径则返回 IO_ERROR / not_applicable。这些错误保留原文件及链接，不创建替代位置，修正实际原因后可沿原入口继续。可正常解析的 Ledger 链接仍绑定其解析后的路径。

打开既有库默认使用只读连接。若 SQLite 明确返回 `SQLITE_READONLY_ROLLBACK`，表示上次中断留下的热回滚日志必须先恢复，则重新核对私有文件与身份标记，针对同一既有库以 `mode=rw` 重开一次，由 SQLite 的锁和日志机制回滚未提交页面，随后核对库格式、身份并启用 query_only。不会手工删除日志、重放请求或初始化替代库。这个文件层恢复可能写回数据库，但不新增领域状态、回执或事件；只读 API/CLI 仍为 not_applicable。

所有连接在 SQLite 接触既有回滚日志前执行同一检查，包括已有库对象发起的写入和恢复重开：日志若存在，须为当前用户拥有、无组/其他用户权限且仅一个硬链接的普通文件。符号链接、悬空链接、FIFO、目录或不合要求的文件均拒绝并保留；日志不存在或已被并发提交删除是正常状态。此检查不通过时不会先让 SQLite 恢复或清理该日志。

库级 open_store 的失败统一为 not_applicable，表示打开与观察失败；写请求在提交前被同一检查拒绝仍为 not_committed。两者均不否认同键可能已有的历史提交。

知识目录必须仍是当前用户拥有、无组/其他用户权限的真实目录；每次连接（包括已有对象的调用及热日志恢复重开）都会重新检查，然后核对数据库、身份文件和回滚日志。连接时发现目录权限改变、变为符号链接或消失即拒绝，不重建目录；新材料发布不能绕过首次 K 连接检查直接写入 Ledger。恢复符合原约束的目录后，可继续使用原库对象和原请求。

身份文件上限为 256 KiB，新打开和已有对象每次连接使用同一有界读取。打开时不跟随最终文件名的符号链接，并使用非阻塞方式；对实际打开的文件再次检查普通文件类型、用户归属、私有权限、硬链接数及大小。读取最多取上限加一个检测字节，文件在大小检查后变大仍拒绝，不整文件载入或截断后接受；身份内容仍须与原绑定完全一致。

SQLite 内保存的身份副本同样按 256 KiB 的严格 JSON 解码，再与文件中的身份核对；重复字段、过深嵌套、缺失或非文本值均拒绝。读取该副本时临时限制 SQLite 单值/行的大小，先阻止超大值载入 Python，再检查 JSON 字节限额；检查后恢复连接原限额，不改变其他记录及诊断的契约。身份副本异常返回 STORE_INVALID，读取为 not_applicable、尚未开始写入的请求为 not_committed，原件保留，修正后可沿原请求继续。

仍在执行的写入者继续受 SQLite 锁保护，忙错误不触发上述回退。健康的只读库不要求改为可写；需要恢复但写权限不足或 I/O 失败时返回 IO_ERROR，保留文件，修正实际原因后可再次打开。损坏、格式或身份矛盾不会按该条件重试。本机制限于当前本地 SQLite 的中断事务恢复，不是组合快照启用或任意掉电恢复保证。

## 请求形状

每个请求恰含：

```json
{
  "schema": "operational-knowledge-v1",
  "scope": "example:operator",
  "operation": "publish_material",
  "request_id": "request:material-001",
  "body": {
    "material_id": "material:build-001",
    "source_ref": "example:build-tool",
    "task_ref": "task:build-001",
    "context": {"platform": "linux"},
    "claimed_outcome": "FAILED",
    "gaps": [],
    "text": "Synthetic build log: generated configuration was absent.\n"
  }
}
```

请求幂等键为 `(scope, operation, request_id)`，指纹覆盖完整规范化请求。对象键排序、数组保留顺序、字符串不做 Unicode normalization；相同键换内容冲突。scope 是去重边界；它和 reviewer、source_ref 都不构成身份认证或授权。

material_id 在一个知识库内全局唯一；`propose` 和 `propose_revision` 共用候选去重键 `(scope, proposal_id)`。同一作用域下，把已用的普通提案 ID 用于修订会返回 `CONFLICT`，即使更换了请求 ID。候选、审查和知识版本的对象 ID 由 K 创建后永久保留，不按文本相似度合并。

| operation | body 必需字段 | 结果 |
| --- | --- | --- |
| `publish_material` | `material_id source_ref task_ref context claimed_outcome gaps text` | 保存有界 UTF-8 原件到 Ledger，再提交材料记录 |
| `register_material` | 同上，将 `text` 替换为 `reference` | 首次登记该材料时，核对已有版本及全部预期内容，保存引用。复用已有材料不要求原件当前可读。两种情况均不写 Ledger |
| `propose` | `proposal_id kind content conditions material_ids` | 引用已有材料，创建待审候选；同 scope/proposal_id 同内容返回同一候选 |
| `review` | `candidate_id candidate_sha256 decision reviewer reason evidence_material_ids` | 同候选一个终态决定；ACCEPT 创建一个有效知识版本，REJECT 不创建知识 |

未知字段、重复 JSON key、非法 UTF-8、BOM、孤立 surrogate、浮点数、NaN、Infinity 均拒绝。所有字段均必需，不隐式填补缺少的来源、条件或缺口数组。

- 稳定 K ID 长 3–128 个 ASCII 字符，首字符为字母或数字，其余允许字母、数字、`.`、`_`、`:`、`/`、`-`。请求 `scope` 为非空、无 NUL、最多 256 UTF-8 bytes 的字符串；ASCII 名称最多 256 字符，非 ASCII 名称按 UTF-8 编码长度计，不按显示字符数计。
- `source_ref`、`task_ref`、`reviewer` 各为 1–512 UTF-8 字节，`reason` 为 1–4096 字节。字符串拒绝 NUL。`task_ref` 还拒绝 U+0000–U+001F 和 U+007F。K 在保存发布意图或写 Ledger 前检查这些字段。
- `claimed_outcome` 为 SUCCEEDED、FAILED、CANCELLED 或 UNKNOWN，表示调用方声明，K 不验证外部任务执行事实。
- `context`、`conditions` 为最多 16 项的字符串映射；键匹配 `[a-z][a-z0-9_]{0,31}`，值 1–256 UTF-8 bytes。
- `kind` 为 1–64 UTF-8 bytes 的类型名；content 为 1–65536 UTF-8 bytes，text 允许空内容且至多 65536 bytes。
- gaps 最多 16 个非空字符串，每项最多 512 bytes。material_ids、evidence_material_ids 各为 1–8 个不同材料 ID；候选与审查依据合计最多八个材料。
- 审查时使用同一份 `propose` 或 `propose_revision` 回执中的 `candidate_id` 与 `candidate_sha256`。`candidate_sha256` 绑定规范化的提案 `body`，包括按原顺序列出的材料 ID，修订时还包括 `expected_version_id`。不同 `scope` 提交相同的 `body` 可获得相同摘要和不同的候选 ID。仅凭摘要无法识别候选。`decision` 仅为 `ACCEPT` 或 `REJECT`。

## 使用、反馈和版本变更

所有操作仍经 write/execute 使用上面的同一 envelope；下表字段恰好匹配请求 body。

| operation | body 必需字段 | 结果与前提 |
| --- | --- | --- |
| `start_use` | usage_id、consumer_ref、task_ref、version_id、context | 返回 usage_id。首次登记该使用时，在同一事务中检查准确版本仍 ACTIVE、适用条件匹配、所需材料可读 |
| `complete_use` | usage_id、material | 返回 feedback_id/material_id；保存一次初始反馈及其运行材料 |
| `correct_feedback` | usage_id、expected_feedback_id、material | 追加时 expected_feedback_id 必须指向该使用当前的反馈，返回新的 feedback_id/material_id |
| `propose_revision` | propose 的全部字段，加 expected_version_id | 首次创建修订候选时，目标须为 ACTIVE，kind 不变，材料须包含目标版本未引用过的材料 ID。返回候选 ID 和摘要 |
| `retire` | expected_version_id、reviewer、reason、evidence_material_ids | 首次退休时核对指定版本仍有效且所列退休依据可读，返回 `retirement_id` |

usage_id 是调用方指定的全库唯一稳定 ID。consumer_ref、task_ref、context 沿用材料相应字段的类型与限额。相同 usage_id 和完全相同的作用域/内容换请求 ID 只复用原使用；变更任务、版本或上下文冲突。查询命中不产生 usage，使用登记也不证明外部业务实际执行或授予行动权限。

读取使用及反馈、复用使用或提交新反馈时，还会核对使用记录与唯一创建回执及其事件副本，确认原作用域、任务、消费者、上下文和准确版本未改绑。已保留回执但使用行缺失时，不能把相同 usage_id 当作新使用重新登记；记录与回执矛盾返回 STORE_INVALID，不写入新的反馈材料。可独立核实的历史成功回执仍可返回，当前对象异常另报 UNAVAILABLE；不会自动补造、覆盖或修复记录。修正实际数据问题后可沿原请求继续。

material 是完整的 publish_material body，包含一个新的 material_id、source_ref、task_ref、context、claimed_outcome、gaps、text；正文上限仍为 64 KiB，整个外层请求仍限 256 KiB。source_ref 必须等于原使用的 consumer_ref，task_ref/context 必须与原使用一致。反馈结果是调用方提供的观察，K 不自行推断外部事实。当前反馈入口发布有界文本；其他已有制品仍可通过 register_material 单独引用。

complete_use/correct_feedback 先在 K 保存完整原请求并预留该初始反馈或更正位置，随后经 Ledger 保存精确原件，最后在一个 K 事务内保存运行材料、反馈关联及回执。材料通过 material_id 可被新候选引用，反馈同时保留 usage_id、version_id、predecessor_id。这些提交不构成跨库原子事务。每次使用至多有一条初始反馈，每条反馈至多有一条直接更正。

- 原请求仍占用反馈位置时，换请求 ID 提交同一份更正会收到 `PENDING`。先按原作用域、操作和请求 ID 查询并接续。
- 原请求提交后，原样重放返回原回执和 `replayed=true`。并发提交同一请求的两个调用可以都成功，只产生一条反馈。
- 原请求提交后，仅换请求 ID，保持作用域、操作和完整内容相同，可取得新回执。此时 `receipt.result.reused=true`，`receipt.result.feedback_id` 仍指向原反馈，即使后来又有更正。同一位置改用不同内容则返回 `CONFLICT`。

更正使用新的材料 ID，保留原反馈，不新增使用次数，也不自动修改知识状态。引用反馈材料时，调用方应保留 `usage_id` 和 `feedback_id` 以便[审查时核对最新反馈](DATABASE_MAP.md#d4)。更正不会改动候选中已列出的材料 ID。K 核对这些原件时不会自动检查是否有后续更正。

没有原使用记录的结果不能用 complete_use 伪造先前采用；该操作返回 NOT_FOUND 且不写 Ledger。将结果通过 publish_material 保存，并在 gaps 明确填写例如 `MISSING_USAGE_RECORD: usage:missing; adoption was not registered`。它是带关联缺口的运行材料，可供审查，不计作已登记使用的完成反馈。

首次提交有效的 `propose_revision` 会创建待审候选。`candidate_sha256` 同时绑定 `expected_version_id`。首次接受修订（`ACCEPT`）时，K 再次检查目标仍有效，在同一事务内将旧版本置为 `SUPERSEDED`，在原 `lineage_id` 下建立唯一的 `ACTIVE` 新版本，并保存审查、版本关系和回执。两个竞争修订至多一个生效。本版不跨类型或谱系合并，不自动重新激活退休版本。

**目标已被替代或退休时，为什么还会报材料错误？** 对待审修订执行 `ACCEPT` 时，K 先核对候选和审查列出的材料，再检查目标版本。若 Ledger 中缺少所需原件，可能先返回 `MATERIAL_UNAVAILABLE`。材料齐全且其余输入有效时，过期目标返回 `CONFLICT`。两种情况都不产生审查回执，候选仍待审。可另行明确拒绝（`REJECT`）。

**再次收到候选 ID，是否重新进入待审？** 同一作用域内，保持操作和完整 `body` 不变，仅换请求 ID，可取得 `result.reused=true` 的新回执。即使修订目标已过期，原候选仍可复用。用 `get("candidate", candidate_id)` 核对当前状态，已接受或已拒绝的候选不会回到待审。

修订候选的 `conditions` 完整替换旧条件，K 不会从旧版本或材料的 `context` 补齐字段。例如，原条件为 `{"platform":"linux","language":"python"}`，修订只写 `{"language":"python"}`，接受后其他平台的 Python 任务也能匹配。显式写 `{}` 时，同一 `kind` 下任何合法上下文都满足条件，包括空上下文。省略 `conditions` 则返回 `INVALID_INPUT`。

`retire` 只针对 `expected_version_id`。首次退休核对的是 `evidence_material_ids` 列出的材料。未列入的原知识材料即使暂时不可读，也不妨碍凭其他可核实的依据退休。若修订先获接受，针对旧版本的退休请求返回 `CONFLICT`，不会转到新版本。若退休先提交，针对该版本的待审修订不能再被接受。

同一版本只能有一个退休决定。使用未占用的请求键，即使作用域不同，只要 `body` 完全相同，就可取得复用回执，`result.reused=true`，`retirement_id` 保持不变。改变审查者、理由、依据或仅调换依据顺序都会返回 `CONFLICT`。重放或复用时，即使原退休依据已不可读，仍可返回历史决定。记录可用时，逐项核对 `observation.materials`。

已登记使用不锁住知识。退休或替代后仍可提交原版本的迟到反馈和更正。重放原使用登记会返回原回执。使用记录可读时，`observation.record.state_at_start` 保持 `ACTIVE`，`observation.record.version_state` 才是本次观察的 `ACTIVE`、`SUPERSEDED` 或 `RETIRED`。历史成功不授予新使用许可。

`get("usage", usage_id)` 返回原使用及 `record.version_state`。`get("feedback", feedback_id)` 返回指定反馈、原知识版本和 `record.predecessor_id`。两者的 `record.latest_feedback_id` 均指向本次观察时该使用最新已提交的反馈。初始反馈尚未提交时，使用记录的该字段为 `null`，更正待决时仍指向更正前的反馈。判断原请求是否待决须另查 `pending`。

`materials` 随读取对象而变。使用记录观察原知识材料，反馈记录观察该条反馈的材料，退休记录观察退休依据。用指定反馈的 `record.material_id` 调用 `read-material` 可核对原件。历史回执始终与当前观察分开。

### 接续一笔反馈

直接调用 K 时，`start_use`、`complete_use` 和 `correct_feedback` 可以分别使用不同的 `scope`。使用记录中的 `scope` 属于采用请求，反馈记录及其材料中的 `scope` 属于该次反馈请求。即使请求 ID 相同，拿采用的作用域查反馈也可能查不到，或查到另一笔使用的反馈。

按[连接已有实例](USAGE.md#连接已有实例)设置 `K_PYTHON` 和 `K_STORE`。从保留的**该笔反馈原请求**中取出 `scope`、`operation`、`request_id`，分别赋给 `FEEDBACK_SCOPE`、`FEEDBACK_OPERATION`、`FEEDBACK_REQUEST_ID`。初始反馈用 `complete_use`，更正用 `correct_feedback`。省略操作名会查询或接续 `publish_material`。下面两条命令只接受这两种反馈操作，避免误用同名的材料发布请求。

先只读查询。

```sh
case "${FEEDBACK_OPERATION:?}" in
  complete_use|correct_feedback)
    "$K_PYTHON" -I -B -m domain_operational_knowledge_core --store "${K_STORE:?}" \
      pending --scope="${FEEDBACK_SCOPE:?}" --operation "$FEEDBACK_OPERATION" --request-id "${FEEDBACK_REQUEST_ID:?}"
    ;;
  *)
    echo 'FEEDBACK_OPERATION 仅接受 complete_use 或 correct_feedback' >&2
    false
    ;;
esac
```

`data.state=COMMITTED` 时核对 `data.receipt`，无需接续。`PENDING` 时将 `data.request` 与完整原请求比对，包括 `body.usage_id`、材料和更正时的 `expected_feedback_id`。核对不符时停止。只查历史也到此为止。

确认当前实例和原请求后，确需继续写入时才执行下面的命令。`resume` 会使用库中保存的输入，成功回执在顶层 `receipt`。诊断读取失败的处理见[中断后接续](USAGE.md#中断后接续)。

```sh
case "${FEEDBACK_OPERATION:?}" in
  complete_use|correct_feedback)
    "$K_PYTHON" -I -B -m domain_operational_knowledge_core --store "${K_STORE:?}" \
      resume --scope="${FEEDBACK_SCOPE:?}" --operation "$FEEDBACK_OPERATION" --request-id "${FEEDBACK_REQUEST_ID:?}"
    ;;
  *)
    echo 'FEEDBACK_OPERATION 仅接受 complete_use 或 correct_feedback' >&2
    false
    ;;
esac
```

通过 P `0.1.0a6` 投递初始反馈时，沿用 P 原采用请求的 K 库和顶层 `scope`。K 已提交但 P 未收到回执时，在 P 用原 `run_id` 和 `call_id` 执行 `resume-knowledge`。即使 K 后来已有更正，P 取回的仍是初始反馈回执。最新更正按[反馈记录](DATABASE_MAP.md#d4)另查。

`start_use`、`propose_revision`、`review`、`retire` 是单次 K 事务。输出丢失后核对原 `operation` 或原样重试，不重新执行外部业务。

## 存储格式升级

当前新库使用 SQLite 格式 2（`user_version=2`）。格式 1 和 2 都沿用请求与身份标记 `operational-knowledge-v1`。打开旧库不会自动迁移。格式 1 仍可处理材料、候选、审查、查询及原材料接续。新登记使用、反馈与更正、提议修订和退休需要格式 2，在格式 1 上调用会返回 `UNSUPPORTED_VERSION`。

升级前确认原目录和 `store_id`，停用旧版调用者，保留一致性备份。对选定原库运行 `store.upgrade()` 或 CLI 的 `upgrade`。格式 1 在一次 SQLite 事务内增加生命周期表和索引并更新格式号。原记录、事件、回执、待决输入、身份文件及 Ledger 绑定保持不变。旧版 `0.1.0a1` 无法打开格式 2，本版不提供降级。

**怎样确认升级结果？** 核对返回的 `store_id` 和 `format_version=2`。CLI 中这些字段在 `data` 内。`upgraded=true` 表示本次完成迁移，`false` 表示本次操作时库已是格式 2。已经使用格式 2 的 `0.1.0a2` 库无需再次迁移，仍须注意[长作用域的版本兼容性](#作用域兼容性010a3)。

`upgrade` 没有请求 ID，不生成业务回执。提交结果未知或输出丢失时，排除占用或输出故障后，核对原目录和身份，在同一库重试 `upgrade`。重试返回 `upgraded=false` 可以确认当前格式，无法据此判断先前哪次调用完成了迁移。

升级不读写 Ledger。即使原件暂时不可读，格式升级也可能成功。仍需另行核对原件和当前有效性。已有[同机原路径人工切换与恢复后采用记录](IMPLEMENTATION_PLAN.md#4-独立消费与组合恢复)。跨机切换仍待验证，K 没有自动启用恢复副本的接口。

## 准确材料引用与 Ledger 绑定

初始化时指定已有 Ledger 的数据库路径和一个已知 Artifact ID 作为逻辑锚点。K 保存其完整不可变 Artifact metadata，并在材料操作时通过公共接口重新核对；路径相同不代表绑定相同。锚点可以是调用方已确认的现有 Artifact，也可以由调用方通过 Ledger 公共入口建立；[合成示例](../examples/material_to_knowledge.py)展示后者。

K 初始化时将 Ledger 路径解析为绝对路径并保存。把 K 和 Ledger 一起复制到新目录后，K 副本仍访问原路径，不会自动改用旁边的同名 Ledger。原路径不可用时，旁边的副本不能补足这次读取。知识目录和 Ledger 路径均是本机私有配置。

复制同一 Ledger 会保留相同锚点。锚点只能识别逻辑材料域，无法区分这些副本，也不提供认证、写入互斥或快照回滚保护。本版不提供恢复副本启用或多副本写入协调。

reference 恰含 artifact_id、version_id、entries。entries 与实际根内容完整对应，顺序保持一致；不接受仅声明部分成员的完整性结论：

```json
{
  "artifact_id": "artifact:build-001",
  "version_id": "version:build-001",
  "entries": [
    {"entry_key":"@blob","blob_ref":"blob:build-001","sha256":"0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef","byte_length":42}
  ]
}
```

以上摘要仅为格式示例。单 Blob 根的 `entry_key` 固定为 `@blob`。Manifest 根按原顺序保留 Ledger 的逻辑键，不将键转换为文件路径。K 对每份材料的引用检查以下条件。

- `entries` 共 1–8 项，每项恰含上述四个字段。`entry_key` 互不重复，按 UTF-8 计为 1–512 字节，不能含 NUL。
- 每个 Blob 为 0–64 KiB。`byte_length` 必须为整数，不能为布尔值。
- 按不同的 `blob_ref` 累计，内容最多 256 KiB。多个条目引用同一 Blob 时，摘要和长度必须一致，容量只计一次，所有条目仍须保留。不同 `blob_ref` 即使摘要相同也分别计入。

`artifact_id`、`version_id`、`blob_ref` 使用 Ledger 的 [`StableId` 规则](https://github.com/kongbu0621/infra-artifact-ledger/blob/80df88249b065a72c729469272e45766f20630e9/docs/INTERFACE_PROFILE.md#L31-L38)，最长 256 个 ASCII 字符。K 自己的 `material_id` 最长 128 个。读取时先确认 Version 属于 Artifact，再核对 Root、Manifest、Blob 描述和实际字节。

`register_material` 要求 `task_ref` 与目标 Version 的 `external_source_refs` 中至少一项完全相同。来源列表为空或没有匹配项时，首次登记返回 `IDENTITY_CONFLICT`。Ledger 的来源引用最多 512 个字符，K 的 `task_ref` 最多 512 个 UTF-8 字节。超出字节上限会返回 `INVALID_INPUT`，不能截短原值来匹配。

`publish_material` 把 `task_ref` 写入新版本的来源列表。`source_ref` 记录调用方声明的来源，K 不要求它也列在 `external_source_refs` 中。原件校验通过不能证明来源归属或结果声明属实。

本版使用 Ledger `0.2.0a1` 的 `bounded-local-v0.1` 公共接口。较早验证的提交 `be50effeced6ba92d74f24bf5cb4478c9a65fc9d` 与原设计基线 `58b08fa9cb188c48feec45592a0f775c7178fd7a` 仅相差 README。后续提交 `80df88249b065a72c729469272e45766f20630e9` 保留相同包版本，但运行代码有变化。两个提交分别构建并通过 K 的合成测试，结论限于所测接口。K 仅导入 Ledger 根包，不读取其私有表。

## 提交、恢复与当前观察

publish_material 先在 K 提交原请求及待决状态，随后依固定身份调用 Ledger create/append，最后提交 K 材料引用及成功回执、移除待决输入。原件成功写入但 K 尚未完成时，可以只存在原件；这不是跨库原子事务，也不重新执行生产任务。原输入在待决期间保留，成功后 K 保存结构化材料引用及请求指纹，原件从 Ledger 读取。

resume 核对原 Ledger 操作的幂等身份、指纹及结果；尚未找到时只重试同一确定请求，由 Ledger 的同键事务幂等保证收敛。它不换对象 ID 或 key，也不把一次 NOT_FOUND 当作另起一次写入的依据。失败不会永久封禁该请求；身份冲突应先核对，不能重命名绕过。

读取或接续 K 持久记录时也核对绑定：待决输入必须匹配原请求键、指纹和材料预留；回执必须匹配查询键、库身份、指纹索引及同事务保留的完整事件回执，结果 ID、reused 和时间也不能单独替换。审查重新计算候选内容摘要，知识版本读取核对已接受候选、审查依据及选中记录的索引。字段、摘要或关联不一致返回 STORE_INVALID，保留原记录，不执行不同的请求或用重算新摘要掩盖内容改变。这是当前操作所涉及记录的一致性检查，不是整库审计、密码学防篡改或快照回滚检测。

材料还需对应唯一的初次创建回执及其事件原件；后续 reused 回执不能替代初次创建绑定。register_material 直接核对结构化材料、准确引用与原请求指纹；publish_material 读取原文字节后重建原请求，核对来源、任务、上下文、结果声明、缺口和正文，并核对原请求确定的 Artifact/Version/Blob 身份。即使另一版本正文完全相同，也不能替换原版本。发现材料绑定不一致时拒绝读取、查询或新准入，原成功回执仍单独保留。

对 `publish_material` 和 `register_material`，保持 `scope`、操作和完整 `body` 不变，仅换请求 ID，K 会在新回执中标记 `result.reused=true`。发布时用请求中的正文核对原记录，登记时用准确引用核对。原件暂时不可读时，复用仍可提交，当前材料状态另报 `UNAVAILABLE` 或 `UNKNOWN`。同一 `material_id` 改用其他作用域、操作或内容会冲突。材料读取检查兼容旧记录，不补写原材料摘要。存储格式升级另由显式 `upgrade` 完成。

pending 提供原请求及最近失败诊断；诊断 JSON 损坏或报告超限可能使这次报告读取失败。resume 独立读取并核对原持久意图或成功回执，不依赖诊断报告的解码和输出大小。诊断错误不删除原件，也不阻止已验证原请求按原 Ledger 身份接续；请求或回执自身的矛盾仍拒绝。

写成功返回 status=COMMITTED、commit_state=committed、replayed、receipt、observation。receipt 是不可变的原提交记录，含 store_id、scope、operation、request_id、fingerprint、recorded_at、result。result 按操作包含 material_id、candidate_id/candidate_sha256、review_id/version_id、usage_id、feedback_id/material_id 或 retirement_id，以及 reused。REJECT 的 version_id 为 null。

`fingerprint` 是请求的摘要。若在审查前复制 K，两个副本各自接受同一审查请求，`store_id`、`scope`、`operation`、`request_id` 和 `fingerprint` 可以全部相同，生成的 `review_id` 和 `version_id` 却不同。核对已有提交时，要和可信原回执逐字段比较整个 `receipt`，包括 `recorded_at` 和 `result`。`replayed` 和 `observation` 属于本次调用，不参与原回执比对。

replayed 表示同请求重放；reused 表示首次处理该请求时复用既有逻辑对象。更换请求 ID 不会重复创建同一材料、提案或等价审查。同材料尚在另一原请求中发布时返回 PENDING，调用方接续原请求。已决候选按审查 `body` 复用决定。即使作用域不同，使用未占用的请求键提交相同 `body`，仍可取得原 `review_id` 和 `version_id`。仅调换 `evidence_material_ids` 顺序也会返回 `CONFLICT`。复用成功后仍要检查版本当前状态和材料。

observation 与历史 receipt 分开，包含本次读取时间、对象当前状态和逐材料 VERIFIED / UNAVAILABLE / UNKNOWN。record_status=AVAILABLE 仅表示该次对象记录观察可返回，不证明每份材料现在可用，更不构成行动授权。当前对象/关联记录缺失或不一致时 record_status=UNAVAILABLE，临时读取故障等不能确定状态时为 UNKNOWN；此时 record 和 materials 均为 null，并附 error.code、message、details。

已核对成功的 receipt 继续返回；观察失败不冒充原操作 NOT_FOUND，也不使原提交重新执行。回执本身与原事件不一致时仍报错，不能用“当前未知”掩盖。新审查 ACCEPT 必须重新核对材料可读，REJECT 可以保存对现存但不可读材料的拒绝判断。

`get` 读取指定记录，记录本身缺失或绑定矛盾时会报错。记录可核对、原件无法核实时，`get` 可以成功并在 `materials` 中逐项报告 `UNAVAILABLE` 或 `UNKNOWN`。CLI 的字段位于 `data.materials`。同一原件缺失时，`read-material` 和需要它的查询页会失败。例如 Ledger 找不到已引用的 Blob，K 可返回 `MATERIAL_UNAVAILABLE`，其中 `details.ledger_code=NOT_FOUND`。

`query` 筛选 `kind` 相同且 `conditions` 中每个键值都在 `context` 中精确匹配的 `ACTIVE` 版本。结果按 `version_id` 排序，`limit` 为 1–20，`after` 为上一页游标，末页 `next_after=null`。每页是一次独立观察，发生并发更新时不保证跨页快照。查询不登记实际采用，`usage_recorded=false`。

每条结果包含知识正文、准确版本、审查和候选引用及已核对的材料。本页所需材料不可用时查询失败，不会静默跳过该版本。`content_sha256` 只计算 `content` 的 UTF-8 字节，不含类型、条件或材料。即使正文摘要相同，也要按 `lineage_id` 区分谱系，按 `version_id` 选定具体版本。

## 限额与错误

请求最多 256 KiB，JSON 深度 12、节点数 10000。输出最多 1 MiB，按紧凑 UTF-8 JSON 加末尾换行计，超限拒绝且不截断。CLI 对查询结果再加上 `status`、`commit_state` 和 `data` 封装后检查同一上限，因此库调用成功时 CLI 仍可能超限。错误响应也受此限额约束。诊断本身超限时返回简短 `LIMIT`，保留已知 `commit_state`。

**查询响应超限时如何处理？** 保持 `kind`、`context` 和本次 `after` 不变，调小 `limit` 重试。只用成功页的 `next_after` 继续翻页。单个版本会附带多份材料记录，`limit=1` 仍可能返回 `LIMIT`。此时没有新的游标，不能把这一页当作空结果或跳过它。

若已从 `ACCEPT` 审查回执取得 `receipt.result.version_id`，可用 `store.get("version", version_id)` 读回该版本，再按 `record.material_ids` 逐份调用 `store.read_material(identity=material_id)`。这样只能核对已知版本，不能证明查询完整或该版本当前可用。用新的 `usage_id` 登记使用时，`start_use` 会重新检查状态、适用条件和材料。重放原请求，或仅更换请求 ID 复用同一次登记，都不能授权新的使用。

SQLite 主库最多 256 MiB。空间或锁问题不允许自动另建空库。目录 0700、文件 0600，要求当前用户拥有。活跃数据库只用于可靠本地文件系统。

KnowledgeError 提供 code、message、commit_state、details；CLI 错误为同名字段加 status=ERROR。常见 code：INVALID_INPUT、UNSUPPORTED_VERSION、LIMIT、NOT_FOUND、CONFLICT、IDENTITY_CONFLICT、PENDING、MATERIAL_UNAVAILABLE、BUSY、STORE_INVALID、IO_ERROR。Ledger 错误通过 details.ledger_code 和 ledger_commit_state 保留来源分类。

| commit_state | 含义 |
| --- | --- |
| `not_committed` | 本次 K 领域操作未提交；不否认同键的旧提交 |
| `pending` | 原发布意图已保存，材料尚未确认完整提交到 K；Ledger 可能部分或全部写入 |
| `unknown` | 本地提交结果待核对。业务请求查原 `operation`，材料或反馈发布另查 `pending`。初始化核对原目录，升级按[存储格式升级](#存储格式升级)处理 |
| `committed` | 业务提交、初始化或升级操作已确认，后续输出或观察仍可能失败 |
| `not_applicable` | 只读观察，不表示有写入被撤销 |

只读命令也要区分参数解析和实际读取。例如，`get --kind version` 缺少 `--id`，解析失败时返回 `not_committed`。在有效库上补入 `--id '?'` 后，读取接口拒绝非法 ID，返回 `not_applicable`。两者都是 `INVALID_INPUT`，退出码均为 2，均未改写库。

CLI 成功退出 0。结构化错误按 K 顶层 `code` 判定退出码。`NOT_FOUND` 为 3，`CONFLICT` 或 `IDENTITY_CONFLICT` 为 4，`BUSY` 为 6，其余领域错误为 2。例如 `MATERIAL_UNAVAILABLE` 即使带有 Ledger 的 `NOT_FOUND` 也退出 2。

CLI 直接打开请求或上下文文件失败，或写入标准输出失败时退出 1。成功或错误响应的写入、刷新失败均按 I/O 失败处理；已处理的 stdout 失败不会在解释器退出时再次刷新并覆盖退出码。进程被杀或输出管道失效可能没有完整 JSON；不能单凭退出码认定未提交，按原请求核对。

## 作用域兼容性（0.1.0a3）

请求接收、持久记录校验、回执查询及 pending/resume 统一支持 256 UTF-8 bytes 的作用域，超限在写入前拒绝。仅扩大 scope；稳定 ID 仍为 3–128 个 ASCII 字符。原请求哈希和候选去重组合保持不变，完整作用域参与身份计算，不截断或规范化名称。

CLI 传递以连字符开头的作用域或知识类型时，使用 `--scope="$scope"` 或 `--kind="$kind"`，将选项和值作为一个参数传入。分开传入时，值可能被解析为选项。保留原始字符串，避免改动请求身份或查询条件。

原有短作用域记录无需迁移或重发。长作用域写入后必须使用本版或兼容后续版本读取和恢复，旧版本的 128-byte 校验器不支持这类新记录。

配套 P `0.1.0a6` 的适配器配置有两个作用域。`anchor.scope` 用于查询 K 的原回执，须原样保留，可含中文。顶层 `scope` 用于发起采用等新请求，只接受 1–256 个 ASCII 字符，首字符须为字母或数字，后续还可用 `_ . : / -` 五种符号。不要用新请求的作用域改写锚点。
