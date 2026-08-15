---
name: Java 多 Agent 电商推荐系统
overview: 使用 Java 17、Spring Boot 和 Spring AI 构建面向面试与工程实践的多 Agent 电商推荐系统。
todos:
  - id: java-core
    content: "Java 核心骨架：Spring Boot、Supervisor、4 个 Agent 与模型接入"
    status: completed
  - id: orchestration
    content: "CompletableFuture 两阶段并行编排、结果聚合与降级"
    status: completed
  - id: ab-testing
    content: "稳定流量分桶与推荐策略实验"
    status: completed
  - id: java-tests
    content: "补齐 Java 单元测试、接口测试与异常路径测试"
    status: pending
  - id: production-hardening
    content: "落实超时、透明降级、合规审计与可观测性"
    status: pending
isProject: false
---

# Java 多 Agent 电商推荐系统计划

## 1. 目标

构建一套 Java 单语言实现的多 Agent 推荐服务，覆盖用户画像、商品召回与重排、库存决策、营销文案生成、实验分桶和结果聚合。项目既用于演示 Spring AI 的工程集成，也用于讨论并行编排、稳定性和推荐系统设计。

## 2. 当前技术方案

- Java 17
- Spring Boot 3.4
- Spring AI OpenAI Starter
- `CompletableFuture` 异步任务
- Maven 构建
- H2 默认数据源
- Redis、Milvus、MySQL 作为后续可接入的基础设施

## 3. 核心模块

| 模块 | 位置 | 职责 |
| --- | --- | --- |
| Agent 基类 | `java/src/main/java/com/ecommerce/agent/BaseAgent.java` | 重试、退避、异步执行、降级与错误率 |
| 用户画像 | `agent/UserProfileAgent.java` | 生成画像、偏好和用户分群 |
| 商品推荐 | `agent/ProductRecAgent.java` | 演示数据召回、LLM 重排和兜底排序 |
| 库存决策 | `agent/InventoryAgent.java` | 校验可售库存并返回可用商品 ID |
| 营销文案 | `agent/MarketingCopyAgent.java` | 模板选择、批量生成和敏感词替换 |
| Supervisor | `orchestrator/SupervisorOrchestrator.java` | 两阶段并行、库存过滤、文案调用与聚合 |
| A/B 服务 | `service/ABTestService.java` | 基于用户和实验 ID 的稳定哈希分桶 |
| HTTP API | `config/RecommendationController.java` | 推荐、实验信息和健康检查接口 |

## 4. 执行阶段

1. 第一阶段并行执行用户画像和商品召回。
2. 第二阶段并行执行商品重排和库存检查。
3. 聚合排序与库存结果，得到最终商品列表。
4. 为最终商品批量生成营销文案。
5. 返回实验分组、Agent 明细和总耗时。

## 5. 后续工作

### P0：正确性

- 校验 `userId`、`numItems` 和 `context`。
- 让 A/B 分组真正控制规则排序或 LLM 重排。
- 对价格和库存约束执行代码层过滤。
- 增加正常、降级和失败三种顶层状态。

### P1：稳定性与性能

- 为每个 Agent 落实可取消的真实超时，而不只保存超时配置值。
- 将公共线程池替换为受控执行器，并明确队列、隔离和关闭策略。
- 记录模型耗时、Token、重试和降级指标。
- 为模型输出增加结构化校验和模板兜底。

### P1：测试

- 增加 Controller 参数校验测试。
- 增加 Supervisor 编排顺序和降级测试。
- 增加稳定分桶边界测试。
- 增加文案合规与异常模型输出测试。

详细验收条件见 [优化 PRD](prd.md)。
