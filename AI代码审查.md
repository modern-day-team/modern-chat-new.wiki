# AI 代码审查

## 工作流

`.github/workflows/ai-review.yml` 在 PR `opened` / `reopened` / `ready_for_review` / `synchronize` 时触发。draft、Bot、fork PR 跳过。

- 从 CNB 私有 PyPI 索引固定安装 `gatekeeper==0.6.0`。
- 执行 `gatekeeper review --ci --json`：拉取 diff → 中文审查 → 幂等回贴评论 → 输出覆盖度与降级原因。
- 凭据：仓库 Secret `GATEKEEPER_ACCESS_KEY`（同时作为模型 key），平台令牌用 `GITHUB_TOKEN`。
- Gatekeeper 不修改代码、不 approve、不 merge，只给门禁信号。0.6.0 增加 fail-closed、增量审查、SARIF 与 lockfile 依赖扫描；仓库用 `.gatekeeper.yml` 显式保持 critical-only。

## 审查清单

审查规则放在主仓库 `docs/collaboration/代码审查技能.md`，工作流用 `GATEKEEPER_RULE_FILES` 从**基线分支**读取；改规则只改该文件，无需改工作流。

1. 安全：凭据、私钥、`.env`、token 不得入库；服务端日志不得记录密码 / 令牌 / 消息正文。
2. 契约：REST / WS 变更必须同步规格、`proto.ts` 与 `contracts/`。
3. 文档：功能、配置、用户可见变更必须同 PR 更新 docs 与 CHANGELOG。
4. 前端：禁止 `v-html`、消息图片禁 `loading="lazy"`、颜色 / 动效走令牌。
5. 错误：客户端错误统一中文，不回显底层英文。
6. 迁移：版本递增即可，0028–0030 为历史断号，不补占位。
7. 代码质量：边界、错误处理、并发 / 竞态、资源泄漏、幂等、测试覆盖。

## 门禁

Gatekeeper 的 `--ci` 退出码即门禁信号：

- `0`：审查完成且无 critical；执行异常按降级策略放行，但评论与 JSON 会标记。
- `1`：存在 critical 问题，job 失败并阻断自动合并。
- `3`：`GATEKEEPER_ACCESS_KEY` 缺失或无效，阻止自动合并。

不再保留 PR-Agent 时代的评论抓取脚本；critical 判定只有一套口径。

> 未配置 `GATEKEEPER_ACCESS_KEY` 时 fail-closed：review job 直接失败，不会开启自动合并。

## 自动合并

`Auto Merge` job 依赖 review 成功，调用：

```bash
gh pr merge --auto --squash
```

head 分支清理由 `delete-merged-branch.yml` 在 `AI PR Review` 完成后执行（`workflow_run`），并每 6 小时定时兜底；Auto Merge 只负责开启自动合并后立即退出。AI 不手动 approve / merge，回滚也走 revert 分支 + PR。

## 本地自检建议

提 PR 前先跑 [[测试指南]] 中的全部检查，避免把本可本地发现的问题交给 AI 审查。
