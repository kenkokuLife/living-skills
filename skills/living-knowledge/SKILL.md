---
name: living-knowledge
description: 调查真实工程项目的需求、信息需要、数据资源、方案、流程和关系，按 Living Contract 4 构筑或增量修订可追溯 Knowledge，验证、同步并回读。
metadata:
  version: "0.5.4"
  bundle: "living-skills"
  living-knowledge-contract: "4"
  living-sync-protocol: "1"
---

# Living Knowledge · Contract 4

没有 Living MCP 工具的会话（例如按接入提示词首次接入，或 Agent 不支持 MCP）：每个 `project_*` 工具都可以用 `living-records call <工具名> --json '<参数 JSON>'` 调用，参数和结果与 MCP 相同；大载荷用 `--input <文件>`（例如 `bundle --out` 的输出），同步再加 `--json '{"user_requested":true}'`。`project_id` 默认取 `.living/project.json`。令牌由客户端从用户的凭证文件读取，不出现在命令中。

## 构筑的目的、范围与停止（First Release）

构筑是用户主动发起的第三阶段（初始化见 living-init）：用户说「请根据当前项目目的，构筑或更新 Living 的工程认知」之类的话时才开始。前提是项目已经初始化（`.living/project.json` 存在）并且能从 Living 读到项目目的；读不到时停止并说明，不凭本地资料自行开始，也不写替代的工程说明。用户在指令中要求完成后同步时，这就是同步的授权，不必再问一次。

1. 开始前用 `project_get_context` 读取项目目的与当前目标（属于用户，Agent 不修改）。能从项目目的合理判断这次的工程重点时，直接按它调查与推荐，不再询问；方向明显不确定时，可以问用户这次想关注什么（可多选或自由描述），用户跳过或无法回答时做完整基础构筑，按实际工程领域整理各方面值得关注的事项。不因确认优先级而阻塞构筑，不在每次构筑重复问同样的问题。
2. 资料只限用户指定的项目工作目录：代码、文档、未提交文件、Git 历史与 `.living/` 记录。Git 不是必须条件：有 Git 时优先引用固定 Commit 的文件和行；没有 Git 或资料未提交时，用 `local` 来源（`path`、`access_scope`、`sha256`、`checked_at`）。不读取其他目录、个人目录、其他项目或历史会话；需要时请用户提供并说明用途。
3. 完整基础构筑覆盖 Living 三个阅读空间所需的认知：项目概览（目的与背景、整体情况、主要能力与成果）、工程成果（实际实现、验证、预期与现实的差距、未确认部分）、系统实现（系统结构、运行机制、功能与实现、横向设计及其取舍）。完整不等于逐项穷尽：按项目情况和用户目的决定广度、深度与停止条件，在 Run 的范围、`sources_consulted` 与 `unresolved` 中写明调查了什么、没调查什么、还有哪些未知。
4. Requirement 表达有独立工程意义的要求；一个 Requirement 默认对应一个当前完整 Solution；Solution 内部的算法和处理步骤不无理由拆成多个 Solution，也不为页面组织复制 Solution。设计理由只写有依据的；从实现推导出的倾向要写明是推导，不写成用户的决定。
5. 项目变化后的更新：先读取已有知识与 baseline，再比较当前资料，只新增或修订受影响的对象，不重建全部；未重新调查的部分不假装已覆盖。增量调查可以参考 Git diff，但不依赖 Git；没有代码变化的认知深化同样可以更新。
6. 构筑完成后向用户报告范围、结果与未知。用户的构筑指令已经要求同步时直接同步；否则询问是否同步，只有用户明确同意后才调用 `project_sync_records`。被拒绝或失败时 Living 上次成功的内容保持不变。
7. 日常工程记录（living-records）是构筑的重要依据：先读 `.living/records/` 中自上次构筑以来的记录，再决定要重新调查什么。

以 `project_get_record_contract(part: "knowledge")` 返回的 Schema、布局和规则为权威。读取 `project_get_context`、`project_get_knowledge` 及其 baseline，核对本地作者目录的绑定与草稿状态。已有对象以稳定 ID 复用，比较语义后只修订相关对象。旧项目或原型可提供查找线索，重新核对原始产品入口、源代码、文档、数据和测试。

