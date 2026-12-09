# AI 生图现状调查与架构讨论

> 调查日期：2026-12-09（代码基线：main，最近提交 `787994462c`）
> 性质：接手阶段的调查存档，不是定稿方案。负责范围尚未划定，下文的"建议"仅供讨论。
> 需求来源：`.kiro/生成文件/AI设计工作台/` 下的原型 HTML、AI 生图需求文档、AI 生图各场景提示词文档。

---

## 1. 需求概要

- 14 个图片场景（图片翻译、元素消除、智能消除、超清修复、无损扩图、商品换肤、背景替换、万能生图、组合生图、商品印花、商品效果图、商品宣传图、商品详情图、商品营销图、商品模特）加 1 个视频生成场景。
- 技术上都是同一件事：输入（0 到多张图 + 参数）→ 拼提示词 → 调模型 → 取图 → 转存 → 记录。差异只在"表单怎么变成提示词"。
- 提示词分两类：
  - 直传型（11 个场景）：输入框预填的提示词就是最终提示词，`【…】` 是商家要填的占位。
  - 拼装型（智能消除、背景替换、营销图、印花）：由表单值拼出提示词。提示词文档第 2 章的拼接句式是"建议写法"，需产品和算法确认。
- 原型里的"模型选择"（DeepSeek / GPT / 通义千问）只是效果展示，不一定是真正出图的模型（产品已确认）。
- 去刊登：选店铺 → 刊登编辑页 → 可选"AI 识图"生成标题、详情、属性、推荐类目。类目必须在平台真实类目树里匹配，匹配失败留空。

## 2. 已提交的实现（mufei、fengtiao 提交）

| 部分 | 位置 | 说明 |
|---|---|---|
| 前端面板 | `G.Web/Pages/AI/Common/ImagePanel.cshtml`、`G.Web/wwwroot/AI/Common/ai-image.js`（约 770 行） | 14 个场景共用一套骨架，差异集中在 `AI_IMAGE_SCENES` 配置；提示词预填、系统模版、拼装型场景的提示词拼接都在前端 |
| 生图后端 | `G/AI/Image/ImageGenerator.cs`（12-09 前在 `G.Web/Controllers/AIAgent/AiImageGenerator.cs`） | 同步调用百炼多模态生成接口，下载临时图后转存 OSS，超 1MB 做压缩 |
| 识图后端 | `G/AI/Image/ImageRecognizer.cs` | 多模态模型返回 JSON：标题、卖点、参数、属性 |
| 页面处理方法 | `G.Web/Pages/AI/Common/AiPageModelBase.cs` | `OnPostImageGenerate`、`OnPostImageSaveToSpace`、`OnGetImageDownload`、`OnPostShops` |
| 刊登接入 | `G.Web/Pages/Item/Listing/ItemCreator.cshtml(.cs)`、`item-creator.js` | 去刊登后的 AI 识图 |
| 模型目录 | `G/AI/Llm/LlmModels.cs` | 对话、生图、识图、标题共用 |

生图模型（`Family` 决定参数写法）：千问 3.0 Pro / 3.0、万相 2.7 Pro / 2.7、Z-Image Turbo。百炼地址和 Key 读 `Platform_ApiConfig`（平台号 `DashScope`）。

## 3. 现有实现的缺口

| 缺口 | 现状 | 风险 |
|---|---|---|
| 同步调用 | 一个 HTTP 请求内完成出图、下载、转存、压缩，HttpClient 超时 5 分钟 | 网关或浏览器超时、刷新页面会丢图但已产生费用；视频无法用此方式 |
| 无生图记录 | 代码注释"不保存生成记录" | 需求里的"生图记录"弹窗没有数据来源 |
| 无用量、无扣费 | 代码注释"不记用量（第一版）"；识图同样"不扣费" | 每次调用都是公司付费，没有额度和统计 |
| 无限流、无并发控制 | 无 | 单商家连点可能占满百炼额度 |
| 提示词在前端拼装 | 拼装型场景在 `ai-image.js` 拼接 | 改提示词要发前端版本；后端无法校验占位符是否未填 |
| 单一供应商 | 全部走百炼 | 当前可接受 |

已有且可保留：前端 14 场景骨架、OSS 转存与压缩、保存至图片空间（`FileService.UploadFile`）、保存至本地、去刊登选店铺、识图的类目匹配思路。

## 4. 现有设施调查

### 4.1 后台任务队列

- `ToDoList`（库 `G.Combine`）：字段含 `co_id`、`task_code`、`relative_id`、`type`、`status`（wait/doing）、`json_data`、`error_count`、`error_msg`、`next_retry_time`；完成后移入 `ToDoListHistory`。
- 处理基类：`ToDoProcessByDBBase`（按商家分组，每商家独立事务，带重试）、`ByQueueTaskBase<ToDoList>`（整店搬家使用，公司级 job）。
- 参考实现：整店搬家 `G/API/Item/Listing/ShopItemCopyTask.cs`（"处理过就 3 秒后重跑"，一个商家一个实例）、`SlipVerifyProcessService`、`PayNotifyRetryProcessService`。
- 开发者反馈（本次对话）：商品刊登发布也是"任务生成服务 + 多个处理客户端"的方式，在 G.Task 中。
- 结论：异步生图的"让后台去做"可复用该机制，不需要新建 RabbitMQ 消费者。

