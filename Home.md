# ModernChat Wiki

ModernChat 是前后端分离、插件优先的网页聊天平台。本仓库 `Modernchat-new` 是项目组核心；SSO、Hub、desktop、mobile 是可独立部署、也可与核心联合的组件。

> **文档真源**：仓库内 `docs/`。本 Wiki 提供导航与摘要；接口、配置、规范发生冲突时，以仓库 `docs/` 与代码契约为准。

## 快速导航

- [[快速开始]] — 本地启动与首次注册
- [[架构与模块]] — 核心/组件关系与目录结构
- [[接口与协议]] — REST、WebSocket、契约金样本
- [[前端开发]] — Vue 3 前端结构与硬约束
- [[插件开发]] — 用户插件与服务端插件
- [[部署与运维]] — 环境变量、迁移、备份与升级
- [[邮件模板]] — SMTP HTML 模板与 SES 模板
- [[开发流程]] — 分支、PR、自动合并与自动删分支
- [[AI代码审查]] — PR-Agent 门禁与模型配置
- [[常见问题]] — 高频排障

## 关键约定

- `main` 受保护，所有改动走短生命周期分支 + PR。
- PR-Agent + CI 全绿后自动 Squash 合并，并自动删除 head 分支。
- REST/WS 改动必须同步 `docs/后端需求规格.md`、`web/src/types/proto.ts` 与 `contracts/` 金样本。
- 服务端日志永不记录密码、令牌、消息正文。
- 用户可见变更必须同 PR 更新 `CHANGELOG.md [未发布]`。

## 相关链接

- 主仓库：https://github.com/modern-day-team/modern-chat-new
- 官网：https://newchat.modern-chat.top
