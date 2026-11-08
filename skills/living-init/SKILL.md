---
name: living-init
description: 初始化或核对隔离的 Living Beta 0.3 Contract 4 项目，区分项目目的、当前工作目标和有来源的业务目标。在独立作者目录安装固定版本的 Skills 并绑定 Living 签发的项目 ID。
metadata:
  version: "0.4.0-rc.1"
  bundle: "living-skills"
  living-bootstrap-version: "1"
  living-record-contract: "1"
  living-knowledge-contract: "4"
---

# Living Init · Beta 0.3 RC

1. 在明确隔离的 Beta 0.3 RC 服务上调用 `project_get_record_contract(part: "knowledge")`，确认当前写入 Contract 为 4。确认源仓库路径、实际分支、固定 HEAD 和工作区状态。需只读时另建作者目录，把仓库路径仅当作调查来源。
2. 如果用户已指定隔离项目 ID，先用 `project_get_context` 回读。只有明确授权创建新隔离项目时，在未绑定的 MCP 连接调用 `project_create_pilot`，使用用户授权的名称、项目目的、当前工作目标及 `user_requested: true`。同输入可安全重试。项目目的说明此项目解决什么，工作目标说明本轮调查。正式业务目标另填，仅限有明确来源的声明；技术 README 的范围可作为项目背景。
3. 对已确认项目调用 `project_get_bootstrap`。核对 `ready`、`living.mode: rc`、知识 Contract 4、服务地址、Project ID 和固定 Skill Commit。在独立作者目录运行返回的 `commands.bootstrap`，再运行 `commands.verify`。两个命令使用同一个锁定 Commit。收到 `PILOT_LOCAL_CANDIDATE` 时，先确认所连接的服务。开发 Pilot 只用于单独授权的本地候选评估。
4. 回读 `project_get_context` 和 `project_get_knowledge`，核对身份、目的和工作目标。检查本地项目 ID、服务地址、固定来源和当前对象基准。全新项目预期无对象。把调查交给 living-knowledge。

保留已有工作树、安装标记和项目绑定。安装冲突或项目身份不符时停止该目录上的初始化。Run、Knowledge 和记录由对应 Skill 按独立授权范围提交。
