---
name: living-knowledge
description: 调查真实工程项目的需求、信息需要、数据资源、方案、流程和关系，按 Living Contract 4 构筑或增量修订可追溯 Knowledge，验证、同步并回读。
metadata:
  version: "0.4.0-rc.1"
  bundle: "living-skills"
  living-knowledge-contract: "4"
  living-sync-protocol: "1"
---

# Living Knowledge · Contract 4

以 `project_get_record_contract(part: "knowledge")` 返回的 Schema、布局和规则为权威。读取 `project_get_context`、`project_get_knowledge` 及其 baseline，核对本地作者目录的绑定与草稿状态。已有对象以稳定 ID 复用，比较语义后只修订相关对象。旧项目或原型可提供查找线索，重新核对原始产品入口、源代码、文档、数据和测试。

## 调查与建模

- 先记录仓库真实状态，优先读取固定 Git 对象。用 `living-records run start <slug> --goal <目的>` 建一次有范围的 Construction Run。独立作者目录加 `--repository <真实检出>`，保留真正调查的分支、提交和工作区状态。检查候选来源与范围，保留 `sources_consulted` 与 `unresolved`。模型身份未获可靠声明时保持 Unknown。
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

运行 `living-records validate`，再用 `bundle --base-file <baseline> --knowledge-contract 4 --out <文件>` 打包。按 `project_validate_records` 接口传项目、记录、知识、Run、附件，检查整批及逐项结果。仅在用户授权的隔离范围，用同内容和幂等键调用 `project_sync_records`。成功回执用 `apply-receipt` 写入作者目录；超时重试保留幂等键。冲突后从最新完整对象重读、协调并重新 Validate。

用 `project_get_knowledge` 回读当前内容、精确历史版本、Run 和断言，核对实际写入；用 `project_get_pilot_projection` 对照两个阅读层的业务映射、用途、终点与未知。提交成功只证明 Living 接受并保存这些声明。报告调查缺口、可复核来源与实际同步结果。