### 4.2 记录存放

| 候选 | 结论 |
|---|---|
| `ToDoListHistory` | 不适合：只含完成项，无业务字段，保留策略未确认 |
| `MsgSession` / `Msg`（AI 对话表） | 不适合：聊天模型，且代码要专门排除 AI 会话类型 |
| `File`（图片空间） | 不适合：只有用户点"保存至图片空间"才写入 |
| `ShopItem_ListingLog_$$1`（刊登日志） | 不适合：绑定 `si_id`、店铺、平台，字段是商品快照 |
| `CommonAction_$$1`（G.Combine，通用进程记录） | 可能适合，见下 |

`CommonAction_$$1` 字段：`ca_id`、`k`、`co_id`、`action_type`、`action_name`、`remark`（JSON 文本）、`creator`、`created`、`is_show`、`creator_name`。
- 整店搬家用它存任务状态：`k` 为任务键，`action_type` 在 doing / done / error 间流转，`remark` 存 JSON 详情（`CommonActionDA.AddUpdateActionStatus`）。
- CSCN 知识整理（`CscAiIngestService`）用它存记录，状态放在 `remark` JSON 里，用 `UpdateRemarkIfJsonValue` 做条件流转，保证只有一次请求能完成"analyzing → pending"并扣水滴。这个并发保护写法可直接借鉴。
- 待确认：
  1. 按用户分页查列表现有方法不支持（`LoadRecentActions` 需要指定 `k`，`LoadActions` 需要 key 集合），需要新增 DA 查询。
  2. `k` 是否有唯一约束、索引是否为 `(co_id, k)`：只是从代码注释推断，未在库中验证。
  3. `remark` 的长度上限未确认（导入记录有"长日志限制"，见 `ImportAndExportCommonAction.cs`）。
- 备选：新建一张小表专存生图记录。

### 4.3 算力与计费：公司已有两套口径

| 体系 | 位置 | 特点 |
|---|---|---|
| 收费模块（配额） | `G/FMS/Billing/`：`CompanyBillingCheckService`、`CompanyBillingFundService` | 额度存在 `Fund.ra`，按"计费因子 SKU"区分；`CheckAndDeduct` / `DeductRealTime` 立即扣减，独立事务；`bizId`（≤50 字符）保证同一键只扣一次；自动写消耗明细和每日汇总；**没有退还方法**（`AdjustQuota` 是管理员手动调整，备注为"管理员手动调整"）；类注释示例已包含 "Token / AI 消耗" 场景；需要在套餐产品管理里配置计费因子 |
| 水滴 | `G/CSCN/Bot/CscWaterDropService.cs` | 数据落 `GCSC.DailyStat`：总账、流水、日账单；`Charge(coId, AiUsage, source)` 按 AI 服务返回用量 ×2 扣减，允许扣成负数（欠费）；`source` 参数已用于区分"AI 工作台（配置助手）"等来源 |

生图接哪一套、算力点怎么定价，需由负责人决定（本次对话中已确认：此事未定）。

扣费时机两种做法：

| 做法 | 流程 | 优点 | 缺点 |
|---|---|---|---|
| A 成功后扣 | 提交时只检查余额，成功后用任务编号做 `bizId` 扣减 | 不需要退还 | 并发时可能略微超额 |
| B 先扣后退 | 提交即扣，失败退还 | 不超额 | 需要新增退还方法，需确认明细展示 |

开发者倾向 A，待负责人确认。

## 5. 全项目 AI 功能计费与用量现状

| 功能 | 模型来源 | 计费 | 用量记录 |
|---|---|---|---|
| AI 助手对话（dsh） | 百炼、OpenRouter，经 `G/AI/Dsh/DshLlmService.cs` 中转 | 无（AGENTS.md：暂不扣费） | 有：本轮 Token 在 Redis，写入回复 `Msg.data.ai_usage`，会话累计 `data.ai_dsh.total_tokens` |
| 会话标题生成 | 百炼 flash（`DshTitleGenerator`） | 无 | 返回 Token 数；是否并入本轮统计未确认 |
| AI 生图 | 百炼 | 无 | 无 |
| AI 识图 | 百炼多模态 | 无 | 无 |
| 独立站 AI 助手 `G/Shops/Service/ShopAIService.cs` | 百炼 | 未找到 | 未找到（仅关键词检索，未细读） |
| 客服机器人、配置助手、知识整理（CSCN） | 外部 AI 服务 | 水滴 | 有流水和日账单 |
| 在线翻译 | Google、腾讯、阿里 | 平台额度 | `TranslationUsageTracker` |
| AI Hub 属性映射 | AI Hub（`AiHubApiClient`，仅文本） | 无 | 无；`ListingShopItemService.AI.cs` 中调用处已注释，现状可能未启用 |
| 凭证机审（SlipVerify） | 未确认是否使用 AI 模型 | 未确认 | 未确认 |

