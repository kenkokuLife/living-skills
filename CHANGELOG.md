# 0.5.5 — 2026-12-06（candidate，未打 tag）

- `living-knowledge` 明确首次构筑的整体范围、目的重点与未知。既有草稿和文档是线索，重要事实以当前来源核对。
- 综合前后核对三个阅读空间；整体解读与架构概述分别表达，允许诚实的部分交付。
- 对关键 Flow 抽查实际终点、提前返回和被跳过的步骤。 候选实测发现分开的转移仍可能指向不适用的共享步骤，核对补充到实际撰写的路径与步骤职责。沿用 Contract 4 和同一套跨 Agent 技能。

# 0.5.4 — 2026-12-01（candidate，未打 tag）

- 配合 Living First Release 第二次人工验收后的产品设计对齐（Living `docs/FIRST-RELEASE.md` §13）。需要同一轮的 Living 客户端与服务（`living.engineering-index/1` 新增的可选部分、`living-records guide --print`、`index check` 的 `notes`）。
- `living-init`（AX-18）：Living 工作规范只写在 AGENTS.md，所有 Agent 共用；Claude Code 通过 CLAUDE.md 的 `@AGENTS.md` 读取（没有 CLAUDE.md 时新建，已有自己规则时只追加带标记的导入）；AGENTS.md 有用户自己的规则而 CLAUDE.md 未导入时由用户决定；权限检查拒绝 `guide` 命令时改用 `--print` + Agent 的编辑工具，不重试、不绕过。
- `living-knowledge`：能从项目目的判断工程重点时直接按它调查，方向不清楚时才询问，不阻塞构筑；新增 `intent.reading`（项目目的的阅读表达，不改变原意）、`results.goals`（目标与现实）、`design.areas`（横向系统设计：先写当前设计，再写理由、限制与审视）、`architecture.flows` 的场景名；Capability 的分组原则（辅助功能归入主要能力，产品价值目标不写成缺少的功能）；效果只说明验证到的范围；工程关注区分「识别」与「当前推荐」（`goal_relation`、`area`）；增量构筑时同一事实在各处一起更新，按 `index check` 的 `notes` 检查标签与引用。
- 要求不变：Contract 4、工程记录 1 / 结构化 Verification 2、同步协议 1。

# 0.5.3 — 2026-11-30

- 配合 Living First Release 第一次人工验收的修正（Living `docs/FIRST-RELEASE.md` §12）。
- `living-init`：只做初始化（第一阶段），完成后停止并给出构筑指令；先检查环境与访问，沙箱阻止网络（含 127.0.0.1）、`~/.living` 或 `.agents/` 写入时用 Agent 正常的审批方式请求批准；接入失败时不生成替代的工程认知草稿、不修改用户文档、不在未读取项目目的时构筑；用 `living-records guide` 在 AGENTS.md / CLAUDE.md 中写入带标记、可重复的 Living 工作规范。
- `living-knowledge`：构筑是用户主动发起的第三阶段；指令中要求同步即为授权；先读日常工程记录；工程认知综合新增 `capabilities`（使用者现在能做什么）与 `results`（实际成果、效果、限制与差距）的写法；更新时沿用已有表述与领域名称。
- `living-records`：日常工程记录的范围与边界。
- 项目自己的规则优先：项目要求记录每次工作（例如 CHANGELOG）时照项目规则做并在汇报中说明；Living 本身不需要修改这些文件。
- 需要 Living First Release 的客户端（`living-records guide`，验证后的初始化报告）。要求不变：Contract 4、工程记录 1 / 结构化 Verification 2、同步协议 1。

# 0.5.2 — 2026-11-30

- 配合 Living First Release 的「一条提示词接入」：用户从网页复制含一次性接入码的提示词，Agent 按 Living 公开接入说明下载客户端并执行 `living-agent.mjs connect`，令牌保存在用户的 `~/.living/credentials.json`，不出现在提示词、命令、项目或 MCP 配置中。
- 三个 Skill 说明：没有 Living MCP 工具的会话用 `living-records call <工具名>` 调用同名工具（参数与结果相同），因此不支持 MCP 的 Agent、或首次接入时尚未配置 MCP 的会话也能完成初始化、构筑和同步。
- `living-init`：前提改为接入提示词或已配置的 Living MCP；同一会话可直接读取新安装的 SKILL.md 继续；不覆盖已有 MCP 配置，修改全局配置前先征得用户同意。
- 安装目标增加 `other`（任何能运行命令的 Agent，使用 `.agents/skills`）。
- 要求不变：Contract 4、工程记录 1 / 结构化 Verification 2、同步协议 1。

# 0.5.1 — 2026-11-30

- `living-knowledge`：新增「工程认知综合（engineering index）」：在 Knowledge 与记录同步后写 `.living/engineering-index.json`，用 `living-records index check` 在本地核对摘录，再用 `project_validate_engineering_index` / `project_sync_engineering_index` 校验与同步；无 Git 时引用带摘录证据的记录。
- `living-records knowledge new` 在 Contract 4 项目中生成 Contract 4 骨架（需要 Living First Release 的客户端）。
- 要求不变。

# 0.5.0 — 2026-11-29

