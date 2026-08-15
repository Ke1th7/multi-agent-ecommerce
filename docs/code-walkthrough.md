# Java 代码讲解

## 1. 应用入口与配置

`java/src/main/java/com/ecommerce/MultiAgentApplication.java` 是 Spring Boot 入口。`java/src/main/resources/application.yml` 从以下环境变量读取模型配置：

- `ECOM_LLM_API_KEY`
- `ECOM_LLM_BASE_URL`
- `ECOM_LLM_MODEL`

Spring AI Starter 自动配置 `ChatClient.Builder`，领域 Agent 通过构造器注入并创建客户端。项目不重复声明同类型 Bean，避免配置 Bean 自引用。

## 2. `BaseAgent`：统一执行语义

四个领域 Agent 都继承 `BaseAgent`，只实现自己的 `execute` 方法。公共逻辑集中在 `runAsync`：

```java
public CompletableFuture<AgentResult> runAsync(Map<String, Object> params) {
    return CompletableFuture.supplyAsync(() -> {
        while (attempt < maxRetries) {
            try {
                return execute(params);
            } catch (Exception e) {
                // 记录失败并指数退避
            }
        }
        return fallback(latency, lastError);
    });
}
```

这保证调用方始终拿到 `AgentResult`，但也要注意两个当前限制：使用的是公共线程池，`timeoutSeconds` 尚未绑定实际超时控制。

## 3. 四个领域 Agent

### `UserProfileAgent`

根据用户 ID 调用模型生成画像，包括分群、偏好类目和价格范围。Supervisor 在后续重排与文案阶段复用画像。

### `ProductRecAgent`

同一个 Agent 承担召回和重排：没有画像时从内置商品集合召回；有画像时先按偏好类目调整候选顺序，再让 LLM 返回商品 ID 数组。模型调用或 JSON 解析失败时使用默认顺序。

### `InventoryAgent`

检查候选商品库存，返回 `available_products`。Supervisor 用这个 ID 集合过滤重排结果；过滤后为空时，当前实现会退回未过滤的排序结果，这是需要按 PRD 改进的风险点。

### `MarketingCopyAgent`

按照用户分群选择五套模板之一，为最终商品批量生成文案。模型结果解析为 JSON 数组后，逐条替换禁用词；解析失败时当前返回空列表。

## 4. `SupervisorOrchestrator`：依赖编排

核心方法 `recommend` 分三个阶段：

```java
CompletableFuture<AgentResult> profileFuture = userProfileAgent.runAsync(profileParams);
CompletableFuture<AgentResult> recFuture = productRecAgent.runAsync(recallParams);

AgentResult profileResult = profileFuture.join();
AgentResult recResult = recFuture.join();

CompletableFuture<AgentResult> rerankFuture = productRecAgent.runAsync(rerankParams);
CompletableFuture<AgentResult> inventoryFuture = inventoryAgent.runAsync(inventoryParams);

AgentResult rerankResult = rerankFuture.join();
AgentResult inventoryResult = inventoryFuture.join();
```

两个 Future 在调用 `join` 前已经提交，所以每个阶段内部并行；第二阶段需要第一阶段结果，因此阶段之间串行。营销文案依赖最终商品列表，位于第三阶段。

## 5. `ABTestService`：稳定分桶

服务对 `userId:experimentId` 计算 MD5，并将前四字节映射到 100 个桶。前 50 桶为控制组，后 50 桶为 LLM 实验组。分桶具有确定性，但当前 Supervisor 尚未按分组切换排序策略。

## 6. `RecommendationController`：HTTP 边界

Controller 基路径为 `/api/v1`：

- `POST /api/v1/recommend`
- `GET /api/v1/experiments`
- `GET /api/v1/health`

当前请求体尚未使用 Bean Validation，异常与降级也没有统一映射为明确的 HTTP 或顶层业务状态。

## 7. 阅读顺序

1. 从 `RecommendationController` 看入口和接口契约。
2. 阅读 `SupervisorOrchestrator` 理解执行阶段和数据依赖。
3. 阅读 `BaseAgent` 理解重试与降级语义。
4. 依次查看四个领域 Agent 的业务逻辑。
5. 最后查看模型类、配置和 `ABTestService`。
