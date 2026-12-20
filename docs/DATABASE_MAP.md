# 从数据库看知识库：谁管理、谁使用、保存什么

**以数据库或存储区为中心，沿连线看相关仓库。** 本图覆盖 7 个 Public 组件与 2 个 Private 仓库，包含 D1～D7 七组存储角色、25 条用途连线；不是七个必须新建的数据库实例，也不是安装或部署清单。

[![数据库与存储到九个仓库的关系图](diagrams/knowledge-database-map.svg)](https://github.com/kongbu0621/domain-operational-knowledge-core/raw/012461e7fd2c328171d0d9ed5f8338fca6f4de93/docs/diagrams/knowledge-database-map.png)

[打开高清原图，点击放大](https://github.com/kongbu0621/domain-operational-knowledge-core/raw/012461e7fd2c328171d0d9ed5f8338fca6f4de93/docs/diagrams/knowledge-database-map.png) · [SVG](diagrams/knowledge-database-map.svg) · [Mermaid 图源](diagrams/knowledge-database-map.mmd) · [生成说明](diagrams/KNOWLEDGE_DIAGRAMS.md#database-map)

图中从存储展开参与者，**箭头不表示数据流向或可以直接连接数据库**。实线表示组件管理所属记录的规则及写入；虚线表示通过管理者接口、宿主端口使用数据，或交回结果由宿主保存。图中“待实现”和“计划交回”保留制图时点，当前源码的分工见下表。D2 连线上的“稿件”指发布到 Ledger 的文档，日常草稿和提案保存在 D1。

- **D1 共库、分记录归属：** 工作台与 Runtime 按既有同库事务合同协作；语义组件计划经宿主适配落库。共享连接不允许任意跨组件改表。
- **D2 按内容版本关联：** Ledger 保存准确字节，业务状态留在相应状态库；一个逻辑 D2 可以对应不同宿主绑定的物理实例。
- **D3 是文件，D7 是派生结构：** 经验 Git/文件不是 SQLite；索引可在保留准确来源和构建配置后重建，不能替代权威内容及业务记录。
- **D4/D5/D6 各管状态：** K、P、Local Hand 各自负责知识、生产、执行事实，按需通过接口组合。Wiki 没有独立数据库。

<a id="database-usage-tables"></a>

## 每组存储的一对多说明

一张表对应一个存储中心，一行对应图中的一条连线。每行同时说明记录内容和访问方式，避免把“通过接口引用”理解成“直接改别人数据库”。Wiki 和语义组件已有基础合同，新增检索与业务适配仍须分项验收。已有接口不等于本工作区已经安装和接通全部流程。

[D1 宿主协调 SQLite](#d1) · [D2 Ledger 内容 SQLite](#d2) · [D3 经验 Git 与文件](#d3) · [D4 K 知识状态库](#d4) · [D5 P 生产状态库](#d5) · [D6 Local Hand 执行存储](#d6) · [D7 派生检索索引](#d7)

<a id="d1"></a>

### D1：宿主协调 SQLite

工作台与 Runtime 在现有合同下协作；新增语义记录计划复用宿主存储适配。工作台根据原任务、原调用和材料版本重放 Wiki 候选，保存时再记录草稿或提案。共享数据库保留各组件的记录所有权和接口边界。

对应图中 **4 条连线**：

| 相关仓库（类型） | 与这组存储的关系 | 管理、保存或使用什么 | 访问方式与边界 |
| --- | --- | --- | --- |
| [knowledge-intake-workbench](https://github.com/kongbu0621/knowledge-intake-workbench)<br/>Private | **管理：业务、任务、修订与采用** | 管理材料登记、研究草稿及各次修订正文、更新提案、权限、任务、策略、审阅发布和采用记录。 | 材料与发布到 Ledger 的文档引用 D2 的具体版本。共享事务不授予修改其他组件内部表的权限。 |
| [infra-model-runtime](https://github.com/kongbu0621/infra-model-runtime)<br/>Public | **管理：调用身份、状态、预算与恢复** | 管理原调用身份、状态、用量、预算占用/结算和恢复记录。 | 已有同库事务合同；业务与调用状态按合同协调。准确输入输出经宿主内容端口保存 D2。 |
| [knowledge-semantics](https://github.com/kongbu0621/knowledge-semantics)<br/>Public | **计划管理：定义、关系、血缘记录** | 计划管理版本化定义、概念关系、证据关联与血缘记录，引用 D2 的准确材料。 | 关系持久化仍待实现。通过明确存储接口落到宿主库，首次写入同时交付格式、迁移和恢复合同。 |
| [llm-wiki-core](https://github.com/kongbu0621/llm-wiki-core)<br/>Public | **交回宿主处理候选** | Wiki 核心组装正文、核对引用，更新提案还要绑定基础修订。 | 工作台负责保存与采用。Wiki 核心不直接写 D1。 |

<a id="d2"></a>

### D2：Ledger 内容 SQLite

Ledger 管理稳定内容身份、不可变版本、来源引用和成功写入记录。各宿主可绑定不同的 Ledger 实例。

**怎样确认原件现在可读？** Ledger 的 [`get_operation`](https://github.com/kongbu0621/infra-artifact-ledger/blob/80df88249b065a72c729469272e45766f20630e9/docs/INTERFACE_PROFILE.md#L170) 能核对原写入及结果引用。要检查材料，调用 K 的 `read_material(material_id)`。K 按绑定的成果和版本核对来源、条目和内容描述，再通过 Ledger 的 `read_blob` 核验实际字节。读取结果只反映当次检查，不产生新的写入回执。

**哪些原件可以登记？** K 首次登记已有版本的材料时会核对任务来源和完整清单，还会检查[材料限额](INTERFACE.md#准确材料引用与-ledger-绑定)。Ledger [按字符计数](https://github.com/kongbu0621/infra-artifact-ledger/blob/80df88249b065a72c729469272e45766f20630e9/docs/INTERFACE_PROFILE.md#L38)，允许清单中的 [`entry_key` 长达 512 个字符](https://github.com/kongbu0621/infra-artifact-ledger/blob/80df88249b065a72c729469272e45766f20630e9/docs/INTERFACE_PROFILE.md#L72-L78)。例如用 171 个“中”作键，编码成 UTF-8 后有 513 字节，超过 K 的 512 字节上限。K 会拒绝登记，不能截短键或省略条目来引用原版本。

对应图中 **8 条连线**：

| 相关仓库（类型） | 与这组存储的关系 | 管理、保存或使用什么 | 访问方式与边界 |
| --- | --- | --- | --- |
| [infra-artifact-ledger](https://github.com/kongbu0621/infra-artifact-ledger)<br/>Public | **管理内容和写入记录** | 为 `create_artifact`、`append_version` 和 `import_bundle` 的成功写入保存幂等记录。 | 当前公共 SQLite 实现用 payloads BLOB 保存内容。保存成功确认内容事实，不决定稿件发布或知识生效。 |
| [knowledge-intake-workbench](https://github.com/kongbu0621/knowledge-intake-workbench)<br/>Private | **接口读写材料、模型内容与发布文档** | 保存导入材料、模型调用的输入、发送内容和响应。发布到 Ledger 时写入含指定修订和审阅记录的文档。 | 保存研究草稿、人工修订或更新提案只更新 D1，不为每次编辑新建 D2 版本。 |
| [infra-model-runtime](https://github.com/kongbu0621/infra-model-runtime)<br/>Public | **端口读写：准确请求与返回内容** | 经宿主内容端口固定和核对实际请求及响应，使恢复仍使用原内容版本。 | 不直接操作 Ledger 内部表；调用状态与预算仍属于 D1，不在 D2 再建竞争调用账本。 |
| [llm-wiki-core](https://github.com/kongbu0621/llm-wiki-core)<br/>Public | **经宿主读取依据** | 宿主向 Wiki 核心提供获准的材料和模型结果，取得带引用的候选。 | Wiki 核心不直接连接 D2。原始模型响应和组装后的候选正文应分别核对。 |
| [knowledge-semantics](https://github.com/kongbu0621/knowledge-semantics)<br/>Public | **计划引用：关系证据及来源版本** | 语义关系绑定具体材料版本、片段或稿件修订；需要内容核对时由宿主提供读取能力。 | 关系及血缘记录归 D1；引用 D2 不等于复制可编辑正文，也不授予直接写库权限。 |
| [domain-operational-knowledge-core](https://github.com/kongbu0621/domain-operational-knowledge-core)<br/>Public | **接口读写材料原件** | K 通过绑定的 Ledger 保存运行和反馈材料原件，也可在 K 登记已有材料的准确版本。 | 用 `read_material` 核对材料字节。知识版本的正文、条件和状态由 D4 管理。 |
| [control-production-plane](https://github.com/kongbu0621/control-production-plane)<br/>Public | **接口读写：成果归档与版本读回** | 通过已有适配归档成果，并按指定版本读回；生产运行与验收记录引用这些内容。 | 使用 P 配置绑定的 Ledger；验收事实属于 D5，归档成功不等于成果验收通过。 |
| [infra-local-hand](https://github.com/kongbu0621/infra-local-hand)<br/>Public | **可选接口：封存结果与证据归档** | 按配置将已封存的结果和证据归档，并保留准确内容引用供调用方核对。 | Ledger 归档可选；机器任务状态和工作文件仍归 D6，不因归档而合并为一个库。 |

<a id="d3"></a>

### D3：经验 Git 与文件

经验正文以 Git、Markdown 和附件文件保存。工作台可以按配置导入指定版本；写回经验库须走明确的发布流程。Git 原文与 Ledger 导入快照通过来源版本关联。

对应图中 **2 条连线**：

| 相关仓库（类型） | 与这组存储的关系 | 管理、保存或使用什么 | 访问方式与边界 |
| --- | --- | --- | --- |
| [engineering-experience](https://github.com/kongbu0621/engineering-experience)<br/>Private | **管理：经验正文、案例与 Git 历史** | 维护成功和失败案例、适用条件、证据与正文修订，是这些经验源文件的维护方。 | 通过 Git/文件流程变更正文；经验收录不会自动完成 K 的正式知识准入。 |
| [knowledge-intake-workbench](https://github.com/kongbu0621/knowledge-intake-workbench)<br/>Private | **经流程：固定提交导入；批准后发布** | 选定 Git 提交、文件及摘要，导入获准材料到 D2，并在 D1 记录来源；批准发布时走原发布流程。 | 具体配置和接入需核对；导入不是同步覆盖，AI 生成或采用草稿不自动修改经验源文件。 |

<a id="d4"></a>

### D4：K 知识状态库

K 在 `knowledge.sqlite` 中保存候选和正式版本的正文、适用条件及材料 ID。用 `get("version", version_id)` 查指定版本，用 `query` 查符合当前任务条件的有效版本。开始新使用时，`start_use` 会重新核对指定版本和所需材料。

对应图中 **3 条连线**：

| 相关仓库（类型） | 与这组存储的关系 | 管理、保存或使用什么 | 访问方式与边界 |
| --- | --- | --- | --- |
| [domain-operational-knowledge-core](https://github.com/kongbu0621/domain-operational-knowledge-core)<br/>Public | **管理：审查、有效性、使用与退役** | 保存材料与 Ledger 版本的绑定、候选、审查决定、版本及其替代关系、使用、反馈和退役记录。 | 稿件发布不触发 K 准入。已被替代或退役的版本仍可追溯，原使用的后续反馈仍归原版本。 |
| [control-production-plane](https://github.com/kongbu0621/control-production-plane)<br/>Public | **经 K 投递学习候选、查询、登记采用和反馈** | P 在 D5 保留原请求和 K 返回的完整成功回执。 | 对已选知识的任务，P 在执行器预检后[重新检查](https://github.com/kongbu0621/control-production-plane/blob/7fcc473ee41d7cb3c35e0a966de8de36dd98e9e9/docs/KNOWLEDGE.md#L67-L77)原使用、指定版本及其材料，再决定能否提交。 |
| [knowledge-intake-workbench](https://github.com/kongbu0621/knowledge-intake-workbench)<br/>Private | **计划经 K：递交候选、读取资格** | 业务确需正式知识时，通过 K 接口递交候选或使用已获准版本，并记录业务关联。 | 按需接入；普通阅读、编辑或草稿保存不以 K 为前置，工作台不能自行把 K 状态改成有效。 |

**P 选版时固定了哪些内容？** [选择结果中的 `item`](https://github.com/kongbu0621/control-production-plane/blob/7fcc473ee41d7cb3c35e0a966de8de36dd98e9e9/src/control_production_plane/knowledge.py#L261-L273) 保存谱系、版本、正文摘要、审查引用和适用条件或其摘要。它不保存完整任务上下文。两个任务即使额外字段不同，也可能得到相同的 `item`。P [登记采用](https://github.com/kongbu0621/control-production-plane/blob/7fcc473ee41d7cb3c35e0a966de8de36dd98e9e9/src/control_production_plane/knowledge.py#L328-L344)时按计划指定的版本重新核对，并把本次完整 `context` 写入 `start_use` 请求。若选定版本已被替代，P 不会自动改用正文相同的其他版本。

**接入 P 前先确认 K 已升级。** P [要求使用已升级的原库](https://github.com/kongbu0621/control-production-plane/blob/7fcc473ee41d7cb3c35e0a966de8de36dd98e9e9/docs/KNOWLEDGE.md#L9)。误接格式 1 时，查询和选择仍可能成功，登记使用时 K 库返回 `UNSUPPORTED_VERSION`。P 命令行可能只显示 `ADAPTER_ERROR` 和 `commit_state=unknown`。仅凭此错误无法判断原因，先核对所选实例和 [P 保留的原请求](https://github.com/kongbu0621/control-production-plane/blob/7fcc473ee41d7cb3c35e0a966de8de36dd98e9e9/docs/KNOWLEDGE.md#L53-L63)。

若已确认是格式问题，且 P 的采用请求仍为 `PENDING`，在[原库升级](INTERFACE.md#存储格式升级)后，用原 `run_id` 和 `call_id` 调用 P 的 [`resume-knowledge`](https://github.com/kongbu0621/control-production-plane/blob/7fcc473ee41d7cb3c35e0a966de8de36dd98e9e9/docs/KNOWLEDGE.md#L39-L41)。P 先查 K 回执。若 K 尚未登记，已取消或已被替换的尝试不能补做采用，K 也会拒绝对已被替代或退休的版本登记新使用。

**候选材料全部可读，为什么版本仍不可用？** `get("candidate", candidate_id)` 只观察候选列出的材料。`get("review", review_id)` 的 `materials` 还包括审查者补充的依据。若仅这份补充原件缺失，候选材料仍可全部显示 `VERIFIED`，审查和已接受的版本却会列出 `UNAVAILABLE`。即使版本仍为 `ACTIVE`，需要它的查询页和首次使用登记也会失败。

**回执和材料状态可以不同。** 例如，版本引用两份材料，其中一份来自审查者。若这份材料缺失，K 查询原使用回执时仍可返回 `observation.record_status=AVAILABLE`，对应材料却是 `UNAVAILABLE`。临时读取故障也可能让材料状态变为 `UNKNOWN`。两种情况下，依赖该材料的新使用都无法登记。重放原登记请求返回原回执和本次观察，不增加使用次数。若材料记录仍在但原件不可读，审查者可明确拒绝候选，不能据此接受候选。

**退休后，三类材料分别怎么查？** 例如，一次使用的初始反馈报告失败，审查者据此退休版本。此时一笔反馈更正仍待决。更正提交后，`latest_feedback_id` 指向新反馈，退休记录仍引用原反馈材料，版本仍为 `RETIRED`。分别核对版本的 `material_ids`、[退休决定](USAGE.md#完整生命周期示例)的 `evidence_material_ids` 和最新反馈的 `material_id`。

P 在执行前核对原知识版本的材料。对已退休的版本，若这些材料不可读，检查可能先返回 `KNOWLEDGE_UNAVAILABLE`。材料恢复后，P 仍会因版本已退休返回 `NOT_READY`。两种情况都阻止提交，均不能据此判断退休依据是否可读。

**恢复副本中的版本还有效吗？** P 在执行前核对原采用回执、版本和材料，看到的是所连接的 K 的状态。若快照早于替代或退休，原回执可以完全一致，材料也都可读，旧库仍显示 `ACTIVE`。按 [P 的组合恢复演练](https://github.com/kongbu0621/control-production-plane/blob/7fcc473ee41d7cb3c35e0a966de8de36dd98e9e9/docs/COMBINED_RECOVERY.md#L24-L30)，从副本之外核对恢复点，用 `get_operation` 逐笔比对已知的后续审查或退休回执。缺少已知决定，或无法确认后续历史是否完整时，副本只供历史核对，不能据此开始新使用或执行任务。

**一次使用实际引用了哪些依据？** 从 `get("usage", usage_id)` 取原 `record.version_id`，再用 `get("version", version_id)` 查该版的 `material_ids`。按 `candidate_id` 和 `review_id` 分别读取候选和审查，区分候选的 `material_ids` 与审查的 `evidence_material_ids`。逐份用 `get("material", id)` 查任务、来源和结果声明，用 `read_material(id)` 核对准确引用和原件。

例如，两条材料的 `claimed_outcome` 分别为 `SUCCEEDED` 和 `FAILED`，却指向同一 Ledger 的同一 Artifact 和 Version。两条都可显示 `VERIFIED`。审查限额按两个材料 ID 计算，原件只有一份。此时应核对任务和原始记录，不能把两条声明当作独立佐证。

**怎样核对一次使用的反馈？** `get("usage", usage_id)` 返回的 `materials` 反映原知识版本的依据是否可读。若 `record.latest_feedback_id` 有值，用该 ID 调用 `get("feedback", feedback_id)`，核对 `record.usage_id` 和 `record.version_id`，再按 `record.material_id` 调用 `read_material`。读旧反馈时，`materials` 只反映那条反馈的原件。即使旧原件已核实，更正原件也可能不可读。若两次读取之间 `latest_feedback_id` 已变化，须重新核对最新记录。

P 的[反馈接口](https://github.com/kongbu0621/control-production-plane/blob/7fcc473ee41d7cb3c35e0a966de8de36dd98e9e9/docs/KNOWLEDGE.md#L63-L65)只投递初始反馈。更正由调用方通过 K 的 `correct_feedback` 追加。P 保存的初始回执仍指向原反馈，不能靠重试 P 的投递来改写它。

**修订时哪些依据会保留？** [审查接口](INTERFACE.md)将本次候选和审查列出的材料 ID 合并去重，最多 8 个。例如候选列出 7 个，审查列出 2 个，其中 1 个与候选重复，合计 8 个。若两组没有交集，合计 9 个，审查返回 `LIMIT`，候选仍待审。新版本只关联本次合并的材料，沿用的旧依据须明确列出。旧版的依据可从旧版记录追溯。

<a id="d5"></a>

### D5：P 生产状态库

P 管理生产目标及执行协调过程。知识资格来自 K，机器执行事实来自 Local Hand，准确成果来自 Ledger；P 在自己的状态库中关联这些结果并记录生产验收。

对应图中 **2 条连线**：

| 相关仓库（类型） | 与这组存储的关系 | 管理、保存或使用什么 | 访问方式与边界 |
| --- | --- | --- | --- |
| [control-production-plane](https://github.com/kongbu0621/control-production-plane)<br/>Public | **管理：运行、尝试、验收与接续** | 管理生产运行、修订、动作与尝试、候选成果、验收决定、学习候选、事件和原请求回执。 | 使用自己的 runs.sqlite；通过原接口接续，不改写 K、Local Hand 或 Ledger 的内部事实。 |
| [knowledge-intake-workbench](https://github.com/kongbu0621/knowledge-intake-workbench)<br/>Private | **计划经 P：提交目标、查询生产结果** | 需要生产协调时提交获准目标、输入与条件，读取运行进度、成果引用和验收结果。 | 通过 P 接口使用；D1 可保留业务任务到 P 运行的关联，不复制一份独立可改的生产验收状态。 |

**从 P 的学习候选追溯 K 的审查状态**

1. P 为一次[学习候选投递](https://github.com/kongbu0621/control-production-plane/blob/7fcc473ee41d7cb3c35e0a966de8de36dd98e9e9/docs/KNOWLEDGE.md#L85-L113)固定 `publish_material` 和 `propose` 两个请求。前者保存生产观察，后者引用这份材料，还可附加至多 7 个已有 K 材料 ID。材料的 `context` 描述来源，候选的 `conditions` 限定新任务的适用范围。
2. P 用自己的 `candidate_id` 查询或接续投递。若 K 已提交但响应丢失，P 可能仍显示 `PENDING`。沿原投递接续并核对回执。P 的 `RECEIVED` 只确认已收到 K 的提案回执。
3. 从投递结果的 `receipts.propose.result` 取 K 的 `candidate_id` 和 `candidate_sha256`。用 K 的 `get("candidate", candidate_id)` 查当前状态，审查前核对正文、条件和材料。接受或拒绝均由 K 记录，P 的 `admission=NOT_REQUESTED` 不能用来判断 K 是否已审查。要查理由，使用 K 的 `review` 回执中的 `result.review_id` 读取审查记录。

P 的投递调用 `propose`。即使列入旧版的全部依据，接受新候选也不会替代旧版。要修订原谱系，须通过 K 的 [`propose_revision`](INTERFACE.md#使用反馈和版本变更) 指定目标版本。候选在版本退休后仍显示 `ACCEPTED`，当前有效性要查版本的 `state`。

<a id="d6"></a>

### D6：Local Hand 执行存储

Local Hand 管理机器任务状态及执行产物。数据库记录和工作/证据文件需要一起理解；P 或业务宿主通过执行与查询接口获取结果。

对应图中 **3 条连线**：

| 相关仓库（类型） | 与这组存储的关系 | 管理、保存或使用什么 | 访问方式与边界 |
| --- | --- | --- | --- |
| [infra-local-hand](https://github.com/kongbu0621/infra-local-hand)<br/>Public | **管理：任务状态、工作文件与封存证据** | 管理获准任务、执行状态、结果、工作目录和证据封存，返回可核对的执行事实。 | jobs.sqlite 保存状态，文件保存执行产物；不会因机器成功退出就替 P 验收或替 K 宣告知识有效。 |
| [control-production-plane](https://github.com/kongbu0621/control-production-plane)<br/>Public | **经 Hand：委托、查询与提取证据** | 按任务委托执行，查询原任务状态并取得证据；在 D5 保存执行关联和验收记录。 | 已有公共接口适配；不直接写 jobs.sqlite，也不把 P 的验收决定当成机器执行记录。 |
| [knowledge-intake-workbench](https://github.com/kongbu0621/knowledge-intake-workbench)<br/>Private | **计划经 Hand：执行请求与结果查询** | 业务确需机器操作时可直接委托并查询结果；若通过 P 委托，则由 P 负责执行协调。 | 不能同时以两个新任务重复执行同一操作。工作台只保存业务关联，不绕过机器授权或改写执行库。 |

<a id="d7"></a>

### D7：派生检索索引

D7 是检索结构的逻辑角色，不代表必须新增一台数据库服务。它可保存 RAPTOR 分层索引、GraphRAG 图/向量投影等派生产物；源内容、定义和业务事实仍由原所有者管理。

对应图中 **3 条连线**：

| 相关仓库（类型） | 与这组存储的关系 | 管理、保存或使用什么 | 访问方式与边界 |
| --- | --- | --- | --- |
| [knowledge-intake-workbench](https://github.com/kongbu0621/knowledge-intake-workbench)<br/>Private | **计划管理：构建、查询、版本与重建** | 组织获准材料的索引构建、版本切换、查询和重建，记录来源版本、配置与完成进度。 | 具体实现可复用现有设施或按需增加后端。已有文字搜索不代表高级索引已实现；过期或不完整结果必须可识别。 |
| [knowledge-semantics](https://github.com/kongbu0621/knowledge-semantics)<br/>Public | **计划支撑：关系投影、血缘与查询** | 提供关系和来源映射，支持查询适配及变更影响判断，帮助索引找到应更新的部分。 | 权威定义/关系归 D1，准确内容归 D2；派生投影不能成为另一个可独立修改的事实来源。 |
| [llm-wiki-core](https://github.com/kongbu0621/llm-wiki-core)<br/>Public | **计划消费：宿主提供的检索证据** | 消费宿主提供的有界检索结果，生成有引用的摘要或综合候选；来源要能回到准确内容。 | 不直接打开索引数据库；宿主核对当前权限及来源版本，Wiki 不把索引命中自动当作充分证据。 |

**Graphiti 时态后端单独评估。** 尚未选定物理引擎及记录归属，不能把完整时态事实都塞进“可删除重建的 D7 缓存”。若引入需要独立持久化的时态后端，应先明确它与 D1 定义/血缘、D2 来源内容的事实归属、同步、撤销、迁移和恢复合同，再更新本图；目前不凭图新增部署。

## 同一份材料怎样跨存储关联

| 发生什么 | 保存位置及负责人 | 保留什么关联 |
| --- | --- | --- |
| 经验正文产生新修订 | 经验库维护 D3 Git/文件 | 固定 Git 提交、文件路径和摘要 |
| 工作台导入获准版本 | 经 Ledger 保存 D2；工作台在 D1 登记材料 | D1 材料记录引用 D2 的准确内容版本及 D3 来源 |
| 模型整理出候选 | 工作台和 Runtime 在 D1 记录任务、调用与预算，D2 保存模型输入输出 | 工作台用原调用结果和指定材料版本重放候选并核对引用 |
| 保存草稿或更新提案 | 工作台将修订正文或提案内容及保存回执写入 D1 | 提案绑定基础修订，保存提案不覆盖当前稿 |
| 发布到 Ledger | 工作台记录 D1 发布进度，执行发布时将文档写入 D2 | 发布文档绑定指定修订及审阅记录，发布前的准备步骤不写入该文档 |
| 按需生成检索索引 | 工作台通过索引适配管理 D7 | 来源内容版本、定义版本、索引配置和构建版本；过期投影不伪装成最新 |
| 按需用于正式知识与生产 | K 管 D4、P 管 D5、Hand 管 D6，各自调用 Ledger | 知识版本、生产运行、机器任务及成果版本分别关联；执行成功不自动等于验收或知识生效 |

同一个业务对象可以在多处有相关记录；**同一事实仍由一个组件负责修改**。Git 原文、Ledger 导入快照、稿件新版本和检索索引各有用途及来源，不能变成几份彼此竞争的可编辑正文。

D1 内的同库协作按既有事务合同进行；D1、D2、Git 和 K/P/Hand 状态库之间不能假定存在一次覆盖所有存储的事务。跨存储操作须保留原操作身份、逐步回执和未完成状态，部分失败后查询并接续；此图与列表不构成一致性已实现的验收证据。

## 实现来源与相关视图

公共存储名称与内容形式可核对：[Ledger 的元数据与 BLOB](https://github.com/kongbu0621/infra-artifact-ledger/blob/5f83569fd443d3dcec9f19feee5113d9606edb18/src/infra_artifact_ledger/sqlite_store.py)、[K 的 knowledge.sqlite](https://github.com/kongbu0621/domain-operational-knowledge-core/blob/524f7967dee2529faa00d5f0d5be14fbb66b2ea3/src/domain_operational_knowledge_core/database.py)、[P 的 runs.sqlite](https://github.com/kongbu0621/control-production-plane/blob/480ac6de782ff9139fb54abb8d2712f4bf48d38c/src/control_production_plane/store.py)、[Local Hand 的 jobs.sqlite](https://github.com/kongbu0621/infra-local-hand/blob/c6b321b9215571a7872df48469aa7b60da5bc147/tools/local_hand_jobs/cli.py)。这些是源码事实，不据此推断当前安装或部署。

[技术 → 仓库应用图与六张表](TECHNICAL_ROADMAP.md#technology-usage-tables) · [按仓库反查数据归属](TECHNICAL_ROADMAP.md#repository-storage) · [九仓协作关系](ARCHITECTURE_MAPS.md#repositories)

旧交付流程图保留为[流程参考](diagrams/knowledge-delivery-storage.svg)；当前数据库视角以本页图与七张表为入口。这里公开的是已确认的仓库名称和职责，不包含私有正文、部署路径或凭据。
