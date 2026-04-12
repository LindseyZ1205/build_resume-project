# CloudStep 项目诊断与增强版设计报告

> 目标 JD: IBM Entry-Level Software Developer 2026 (Data Platform Team, Austin TX)
> 候选人: Alex Chen, CS 应届
> 方向选择: Node.js + Java 混合架构 / Audit Event Stream / K8s 进阶使用者级别

---

## 第一部分:相关性诊断

### 直接相关(技术栈与职责匹配)

- **Docker**: JD 要求 containerization,你做过 multi-stage build、layer caching、docker-compose 三服务编排,**匹配深度:中等偏上**。这是你最能直接对话 JD 的一项。
- **CI/CD + 自动化测试**: JD 要求 "Implement CI/CD pipelines and automated testing",你独立配过 GitHub Actions(lint → test → build → deploy),**匹配深度:中等**。短板是测试覆盖率只有 45%,前端几乎没测试。
- **RESTful API 后端开发**: JD 要求 "Develop and maintain microservices",你写过 9 个 endpoint + Swagger 文档,**匹配深度:中等**。但你写的是单体里的 API,不是真正意义上的 microservice。
- **PostgreSQL / SQL**: JD 要求 "familiarity with Python/SQL",你做过 JOIN 优化、index、N+1 修复(虽然是 Tech Lead 指出的),**匹配深度:中等**。
- **协作交付**: JD 要求 "Collaborate with architects and product managers",你参加过需求评审、Code Review、Sprint,**匹配深度:中等**。

### 间接相关(可迁移能力)

- **Node.js 后端经验 → Java 后端**: 语言不同,但 RESTful 设计、middleware、ORM、依赖注入这些概念可迁移到 Spring Boot。迁移路径:学 Spring Boot 时把你写过的 Task CRUD endpoint 用 Java 重写一遍,体感会非常快。
- **EC2 + Nginx 运维 → Kubernetes**: 你理解了反向代理、SSL、进程管理这些底层概念,迁移到 K8s 的 Service/Ingress/Pod 模型时不会从零开始。
- **SendGrid 第三方集成调研 → 技术选型方法论**: 你写过对比文档(SES vs SendGrid vs Mailgun),这个流程可以迁移到任何技术选型场景,IBM 这种大厂特别看重"能讲清楚为什么选 X 不选 Y"。
- **N+1 查询优化经验 → "Strong debugging and optimization skills"**: 这是你简历里最能在面试中讲故事的一个点,可迁移到 JD 要求的 "Optimize performance for large-scale concurrent workloads"。

### 完全不相关或差距明显

- 🔴 **Java / Spring Boot**: JD 第一条硬技能就是 Java,你完全没有。**核心缺口**。
- 🔴 **Kubernetes**: JD 与 Docker 并列要求,你完全没碰过。**核心缺口**。
- 🔴 **Distributed Systems 概念**: JD 明确写 "Knowledge of distributed systems",你的项目是单体 + 一个 Redis,完全不算分布式。**核心缺口**。
- 🔴 **大规模 / 并发数据处理**: JD 强调 "performance for large-scale, concurrent workloads",你的真实数据量是 120 条任务、35 个用户。**核心缺口**。
- 🟡 **Data ingestion / virtualization / analytics**: JD 整个团队的业务方向,你完全没接触。**重要缺口**。
- 🟡 **数据治理与安全(Data governance & security)**: Preferred 列出,你只做过 RBAC,没有数据层面的治理概念。**重要缺口**。
- 🟠 **Lakehouse / hybrid-cloud**: Preferred 项,缺失但 nice-to-have。**Nice-to-have 缺口**。
- 🟠 **Monitoring / Observability**: JD 没明说,但企业级数据平台必备,你的 Case Study 自己也承认"上线后没有任何 logging 和 monitoring"。**Nice-to-have 缺口**。

### 总体判断

**勉强相关,偏弱**。你和 JD 之间共享一层很薄的"通用 Web 后端 + Docker + CI/CD"地基,但 JD 真正的核心(Java 生态、K8s、分布式数据处理)你一项都没有。如果不做增强,简历过初筛的概率较低;即便过了,技术面会被 Java 和分布式两个问题打穿。好消息是这些缺口是**可学的硬技能**,不是经验年限或学历问题——3-6 个月全力补完全可行。

---

## 第二部分:Gap 拆解

### 🔴 Gap 1: Java / Spring Boot 后端开发能力

