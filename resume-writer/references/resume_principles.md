# 简历项目经历编写原则

## 四段式结构

| 段落 | 内容 | 篇幅 |
|------|------|------|
| **背景** | 业务场景 + 痛点 | 1-2 句 |
| **目标** | 技术目标 + 核心能力 | 1 句 |
| **过程** | 动词开头的技术 bullets | 3-5 条 |
| **结果** | 量化指标汇总 | 2-4 条 |

## 编写原则

### 1. 动词开头
每个 bullet 以强动词开头：设计、实现、优化、重构、搭建、引入、替换、落地

### 2. 技术 + 量化
- BAD: "优化了系统性能"
- GOOD: "通过 SFT+GRPO 微调 8B 模型替代 72B，推理耗时从 42min 降至 7min（6x 加速），GPU 成本降低 50%"

### 3. 问题导向
先说解决什么问题，再说怎么解决：
- BAD: "使用了 Redis 缓存"
- GOOD: "针对画像查询延迟高的问题，引入 RedisJSON 支持 JSONPath 部分更新，P50 读取延迟 < 2ms"

### 4. 体现设计思维
展示架构选择的理由，而非仅列举技术栈：
- BAD: "使用 TypeScript + Fastify"
- GOOD: "选用 TypeScript strict 模式 + Fastify (Schema-based validation) 保障画像数据模型的类型安全"

### 5. 不夸大不缩小
- 使用"设计并实现"（独立完成）/ "参与设计并负责实现"（团队协作）
- 量化数据必须有出处，不编造数字
- 标记为"未来展望"的功能不写入过程和结果

## 技术标签分类

| 类别 | 示例标签 |
|------|---------|
| 语言/运行时 | TypeScript, Node.js, Python |
| 框架 | Fastify, Express, Flask |
| AI/ML | SFT, GRPO, RAG, LangGraph, vLLM |
| 存储 | Redis, PostgreSQL, Elasticsearch |
| 架构 | DDD, EventBus, Clean Architecture |
| 工程 | Vitest, OpenTelemetry, cockatiel |

## 避坑

- 避免简历中出现"学习了 XX"、"了解了 XX"
- 避免罗列不相关的技术栈（前端项目不写 Kubernetes）
- 避免过度缩写（第一次出现写全称 + 缩写）
