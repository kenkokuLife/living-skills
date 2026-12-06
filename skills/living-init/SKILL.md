---
name: living-init
description: 把当前工程项目目录连接到用户在 Living 网页中创建的项目（第一阶段：只做初始化）：确认服务与项目，安装固定版本的 Living Skills，初始化 .living/，在 AGENTS.md 中加入所有 Agent 共用的 Living 工作规范（Claude Code 经 CLAUDE.md 的 @AGENTS.md 读取），读取项目目的并核对绑定，然后停止。适用于「初始化当前项目的 Living」「把这个项目接入 Living」。不创建项目、不调查、不构筑、不同步。
metadata:
  version: "0.5.5"
  bundle: "living-skills"
  living-bootstrap-version: "1"
  living-record-contract: "1"
  living-knowledge-contract: "4"
---

# Living Init · First Release

前提：用户已在 Living 网页创建项目、填写项目目的，并按网页的「Agent 连接与构筑」接入：推荐方式是用户粘贴的接入提示词（Agent 按其中的 Living 接入说明下载客户端，并用一次性接入码执行 `living-agent.mjs connect`，令牌保存在用户的 `~/.living/credentials.json`）；也可以是已配置的 Living MCP（`living-agent.mjs mcp`）。令牌只对应一个项目。项目由用户在网页创建，Agent 不创建项目、不生成 Project ID。

没有 Living MCP 工具的会话（例如按接入提示词首次接入，或 Agent 不支持 MCP）：每个 `project_*` 工具都可以用 `living-records call <工具名> --json '<参数 JSON>'` 调用，参数和结果与 MCP 相同；大载荷用 `--input <文件>`（例如 `bundle --out` 的输出），同步再加 `--json '{"user_requested":true}'`。`project_id` 默认取 `.living/project.json`。令牌由客户端从用户的凭证文件读取，不出现在命令中。

初始化是第一阶段，完成后停止：不调查项目、不构筑 Knowledge、不写工程认知综合、不同步。正式构筑由用户之后另外发起（living-knowledge）。

1. 在用户希望接入的工程项目根目录工作。这个目录就是之后构筑的资料范围；不把其他目录、个人目录或历史会话当作资料。
2. 先检查环境与访问：Node.js 24.10+（用 `node -p process.execPath` 的绝对路径），Living 服务可以访问。Agent 的沙箱常常阻止网络访问（包括 127.0.0.1 这样的本机地址）、写入 `~/.living` 或项目中受保护的目录（Codex 的 `.agents/`）。遇到「connection refused」「operation not permitted」、EPERM 等沙箱错误时，用 Agent 正常的审批方式请用户批准这一条命令后重试（Codex：以提升的沙箱权限运行该命令）；不要求用户关闭整个沙箱或改用完全访问。得不到批准就停止并说明阻塞。
3. 调用 `project_get_bootstrap`（有 `.living/project.json` 时传其中的 `project_id`）。核对 `status: ready`、`living.mode: public`、知识 Contract 4、`living.server_url`、项目名称与 Project ID、固定的 Skill Commit。`status` 不是 `ready` 时停止并说明原因；`project_required` 或 `project_not_found` 时请用户检查网页中的项目和令牌。
4. 在项目根目录运行返回的 `commands.bootstrap`。退出码非 0 时停止，报告 `error.code` 与 `error.message`，不换来源、不手工复制文件。已有 `.living/` 绑定同一项目时原样保留；绑定其他项目时停止并询问用户。
5. 运行 `living-records guide --agent <agent> --lang <用户的语言>`：Living 工作规范只写在 AGENTS.md 中一段带标记的区块里（`<!-- living:begin -->` … `<!-- living:end -->`），所有 Agent 共用这一份。Claude Code 通过 CLAUDE.md 中的 `@AGENTS.md` 读取：没有 CLAUDE.md 时新建只含这一行的文件；CLAUDE.md 已有自己的规则时只追加一段带标记的导入，其余内容不变。结果中有 `decision_needed` 时（AGENTS.md 有用户自己的规则、CLAUDE.md 没有导入它），把这句话转告用户，由用户决定是否共用。重复运行不会重复写入。
   - 如果 Agent 的权限检查拒绝了这条命令（有些 Agent 不允许 Shell 命令修改指引文件）：不要重试或绕过；改用 `--print` 再运行一次，用 Agent 正常的文件编辑工具按输出的 `files[].content` 写入，让用户看到并批准这次修改；仍被拒绝时停止，把要加入的文字给用户。
   - 原有指引与这些规范明显冲突时告诉用户，不改写用户的规则。
6. 运行 `commands.verify`。通过后客户端会告诉 Living 这个项目已经初始化（用户能在网页上看到）。
7. 调用 `project_get_context` 读取项目目的，向用户用一两句话复述项目目的与当前目标。项目目的属于用户：Agent 不修改；发现与实际工程明显不符时，只向用户提出，由用户在网页修改。
8. 停止并汇报：安装或保留了哪些 Skill（名称、版本、目录、Commit），`.living/` 是新建还是保留，哪些指引文件有变化（AGENTS.md 的 Living 区块、CLAUDE.md 的导入：新建、追加、更新或未变；有 `decision_needed` 时一并说明），读到的项目目的，以及没有做的事（未调查、未构筑、未同步、未提交任何文件）。最后给用户一句之后可以直接发给 Agent 的构筑指令，例如「请根据当前项目目的，构筑或更新 Living 的工程认知，完成后同步到 Living。」（用用户的语言）。新安装的 Skill 通常会被 Agent 自动发现；没有发现时开始新会话。

接入失败时：不绕过检查；不自行生成替代的工程认知草稿或基线文档；不为了弥补而修改用户的工程文档；没有从 Living 读到项目目的就不开展调查或构筑；不把未同步的本地结果说成 Living 构筑完成。

安全：不显示、不复制令牌，不把令牌或接入码写进 `.living/`、代码、文档、MCP 配置或提交；`.mcp.json` 含令牌时提醒用户不要提交到 Git。修改 Agent 的全局配置（例如添加 MCP）前先征得用户同意，不覆盖已有的 MCP 配置（例如名为 `living` 的条目）。初始化只写 `.living/`、Skills 目录与指引文件中的 Living 区块；Living 本身不需要修改 README、CHANGELOG、设计文档或代码；不提交任何文件（是否纳入版本管理由用户决定）。项目自己的规则优先：如果它要求记录每次工作（例如写 CHANGELOG），照项目规则做，并在汇报中说明改了哪个文件；与 Living 规范冲突时告诉用户，不擅自改写任何一方。

本地开发环境（`living.mode: rc` 或 `production`，仅本机）沿用同一流程；只有用户明确授权时才在未绑定的连接上用 `project_create_pilot` 创建隔离项目。