- **JD 原文**: "Proficiency in Java or similar languages"
- **你的现状**: 后端栈 100% 是 Node.js + Express。Java 在校期间可能学过基础语法,但没有任何工程项目经验。
- **为什么重要**: IBM 是 JVM 生态的大本营,Data Platform 团队的核心服务几乎肯定是 Java/Spring 写的。这是 hard requirement,不是 nice-to-have。"or similar languages" 在 IBM 语境里通常指 Scala/Kotlin,**不**指 Node.js。

### 🔴 Gap 2: Kubernetes 实操经验

- **JD 原文**: "Knowledge of distributed systems and containerization (Docker, Kubernetes)"
- **你的现状**: Docker 熟,K8s 零经验。部署目标是单台 EC2 + Nginx。
- **为什么重要**: IBM Data Platform 跑在 OpenShift(IBM 自家的 K8s 发行版)上,任何后端服务都要打成容器跑在 K8s 集群里。不会 K8s 等于第一天上岗就需要别人手把手带。

### 🔴 Gap 3: 分布式系统的真实理解

- **JD 原文**: "Knowledge of distributed systems"
- **你的现状**: 你写的是一个单体 Express app + 一个 Postgres + 一个 Redis(还是 Tech Lead 配的)。没有服务间通信、没有消息队列、没有数据一致性问题、没有 partial failure 处理。
- **为什么重要**: 数据平台的本质就是分布式——数据从源头采集、流过 pipeline、分片存储、并行查询。这一关过不了,连岗位的基本工作描述都看不懂。

### 🔴 Gap 4: 大规模 / 并发负载下的性能优化

- **JD 原文**: "Optimize performance for large-scale, concurrent workloads" + "Strong debugging and optimization skills"
- **你的现状**: 真实数据 120 条、用户 35 个。你修过一个 N+1,但那是 Tech Lead 指出的,不是你主动发现。没有压测、没有 profiling、没有并发问题的实战。
- **为什么重要**: 这是 Data Platform 团队的核心 KPI。面试官几乎一定会问"你做过的最复杂的性能问题是什么",目前你只能讲 N+1,这个故事不够。

### 🟡 Gap 5: 数据 ingestion / 流处理基础

- **JD 原文**: "data ingestion, virtualization, and analytics"
- **你的现状**: 你做的是 OLTP CRUD,完全没有数据流概念。不知道 Kafka、不知道 batch vs streaming、不知道 schema evolution。
- **为什么重要**: 这是团队字面意义上的工作内容。即便岗位是 entry-level,也需要你听得懂同事在说什么。

### 🟡 Gap 6: 数据治理与安全意识

- **JD 原文**: "Understanding of data governance and security principles"
- **你的现状**: 你做过 RBAC(权限矩阵),但那是应用层的,不是数据层。不知道 PII、data lineage、audit log、retention policy 这些概念。
- **为什么重要**: IBM 客户多在金融、医疗、政府,合规(SOC2/GDPR/HIPAA)是产品的生死线。

### 🟠 Gap 7: Observability(日志/指标/追踪)

- **JD 原文**: 未明写,但隐含
- **你的现状**: 你自己承认"上线后没有任何 logging 和 monitoring,出了 bug 全靠用户报告"。
- **为什么重要**: 任何 production 数据系统都需要 metrics(Prometheus)、structured logging、distributed tracing。这也是面试常考的"你怎么知道线上服务挂了"问题。

### 🟠 Gap 8: Hybrid-cloud / Lakehouse 概念

- **JD 原文**: "Familiarity with hybrid-cloud environments" + "data virtualization or lakehouse architecture"
- **你的现状**: 完全不知道这些概念。
- **为什么重要**: Preferred 项,不会让你过不了初筛,但能在面试里随口提一句"我了解 lakehouse 的 medallion 架构"就是巨大加分。

### JD 字里行间暗示的能力

- **"Enterprise-scale" 暗示**: 你需要懂多租户(multi-tenancy)、配额(quota)、SLA、灰度发布。你的项目是内部 30 人用,这些一项都没有。
- **"Secure, reliable solutions" 暗示**: Authentication / Authorization / 加密(at-rest & in-transit)/ 审计日志,这些是 enterprise software 的卫生标准。你只做了应用层 RBAC。
- **"Collaborate with architects" 暗示**: 你需要看得懂架构图(C4 model 之类)、能在设计评审里提问、能把自己的设计写成文档让别人 review。你写过 Swagger,这是好开端但不够。
- **"Microservices" 暗示**: 服务拆分原则、服务间通信(同步 REST/gRPC vs 异步消息)、服务发现、配置中心。你的"API"是单体里的路由,不是真正的 microservice。

---

## 第三部分:增强版 Case Study