## 工程认知综合（engineering index）

Knowledge 与记录同步成功后，为三个阅读空间写项目的综合认知：系统是什么、主要组成与依赖、运行机制、各工程领域的现状与限制、已取得的成果、值得现在确认的事项。

1. 读 `project_get_record_contract(part: "engineering_index")` 的 Schema 与规则。用 `living-records index new` 生成 `.living/engineering-index.json` 骨架（已有时直接修订）。
2. 按规则只写有依据的内容：每条陈述引用项目固定 Commit 的文件、行与逐字摘录，或已同步的工程记录（`record_refs`）。没有 Git 或资料未提交时，先把读到的内容写成带 inline 摘录证据的记录并同步，再引用记录。`prepared.status` 保持 `candidate`；`experiences` 保持 `null`。
3. 先写当前实际设计，区分已实现、已验证、推断与未知；产品目标不写成成果；工程领域使用开发者熟悉的名称，后续构筑沿用。
   - **intent.reading**（项目目的的阅读表达，可选）：在保留用户原意的前提下把项目目的写得更清楚，可以补充有依据的工程背景（`purpose`、可选 `background`、`current_focus`）；不改变目的、范围、优先级或承诺，引用项目目的来源。用户写的原文仍是来源，会并列显示。
   - **capabilities**（项目概览）：2–6 项「使用这个系统的人现在能做什么」，用使用者的话、保持一致的抽象层次；不是需求列表，不写组件、API、MCP 工具、初始化或保护机制，也不写计划。主要能力要有某类使用者（读者、开发者、运维、Agent）独立的使用目的，并有自己的处理或数据边界；某项能力的辅助功能（推荐问题、反馈按钮、设置开关、共用流程中的一个特例）写进那项能力的说明里，不单列。开发者独立使用的能力（例如检索调试与评价）可以是主要能力。有限制时写 `limited` 并写明限制；用 `requirement_ids` / `solution_ids` 链接实现它的对象。`not_available` 只写现在没有的功能；项目希望产生的产品价值（让用户产生兴趣、觉得有用）是目标，写进 `results.goals`，不写成缺少的功能。每一项都以当前系统的证据为依据；旧版本或以前的人工 Review 中出现过的能力不默认仍然成立。
   - **results.goals**（工程成果「目标与现实」）：按项目目的的顺序，每个目标一项：目标（读者的话）、`expectation`（已知时）、`reality`（现在实际走到了哪里）、`result_ids`、`confirmed`（已经确认的几句）、`distance`（还差什么或还不确定什么）、`state`（not_started / under_way / value_unconfirmed / reached / cannot_judge）。区分四种情况：已实现的能力、尚未实现的功能、效果尚未证明的产品目标、资料不足以判断的事项。不写百分比或评分，研究型、探索型目标可以只有定性描述。
   - **results.items**（工程成果）：项目实际产出了什么。每项写性质（系统设计、系统实现、研究结论、数据与产物、运行与部署、候选实现、隔离实验）、摘要、与项目目的的关系、实际效果及其证明方式（`effect.status`：verified / partially_verified / observed / not_verified，附来源）、适用范围与限制、作为详细依据的 `knowledge_ids`。`effect.text` 写清楚验证了什么、在什么对象上；`limits` 写它不能说明什么（数据可重放 ≠ 每个事实正确；离线测试通过 ≠ 回答质量已验证；多语言能运行 ≠ 翻译质量已验证；以前部署成功 ≠ 现在的运行状态）。需求本身不是成果；测试数量或对象数量不是产品价值。被否定的方案只有在这个结论本身是重要研究成果时才写成成果。`results.gaps` 写其余尚未实现或未确认的内容。资料不足时留空（null），不硬写。
   - **judgments**（当前工程关注）：识别问题与推荐现在处理是两个判断。尽量覆盖系统的重要工程方面，但 `primary`（一项）与 `secondary` 只给与项目目的的当前目标直接相关的事项；写 `goal_relation`（current_goal / later_goal / general）与 `area`（下面 design 的领域）。性能、运维、安全、测试覆盖、生产成熟度不默认优先，只有项目目的、阶段或证据说明需要时才是当前重点。明确的重大安全或数据正确性风险即使与当前目标关系不大也不隐藏，写明关系。
   - **design.areas**（系统实现「横向系统设计」）：3–8 个领域，用开发者熟悉、按项目选择的名称（例如数据设计、检索与生成、接口与集成、部署与运行、安全与权限、质量与验证、证据与追溯；项目特有名称更清楚时可用）。每个领域先写现在实际怎样设计（`summary`、`current`，带来源），再写涉及的 `components` 与 `solution_ids`、覆盖的固定领域 `domains`（让记录与关注落到这里）、设计理由 `reasons`（`stated` / `recorded` 需要来源；`interpretation` 是 Living 的推断，会这样标出；不编造历史理由，不把推断写成用户的决定）、实际限制 `limits`、工程审视 `review`（now / later / not_considered，是建议）。技术选型、算法取舍、并发设计等理由放进它所属的领域或 Solution，不集中成一个单独列表。
   - **architecture.flows**：给每个映射到组件的 Flow 写读者能理解的场景名 `title`（例如「在线原文证据问答」）与一句 `summary`；组件 ID 与系统结构一致。Agent 系统按实际的决策、工具执行、状态、循环与重新规划映射，不强行写成线性流程。
   - 更新时沿用已有的 ID、能力与成果的表述、领域 ID 与名称，只修订受变化影响的部分；但同一事实出现在几处时要一起更新：新的测试运行既更新引用测试的成果，也更新「质量与验证」领域；新的部署观察既更新运行与部署，也更新运行状态。旧事实作为带日期的历史保留，不写成当前状态。新记录用对应领域的 `record_tags` 标注（或扩充这些标签）；`living-records index check` 的 `notes` 会列出没有领域标签覆盖的记录和综合认知没有引用的记录，逐条看一遍。
