> **资料状态（2026-12-07）** 已归档的早期方案。现行部署和权限按 [系统架构设计](https://github.com/SogoL-55152/Handwritten-Digit-Recognition/wiki/%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1) 与 [口径与易错点](https://github.com/SogoL-55152/Handwritten-Digit-Recognition/wiki/%E5%8F%A3%E5%BE%84%E4%B8%8E%E6%98%93%E9%94%99%E7%82%B9) 核对。

> **已失效（2026-11-09）**：本页是 2026-11-02 的 v2.0 SaaS 草案，已被仓库版计划取代。当前 SaaS 范围见 [团队分工与工作计划](https://github.com/SogoL-55152/Handwritten-Digit-Recognition/wiki/%E5%9B%A2%E9%98%9F%E5%88%86%E5%B7%A5%E4%B8%8E%E5%B7%A5%E4%BD%9C%E8%AE%A1%E5%88%92) 第十章「W8+：SaaS 化路线」，本页仅作历史决策记录保留，不得作为实现依据。

# SaaS 接口与数据迁移方案 v2.0（设计草案）

> 更新：2026-11-02｜M2 协调，各业务主责负责各自接口/迁移｜**未实现、未执行 DDL、未修改 OpenAPI**。本页与 [需求规格说明书](https://github.com/SogoL-55152/Handwritten-Digit-Recognition/wiki/%E9%9C%80%E6%B1%82%E8%A7%84%E6%A0%BC%E8%AF%B4%E6%98%8E%E4%B9%A6)、[系统架构设计](https://github.com/SogoL-55152/Handwritten-Digit-Recognition/wiki/%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1) 配套，不能把接口示例当作当前可调用 API。

## 1. 版本和兼容性

- 当前 W1 `/api/auth/*` 和健康接口继续以现有代码为准；其余旧目标 API 不视为已实现。
- SaaS 业务新增 `/api/v2`。新登录与注册为 `/api/v2/auth/*`，PC 新页面和小程序新流程使用 v2。旧认证只用于受控迁移窗口，不用旧 ADMIN/USER 直接访问 SaaS 空间业务。
- v2 登录令牌需携带可核验的会话/版本标识；每次请求校验当前账号、会话、空间状态与成员关系。升级时强制旧会话重新登录，公开环境不允许旧 token 绕过检查。
- v2 注册同时创建个人空间和 OWNER 关系，事务失败不留下半个账号/空间；响应包含账号与默认空间，不接受请求设置平台管理员角色。
- 成功仍使用 `{code:0,message:"ok",data:...}`，同时采用正确 HTTP 成功状态；错误 HTTP 状态与 `code` 取相应分类值。旧 v1 HTTP 200 + 业务码保持历史行为，前端不得混用解析假设。
- 普通分页 `page>=1`、`1<=size<=100`；任何列表总数也在授权范围内计算。

## 2. 授权与错误约定

使用 `Authorization: Bearer <token>`。空间 API 把 workspaceId 放在路径；客户端选中的空间只是上下文，Java 必须核验成员关系及对象归属。资源创建的 workspaceId、creatorId 由服务端赋值，不从正文批量绑定。

| 情况 | HTTP / code | 说明 |
|---|---|---|
| 参数、图片/标签/训练配置非法 | 400 | 返回字段错误，不泄露服务器路径 |
| 未登录、会话撤销/过期 | 401 | 提示重新登录 |
| 有空间成员身份但操作权限不足、账号被停用 | 403 | 不以隐藏页面代替服务端校验 |
| 非成员、跨空间/不可见对象、对象不存在 | 404 | 统一响应，避免枚举其他空间对象 |
| 版本冲突、默认模型不可删、引用中 | 409 | 保留原状态并给出可操作提示 |
| 上传字节超限 | 413 | 代理层可能不是标准 JSON，客户端也须处理 |
| 额度/限流/接纳队列超限 | 429 | 返回类别和重试时间；不得自动无限重试 |
| 内部推理故障或服务不可用 | 502/503 | 返回 requestId 和安全错误摘要 |

对本人历史额外校验 creatorId；ADMIN/OWNER 的空间汇总权限不等于代看个人图片。平台 API 只限 SUPER_ADMIN，私有资源仍走独立授权。

## 3. 建议接口清单与责任

下表是路径/语义草案，实施 PR 须补 DTO、OpenAPI、状态码、参数上限和自动化测试。除身份/平台外的路径都带 `/api/v2/workspaces/{workspaceId}` 前缀。

| 模块/主责 | 建议 API | 权限与关键约束 |
|---|---|---|
| 账号 M2 | `POST /api/v2/auth/register`、`POST /api/v2/auth/login`、`POST /api/v2/auth/logout`、`GET /api/v2/auth/me`、`PUT /api/v2/auth/password` | 注册/登录公开且限流；其余验证会话；密码变化撤销旧会话 |
| 空间 M2 | `GET/POST /api/v2/workspaces`、`GET/PATCH/DELETE /api/v2/workspaces/{workspaceId}` | 列表仅本人加入；创建受账号上限约束；设置/解散限 OWNER |
| 成员 M2 | `/members`、`/invitations`、`POST /api/v2/invitations/accept`、`POST .../transfer-owner`、`POST .../leave` | 邀请凭证短时单次绑定账号；ADMIN 仅管理 MEMBER，OWNER 变更须保持唯一 |
| 识别 M5 | `POST .../recognitions` | 有效成员，multipart PNG/JPEG；Java 固定本次模型版本，扣用量后调用内部服务 |
| 历史 M5 | `GET .../recognitions`、`GET/DELETE .../recognitions/{id}`、`PUT .../recognitions/{id}/feedback` | 本人范围；标签 0–9，反馈参与数据集另行同意 |
| 数据集 M4 | `/datasets`、`/datasets/{id}`、`/datasets/{id}/versions`、`/datasets/{id}/samples` | ADMIN/OWNER 管理；公共 MNIST 只读；上传与标签校验 |
| 自愿样本 M4/M5 | `POST .../datasets/{id}/submissions` | 有效成员可向本空间开启接收的自采数据集提交本人样本与用途同意；M4 管接口/存储，M5 管双端入口；不开放列表/修改他人样本 |
| 模型 M4 | `GET .../models`、`GET/DELETE .../models/{id}`、`PUT .../default-model` | 列表为公共可用+空间私有；删除/默认切换限 ADMIN/OWNER，带版本条件 |
| 训练 M3 | `POST/GET .../train-tasks`、`GET .../train-tasks/{id}`、`GET .../train-tasks/{id}/metrics`、`POST .../train-tasks/{id}/cancel` | 创建/取消限 ADMIN/OWNER；成员只能看其自己有权访问的任务；指标也须查归属 |
| 文件 M4 | `GET .../files/{id}/download` | 校验资源、空间和角色；不暴露磁盘绝对路径，不直接公开目录 |
| 用量 M1 | `GET .../usage` | MEMBER 仅本人；ADMIN/OWNER 可请求空间汇总 |
| 运营 M1 | `/api/v2/platform/workspaces`、`/accounts`、`/quotas`、`/audit-events`、`/health-summary` | SUPER_ADMIN；状态/配额写操作审计，不提供私有文件旁路 |

### 3.1 识别请求与结果

请求由 multipart `image` 和幂等请求标识组成，不允许自行指定 userId、资源路径或全局 activeModel。空间默认模型由 Java 解析。

成功 `data` 的建议字段：`recognitionId`、`requestId`、`digit`、`confidence`、`modelId`、`modelVersion`、`source`、`processingMs`、`createdAt`。source 只能为允许值，不作为权限依据。返回的置信度不能用于统计真值准确率。

超时后的重复提交在同一账号/空间/操作下去重；幂等键相同但图片摘要不同返回 409。计数规则以 [需求规格说明书](https://github.com/SogoL-55152/Handwritten-Digit-Recognition/wiki/%E9%9C%80%E6%B1%82%E8%A7%84%E6%A0%BC%E8%AF%B4%E6%98%8E%E4%B9%A6) 为准。

### 3.2 训练与指标

创建字段：`datasetVersionId`、`modelName`、`epochs`、`batchSize`、`learningRate`、`seed`；架构使用平台固定 CNN 模板。拒绝额外可执行参数、任意路径和下载 URL。成功接纳返回 202 和持久化 taskId/status。

指标建议字段：`taskId`、`attempt`、`seq`、`epoch`、`totalEpochs`、`trainLoss`、`valLoss`、`valAccuracy`、`elapsedMs`、`recordedAt`。无值应为缺失/null，不以 0 构造成功曲线。准确率单位 0–1，前端转换百分比。

`GET metrics?afterSeq=...&attempt=...` 返回当前状态和增量点，首次请求可分页读取历史。P0 两秒轮询，终态停止；取消接口返回“取消请求已受理”而非立即完成。重试 attempt 的指标不得与旧 attempt 拼接成同一曲线。

### 3.3 内部 Java—Python 协议

内部命名空间建议 `/internal/v2`，与旧 `/api/v1` 区分。使用内部服务凭据和网络隔离，客户端不直连。接口包含指定版本推理、任务接纳/查询/取消、模型校验、指标/产物事件。

Java 传可信 workspaceId、taskId/attempt、资源版本和关联 requestId；Python 验证允许的资源范围，不接收客户端路径。内部回调须认证，Java 用已存在的 taskId/attempt 反查归属，忽略或拒绝篡改空间。重复事件幂等，旧 attempt 不能把新 attempt 标记成功。仅在模型产物验证和登记完成后发布 SUCCEEDED。

## 4. 数据模型差异（未实施）

保留 [数据库设计](https://github.com/SogoL-55152/Handwritten-Digit-Recognition/wiki/%E6%95%B0%E6%8D%AE%E5%BA%93%E8%AE%BE%E8%AE%A1) 作为 W1 现状字典。本表列出新增概念，具体列类型、索引名称、外键和升级 SQL 在实现前评审。

| 对象 | 建议变更 | 一致性要求 |
|---|---|---|
| 用户/会话 | 区分平台角色、账号状态、会话版本或撤销记录 | 旧 ADMIN 不能自动成为 SUPER_ADMIN；停用/改密及时生效 |
| workspace | 名称、状态、owner、默认模型引用、配置版本 | OWNER 唯一，创建个人空间和成员关系原子完成 |
| workspace_member | workspace_id、user_id、角色、状态 | 唯一有效成员关系；角色受固定枚举规则约束 |
| workspace_invitation | 空间、目标账号、角色、凭证摘要、有效期、消费状态 | 单次消费并校验当前邀请人权限，不明文保存邀请秘密 |
| dataset/version/sample | 公共/私有 scope、空间归属、来源/用途、版本、标签与文件引用 | 私有必须归属一个空间；被引用版本冻结；公共资源只读 |
| model/version | scope、workspace_id、产物、来源任务/attempt、评估指标 | 空间默认只引用本空间或公共可用模型；删除需检查引用 |
| train_task/attempt/metric | 空间、创建人、数据版本、参数、状态/心跳、seq 和产物 | task+attempt+seq 唯一指标，成功模型登记幂等 |
| recognition/feedback | 空间、创建人、来源、模型版本、结果/置信度、正确标签及用途同意 | 默认只保存元数据；本人访问；反馈不等同全量准确率 |
| quota/usage/dispatch | 空间/账号日用量、幂等键、待派发记录、占用状态 | 接纳与占用可恢复；按 UTC 日界；重复派发不会双执行 |
| audit/deletion | 操作者/目标/原因、删除任务与备份恢复清单 | 不保存密码/token/原图；删除可重试且恢复不复活数据 |

私有对象查询建立空间范围索引，例如 `(workspace_id,id)`、`(workspace_id,created_at)`；默认模型/数据引用必须验证同空间或显式公共可见性。单列外键只能保证“存在”，不能自动保证“属于同一租户”。

## 5. 迁移顺序和回退

1. **盘点/备份**：记录 schema 版本、已有用户和业务数据、文件目录、默认模型与引用关系；备份并验证可恢复。
2. **扩展 schema**：通过显式版本化迁移建立空间/成员/会话等结构，添加归属与版本列。`CREATE TABLE IF NOT EXISTS` 不能完成已有表升级。
3. **明确旧数据归属**：每个旧账号建立个人空间；只有来源明确属于该用户的数据才回填。无法判定归属的数据隔离待人工处理，不自动开放到公共空间。合法公共 MNIST/可信基线由受控流程标记公共。
4. **身份转换**：旧 USER 转为普通平台账号，各自成为个人空间 OWNER；旧 ADMIN 仍为普通平台账号，是否成为运营管理员须受控配置和人工授权。强制重新登录，禁用公共部署的默认口令。
5. **约束收紧**：完成回填及引用校验后再启用必填、唯一性及一致性约束；清除旧全局活跃模型语义，逐空间初始化默认模型。
6. **应用切换**：前后端同步采用 v2；确认每类列表/详情/下载/指标/后台任务都有授权。旧接口在公网停用或限制，不保留单租户旁路。
7. **验收与恢复**：两个空间、多角色、同名资源、替换 ID、并发切换/删除、旧 token、重复任务都验证；对比迁移前后条数与文件归属，演练恢复。

迁移在受控维护窗口实施。未发生 v2 写入时可用已验证备份恢复；一旦产生新租户数据，不直接启动旧版本应用读取新库。先停写、备份新增数据、评估向前修复或可验证的数据回退方案，不能把简单反向 DDL 当作安全回滚。

## 6. 分阶段落地与文档门禁

| 阶段 | 重点 | 主责 |
|---|---|---|
| W2 | v2 身份/空间最小模型、普通用户 PC 入口、双端识别、公共资源引用 | M2/M5/M3/M4，M1 集成 |
| W3 | 邀请/角色、私有资产、默认模型、历史及系统化隔离测试 | M2/M4/M5 |
| W4 | 任务/attempt/指标、worker 幂等、真实可视化、产物登记 | M3，M1/M4 协作 |
| W5 | 配额/审计、取消/清理、状态可靠性 | 各业务主责，M1 协调 |
| W6–W7 | 真实迁移、双端安全与公网验收、部署恢复文档 | 全员 |

每次实现 PR 更新对应 DTO/OpenAPI、迁移脚本、页面与负向测试。文档上写了空间字段不代表 SQL 自动安全；UI 守卫通过不代表 API 获得授权。现有 W1 测试继续保留，新用例是增量。
