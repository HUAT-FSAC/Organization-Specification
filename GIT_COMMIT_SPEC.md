# Git Commit 规范

采用 Conventional Commits：`<type>(<scope>): <subject>`，scope 可省略。标题简洁，建议 50 字符以内、英文动词开头；正文及页脚按需提供原因、风险、兼容性、验证及任务链接，英文优先，项目已有语言约定继续适用。

常用类型：feat、fix、docs、style、refactor、test、chore、ci、build、perf、revert。项目已允许的 config 等类型及更严格的 commitlint 规则继续有效。

示例：
```text
fix(planning): handle empty input
docs(governance): clarify review policy
ci: pin workflow dependency
```

每个提交对应独立完整的逻辑变更，缺陷带相关回归测试，避免无关修改、机械拆分及频繁推送。提交前自审并执行项目适用门禁。已有 hooks、commitlint 和格式检查不得绕过；未使用该工具的项目无需强制安装 Node 工具链。

关联真实任务时使用 Related to #123；仅在满足验收且有权关单时使用 Closes #123。破坏性变更按项目要求记录 BREAKING CHANGE，须遵守风险分类及授权。

分支、PR 和合入路径以 [DEVELOPMENT_FLOW_SPEC.md](DEVELOPMENT_FLOW_SPEC.md)、[PR_FLOW_SPEC.md](PR_FLOW_SPEC.md) 为准，不强制为每次提交创建 PR。
