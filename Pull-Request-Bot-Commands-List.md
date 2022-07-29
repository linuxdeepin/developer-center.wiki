Command              | Explain                                | 说明
---------------------|----------------------------------------|---------------------------
`/check`             | Retrigger all CI checks                | 重新触发所有 CI 检查
`/check jobname`     | Retrigger *jobname*                    | 重新触发 *jobname* 检查
`/assign @username`  | Assign @username for the given PR      | 指派 @username 处理 PR
`/review @username`  | Add @username to reviewer              | 添加 @username 为代码评审人员
`/merge`             | Merge PR if meed all merge requirement | 在满足所有合并要求时，执行合并
`/+1` or `/approve`  | Add a approve label (maintainer-only)  | 添加一个 approve 标签

Merge Requirement:

1. At least one valid approval (from people who have [at leaset *write* permission](https://docs.github.com/en/organizations/managing-access-to-your-organizations-repositories/repository-roles-for-an-organization#permissions-for-each-role)).
2. All CI check passed.

Please note: `/approve` is only for marking purpose, for actual code review, you still need to go through the GitHub's code review process.

合并要求:

1. 至少有一个有效的 Approval（加分/合并许可）
2. 所有 CI 检查通过

请注意: `/approve` 仅为添加标记的目的，对于实际的代码评审，请使用 GitHub 的代码评审流程。

