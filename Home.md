# 手写数字识别系统 · Wiki

基于深度学习的手写数字识别系统：微信小程序书写数字，Spring Boot 网关调用 Flask 模型服务返回识别结果；Vue 管理端负责模型训练、模型管理、用户管理与统计分析。目标准确率 **≥ 90%**。

## 文档导航

| 文档 | 内容 |
|---|---|
| [[团队分工与工作计划]] | 角色分工、7 周 Sprint 计划、交付物责任表、DoD |
| [[需求规格说明书]] | 范围、角色、FR/NFR、验收口径（v1.0） |
| [[系统架构设计]] | 总体架构、模块划分、关键流程、技术选型（v1.0） |
| [[接口契约]] | 前后端与 Java↔Python 接口约定（v1.0） |
| [[Git与CI规范]] | 分支模型、提交规范、MR 与 CI |

## 当前阶段

**W1**：需求冻结、架构定稿、三端工程跑通。

- `develop`：纯框架基线（四端工程骨架、鉴权、登录、健康检查、CI、Compose）
- `feature/m1-foundation`：M1 的 W1 交付物（需求、架构、接口契约、Git/CI 规范）
- 各成员从 `develop` 拉 `feature/<模块>` 分支开发

## 相关链接

- [代码仓库](https://github.com/SogoL-55152/Handwritten-Digit-Recognition)
- [CI 运行记录](https://github.com/SogoL-55152/Handwritten-Digit-Recognition/actions)
- [OpenAPI 初稿](https://github.com/SogoL-55152/Handwritten-Digit-Recognition/blob/feature/m1-foundation/docs/api/openapi.yaml)

## 维护约定

- Wiki 是团队文档的统一入口，所有成员可直接编辑页面。
- 接口或表结构变更时，同步更新 [[接口契约]] 并通知相关成员。
- 页面修改历史可在 Wiki 的 **History** 中查看，重要变更请在页面底部“修订记录”中登记。
