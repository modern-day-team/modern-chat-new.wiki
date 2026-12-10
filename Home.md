# ModernChat Wiki

ModernChat 是**前后端分离、插件优先**的网页聊天平台。仓库 `Modernchat-new` 是项目组核心；SSO、Hub、desktop、mobile 是可独立部署、也可与核心通过标准契约联合的组件。

> **文档真源**：主仓库 `docs/`。本 Wiki 提供长期导航与上手说明；接口字段、配置项、契约口径发生冲突时，以主仓库 `docs/`、`contracts/` 与代码为准。

## 当前状态

- 最新正式版本：**0.13.1**（2026-12-06）。
- 产品基线：账号、好友、单聊 / 群聊、文本 / 图片 / 语音 / 视频消息、文件存储、插件运行时、站长后台。
- 近期基线：RESTful 资源端点与规范；视频自绘播放器、图片灯箱缩放、文件 blob 下载；`api/admin` 按职责拆包；鉴权 / 插件列表 / 会话写库 / 后台计数四项性能优化。
- 工程基线：`main` 受保护；短生命周期分支 + PR；Gatekeeper 门禁与 CI 全绿后自动 Squash 合并。
- 跨端契约真源：`contracts/ws-frames.json`、`contracts/rest-samples.json`；desktop / mobile 持副本并用 SHA256 指纹接入各自 CI。

## 文档导航

### 入门与使用

- [[快速开始]] — 本地启动、首次注册、基本操作
- [[使用指南]] — 聊天、群聊、消息、通话、插件与后台功能
- [[常见问题]] — 高频排障

### 开发与测试

- [[架构与模块]] — 核心 / 组件关系、代码结构、内核边界
- [[开发流程]] — 分支、提交、PR、自动合并、文档同提交
- [[测试指南]] — 单测、集成测试、覆盖率、前端与官网测试
- [[接口与协议]] — REST / WS、鉴权、错误、限流、版本协商
- [[前端开发]] — Vue 3 前端结构、状态管理、UI 令牌与坑
- [[插件开发]] — 用户插件、服务端插件、WASM、权限与沙箱
- [[AI代码审查]] — Gatekeeper、门禁、凭据配置与自动合并

### 版本与运维

- [[版本与发布]] — 版本号、CHANGELOG、tag、Release、升级策略
- [[部署与运维]] — 环境变量、迁移、备份、日志、升级与回滚
- [[邮件模板]] — SMTP 本地模板、腾讯云 SES 模板与后台配置

## 关键约定

1. `main` 是唯一交付分支，禁止直接 push。
2. REST / WS 改动必须同步 `docs/backend/后端需求规格.md`、`web/src/types/proto.ts` 与 `contracts/` 金样本。
3. 功能、配置、用户可见变更必须在同一 PR 内更新 `docs/` 与 `CHANGELOG.md [未发布]`。
4. 服务端日志永不记录密码、令牌、消息正文；登录失败只记用户名与 IP。
5. 前端颜色、圆角、动效一律走 `--td-*` / `--mc-*` 令牌；消息正文禁用 `v-html`。
6. AI 只做到「推分支 + 开 PR + 贴自检结果」，不手动 approve、不 merge。

## 相关链接

- 主仓库：https://github.com/modern-day-team/modern-chat-new
- Wiki 源：https://github.com/modern-day-team/modern-chat-new.wiki.git
- 官网：`https://<你的域名>`（自行部署后替换；本 wiki 公开可见，勿写真实部署地址）