4. 运行 `living-records index check --out <文件>`（在本地 Git 历史中逐条核对摘录），再调用 `project_validate_engineering_index`。用户同意同步后调用 `project_sync_engineering_index`。被拒绝时 Living 保留上一次的综合认知；按 `checks` 修正后重试。
5. 之后 Knowledge 或记录变化时，Living 会把综合认知标为可能过期；更新时修订受影响的部分并重新同步。

## 调查与建模

- 先记录工作目录的真实状态：有 Git 时记录分支、HEAD 与工作区是否有未提交修改，优先读取固定 Git 对象；没有 Git 时记录目录与读取时间。用 `living-records run start <slug> --goal <目的>` 建一次有范围的 Construction Run。独立作者目录加 `--repository <真实检出>`，保留真正调查的分支、提交和工作区状态。检查候选来源与范围，保留 `sources_consulted` 与 `unresolved`。模型身份未获可靠声明时保持 Unknown。
- 先找用户面向的任务或约束。以正式入口、产品资料或用户陈述支持 Requirement。保存真实问题及预期，区分典型使用、测试定义、历史执行及建议，保留稳定局部 Scenario ID。
- 对每个任务独立分析 InformationNeed。确认必需、条件性和质量需要，记录条件及业务充分性仍有哪些未知。以实际内容、粒度、覆盖、角色和来源描述 Resource。可追溯样例按数据集版本、包内成员和记录键或区间定位；仅保存获准的短摘录。
- 分别查业务映射、实现范围、选用依据和运行用途。映射仅用有据的 maps_to，真实用途用 uses；章节总结、画像等材料是否映射由业务需要决定。每个关系和局部声明有自己的断言。检查资源的独立用途及配置角色。依据不足的当前选择或部署范围留空。
- 明确授权来源支持独立可判定标准时才建 Criterion。用户面向的质量描述可留在质量说明。源码实现、已部署和实际验收分别报告。测试定义和样例定位只证明它们自己的范围。
- 在作者目录按 MCP 返回的 Schema 创建新信封。源定位要能回到准确的版本、文件、行区间或记录。

## 调查 Flow 的输出边界