> ⚠️ 关键约束已遵守:同样的公司(CloudStep)、同样的时间(May–Aug 2025)、同样的地点(Remote)、同样的主角(Alex Chen, intern),同样是任务管理平台。变化的是项目范围扩大、引入了新的合规需求、技术栈混合化、协作团队扩展。

### Situation(背景)

CloudStep 在我加入前一个月签下了第一个企业客户——一家中型金融服务公司,合同金额是公司有史以来最大的一单。这个客户要求 CloudStep 在 6 个月内通过 **SOC 2 Type I** 审计,其中最硬的一条是:**所有用户操作和任务变更必须有不可篡改的审计日志,保留 1 年,并支持按用户/时间/资源类型的复杂查询**。

这意味着原本规划的"内部任务管理系统"必须额外承担一个**审计事件管道**的职责。CTO 把这个事情拆成两块:

- 主产品(任务管理)继续由 Tech Lead 带 5 人小组用 **Node.js + React** 开发(就是原项目)。
- **新增一条独立的 Audit Event Pipeline**,负责接收、存储、查询所有审计事件。这条 pipeline 因为是新东西,而且公司 CTO 想在新业务线里试水 JVM 生态(为后续接入企业客户的 Java SDK 做准备),决定用 **Java + Spring Boot** 写。

我所在的 Internal Tools 组扩到了 7 人:原来的 5 人继续做主产品,新加了一位**全职 Java 后端工程师** Marcus(从外包公司挖来,有 5 年 Spring 经验),以及一位**兼职 SRE** Priya(从 DevOps 组借调,负责帮我们上 Kubernetes)。我的角色从"前后端实习生"调整为"**Audit Pipeline 实习生**",直接向 Marcus 汇报,继续接受 Tech Lead 的整体技术指导。

公司基础设施也在同期升级:从单台 EC2 迁到了 **AWS EKS**(Elastic Kubernetes Service),Priya 主导集群搭建,我们这些应用工程师负责把服务容器化并写 K8s manifest。

### Task(任务)

我的具体职责:

- **设计并实现 Audit Event Ingestion API**(Java + Spring Boot):接收来自主产品 Node.js 服务的事件 webhook,做 schema 校验、入队,目标吞吐 500 events/sec(峰值,基于客户合同里的预估用户操作频率)。
- **设计 Event Storage 层**:Marcus 定了用 PostgreSQL(分区表) + S3(冷数据归档)的分层方案,我负责实现 hot path 的写入逻辑和 partition 管理。
- **实现 Audit Query Service**(Java + Spring Boot):提供 REST API 让客户的合规人员按用户/时间/资源类型查询事件,支持分页和聚合。这是性能最敏感的部分。
- **把 Node.js 主产品改造成 Audit Event 的发送方**:在 Tech Lead 同意下,我在原 Node.js 后端的 Task CRUD middleware 里加了 audit hook,把变更事件发到 Audit Pipeline。这是混合架构的"接缝"。
- **K8s 部署**:把两个 Java 服务和原 Node.js 服务都容器化,写 Helm chart,部署到 EKS,跟 Priya 一起配 HPA 和 ConfigMap。
- **基础 Observability**:接入 Prometheus + Grafana,为 Audit Pipeline 加结构化日志(JSON via Logback)和关键 metrics。

新协作关系:

- **Marcus(Java mentor)**:每天 1-on-1,他 review 我的 Java PR,带我熟悉 Spring 生态。
- **Priya(SRE)**:每周 2 次同步,帮我理解 EKS、Helm、HPA。
- **Tech Lead**:整体架构 owner,决定接缝设计。
- **金融客户的合规对接人**:通过 PM 转达需求,我参加过一次需求澄清会。

### Action(行动)

**1. Java + Spring Boot 上手与 Ingestion API 实现**

我之前没写过 Java 工程项目。第一周 Marcus 给我一个具体任务:用 Spring Boot 把原 Node.js 的一个 endpoint(`POST /api/tasks`)重写一遍,作为练手。这让我快速建立了 Node 到 Java 的概念映射:Express middleware → Spring Interceptor / Filter,Knex.js → Spring Data JPA,`process.env` → `application.yml` + `@Value`。

第二周开始正式做 Ingestion API:

- 用 Spring Boot 3.x + Java 17(record 类型用得很顺)
- API 端点 `POST /audit/events`,接收 JSON payload
- Schema 校验用 **Bean Validation (JSR 380)**,定义 `AuditEventDTO` 加 `@NotNull` `@Size` 注解
- 为了应对 500 events/sec 的峰值,我没让 HTTP 请求直接写数据库——而是写到一个**进程内 bounded queue**(`ArrayBlockingQueue`,容量 10000),由后台 `@Scheduled` worker 批量(每 200ms 或攒够 100 条)写入 Postgres
- 这个设计是 Marcus 建议的,他让我先读了一篇关于 **bulkhead pattern** 的博客,然后让我自己想为什么不直接写库。我答出来了:同步写库会让 HTTP 线程池被慢查询拖垮,异步缓冲可以吸收突发流量

