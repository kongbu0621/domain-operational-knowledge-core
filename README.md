# domain-operational-knowledge-core

可独立复用的运行知识组件，管理经验候选、明确审查、知识版本、采用登记和反馈，以及有依据的修订与退休。

它要解决的问题是：**怎样把一次任务的经验，变成以后可以有依据地使用、发现不适用时可以修正的知识。**

**当前版本：`0.1.0a3` alpha · Linux / Python 3.12 · [MIT 许可](LICENSE)。** 已提供独立库与 CLI，支持 Ledger 材料发布/引用、候选与明确审查、有效知识查询、准确版本的使用登记、效果反馈、更正、修订与退休。已完成 P 真实知识采用与反馈、反馈驱动的明确审查修订，以及本地文档交付对新版本的采用和结果回流；已有试点通过只读组合恢复对账，并完成同机原路径的受控启用及恢复后的新采用/反馈。另已完成一次独立本地 Codex 文档任务的准确版本采用、实际发布和反馈，见[独立消费记录](docs/DEVELOPMENT.md#独立本地-codex-文档交付2026-11-03)。真实退休、更多消费者及跨机切换仍在[后续计划](docs/IMPLEMENTATION_PLAN.md)中；当前没有常驻网络服务。

**知识库图与说明（本仓保存）：** [九仓组件架构与数据存储](docs/ARCHITECTURE_MAPS.md#architecture) · [知识库组件协作关系图](docs/ARCHITECTURE_MAPS.md#repositories) · [六项技术如何用于各仓库](docs/ARCHITECTURE_MAPS.md#route) · [六项技术逐仓应用表](docs/TECHNICAL_ROADMAP.md#technology-usage-tables) · [数据库关系图与七张表](docs/DATABASE_MAP.md)。图示、图源和配套说明均在本仓；协作图在下方直接展示，包含 7 个 Public 组件与 2 个 Private 仓库。

<!-- knowledge-collaboration:start -->
## 知识库相关仓库协作关系

本知识库由 **7 个 Public 组件仓库 + 2 个 Private 应用／内容仓库**协作。下图与职责表列出这 9 个仓库；私有仓库链接需要相应访问权限，公共组件可由其他宿主独立复用。

实线表示已有接口或机制；虚线按文字标明计划接入或按需组合。箭头表示调用或委托，结果通过对应接口返回。图中保留制图时点的目标职责和进度，实际接入与部署须另行核对。Wiki 和语义组件的[源码候选及适用范围](docs/ARCHITECTURE_MAPS.md)见正文。

图中 Ledger 的“读写回执”里，“读”指当次读取结果。只有成功写入会留下幂等记录。

[![知识库相关仓库协作关系图：7 个 Public 组件与 2 个 Private 仓库](docs/diagrams/knowledge-repositories.svg)](https://github.com/kongbu0621/domain-operational-knowledge-core/raw/012461e7fd2c328171d0d9ed5f8338fca6f4de93/docs/diagrams/knowledge-repositories.png)

[高清原图（点击放大）](https://github.com/kongbu0621/domain-operational-knowledge-core/raw/012461e7fd2c328171d0d9ed5f8338fca6f4de93/docs/diagrams/knowledge-repositories.png) · [详细协作说明](docs/ARCHITECTURE_MAPS.md#repositories) · [Mermaid 图源](docs/diagrams/knowledge-repositories.mmd)

打开高清原图后，可点击图片切换适合窗口与原始尺寸，再滚动查看细节；也可保存到本地图片查看器缩放。

### 各仓库的职责和作用

| 类型 | 仓库 | 职责与边界 |
| --- | --- | --- |
| Private | [knowledge-intake-workbench](https://github.com/kongbu0621/knowledge-intake-workbench) | 业务宿主：材料、阅读、搜索、编辑、权限、任务策略、质量验收、采用与发布；提供模型、内容、语义查询及存储适配 |
| Private | [engineering-experience](https://github.com/kongbu0621/engineering-experience) | 保存经验正文、成功与失败案例、适用条件、证据和 Git 修订；经验收录不自动完成 K 准入 |
| Public | [llm-wiki-core](https://github.com/kongbu0621/llm-wiki-core) | 候选版组装带引用的片段，支持绑定基础版本和重放。宿主保存与采用，语义充分性另核 |
| Public | [knowledge-semantics](https://github.com/kongbu0621/knowledge-semantics) | 候选版提供版本化定义、证据核对和给定关系集内的影响查询。具体含义与采用由业务层决定 |
| Public | [domain-operational-knowledge-core（K）](https://github.com/kongbu0621/domain-operational-knowledge-core) | 正式运行知识的审查、生效、采用、反馈、修订与退役；按需接入，不是普通阅读的前置 |
| Public | [control-production-plane（P）](https://github.com/kongbu0621/control-production-plane) | 生产目标、任务尝试、执行协调、验收和接续；已有 K、Local Hand、Ledger 适配，不据此推断工作台生产链已接通 |
| Public | [infra-local-hand](https://github.com/kongbu0621/infra-local-hand) | 获准机器任务的执行、状态、结果与封存证据；可以经 P 或由应用按需直接委托 |
| Public | [infra-model-runtime](https://github.com/kongbu0621/infra-model-runtime) | 模型服务配置、调用身份、协议、用量、预算、取消及恢复；不接管业务质量和发布决定 |
| Public | [infra-artifact-ledger](https://github.com/kongbu0621/infra-artifact-ledger) | 保存材料原件、稳定身份、不可变版本、来源和成功写入记录。`read_blob` 核验内容字节，K 决定知识是否生效 |

经验库保存经验正文，Wiki 核心生成整理候选，K 管理正式运行知识生命周期，三者各有职责。具体业务语义由业务层定义，语义组件提供通用机制；P 与 Local Hand 按需使用，普通阅读与编辑不必经过它们。9 个仓库不意味着 9 个数据库：各组件通过明确接口操作所属记录，并引用准确内容版本。
<!-- knowledge-collaboration:end -->

## 它负责什么

| 使用者的问题 | 本组件的职责 |
| --- | --- |
| 这条经验从哪里来？ | 关联运行记录和原始材料的准确版本，保留来源与缺口 |
| 一次成功能直接变成知识吗？ | 先保存候选和适用条件，经明确审查才进入当前可用知识 |
| 当前有哪些适用于这项任务的知识？ | 查询有效且条件匹配的版本。按返回的 `review_id` 调用 `get("review", review_id)` 查审查理由和依据 |
| 任务登记采用了哪一版，后来怎样？ | 按 `usage_id` 查登记的版本、任务上下文和最新反馈 ID。实际执行与验收结果由调用方核对 |
| 经验过时或者出现反例怎么办？ | 根据新材料提出修订或退休，保留旧版本与历史使用记录 |

例如，一次构建失败后得到了一条解决办法：先记录失败、处理和结果，再提出带适用环境的经验候选。审查者接受后，调用方可以查询知识、读取准确版本及其材料。调用方登记采用的准确版本，再提交形成运行材料的效果反馈；新材料经审查可以支持修订或退休；查询命中本身不证明已采用或产生效果。

**保存材料、检索命中和任务成功，都不能自动代替知识准入。** 本组件记录明确的审查决定；知识可用也不等于获得执行某项操作的权限。

## 与其他组件的关系

K 已接通 Ledger 公共库的有界材料读写；P 已通过 K 公共库接入查询、准确版本采用及结果反馈。本地 Codex 已在同一受信数据域直接通过 K 公共接口完成一次独立文档交付的采用与反馈；未导入 P，范围见上方记录。

| 组件或仓库 | 主要职责 | 与本仓的关系及状态 |
| --- | --- | --- |
| **domain-operational-knowledge-core（K）** | 管理正式运行知识的候选、明确审查、有效版本、采用、反馈及修订退休 | 本仓拥有正式运行知识生命周期；查询命中不等于实际采用或行动授权 |
| [infra-artifact-ledger](https://github.com/kongbu0621/infra-artifact-ledger) | 保存成果稳定身份、不可变版本、准确内容与来源关系 | 已通过公共接口保存和读取准确材料，知识状态由 K 自己保存 |
| [control-production-plane（P）](https://github.com/kongbu0621/control-production-plane) | 协调生产目标、任务尝试、执行、验证与接续 | 可查询、登记采用和反馈，也可[投递学习候选](docs/DATABASE_MAP.md#d5)。投递回执和 K 的审查决定分别查询 |
| [infra-local-hand](https://github.com/kongbu0621/infra-local-hand) | 执行获准机器任务，返回原任务状态、结果与封存证据 | 间接材料来源：执行结果经 P 或应用组织；K 不执行机器任务，也不要求安装 Local Hand |
| [infra-model-runtime](https://github.com/kongbu0621/infra-model-runtime) | 管理模型配置、协议、逐调用身份与状态、用量预算、取消和恢复 | 模型辅助候选可通过应用的调用端口组合；K 不接管模型调用账，也不把模型意见当审查决定 |
| [llm-wiki-core](https://github.com/kongbu0621/llm-wiki-core) | 整理获准材料，生成带证据的草稿与绑定基础修订的更新提案 | 能组装带证据的候选。由应用按 K 公共接口投递的适配仍待实现 |
| [knowledge-semantics](https://github.com/kongbu0621/knowledge-semantics) | 提供语义定义版本、概念与关系、证据关联、血缘及查询机制 | 计划复用通用定义、条件和关系查询；K 的有效性、审查、使用和退休状态不转交语义组件，接入待实现 |

`domain-` 表示这里拥有运行知识的领域对象和状态含义。Ledger 保存材料原件，K 保存候选和知识版本的正文、适用条件、状态与使用记录。使用知识的任务由调用方推进，也可按需交给 P 协调；独立应用或 Agent 使用 K 不要求接入 P。K 和 P 可以独立建设，也可以通过明确接口组合。

Wiki 核心直接使用语义组件的轻量接口。K 在[包声明](pyproject.toml)中只依赖 Ledger，应用负责材料权限、术语含义和稿件采用。将 Wiki 候选转交 K 的适配仍需单独实现和验收。

**带引文的稿件怎样成为可用知识？** 引文能定位到原文，仍须核对它是否支持结论和适用条件。调用方先通过 K 发布或登记材料，再用 `propose` 提交候选。审查者核对候选及其依据，提交 `review` 时须提供 `candidate_id` 和 `candidate_sha256`。首次接受候选（`ACCEPT`）时创建有效版本。`query` 命中不登记使用。新任务通过 `start_use` 指定 `version_id`，K 会重新检查有效性、任务条件和材料可读性。

**已有使用回执，任务就能执行吗？** 仅凭回执无法判断。用 K 的 [`get_operation`](docs/INTERFACE.md#提交恢复与当前观察) 核对原请求。`receipt` 证明当时登记成功，`observation` 描述本次观察。即使使用记录可读、版本仍为 `ACTIVE`，材料也可能暂时无法核实。选用该知识的 P 任务会在提交前[重新核对原使用、版本和材料](docs/DATABASE_MAP.md#d4)。执行权限仍由调用方另行检查。

**出现反例后怎么办？** 要替换现有知识，用 `propose_revision` 指定当前版本，写明新版本的完整适用条件，并引用至少一个该版本未引用的材料 ID。同一份材料换个 ID 并不能提供独立佐证。修订获准后，旧版本保留供查阅，不能再登记新使用。若用 `propose` 另建候选，接受后会建立独立谱系，原版本仍可能被采用。已登记的任务可用原 `usage_id` 提交 `complete_use`，反馈仍归原版本。详见[使用、反馈和版本变更](docs/INTERFACE.md#使用反馈和版本变更)。

## 完整设计与实现状态

图中蓝色节点标注**已实现**的库 / CLI 能力，黄色虚线框标注**待实现**的扩展；灰色是外部职责。图中绿色节点展示调用方实际执行的情形。任务也可在登记采用后、提交执行前取消。此时登记仍保留，P 在没有执行观察时提交的反馈结果为 `UNKNOWN`。

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 240}}}%%
flowchart TD
    A["外部 · P / 独立应用 / Agent<br/>提供材料、候选和明确决定"]
    M["已实现 · 运行材料<br/>准确引用、内容核对<br/>持久发布意图与原请求接续"]
    L["外部 · Artifact Ledger<br/>保存原始材料与准确版本"]
    C["已实现 · 候选与明确审查<br/>经验、适用范围和材料依据"]
    V["已实现 · 知识版本<br/>接受后生效 / 修订原子替换<br/>同谱系至多一个当前有效版本"]
    H["已实现 · 历史保留<br/>拒绝、被替代和退休<br/>不进入当前有效知识查询"]
    Q["已实现 · 查询与使用登记<br/>重新核对当前有效性、条件与材料<br/>绑定准确版本和使用 ID"]
    U["调用方实际采用知识并完成任务<br/>执行权限与业务判断由调用方负责"]
    F["已实现 · 效果反馈与更正<br/>关联原使用和旧版本<br/>形成可再审查的运行材料"]
    G["待实现 · 按需扩展<br/>模型形成候选、语义检索<br/>不能绕过明确审查和当前使用检查"]
    R["待实现 · 恢复产品入口<br/>组合快照、路径迁移与副本启用<br/>现有人工受控切换不等于这些接口"]
    A --> M
    M -->|"发布 / 校验读取"| L
    L -->|"准确材料内容"| M
    M --> C
    A -->|"提供明确审查输入"| C
    C -->|"接受或接受修订"| V
    C -->|"拒绝"| H
    V -->|"被替代或明确退休"| H
    V --> Q
    Q --> U
    U -->|"提供实际效果材料"| F
    F -->|"新的审查依据"| M
    G -.->|"候选 / 查询扩展"| C
    G -.->|"仍须当前核对"| Q
    R -.->|"核对恢复点、后续决定与写入隔离"| V
    class M,C,V,H,Q,F built
    class G,R pending
    class A,L external
    class U outcome
    classDef built fill:#e8f1fc,stroke:#35689c,color:#102a43
    classDef pending fill:#fff3d6,stroke:#9a6700,color:#493500,stroke-dasharray:5 3
    classDef external fill:#f1f3f5,stroke:#6b7280,color:#202938
    classDef outcome fill:#e6f4ea,stroke:#33734a,color:#173d26
```

修订与退休接口已实现，**真实退休使用验证仍待完成**；更多消费者与跨机切换也仍待验。迟到反馈和更正都归原使用版本。要查某版为何退休，可按[完整生命周期示例](docs/USAGE.md#完整生命周期示例)从退休回执找到决定和依据。`correct_feedback` 追加更正，保留原反馈，不增加使用次数，也不改变知识状态。材料在 Ledger 的提交与 K 的提交不是跨库原子事务。

**候选引用的反馈后来有了更正，审查时看哪份？** 保留候选引用的原件，再用 `get("usage", usage_id)` 的 `record.latest_feedback_id` 找到[最新已提交的反馈及原件](docs/DATABASE_MAP.md#d4)。K 不会自动替换待审候选中的材料。若要把这份更正作为新增依据，在 `review` 的 `evidence_material_ids` 中列出更正材料的 ID。若需改动候选正文或条件，应另提候选。

恢复副本即使保留了完整回执、材料和 `ACTIVE` 状态，也可能遗漏后来的替代或退休。开放新使用前，先[核对恢复点和后续决定](docs/DATABASE_MAP.md#d4)。当前已有同机原路径的人工受控切换记录，但没有组合快照或自动启用产品接口。向量检索、多租户网络服务等仍是按需取舍，不作为现有核心的依赖。设计依据：[架构](docs/ARCHITECTURE.md) · [实施计划](docs/IMPLEMENTATION_PLAN.md)。

## 当前入口

以下子命令均接在 `operational-knowledge --store DIR` 后。为避免 `PYTHONPATH` 引入其他版本，可按[安装与核对](docs/USAGE.md#安装)使用所选解释器的 `-I -B -m domain_operational_knowledge_core` 入口。字段和错误语义见[公共接口](docs/INTERFACE.md)。

| 命令 | 用途 |
| --- | --- |
| `init` | 初始化新的私有知识库，绑定已确认的 Ledger |
| `write --request FILE` | 发布/登记材料、提出候选、明确审查、登记使用与反馈、修订或退休 |
| `query --kind KIND --context FILE` | 查询当前有效且适用的知识，核对实际材料内容 |
| `get --kind KIND --id ID` | 读取指定材料、候选、审查、知识版本、使用、反馈或退休记录及当前观察 |
| `read-material --id ID` | 按材料的准确 Artifact/Version 取回并校验内容 |
| `operation` | 按作用域、操作名和请求 ID 核对原成功回执，另看本次观察 |
| `pending`、`resume` | [查询或接续原发布请求](docs/USAGE.md#中断后接续)。反馈须显式指定 `--operation` |
| `upgrade` | 将指定知识库从[格式 1 升至格式 2](docs/INTERFACE.md#存储格式升级)，保留旧记录与待决请求 |

**旧库能查到 `ACTIVE`，为什么还不能登记使用？** 格式 1 支持审查和查询。登记使用、提交反馈、修订和退休需要格式 2。安装新版 K 或打开旧库都不会自动升级。若旧库在登记时返回 `UNSUPPORTED_VERSION`，先核对所选实例和[升级条件](docs/INTERFACE.md#存储格式升级)。

**查到版本后，怎样确认原件可读？** `get` 可能返回 `ACTIVE` 的版本，同时在 `data.materials` 中标出不可读或暂时无法核实的材料。逐项查看 `status`，需要原件时按材料 ID 调用 `read-material`。多条 `VERIFIED` 材料可能引用同一份原件。判断有几份独立依据时，先[从使用记录追溯到具体版本和材料](docs/DATABASE_MAP.md#d4)。

待审或被拒候选不进入有效知识查询。若本页匹配版本的必要材料无法核实，`query` 报错，调用方应保留失败原因，不能按“没有匹配”处理。

若 `query` 因响应超限返回 `LIMIT`，保持查询条件和游标不变，减小 `limit` 重试。单条结果也可能超限，此时查询仍未完成。已有准确版本 ID 时，可[单独核对版本和原件](docs/INTERFACE.md#限额与错误)。

## 开始使用

从源码构建并安装 K 和 Ledger wheel，步骤见[安装与使用](docs/USAGE.md)；尚未发布 PyPI 包。安装后，使用一个不存在的私有目录运行[合成示例](examples/material_to_knowledge.py)：

```sh
.venv/bin/python -I -B examples/material_to_knowledge.py /absolute/private/new-knowledge-example
```

它完成材料保存、待审隔离、明确审查、重开知识库和准确材料读回。另有[完整生命周期示例](examples/knowledge_lifecycle.py)，展示准确版本使用、效果回流、审查修订和退休。示例及验证数据均为合成数据，不代表真实生产效果或 Ledger A3 已完成。

## 首版完整目标

1. 原始材料在 Ledger 中保存，运行记录引用准确的 Artifact/Version。
2. 候选引用已有运行记录，声明经验内容及适用范围；待审或被拒候选不进入主动知识查询。
3. 明确审查接受后生成知识版本，查询与使用保留准确版本及依据。
4. 使用效果形成新的运行记录，支持有依据的版本修订或退休；旧记录保持可追溯。

当前实现采用单机、离线优先、一个受信本地数据域，提供独立库与 CLI。已有 P 真实采用、所选试点的只读组合恢复和同机原路径受控启用验证；更多消费者、跨机切换及自动故障转移仍需各自实现或验收。模型生成候选、向量检索、多租户服务和完整数字自我留待实际需要明确后扩展。运行数据保存在调用者指定的私有位置，公开仓库只保存通用文档、代码和合成样例。

## 文档

- [安装与使用](docs/USAGE.md)：独立安装、示例和原请求接续。
- [公共接口](docs/INTERFACE.md)：当前库/CLI、JSON 字段、错误及限额。
- [需求](docs/REQUIREMENTS.md)：使用场景、范围和成功标准。
- [架构](docs/ARCHITECTURE.md)：对象、接口方向、状态和恢复边界。
- [实施计划](docs/IMPLEMENTATION_PLAN.md)：实现顺序与验证方式。

开发过程、阶段记录和任务接续见[开发与接续记录](docs/DEVELOPMENT.md)；参与维护从 [AGENTS.md](AGENTS.md) 开始。
