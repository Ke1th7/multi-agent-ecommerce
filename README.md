# Multi-Agent E-Commerce Recommendation System

基于 Java 17、Spring Boot 和 Spring AI 的多 Agent 电商推荐与营销系统。

## 系统流程

```text
请求 -> SupervisorOrchestrator
          |-- Phase 1: 用户画像 Agent || 商品召回 Agent
          |-- Phase 2: LLM 重排 Agent || 库存决策 Agent
          |-- Phase 3: 库存过滤 -> 营销文案 Agent
          `-- 聚合推荐结果、实验分组和各 Agent 执行状态
```

系统包含用户画像、商品推荐、营销文案和库存决策四个领域 Agent。`BaseAgent` 统一提供异步执行、重试、退避、降级结果和错误率统计，`SupervisorOrchestrator` 使用 `CompletableFuture` 组织两阶段并行任务。

## 技术栈

- Java 17
- Spring Boot 3.4
- Spring AI OpenAI Starter
- Maven
- H2（默认数据源）
- Redis、MySQL、Milvus（可选基础设施）

当前商品、画像和库存数据主要为演示数据；LLM 用于用户画像、商品重排和营销文案生成。

## 快速开始

前置条件：JDK 17、Maven 3.9+，以及可访问 OpenAI Compatible Chat API 的模型凭据。

```powershell
$env:ECOM_LLM_API_KEY = "your_api_key"
$env:ECOM_LLM_BASE_URL = "https://api.minimax.chat/v1"
$env:ECOM_LLM_MODEL = "MiniMax-M1"

Set-Location java
mvn clean test
mvn spring-boot:run
```

服务默认监听 `8080` 端口。

```powershell
Invoke-RestMethod -Method Post `
  -Uri http://localhost:8080/api/v1/recommend `
  -ContentType "application/json" `
  -Body '{"userId":"user_001","scene":"homepage","numItems":5,"context":{}}'
```

可选基础设施通过根目录 Compose 文件启动：

```powershell
docker compose up -d
```

Compose 只启动 Redis、Milvus 和 MySQL，不负责构建或启动 Java 服务。

## API

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `POST` | `/api/v1/recommend` | 获取个性化推荐 |
| `GET` | `/api/v1/experiments` | 查看推荐策略实验 |
| `GET` | `/api/v1/health` | 健康检查 |

请求示例：

```json
{
  "userId": "user_001",
  "scene": "homepage",
  "numItems": 5,
  "context": {
    "recentViews": ["手机", "耳机"]
  }
}
```

响应包含 `requestId`、`userId`、`products`、`marketingCopies`、`experimentGroup`、`agentResults` 和 `totalLatencyMs`。

## 项目结构

```text
multi-agent-ecommerce-system/
|-- java/
|   |-- pom.xml
|   `-- src/main/
|       |-- java/com/ecommerce/
|       |   |-- agent/          # 四个领域 Agent 与 BaseAgent
|       |   |-- config/         # LLM 配置和 REST Controller
|       |   |-- model/          # 请求、响应和领域模型
|       |   |-- orchestrator/   # Supervisor 编排
|       |   `-- service/        # A/B 分桶服务
|       `-- resources/
|           `-- application.yml
|-- docs/                       # 架构、代码和面试资料
|-- docker-compose.yml          # 可选基础设施
`-- README.md
```

## 文档

- [架构设计](docs/architecture.md)
- [代码讲解](docs/code-walkthrough.md)
- [面试指南](docs/interview-guide.md)
- [简历模板](docs/resume-template.md)
- [项目计划](plan.md)
- [优化 PRD](prd.md)

## License

MIT License