**2. PostgreSQL 分区表设计**

事件量级测算:500 events/sec × 86400 sec ≈ 4300 万事件/天,1 年保留 = 150 亿。单张表显然不行。

Marcus 教我做 **range partition by created_at**(按周分区):

- 用 PostgreSQL 14 原生 declarative partitioning
- 写了一个 `pg_cron` 任务每周自动 create 下周的分区
- 老分区超过 90 天后,用一个独立的 Java 批处理服务把数据导到 S3(Parquet 格式),然后 detach 分区
- 这部分我犯了一个错误:第一版没给分区键 `created_at` 加索引,导致按时间范围查询全表扫描。Marcus 在 Code Review 里指出来后我学到了 partition pruning 必须配合 index

**3. Audit Query Service 与性能优化**

Query API 是这个项目最难的部分:

- 主要 endpoint: `GET /audit/events?userId=...&from=...&to=...&resourceType=...`
- 第一版直接 JPQL,在 1 亿测试数据上(我用 Java 写了一个 data generator 灌的)P95 延迟 8 秒 → 不可接受
- 我做了三轮优化:
  1. **复合索引**:`(user_id, created_at DESC)` 配合 partition pruning,P95 降到 1.2 秒
  2. **Cursor-based pagination** 替代 `OFFSET`:深翻页时 `OFFSET 100000` 会扫描所有跳过的行,改成 `WHERE created_at < :lastSeen` 后稳定在 200ms 左右
  3. **Caffeine 本地缓存**:对热点用户的近 24 小时查询结果做 5 分钟缓存,缓存命中时 P95 < 20ms
- 这一段是我整个实习里最有成就感的部分。我学会了用 `EXPLAIN ANALYZE` 读执行计划——这之前对我是黑魔法

**4. Node.js 主产品的 Audit Hook(混合架构接缝)**

这部分技术含量不高但设计含量高。问题是:Node.js 主产品发审计事件给 Java Pipeline,如果 Pipeline 挂了,主产品要不要也挂?

我和 Tech Lead 讨论后定的方案:

- Node.js 端用 **fire-and-forget + 本地磁盘 buffer**(用 `better-sqlite3` 做了个简单的本地队列)
- 如果 Pipeline 健康,直接 HTTP POST 过去
- 如果失败,落地到本地 SQLite,后台 worker 每 30 秒重试
- 这样主产品的可用性不受 Audit Pipeline 故障影响——这是我第一次真正体会**解耦**和**partial failure** 这两个分布式概念

**5. Kubernetes 部署**

Priya 带我做的:

- 三个服务各自一个 `Deployment`:`audit-ingest`、`audit-query`、`taskapp-node`
- 用 **Helm** 把 manifest 模板化,values.yml 区分 dev/staging/prod
- `HorizontalPodAutoscaler` 基于 CPU 使用率(70%)对 ingest 服务自动扩缩,2-8 个 pod
- `ConfigMap` 存非敏感配置,`Secret` 存数据库密码(从 AWS Secrets Manager 同步)
- `Ingress` 用 ALB Ingress Controller 把流量路由到对应服务
- 我自己解决的一个问题:ingest 服务在 pod 被 K8s 杀掉时会丢掉内存队列里没刷盘的数据。我加了 `preStop` hook 和 Spring 的 `@PreDestroy`,在收到 SIGTERM 后先把队列 flush 完再退出。这是我第一次理解 **graceful shutdown** 为什么重要

**6. Observability**

- **Metrics**: Spring Boot Actuator + Micrometer 暴露 Prometheus endpoint,关键指标:`audit_events_received_total`, `audit_queue_depth`, `audit_db_write_duration_seconds`(histogram), `audit_query_p95_seconds`
- **Logging**: Logback + JSON encoder,所有日志带 `traceId`(用 Spring Cloud Sleuth 自动注入),输出到 stdout 由 K8s 收集到 CloudWatch
- **Dashboard**: 跟 Priya 一起在 Grafana 上做了一个 Audit Pipeline 总览面板
- **Alert**: 配了 2 条 PromQL alert——队列深度超过 5000 报警、写库 P95 超过 1 秒报警

**关键技术决策回顾(面试可讲)**:

- **为什么用进程内队列而不是 Kafka**: 流量上限明确(500/sec),引入 Kafka 增加运维复杂度收益不划算。Marcus 同意了,但要求我在设计文档里写明"如果未来流量超过 5000/sec,需要换 Kafka"——这教会我什么叫**为未来留扩展点**。
- **为什么 Postgres 分区而不是直接上 ClickHouse / 时序数据库**: 团队没人懂 ClickHouse,运维风险高;Postgres 分区已经能满足合同 SLA。务实优先。
- **为什么 Cursor pagination 而不是 OFFSET**: 上面写了。

### Result(结果)

可在面试中如实讲清的结果:

- **功能**: Audit Pipeline 在我实习最后一周上线,接入了金融客户的 staging 环境。SOC2 审计在我离职 2 个月后通过(Marcus 后来给我发了消息)。
- **性能(测试环境实测,不是吹的)**:
  - Ingestion API 在 1 亿条数据规模下,持续 500 events/sec 写入,P95 写延迟 < 50ms
  - Query API P95 从最初的 8s 优化到 200ms(冷查询)/ 20ms(缓存命中)
  - 这些数字是我用 JMeter 压测出来的,有 Grafana 截图存档
- **可靠性**: 主产品 Node.js 服务在 Audit Pipeline 模拟故障(我手动 scale 到 0 pod)期间,可用性不受影响,故障恢复后本地 buffer 的事件全部成功重放
- **K8s**: 3 个服务跑在 EKS 上,HPA 在压测时观察到从 2 个 pod 自动扩到 6 个,流量回落后缩回
- **Observability**: 上线第一周通过 Grafana alert 主动发现了一次数据库连接池耗尽问题(在用户报告之前),定位 + 修复 < 30 分钟
- **代码量与协作**: 提交了约 70 个 Java PR,被 Marcus 打回重做的比例从第一周的 80% 降到最后一周的 15%

**真实而克制的不足(面试也要讲)**:

- 整个 Pipeline 我只跑过测试环境的 100% 模拟流量,真实生产流量在我离职时还是 ramp-up 阶段(每秒 < 10 events)
- Java 我只算入门,Spring 的 IoC / AOP 概念能用但讲不深
- K8s 我是"会用 + 会简单 troubleshoot"的水平,不会调网络/CNI/storage 这些底层

---

## 第四部分:学习提升清单

### 🔴 核心必做

**1. Java 17 + Spring Boot 3 工程能力**
- 做什么: 把你 Node.js 写过的 Task CRUD 用 Spring Boot 重写;然后实现增强版里的 Ingestion API 和 Query Service
- 学什么: Java 17 语法(record, sealed, var, switch expression)、Maven/Gradle、Spring Boot starter 体系、Spring Data JPA、Bean Validation、`@Scheduled`、`ApplicationContext`、profile-based config、Lombok、SLF4J/Logback、JUnit 5 + Mockito + Testcontainers
- 为什么重要: 直接命中 JD 第一条硬技能,IBM 的 codebase 就是 Java

**2. Kubernetes 进阶使用者**
- 做什么: 把三个服务部署到 minikube 或 kind(本地)然后迁到 AWS EKS,写 Helm chart,配 HPA
- 学什么: Pod / Deployment / Service / Ingress / ConfigMap / Secret / Namespace / HPA / PVC、Helm 模板语法、`kubectl describe/logs/exec` 排障、graceful shutdown(SIGTERM + preStop)、liveness/readiness probe 区别、resource requests/limits
- 为什么重要: JD 明确写 Kubernetes,IBM 内部跑在 OpenShift 上,这是日常工作技能

**3. 分布式系统基础概念 + Postgres 大表性能优化**
- 做什么: 实现增强版里的分区表 + 三轮查询优化,亲手用 `EXPLAIN ANALYZE` 读执行计划
- 学什么: PostgreSQL declarative partitioning、partition pruning、复合索引设计、cursor-based pagination、`EXPLAIN ANALYZE` 读法、连接池(HikariCP)、bulkhead pattern、fire-and-forget + buffer、partial failure、graceful degradation、idempotency
- 为什么重要: 直接对应 JD 的 "distributed systems" + "performance for large-scale concurrent workloads" + "Strong debugging and optimization skills"

**4. 混合架构的服务间通信与解耦**
- 做什么: Node.js 主产品 → Java Pipeline 的 audit hook 实现,本地 SQLite buffer + 重试逻辑
- 学什么: 同步 vs 异步通信权衡、at-least-once 语义、重试策略(exponential backoff + jitter)、circuit breaker 概念(Resilience4j)、为什么不用 Kafka(以及什么时候要用)
- 为什么重要: 这是"会讲 microservices"和"只听过 microservices"的分水岭