1. 从用户真实入口查到请求参数、默认值、编排调用与结果呈现。读调用链中的返回点和异常处理，并对照已有测试定义中的输入、模拟条件及断言。标出测试定义、实际执行和推断各自能支持的范围。
2. 构筑前在调查笔记列一张核对表，逐项写明 **触发条件 | 源码与测试定位 | 用户可见结果 | 拟用的 Step、Transition 或 Terminal**。沿成功和异常去向核查提前中止、降级、部分结果、其他视图、结果不可用、结构化结果的依据不足，以及哪些异常在何处被捕获、哪些继续传播。检查返回标志经过组装和 UI 后会怎样呈现。只纳入实际存在且有依据的分支，无法确认的写进 Run 的 `unresolved`。
3. 用逻辑步骤表达输入、输出和实际 Uses，以直接成员表达独立可追溯的复用逻辑。按触发条件、结果类型、用户可见行为、验证或失败语义及后续处理决定粒度。业务语义相同的返回可合并，仍应在转移或输出说明中保留有意义的条件差异。维持稳定的 Step、Transition 和 Terminal ID。不按源码返回点的数量逐一造终点，也不套固定步数。
4. 收尾时逐项核对 **源码返回点和异常处理 → Knowledge Flow → 用户可见结果**。检查条件方向、遗漏分支和被合并的不同结果，区分部分结果和正常完成、结构或引用校验和事实验证、静态典型路径和实际 Trace。静态典型路径须有源码依据，实际执行另按 living-records 记录。保留核对结果和调查缺口。

## 安全修订已同步对象

1. 用 `project_get_knowledge` 读取目标的最新完整原件及 baseline，核对项目、对象 ID、Server Revision 和 Content Hash。历史快照只作对照。检查本地绑定，运行 `living-records status`，按 JSON 内容比较本地信封与服务端原始信封，忽略排版和键顺序，保留数组顺序。即使本地显示 `synced`，也要核对服务端是否已前进。
2. 如果存在本地差异、未同步修改或无法证明等同，保留原稿，报告差异及所基于的版本，先协调冲突。若原稿已同步且与当前原件一致，将它移动到扫描目录之外的独立存档位置，记录原路径与基准，保留可恢复副本。确认原路径空闲后才创建草稿。CLI 对已存在文件的拒绝属于保护行为，保留该约束。
3. 为有来源的新发现建立新 Run，以 `living-records knowledge revise --read-file <完整读取> --id <稳定ID> --run <新Run> --change-note <原因>` 生成草稿。仅修改有据的字段与来源，保留 ID 和旧历史。用 `bundle --ids <目标ID>,<新RunID> --base-file <当前baseline> --knowledge-contract 4 --out <文件>` 隔离提交范围，核对实际只含目标对象和本次 Run，并确认草稿的 CAS 基准与回读一致。
4. 本地 Validate 后用同一内容做 MCP Validate / Sync。遇到过期基准，保留草稿，重读当前原件并协调差异，再从新基准准备和验证。相同请求超时重试沿用原幂等键；协调后变更的请求重新打包。应用成功 Receipt，回读确认目标 ID、Server Revision、Content Hash、来源及 producing Run，同时确认旧 Revision 可读、无关对象的 Revision 未变化。

## 检查和提交

按任务列出场景、预期、信息需要、业务映射、方案和用途、已知范围、未知及来源。检查直接成员、所有端点、未映射需要、不可达步骤和真实终点。记录实际调查内容后执行 `run finish`。

运行 `living-records validate`，再用 `bundle --base-file <baseline> --knowledge-contract 4 --out <文件>` 打包。按 `project_validate_records` 接口传项目、记录、知识、Run、附件，检查整批及逐项结果。用户明确同意同步后，用同内容和幂等键调用 `project_sync_records`。成功回执用 `apply-receipt` 写入作者目录；超时重试保留幂等键。冲突后从最新完整对象重读、协调并重新 Validate。

用 `project_get_knowledge` 回读当前内容、精确历史版本、Run 和断言，核对实际写入；用 `project_get_pilot_projection` 对照两个阅读层的业务映射、用途、终点与未知。提交成功只证明 Living 接受并保存这些声明。报告调查缺口、可复核来源与实际同步结果。