要点：
- 百炼 Key 是公司共用的一把，对话、标题、生图、识图、独立站助手都用它；目前无法回答"某商家某月花了多少"。
- 生图按张、视频按条或秒，与对话按 Token 的计量单位不同，公共层不能只记 Token。

## 6. 架构建议（供讨论，未定稿）

### 6.1 生图链路：同步改异步

```
前端提交 → 后端校验、写记录(排队)、(按扣费方案处理算力) → 立即返回任务号
              ↓ G.Task 处理类（参照整店搬家 / 刊登发布）
         调百炼 → 转存 OSS → 更新记录(成功/失败，失败按方案退还或不扣)
前端每 2~3 秒轮询任务状态 → 取结果
```

- 队列：复用 `ToDoList` 和现有处理基类。
- 记录：`CommonAction_$$1`（需新增按用户分页查询）或新建小表，二选一。
- 提示词后端化：拼装型场景由后端按模板拼，模板放配置（UConfig 或表）；前端只传表单值；后端校验 `【…】` 占位符未残留。
- 输入图要记录顺序和角色（组合生图的图 1 / 图 2、印花的目标图 / 印花图）。
- 限流：按商家限制同时进行的任务数。
- 识图仍可保持同步（几秒返回），但需接用量记录和计费。

### 6.2 公共层：用量记录与扣费分开

```
任何 AI 调用点 → 产出一条"用量"（商家、用户、功能来源、模型、数量[Token/张/秒]、业务ID）
              → 第一层：统一记录用量（不依赖计费口径，可先做）
              → 第二层：按配置决定扣不扣、扣哪套（水滴 / 收费模块 / 暂不扣）
```

CSCN 已有 `AiUsage`（credits、total_tokens）可参考，需扩展"张数、秒数"。

### 6.3 分期建议

| 阶段 | 内容 | 结果 |
|---|---|---|
| 一 | 生图记录落库，现有同步接口套上记账 | 有记录、生图记录弹窗有数据来源 |
| 二 | 接入算力扣费（口径待定） | 可收费 |
| 三 | 改成异步（G.Task 处理类 + 前端轮询） | 不丢图、可限流 |
| 四 | 提示词后端化；视频生成 | 完整版 |

## 7. 风险与待确认

1. **协作冲突**：12-09 wulong 把 AI 代码整体搬到 `G/AI/`，fengtiao 也在改 agent 相关代码。动手前需确认用量、计费这一层是否已有人在设计。
2. **计费口径**：生图（及其他百炼直连功能）接水滴还是收费模块，算力点定价，扣费时机 A / B。负责人未定。
3. **AI Hub 能力**：是否支持图片生成、图片输入、异步任务，未向维护方确认。
4. **百炼额度**：并发数、日额度、IP 白名单（代码日志已提示 403 多为白名单问题）。
5. **提示词**：拼装型句式需产品和算法确认；发给模型的最终提示词是否统一语言（多语言文案要求只针对展示给商家的部分）需确认。
6. **未验证项**：`CommonAction_$$1` 的 `k` 唯一性与索引、`remark` 长度；`ToDoListHistory` 保留策略；独立站助手、凭证机审的计费情况；G.Task 中处理类的注册位置。
7. **范围**：开发者刚接手，负责范围尚未划定。

## 8. 相关文件索引

- 前端：`G.Web/Pages/AI/Common/ImagePanel.cshtml`、`G.Web/wwwroot/AI/Common/ai-image.js`、`G.Web/wwwroot/AI/Workbench/workbench.js`
- 后端：`G/AI/Image/ImageGenerator.cs`、`G/AI/Image/ImageRecognizer.cs`、`G/AI/Llm/LlmModels.cs`、`G/AI/Dsh/DshLlmService.cs`
- 页面处理：`G.Web/Pages/AI/Common/AiPageModelBase.cs`
- 刊登接入：`G.Web/Pages/Item/Listing/ItemCreator.cshtml.cs`、`G.Web/wwwroot/Item/Listing/item-creator.js`
- 任务队列：`G/API/OrderProcess/DB/ToDoList.cs`、`G/API/Base/ToDoProcessByDBBase.cs`、`G/API/Item/Listing/ShopItemCopyTask.cs`
- 进程记录：`G/Common/Action/CommonAction.cs`、`CommonActionDA.cs`、`G/CSCN/Bot/CscAiIngestService.cs`
- 计费：`G/FMS/Billing/CompanyBillingCheckService.cs`、`CompanyBillingFundService.cs`、`G/CSCN/Bot/CscWaterDropService.cs`
- 已提交记录：`ba7f4c64a6`（mufei，AI 生图）、`ca1a7f2cd7`（fengtiao，测试 ai 生图）
