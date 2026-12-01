# 组织工程规范索引

先读 [AGENTS.md](AGENTS.md)，再按任务读取：

| 文件 | 职责 |
| --- | --- |
| [REPOSITORIES.md](REPOSITORIES.md) | 公开仓库注册、生命周期和证据缺口 |
| [DEVELOPMENT_FLOW_SPEC.md](DEVELOPMENT_FLOW_SPEC.md) | 主干开发、风险分类、验证与发布 |
| [PR_FLOW_SPEC.md](PR_FLOW_SPEC.md) | PR 选择、独立审查和合入 |
| [GIT_COMMIT_SPEC.md](GIT_COMMIT_SPEC.md) | 提交约定 |
| [CODE_STYLE.md](CODE_STYLE.md) | 通用风格建议与语言适配 |
| [PR 模板](.github/pull_request_template.md) | 本仓库 PR 交付信息 |

组织规范是最低治理基线，不代替项目特定规范。保留现有保护、权限、安全和门禁。主干开发不等于无审查，R2/R3 必须 PR；具体执行以项目实际默认分支和适用契约为准。工具按技术栈选择，已有检查不得降低；不强制 ROS 项目安装 Web 工具链。发现不可兼容的约束时，停止相关操作并记录 Owner 决策。

规范变更本身至少 R2，须独立审查并按既有保护规则合入。