- 面向 Living First Release 公开服务（`living.mode: public`）：项目由用户在网页创建，Agent 通过项目令牌连接；本地 RC / production 环境沿用同一流程。
- `living-init`：改为连接用户已创建的项目，不再由 Agent 创建项目或使用独立作者目录；令牌不得写入项目。
- `living-knowledge`：新增「构筑的目的、范围与停止」：开始时询问理解目的，跳过时完整基础构筑；资料只限用户指定的项目工作目录（代码、文档、未提交文件、Git 历史、`.living/`），Git 不是必须条件；覆盖三个阅读空间所需认知；更新只修订受影响对象；同步须用户明确同意。
- `living-records`：`living-records` 命令改为 Bootstrap 返回的 Living Agent 客户端命令。
- 要求不变：Contract 4、工程记录 1 / 结构化 Verification 2、同步协议 1。
- 验证：`node scripts/build-manifest.mjs --check`；Living `feature/first-release` 的 Bootstrap 安装测试与隔离公开服务上的真实构筑（结果见 Living `docs/FIRST-RELEASE.md`）。

# 0.4.0-rc.1

- 面向隔离 Living Beta 0.3 RC，要求知识 Contract 4，支持工程记录 1 和结构化 Verification 2。
- `living-init` 通过固定 Commit 的 Bootstrap 初始化；`living-knowledge` 保留 Flow 逐分支核对和安全修订规则。
- 三个 Skill 的正式 Schema 由所连接服务的 MCP 提供。

# 0.3.0 RC candidate — 2026-11-07

Unpublished Contract-3 skill candidate: complete reads, stable revisions/CAS, composition, logical needs, conditional flows, scoped evidence and MCP round trips. Public lock remains 0.2.1; this is a reviewable development candidate, without a release tag or publication.

Coverage Review now reports implementation and data modeling separately, retains stable IDs and scoped Unknown/plan states, and keeps Constraints outside the Task inventory. Source guidance distinguishes committed Git files, local files and MCP history; historical execution dates remain separate from the current read-only review date.

# Changelog

## 0.2.1

- `living-knowledge`：新增「识别顺序」：需求 → 主要匹配策略 → 数据资源 → 关系。策略写 `strategy_role`（Primary / Supporting / CrossCutting / Unknown）与 `role_basis`；`realized_by` / `uses` 写 `relation_role`（primary / supporting / control）。按实际用途区分领域数据、派生知识、运行配置 / Prompt、评测资源、研发资料与技术组件。新增「能力边界」：分开写实现范围、`verified_scope`（只接受测试输出或报告）、未验证范围、限制与 `expansion_risks`。补充角色分类按普通修订进行（同一 ID、`revision + 1`、`change_note`）。新增示例与反例（不含特定项目的知识）。
- `requires.knowledge_contract` 改为 `[2]`（Living 0.1.3 起）。Living 0.1.3 仍接受 0.2.0（Contract 1）写的知识。
- `living-init`、`living-records`：只更新版本与兼容说明。
- 对照实验后补充：「被多项需求共用不等于支撑机制」与「检索、生成分别建策略」两条说明（实验中一次独立构建把共用检索标成了 Supporting）。此补充未重新做对照实验。
- 验证：`node scripts/build-manifest.mjs --check`；Living 仓库的角色、关系一致性与能力边界测试；同一范围的受控对照实验（见 Living `docs/PILOT-0.1.3.md`，实验使用 eba16c5）。未验证：Codex。

## 0.2.0

- `living-knowledge`：从「规范说明」改为正式的知识构建流程，共 9 步：范围 → Run → 最小资料 → 去重 → 实现 / 候选 / 未知 → 有来源的关系 → 未知项 → 结束 Run → 等待连携。说明 `.living/knowledge/` 目录、ID 前缀、envelope、三种依据类型、跨会话修订和常见错误。模型身份只在用户声明时记录。
- `living-records`：同步改为一次覆盖记录、知识与 Construction Run；补充记录不改写知识的边界。
- `living-init`：兼容检查加入知识 Contract 1，并说明从 0.1.0 原地升级的方式。
- `requires` 增加 `knowledge_contract: [1]`。
- 验证：`node scripts/build-manifest.mjs --check`；Living 仓库的安装器与同步测试。未验证：真实 Agent 会话中的知识构建、Codex。

## 0.1.0

- 新增 `living-init`：通过 Living MCP `project_get_bootstrap` 按固定 Commit 获取并校验 Skills，安装到项目级目录（Claude Code `.claude/skills`、Codex `.agents/skills`），初始化 `.living/` 并绑定 Living 签发的 Project ID；重复执行不覆盖已有记录或非 Living 安装的 Skills。
- 新增 `living-knowledge`：有依据的工程知识识别与渐进式构建规范。当前版本没有知识同步，只通过工程记录的显式关联引用已有知识对象。
- 新增 `living-records`：源自 Living Beta 0.1 仓库内的同名 Skill，去掉本机路径，改为从 `project_get_bootstrap` 取得本地辅助命令。
- `manifest.json` 由 `scripts/build-manifest.mjs` 生成，包含每个文件的 SHA-256 与兼容的 Living 接口版本（bootstrap 1、记录 Contract 1、同步协议 1、本地布局 1）。
- 验证：`node scripts/build-manifest.mjs --check`；安装与初始化流程在 Living 仓库中测试。未验证：Codex 实际会话。