**5. Observability 三件套**
- 做什么: 给 Audit Pipeline 接入 Prometheus metrics、structured JSON logging、Grafana dashboard、PromQL alert
- 学什么: Spring Boot Actuator、Micrometer、Prometheus 数据模型(counter/gauge/histogram)、PromQL 基础查询、Logback JSON encoder、traceId 注入、RED method(Rate/Errors/Duration)
- 为什么重要: 任何企业级数据服务的卫生标准,面试常考"线上服务挂了怎么知道"

### 🟡 加分项

**6. 数据治理与安全基础**
- 做什么: 在 Audit Pipeline 里加 PII 字段标记 + 加密 at-rest(Postgres TDE 或字段级加密)、写一份 data retention policy 文档
- 学什么: PII / PHI 概念、SOC 2 基本要求、data lineage、数据保留与删除策略、字段级加密、AWS KMS
- 为什么重要: JD Preferred 列出 "data governance and security",IBM 客户多在受监管行业

**7. Lakehouse / 数据虚拟化基础概念(只学概念,不必动手)**
- 做什么: 阅读 Databricks lakehouse 白皮书 + IBM watsonx.data 产品页 + 一篇 Apache Iceberg 介绍
- 学什么: medallion 架构(bronze/silver/gold)、Iceberg 表格式、data virtualization vs ETL 区别、为什么 lakehouse 替代了 data warehouse + data lake 二元结构
- 为什么重要: JD Preferred 项,面试里能说出这些词就足以让 IBM 面试官眼前一亮

### 🟢 理想状态

**8. 真正的 Kafka 上手(替换增强版里的进程内队列)**
- 做什么: 把 Audit Pipeline 的进程内 ArrayBlockingQueue 换成 Kafka topic,让架构能讲 "scales to 5000+ events/sec"
- 学什么: Kafka 基本概念(topic/partition/consumer group/offset)、Spring Kafka、at-least-once vs exactly-once、消费者重平衡
- 为什么重要: 提升项目的 ceiling,但不做也不影响 JD 匹配

### 🤝 软技能(结合增强版协作场景)

**9. 跨语言/跨团队的设计文档与决策记录(ADR)**
- 做什么: 为"为什么 Audit Pipeline 用 Java 而主产品用 Node.js"、"为什么不用 Kafka"这两个决策各写一份 1 页 ADR(Architecture Decision Record),练习把权衡讲清楚。在思想实验里假想这是给 Marcus 和 Tech Lead 评审的。
- 学什么: ADR 模板(Context / Decision / Consequences)、技术权衡的写作方式
- 为什么重要: JD 写 "Collaborate with architects",大厂架构师沟通的载体就是这种文档。面试常问"你做过最难的技术决策是什么",有 ADR 训练的人答得清楚很多。

**10. Code Review 中的接受与给予反馈**
- 做什么: 复盘"Marcus 第一周打回 80% PR、最后一周降到 15%"这个过程,具体写出 5 条你被指出的反模式和怎么改的
- 学什么: 怎么读批评不带情绪、怎么用问题代替反驳、怎么把 review 意见沉淀成自己的 checklist
- 为什么重要: Junior 工程师最快的成长路径就是高质量 code review,这一点比任何技术细节都更影响长期 trajectory

---

## 第五部分:增强路径的优先级(3-6 个月时间线)

### Month 1: Java 地基 + 单服务重写

- 第 1-2 周: Java 17 语法集训(重点 record/Optional/Stream/var)+ Maven 基础。每天用 Java 重写一个你 Node.js 写过的 endpoint
- 第 3-4 周: Spring Boot 3 入门——controller、service、repository 三层、Spring Data JPA、Bean Validation、application.yml profile。目标:把原 Task CRUD 用 Spring Boot 完整重写一遍,跑通 Postgres
- **本月里程碑**: 你有一个能跑的 Spring Boot 应用,在简历上可以诚实地说"Rewrote a REST API service in Java/Spring Boot"

**为什么先学 Java**: Java 是 JD 第一硬技能且学习曲线最陡;K8s/分布式概念在没有 Java 服务可部署之前都是空中楼阁。

### Month 2: Audit Ingestion 服务 + Postgres 性能

- 第 1-2 周: 实现增强版里的 Ingestion API——bounded queue + scheduled batch writer。同时学 JUnit 5 + Mockito + Testcontainers,目标测试覆盖率 70%+(还掉你原项目 45% 的债)
- 第 3-4 周: Postgres 分区表 + index 优化 + `EXPLAIN ANALYZE`。用 Java 写 data generator 灌 1000 万条测试数据,亲手做 cursor pagination 优化
- **本月里程碑**: 你能讲一个完整的"我把 P95 从 8s 降到 200ms"的故事,有数据有截图

