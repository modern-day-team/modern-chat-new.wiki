# AI 代码审查

## 工作流

`.github/workflows/ai-review.yml` 在 PR `opened` / `reopened` / `ready_for_review` / `synchronize` 时触发。draft、Bot、fork PR 跳过。

- 使用 PR-Agent 社区版，固定到 v0.51.0 的 commit，避免 `@main` 漂移。
- 默认模型：SenseNova 6.8 Flash，OpenAI 兼容端点 `https://token.sensenova.cn/v1`，`reasoning_effort=low`，超时 600s。
- 可用仓库 Secret / Variables 覆盖：`AI_REVIEW_API_KEY`、`AI_REVIEW_API_BASE`、`AI_REVIEW_MODEL`。
- 只做 review，不自动 describe、不自动 improve、不 approve、不 merge。

## 审查清单

审查重点写在 `.pr_agent.toml`，引用 `docs/代码审查技能.md`：

1. 安全：凭据、私钥、`.env`、token 不得入库；服务端日志不得记录密码 / 令牌 / 消息正文。
2. 契约：REST / WS 变更必须同步规格、`proto.ts` 与 `contracts/`。
3. 文档：功能、配置、用户可见变更必须同 PR 更新 docs 与 CHANGELOG。
4. 前端：禁止 `v-html`、消息图片禁 `loading="lazy"`、颜色 / 动效走令牌。
5. 错误：客户端错误统一中文，不回显底层英文。
6. 迁移：版本递增即可，0028–0030 为历史断号，不补占位。
7. 代码质量：边界、错误处理、并发 / 竞态、资源泄漏、幂等、测试覆盖。

## 门禁

AI 审查门禁检查未解决、未过期且由 `github-actions[bot]` 发布在 head commit 上的评论，命中 `Possible Issue` / `Security` / `Bug` 时判失败，阻断自动合并。

> 未配置 `AI_REVIEW_API_KEY` 时 fail-closed：review job 直接失败，不会开启自动合并。

## 自动合并

`Auto Merge` job 依赖 review 成功，调用：

```bash
gh pr merge --auto --squash
```

PR 真正进入 `MERGED` 后删除同仓库 head 分支；`delete-merged-branch.yml` 是兜底。AI 不手动 approve / merge，回滚也走 revert 分支 + PR。

## 本地自检建议

提 PR 前先跑 [[测试指南]] 中的全部检查，避免把本可本地发现的问题交给 AI 审查。
