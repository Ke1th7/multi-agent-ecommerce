# Java 系统架构设计

## 1. 系统总览

系统采用 Spring Boot 单体服务和 Supervisor 编排模式。四个领域 Agent 继承 `BaseAgent`，通过 `CompletableFuture` 执行；Controller 暴露推荐、实验信息和健康检查接口。

```text
POST /api/v1/recommend
          |
          v
SupervisorOrchestrator ----> ABTestService
          |
          |-- Phase 1 ----------------------------------|
          |   UserProfileAgent || ProductRecAgent(召回) |
          |----------------------------------------------|
          |
          |-- Phase 2 ----------------------------------|
          |   ProductRecAgent(重排) || InventoryAgent   |
          |----------------------------------------------|
          |
          |-- 库存过滤 -> MarketingCopyAgent
          v
RecommendationResponse
```

## 2. 模块职责

| 模块 | 输入 | 输出 | 当前实现 |
| --- | --- | --- | --- |
| `UserProfileAgent` | `userId` | `UserProfile` | 调用 LLM 生成画像，异常时返回失败结果 |
| `ProductRecAgent` | 画像、数量 | 商品列表 | 内置商品召回，调用 LLM 重排，解析失败时保留默认顺序 |
| `InventoryAgent` | 商品列表 | 可售商品 ID | 基于演示库存数据检查可售状态 |
| `MarketingCopyAgent` | 画像、最终商品 | 文案列表 | 选择分群模板、调用 LLM、替换禁用词 |
| `ABTestService` | 用户 ID、实验 ID | 分组、桶号 | MD5 稳定哈希，50/50 分为 `control` 与 `treatment_llm` |
| `SupervisorOrchestrator` | `RecommendationRequest` | `RecommendationResponse` | 管理依赖、并行任务、过滤和聚合 |

## 3. 数据流与依赖

第一阶段中，画像生成和初始召回互不依赖，因此并行执行。第二阶段在第一阶段完成后开始：重排依赖画像，库存检查依赖召回商品，两者可并行。营销文案依赖最终商品列表，因此在库存过滤后串行执行。

当前版本使用内置演示商品和库存数据，H2 是默认数据源。Compose 中的 Redis、Milvus 和 MySQL 是可选基础设施，尚未成为当前请求链路的强依赖。

## 4. 稳定性边界

`BaseAgent` 当前实现：

- 使用 `CompletableFuture.supplyAsync` 提交任务。
- 最多按 Agent 配置进行重试，并以 500ms 起步指数退避。
- 全部尝试失败后返回 `success=false` 的 `AgentResult`。
- 记录调用次数和错误次数，可计算错误率。

`timeoutSeconds` 目前只保存配置，没有实际中断超时任务；熔断、线程池隔离、指标持久化和顶层失败状态也尚未实现。这些能力属于后续生产化工作，不应描述为当前已具备。

## 5. A/B 测试

`ABTestService` 使用 `userId:experimentId` 的 MD5 前四字节计算 0-99 桶号。0-49 分到 `control`，50-99 分到 `treatment_llm`，因此同一用户在同一实验中稳定分组。

当前分组只写入响应，尚未控制实际排序路径。目标行为是：控制组执行规则排序，实验组调用 LLM 重排，并分别记录曝光、点击和转化。

## 6. 扩展原则

新增 Agent 时应继承 `BaseAgent`、定义清晰的输入输出，并在 Supervisor 中显式声明依赖。新增外部数据源时通过 Spring Service 或 Repository 封装，不把客户端调用散落在 Agent 内。涉及编排、超时或降级语义的设计变更需先与 Keith 确认。