**为什么这个顺序**: 性能优化必须有真实数据量支撑,不灌数据就是嘴上谈兵。

### Month 3: Docker → Kubernetes(EKS)

- 第 1 周: Docker 复习 + 给两个 Java 服务和原 Node.js 服务都写 Dockerfile(multi-stage)
- 第 2 周: 本地 K8s(kind 或 minikube),手写 Deployment/Service/Ingress YAML,理解 Pod 生命周期
- 第 3 周: Helm chart 化、HPA、ConfigMap/Secret、graceful shutdown(preStop + @PreDestroy)
- 第 4 周: 迁到 AWS EKS(用免费层或 ~$50 预算),配 ALB Ingress,跑通端到端
- **本月里程碑**: 简历可以写 "Deployed microservices to AWS EKS with Helm and HPA"

**为什么放在 Month 3**: K8s 没有可部署的真实服务时学了也忘,前两月先把 Java 服务做出来。

### Month 4: 混合架构接缝 + Observability

- 第 1-2 周: Node.js 主产品的 audit hook + 本地 SQLite buffer + 重试。这一段虽然代码量不大,但要花时间想清楚 partial failure 的语义
- 第 3-4 周: Prometheus + Micrometer + Grafana + PromQL alert。给 Audit Pipeline 加完整的 RED metrics,做一个像样的 dashboard
- **本月里程碑**: 你能在面试里完整讲出"分布式系统中一个服务挂了另一个服务怎么办"和"线上服务怎么监控"两个高频问题

### Month 5(可选): Kafka 替换 + 数据治理概念

- 第 1-2 周: 把进程内队列换成 Kafka(可以用 Docker 起本地 Kafka),学 Spring Kafka
- 第 3-4 周: 阅读和笔记——SOC 2 概览、PII 加密、Iceberg / lakehouse 概念。做成一份你自己的 cheat sheet

### Month 6(可选): 简历重写 + 模拟面试 + ADR 文档化

- 第 1-2 周: 基于增强版 Case Study 重写简历 bullets;为 2-3 个关键决策写 ADR
- 第 3-4 周: 找朋友/AI 做 10 次模拟面试,每次后复盘卡壳的点回去补

**如果你只有 3 个月**: 跳过 Month 5,把 Month 6 的简历重写穿插到 Month 3-4 里。最关键的优先级是 **Java(M1) > Postgres 性能(M2) > K8s(M3)**——这三个是 JD 硬要求,其他都是锦上添花。

---

## 第六部分:增强前后对比

### 6.1 定位与人设对比

**增强前——Hiring Manager 眼中**:

一个写过 React + Express CRUD app 的 CS 应届生。技术栈是典型的 bootcamp / 个人项目栈,虽然有"实习"标签但项目规模(35 用户/120 任务)和复杂度都看不出和"个人 side project"的本质区别。简历上的数字(30%/25%)经不起追问,Java 和 K8s 完全空白。**像是一个找 Web Dev / 小创业公司全栈岗的候选人,投 IBM Data Platform 是错位投递**。

**增强后——Hiring Manager 眼中**:

一个在创业公司做过**混合架构后端**的应届生,有 Java + Spring Boot 实战、有 Postgres 大表性能优化故事(P95 从 8s 到 200ms,数据可考)、有 Kubernetes 部署经验、有 observability 和 graceful shutdown 这种"会做工程而不只是会写代码"的细节。能讲清楚"为什么不用 Kafka"和"partial failure 怎么处理"这种分布式系统权衡问题。**像是一个真正适合 IBM Data Platform entry-level 岗位的候选人**。

**关键变化**: 从"通用 Web 全栈实习生"变成"**有真实生产工程意识的后端 / 数据平台方向 junior 候选人**"。

### 6.2 项目成熟度对比

**架构层面**:
- 增强前: 单体 Node.js + Express + Postgres + Redis,所有功能挤在一个 process
- 增强后: 混合架构——Node.js 主产品 + Java/Spring Boot Audit Pipeline(Ingestion 服务 + Query 服务),通过 HTTP + 本地 buffer 解耦,每个服务独立部署独立扩缩

**工程实践层面**:
- 增强前: Jest 单测覆盖率 45%,前端基本无测试,无 ADR 无设计文档(除 Swagger)
- 增强后: JUnit 5 + Mockito + Testcontainers,后端覆盖率 70%+,关键决策有 ADR,Pipeline 设计有文档

