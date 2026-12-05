# AI 代码审查

## 链路

`.github/workflows/ai-review.yml` 在 PR `opened / reopened / ready_for_review / synchronize` 时运行：

1. 检查 `AI_REVIEW_API_KEY` 是否存在；缺失则告警跳过。
2. 用固定 commit 的 PR-Agent 审查 diff 并发布中文评论。
3. `AI 审查门禁` 检查当前 head 上是否有未解决的 AI `Possible Issue` / `Security` / `Bug`。
4. 通过后 `Auto Merge` 开启自动合并；PR 真正合并后删除 head 分支。

## 当前模型

- 端点：`https://token.sensenova.cn/v1`
- 模型：`openai/sensenova-6.8-flash`
- 推理力度：`reasoning_effort=low`
- 上下文上限：`custom_model_max_tokens=128000`
- 超时：`ai_timeout=600`

可用仓库变量 `AI_REVIEW_API_BASE` / `AI_REVIEW_MODEL` 覆盖端点与模型。密钥只存放在 GitHub Actions Secret `AI_REVIEW_API_KEY`，禁止写入仓库。

## 审查技能

`.pr_agent.toml` 的 `extra_instructions` 固化了代码审查技能清单，详见仓库 `docs/代码审查技能.md`：

- 安全审计：注入、SSRF、路径遍历、凭据泄漏、权限绕过、供应链。
- 正确性：空值、边界、错误处理、并发、资源泄漏。
- 契约：REST/WS、数据库迁移、文档与金样本同步。
- 测试：失败路径、边界与并发覆盖。

## 门禁语义

- AI 发现明确 bug：PR-Agent job 失败，阻断合并。
- 普通建议不会直接阻断；规则集已关闭 `required_review_thread_resolution`。
- AI 不会手动 approve 或 merge，合并由 GitHub Actions 自动合并策略完成。
- 若模型不可用，可将变量切到可用模型；模型选择是运维配置，不改变仓库代码。
