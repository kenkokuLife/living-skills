---
name: living-init
description: 把当前工程项目目录连接到用户在 Living 网页中创建的项目：确认服务与项目，安装固定版本的 Living Skills，初始化 .living/ 并核对绑定。适用于「初始化当前项目的 Living」「把这个项目接入 Living」。不创建项目、不构筑、不同步。
metadata:
  version: "0.5.1"
  bundle: "living-skills"
  living-bootstrap-version: "1"
  living-record-contract: "1"
  living-knowledge-contract: "4"
---

# Living Init · First Release

前提：用户已在 Living 网页创建项目、填写项目目的，并按网页的「Agent 连接与构筑」把 Living MCP（`living-agent.mjs mcp`，带 `LIVING_SERVER_URL` 与项目令牌 `LIVING_TOKEN`）加入本 Agent。令牌只对应一个项目。项目由用户在网页创建，Agent 不创建项目、不生成 Project ID。

1. 在用户希望接入的工程项目根目录工作。这个目录就是之后构筑的资料范围；不把其他目录、个人目录或历史会话当作资料。
2. 调用 `project_get_bootstrap`（有 `.living/project.json` 时传其中的 `project_id`）。核对 `status: ready`、`living.mode: public`、知识 Contract 4、`living.server_url`、项目名称与 Project ID、固定的 Skill Commit。向用户确认「把当前目录连接到 Living 项目 <名称>」。`status` 不是 `ready` 时停止并说明原因；`project_required` 或 `project_not_found` 时请用户检查网页中的项目和令牌。
3. 在项目根目录运行返回的 `commands.bootstrap`，再运行 `commands.verify`。两条命令使用同一个固定 Commit。退出码非 0 时停止，报告 `error.code` 与 `error.message`，不换来源、不手工复制文件。已有 `.living/` 绑定同一项目时原样保留；绑定其他项目时停止并询问用户。
4. 调用 `project_get_context` 回读项目，向用户复述项目目的与当前目标。项目目的属于用户：Agent 不修改；发现与实际工程明显不符时，只向用户提出，由用户在网页修改。
5. 汇报：安装或保留了哪些 Skill（名称、版本、目录、Commit），`.living/` 是新建还是保留，以及没有做的事（未构筑、未写记录、未同步、未修改 AGENTS.md / CLAUDE.md）。新安装的 Skill 可能要在新会话中才会被发现。构筑请交给 living-knowledge。

安全：不把令牌写进 `.living/`、代码、文档或提交；`.mcp.json` 含令牌时提醒用户不要提交到 Git。

本地开发环境（`living.mode: rc` 或 `production`，仅本机）沿用同一流程；只有用户明确授权时才在未绑定的连接上用 `project_create_pilot` 创建隔离项目。