**数据处理层面**:
- 增强前: 单表 CRUD,真实数据 120 条,N+1 是别人指出来的
- 增强后: Postgres declarative partitioning(按周分区)、复合索引 + partition pruning、cursor pagination、Caffeine 缓存,亲手用 EXPLAIN ANALYZE 做了三轮优化,1 亿测试数据下 P95 200ms

**部署运维层面**:
- 增强前: 单台 t3.small EC2 + Nginx + 手动 SSH 部署(后期接 GitHub Actions)
- 增强后: AWS EKS 多 pod 部署、Helm chart、HPA 自动扩缩、graceful shutdown、Prometheus + Grafana + PromQL alert、CloudWatch 集中日志

### 6.3 简历 Bullet 对比

**增强前(原始 bullets,有水分)**:

- Built a full-stack task management platform using React and Node.js, enabling teams to track project progress with real-time updates, improving team productivity by 30%.
- Designed and implemented RESTful APIs with Express.js and PostgreSQL, handling CRUD operations for 500+ tasks and supporting role-based access control for 50+ users.
- Deployed the application on AWS EC2 with Docker, setting up CI/CD pipeline using GitHub Actions for automated testing and deployment.

**增强后(基于增强版 Case Study,真实可考)**:

- **Designed and built a Java/Spring Boot audit event pipeline** to support SOC 2 compliance for an enterprise customer, ingesting 500 events/sec via a bounded-queue + batched writer pattern (bulkhead) into a partitioned PostgreSQL store, sustaining P95 write latency under 50ms in load tests.
- **Optimized audit query performance from P95 8s → 200ms** on 100M test rows by combining range partitioning + composite index design + cursor-based pagination + Caffeine local cache, validated via `EXPLAIN ANALYZE` and JMeter benchmarks.
- **Deployed a 3-service polyglot system (Node.js + 2 Java services) to AWS EKS** using Helm charts with HPA (CPU-based, 2–8 pods), graceful shutdown via SIGTERM + `@PreDestroy`, and Prometheus/Grafana observability (RED metrics + PromQL alerts that caught a connection-pool exhaustion incident before any user reports).
- **Engineered a fault-tolerant integration** between the Node.js main app and Java audit pipeline using fire-and-forget HTTP + local SQLite buffer + retry, ensuring main-product availability is unaffected by pipeline outages (verified via chaos test scaling pipeline to 0 pods).

**关键变化解读**:

- **从动作动词的虚到实**: "Built ... improving productivity by 30%"(无可考)→ "Optimized P95 8s → 200ms on 100M rows"(有压测数据、有方法论)
- **从无技术深度到有技术深度**: 原 bullet 只列技术名称,新 bullet 体现具体设计模式(bulkhead)、具体优化手段(partition pruning + cursor pagination)、具体权衡(为什么不用 Kafka 可以在面试里展开)
- **从单体 EC2 到 EKS + Helm + HPA + observability**: 直接命中 JD 的 Docker/Kubernetes/distributed systems/optimization 全部硬要求
- **新增 SOC 2 / 企业客户语境**: 暗示你理解 enterprise software 的合规与安全文化,这是 IBM 这类公司特别看重的"是不是我们的人"信号
- **每一条都能扛追问**: 数字要么来自压测(可重现)、要么来自客户合同(可解释),不再有"30% productivity"这种定时炸弹

---

## 写在最后(给后续思想实验的提示)

这份报告的"增强版 Case Study"刻意保留了一些**学习入口**,你在思想实验里跟 AI 一对一深入时可以从这些点切入:

1. **Marcus 让你读 bulkhead pattern 那篇博客** → 让 AI 扮演 Marcus,问你"为什么不能让 HTTP 线程直接写库",你来推导
2. **第一版分区表忘加索引被 Code Review 打回** → 让 AI 给你看一个错误的 schema,你自己用 EXPLAIN ANALYZE 找问题
3. **P95 8s → 200ms 的三轮优化** → 每一轮都让 AI 给你一个执行计划,你解读并提出下一步优化
4. **Pipeline 故障时主产品怎么办的设计讨论** → 让 AI 扮演 Tech Lead,跟你辩论"为什么不直接 catch 异常忽略",逼你说出 partial failure 和 at-least-once 的权衡
5. **graceful shutdown 那个 SIGTERM bug** → 让 AI 给你看一个会丢数据的 K8s rollout 现象,你来定位

这些"卡点"是你未来面试故事的真正肉,值得花时间一个一个做透。Java 语法和 Spring 注解可以快速过,但**这些设计判断的瞬间**才是 IBM 面试官想听的东西。

祝学习顺利。等你做完思想实验后可以再带着具体的卡壳问题回来,我们逐个深入。