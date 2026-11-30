---
name: living-init
description: 把当前工程项目目录连接到用户在 Living 网页中创建的项目：确认服务与项目，安装固定版本的 Living Skills，初始化 .living/ 并核对绑定。适用于「初始化当前项目的 Living」「把这个项目接入 Living」。不创建项目、不构筑、不同步。
metadata:
  version: "0.5.2"
  bundle: "living-skills"
  living-bootstrap-version: "1"
  living-record-contract: "1"
  living-knowledge-contract: "4"
---

# Living Init · First Release

前提：用户已在 Living 网页创建项目、填写项目目的，并按网页的「Agent 连接与构筑」接入：推荐方式是用户粘贴的接入提示词（Agent 按其中的 Living 接入说明下载客户端，并用一次性接入码执行 `living-agent.mjs connect`，令牌保存在用户的 `~/.living/credentials.json`）；也可以是已配置的 Living MCP（`living-agent.mjs mcp`）。令牌只对应一个项目。项目由用户在网页创建，Agent 不创建项目、不生成 Project ID。

没有 Living MCP 工具的会话（例如按接入提示词首次接入，或 Agent 不支持 MCP）：每个 `project_*` 工具都可以用 `living-records call <工具名> --json '<参数 JSON>'` 调用，参数和结果与 MCP 相同；大载荷用 `--input <文件>`（例如 `bundle --out` 的输出），同步再加 `--json '{"user_requested":true}'`。`project_id` 默认取 `.living/project.json`。令牌由客户端从用户的凭证文件读取，不出现在命令中。

1. 在用户希望接入的工程项目根目录工作。这个目录就是之后构筑的资料范围；不把其他目录、个人目录或历史会话当作资料。
2. 调用 `project_get_bootstrap`（有 `.living/project.json` 时传其中的 `project_id`）。核对 `status: ready`、`living.mode: public`、知识 Contract 4、`living.server_url`、项目名称与 Project ID、固定的 Skill Commit。向用户确认「把当前目录连接到 Living 项目 <名称>」。`status` 不是 `ready` 时停止并说明原因；`project_required` 或 `project_not_found` 时请用户检查网页中的项目和令牌。
3. 在项目根目录运行返回的 `commands.bootstrap`，再运行 `commands.verify`。两条命令使用同一个固定 Commit。退出码非 0 时停止，报告 `error.code` 与 `error.message`，不换来源、不手工复制文件。已有 `.living/` 绑定同一项目时原样保留；绑定其他项目时停止并询问用户。
4. 调用 `project_get_context` 回读项目，向用户复述项目目的与当前目标。项目目的属于用户：Agent 不修改；发现与实际工程明显不符时，只向用户提出，由用户在网页修改。
5. 汇报：安装或保留了哪些 Skill（名称、版本、目录、Commit），`.living/` 是新建还是保留，以及没有做的事（未构筑、未写记录、未同步、未修改 AGENTS.md / CLAUDE.md）。新安装的 Skill 可能要在新会话中才会被 Agent 自动发现；同一会话中可以直接读取安装目录中的 SKILL.md 继续。构筑请交给 living-knowledge。

安全：不显示、不复制令牌，不把令牌或接入码写进 `.living/`、代码、文档、MCP 配置或提交；`.mcp.json` 含令牌时提醒用户不要提交到 Git。修改 Agent 的全局配置（例如添加 MCP）前先征得用户同意，不覆盖已有的 MCP 配置（例如名为 `living` 的条目）。

本地开发环境（`living.mode: rc` 或 `production`，仅本机）沿用同一流程；只有用户明确授权时才在未绑定的连接上用 `project_create_pilot` 创建隔离项目。
