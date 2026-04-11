我是一个 CS 专业 应届毕业生 只有暑期实习经验的初级工程师，正在准备申请 Software Engineer的工作。

下面是我简历上的一段项目经历，以及我对这段经历做的详细 Case Study（诚实版本，包含哪些是我真正做的、哪些有水分）。我还附上了一个我感兴趣的 Job Description。

---

### 我的项目经历（简历 Bullets）

Software Engineer Intern | CloudStep Inc. | Remote, US | May 2025 -- Aug 2025

1. Built a full-stack task management platform using React and Node.js, enabling teams to track project progress with real-time updates, improving team productivity by 30%.
2. Designed and implemented RESTful APIs with Express.js and PostgreSQL, handling CRUD operations for 500+ tasks and supporting role-based access control for 50+ users.
3. Integrated third-party notification service (SendGrid) for automated email alerts on task deadlines, reducing missed deadlines by 25%.
4. Deployed the application on AWS EC2 with Docker, setting up CI/CD pipeline using GitHub Actions for automated testing and deployment.

---

### 我的 Case Study（详细版本）

## Situation（背景）

CloudStep 是一家大约 40 人的 B2B SaaS 创业公司，主要做项目管理和协作工具。我加入的时候公司刚拿到 Series A，正在从外包项目转型做自己的产品。

我所在的团队是 Internal Tools 组，一共 5 个人：一个 Tech Lead（全职 Senior），两个全职工程师，还有我和另一个实习生。团队的任务是给公司内部各部门做效率工具。

**项目起因**：公司之前用的是 Trello 免费版来管理内部任务，但随着团队扩大到 40 多人，Trello 的免费版功能不够用了（比如没有细粒度的权限控制，不能自定义工作流）。CTO 决定让 Internal Tools 组做一个内部任务管理平台，一方面解决内部需求，另一方面也作为公司未来 to-C 产品的技术验证。

**项目状态**：项目是从零开始的。Tech Lead 已经做好了大致的技术选型和系统架构设计，我加入的第一周主要是看设计文档和搭开发环境。

**我的角色**：我主要负责后端 API 开发和部分前端页面。另一个实习生主要做前端 UI 组件。Tech Lead 负责整体架构、Code Review 和关键模块（比如认证系统）。

---

## Task（任务）

### 我具体负责的部分

**后端（主要负责）：**
- Task 的 CRUD API（创建、读取、更新、删除任务）
- 任务筛选和排序的 API（按状态、优先级、负责人等）
- SendGrid 邮件通知的集成
- 部分 role-based access control 的实现（Tech Lead 设计了权限模型，我负责在 API 层实现中间件）

**前端（辅助）：**
- Task Detail 页面
- Task List 页面的筛选功能
- 邮件通知设置页面

**部署（参与）：**
- Docker 容器化（Tech Lead 写了初版 Dockerfile，我在他的基础上做了优化）
- GitHub Actions CI/CD 配置（主要是我配的，但 Tech Lead Review 了）

### 技术决策

坦白说，大部分技术选型不是我做的：

- **React**：团队已经定好了，因为公司其他产品都是 React
- **Node.js + Express**：Tech Lead 定的，理由是团队前后端都用 JS，减少上下文切换
- **PostgreSQL**：Tech Lead 定的，因为任务管理系统需要复杂查询和事务支持
- **SendGrid**：这个是我建议的。当时还考虑过 AWS SES，但 SendGrid 的 Node.js SDK 更好用，文档更清晰。我写了一个简单的对比文档给 Tech Lead，他同意了
- **Docker + EC2**：公司已有的基础设施就是 EC2，所以没有选择余地。Docker 是标配

### 需求来源

需求主要是 Tech Lead 和 PM 一起定的。我参加了两次需求评审会议，提了一些前端交互方面的建议（比如任务拖拽排序），但大部分需求是既定的。

---

## Action（行动）

### Bullet 1: Full-stack task management platform

**真实情况**：

我确实参与了全栈开发，但 "Built" 这个词有点过了。更准确的说法是 "Contributed to building"。

前端部分，我写了大概 30% 的页面（Task Detail、筛选功能、通知设置页）。核心的 Dashboard、任务看板拖拽、用户管理页面是另一个实习生和全职工程师做的。

后端部分，我写了大约 60% 的 API endpoints。认证模块（JWT + refresh token）是 Tech Lead 自己写的，用户管理相关的 API 是另一个全职工程师写的。

**"real-time updates"**：这个是用 Socket.io 实现的。但说实话，Socket.io 的集成是 Tech Lead 搭好框架的，我只是在 Task CRUD 操作完成后加了 emit event 的代码，让其他人能收到实时更新。我不能说 "我实现了 real-time updates"，更准确的说法是 "我在 Tech Lead 搭建的 WebSocket 框架上，为任务模块接入了实时通知"。

**"improving team productivity by 30%"**：

老实说，这个数字是我编的。

实际情况是：项目在我实习快结束的时候 MVP 上线了，内部大约 30 个人开始使用。上线两周后，PM 在 Slack 里做了一个简单的 survey，问大家 "新系统对你工作效率有没有帮助"，大部分人说 "有帮助"。但没有人量化到 30%。

我简历上写 30% 是因为看到别人简历都这么写，觉得需要一个数字。面试的时候如果被追问，我确实答不上来这个数字是怎么来的。

### Bullet 2: RESTful APIs with Express.js and PostgreSQL

**真实情况**：

这条相对真实，是我花最多时间做的部分。

**API 设计过程**：
- Tech Lead 先定义了 API 的整体 URL 结构和命名规范
- 我用 Swagger（OpenAPI 3.0）写了 API 文档，Tech Lead Review 后才开始写代码
- 一共大约 15 个 endpoints，我写了其中 9 个（Task 相关的全部 + 通知设置）

**具体的 endpoints 我写的有**：
- `POST /api/tasks` - 创建任务
- `GET /api/tasks` - 获取任务列表（支持分页、筛选、排序）
- `GET /api/tasks/:id` - 获取单个任务详情
- `PUT /api/tasks/:id` - 更新任务
- `DELETE /api/tasks/:id` - 删除任务（软删除）
- `PATCH /api/tasks/:id/status` - 更新任务状态
- `POST /api/tasks/:id/comments` - 添加评论
- `GET /api/tasks/:id/comments` - 获取评论列表
- `PUT /api/notifications/settings` - 更新通知设置

**"500+ tasks"**：

这个数字指的是测试环境的 seed data。我们用 Faker.js 生成了大约 500 条测试数据来验证列表页的分页和筛选功能是否正常。实际上线后，两周内真实数据大约只有 120 条任务。

所以 "handling CRUD operations for 500+ tasks" 技术上不算说谎（测试环境确实有 500+ 条），但给人的印象是 production 有这么多数据，这有点误导。

**"role-based access control for 50+ users"**：

权限模型是 Tech Lead 设计的，分三个角色：
- **Admin**：可以管理用户、修改所有任务、查看所有数据
- **Manager**：可以创建和分配任务、查看团队成员的任务
- **Member**：只能查看和更新自己的任务

我的工作是在 Express 中间件层实现这个权限检查。Tech Lead 定义了一个权限矩阵，我写了一个 `checkPermission` 中间件，根据用户角色和请求的操作来判断是否有权限。

权限库用的是自己写的简单逻辑，没有用 CASL 或 casbin 这类库，因为需求比较简单。

"50+ users" 也是虚数。实际注册用户大约 35 人（公司内部员工）。

### Bullet 3: SendGrid integration

**真实情况**：

这条是我做的最完整的一个 feature，从调研、方案设计、实现到测试都是我独立完成的（当然最后 Tech Lead 做了 Code Review）。

**为什么选 SendGrid**：
- AWS SES 需要额外配置域名验证，比较麻烦，而且公司 AWS 账号的 SES 还在 sandbox 模式
- SendGrid 免费版每天可以发 100 封邮件，对内部 30 人来说够了
- SendGrid 的 Node.js SDK (`@sendgrid/mail`) 文档清晰，集成很简单
- 我写了一个简单的对比文档（SendGrid vs SES vs Mailgun），Tech Lead 选了 SendGrid

**集成细节**：
- 用的是 SendGrid 的 v3 API，通过 `@sendgrid/mail` npm 包
- 实现了两种邮件：任务分配通知、deadline 提醒（deadline 前 24 小时和 1 小时）
- deadline 提醒用的是 `node-cron` 做定时检查，每小时查一次数据库里即将到期的任务
- 邮件模板是用 SendGrid 的 Dynamic Templates 做的，我自己设计的模板（比较简陋）

**"reducing missed deadlines by 25%"**：

这个数字也是估的。

上线前，PM 说团队平均每周有 4-5 个任务错过 deadline。上线两周后，PM 感觉少了一些，但没有精确统计。我写 25% 是凭感觉估的，因为 PM 在站会上提过 "好像比以前好了"。

如果面试官追问，我只能说 "这是一个 qualitative observation，PM 反馈了 positive trend，但我们没有做严格的 before-after comparison"。

### Bullet 4: AWS EC2 + Docker + CI/CD

**真实情况**：

**Docker**：
- Tech Lead 写了第一版 Dockerfile，用的 `node:18-alpine` 基础镜像
- 我做了一些优化：加了 `.dockerignore`，用了 multi-stage build 减小镜像体积，从 ~800MB 减到 ~200MB
- docker-compose 配置了三个服务：app、postgres、redis（redis 用于 Socket.io 的 adapter）
- 这部分我理解得比较深，因为我之前课程项目也用过 Docker

**AWS EC2**：
- 部署到 EC2 是 Tech Lead 带着我做的
- 用的是 t3.small 实例
- 我配置了 Nginx 做反向代理
- SSL 证书是用 Let's Encrypt + Certbot 配的
- 说实话，我对 EC2 的理解还比较浅，主要是跟着 Tech Lead 的指导操作的

**GitHub Actions CI/CD**：
- 这部分主要是我配置的
- CI pipeline：lint（ESLint）→ unit tests（Jest）→ build
- CD pipeline：main 分支 merge 后自动 build Docker image → push to Docker Hub → SSH 到 EC2 拉取新镜像并重启
- 测试覆盖率大约 45%，主要是 API 的 unit test。前端测试很少，基本没写
- 有一次我配错了 GitHub Secrets，导致 CI 跑不通，debug 了大半天才发现是环境变量名写错了

---

## Result（结果）

### 项目最终状态

- MVP 在我实习倒数第二周上线，内部大约 30 人使用
- 我离开后项目继续由全职工程师维护
- 上线后两周内收到了一些 bug report（主要是前端 UI 问题），我修了其中 3 个
- 项目没有对外发布，只是内部工具

### 真实的 Impact

- 公司内部从 Trello 迁移到了自建平台，PM 反馈 "比 Trello 好用一些，主要是权限控制更灵活"
- 邮件提醒功能确实帮助了团队，有同事在 Slack 里说 "终于不用自己记 deadline 了"
- 但 "productivity improvement" 和 "reduced missed deadlines" 都没有量化数据支撑

### 遇到的困难和解决方案

1. **N+1 查询问题**：任务列表页加载很慢，因为每个任务都要单独查 assignee 信息。解决方案是用 JOIN 查询一次性获取，还加了 index。这是 Tech Lead 在 Code Review 中指出的，我之前不知道 N+1 问题。

2. **WebSocket 连接在部署后不稳定**：因为 Nginx 配置没有正确设置 WebSocket 的 upgrade header。Google 了很久才找到正确的 Nginx 配置。

3. **SendGrid 在开发环境发不了邮件**：因为免费版有发送频率限制，我在开发环境用了 Ethereal（一个假的 SMTP 服务）来测试邮件功能，只在 staging 和 production 用真实的 SendGrid。

4. **Docker build 在 CI 里很慢**：加了 Docker layer caching 后从 8 分钟降到 2 分钟。

---

## 诚实度审计

### Bullet 1: Built a full-stack task management platform...improving team productivity by 30%

**诚实度标记: Inflated（有水分）**

- "Built" 过于夸大了我的贡献，实际是团队 5 人共同完成，我负责约 40% 的代码
- "real-time updates" 框架是 Tech Lead 搭的，我只是接入
- "30% productivity improvement" 完全没有数据支撑，是编的数字

**修正方向**：
- 用 "Developed" 或 "Contributed to" 替代 "Built"
- 删掉 30% 这个无法解释的数字
- 聚焦到自己真正做的部分

### Bullet 2: Designed and implemented RESTful APIs...500+ tasks...50+ users

**诚实度标记: Solid / Inflated（基本实打实，数字有水分）**

- API 设计和实现确实是我做的主要工作
- "Designed" 稍有夸大，整体 URL 结构和规范是 Tech Lead 定的，我在这个框架下设计了具体的 endpoint
- "500+ tasks" 是测试数据量，不是真实生产数据
- "50+ users" 也是虚数，实际约 35 人

**修正方向**：
- 保留 API 设计和实现的描述，这是真实的
- 数字改用真实的，或者用更模糊的表达
- 可以强调 API 文档（Swagger）这个加分项

### Bullet 3: Integrated SendGrid...reducing missed deadlines by 25%

**诚实度标记: Solid / Inflated（实现过程实打实，Impact 数字有水分）**

- SendGrid 集成确实是我独立完成的，这是我最有底气的一条
- 从调研选型到实现到测试，全流程参与
- "25% reducing missed deadlines" 没有精确数据，是 qualitative observation

**修正方向**：
- 保留 SendGrid 集成的描述
- Impact 改为定性描述，或者用更诚实的量化方式

### Bullet 4: Deployed on AWS EC2 with Docker...CI/CD pipeline

**诚实度标记: Solid（基本实打实）**

- Docker 优化和 CI/CD 配置确实是我做的
- EC2 部署是 Tech Lead 带着做的，但我确实参与了
- GitHub Actions 配置主要是我写的
- 这条整体比较真实

**修正方向**：
- 基本可以保留，但可以加一些具体细节（比如 multi-stage build、Docker layer caching）
- 可以诚实地提到测试覆盖率不高（45%）

---

## 技术技能验证

### 已验证（通过项目细节确认确实用过）

- **React**：能说出具体的组件结构和状态管理方案（用了 React Context，没有用 Redux）
- **Node.js + Express**：能详细描述 middleware 的实现方式和 API 设计过程
- **PostgreSQL**：了解 JOIN 查询、索引优化、事务、migration（用了 Knex.js）
- **SendGrid**：能详细描述集成过程、Dynamic Templates、开发环境替代方案
- **Docker**：理解 multi-stage build、layer caching、docker-compose
- **GitHub Actions**：能描述 CI/CD pipeline 的具体配置

### 需要加强的

- **AWS EC2**：只是跟着操作，缺乏独立部署能力
- **Socket.io**：只是接入了 Tech Lead 搭好的框架，没有深入理解 WebSocket
- **前端测试**：基本没写，是一个明显短板
- **系统设计**：权限模型、架构设计都是 Tech Lead 做的，自己还缺乏这方面能力

---

## 如果重新做这个项目

1. **会写更多测试**：45% 覆盖率太低了，尤其是前端几乎没有测试
2. **会主动学 WebSocket**：而不是只在 Tech Lead 的框架上加几行代码
3. **会做更好的 monitoring**：上线后没有任何 logging 和 monitoring，出了 bug 全靠用户报告
4. **会在 Impact 度量上更主动**：比如主动提议加一些使用统计的 analytics，这样简历上就能写真实数字了

---

## 总结：这段经历的真实价值

**确实学到的：**
- RESTful API 设计的完整流程（从文档到实现到测试）
- 团队协作开发的工作流（Git branching、Code Review、Sprint planning）
- 第三方服务集成的完整流程（调研 → 选型 → 实现 → 测试）
- Docker 容器化和 CI/CD 的基本配置
- 在生产环境 debug 的经验（Nginx WebSocket 配置问题）

**还欠缺的：**
- 系统设计和架构能力
- 性能优化和 monitoring
- 前端测试
- 独立做技术选型和架构决策的能力

**最大的收获不是技术，而是**：
- 学会了在 Code Review 中接受批评（Tech Lead 第一次 Review 我的代码打回了 70% 的 PR）
- 理解了 "写代码" 和 "做工程" 的区别（文档、测试、部署、监控都是工程的一部分）
- 认识到简历上的数字如果自己说不清楚，在面试中就是定时炸弹


---

### 目标 Job Description

# Entry-Level Software Developer 2026
**Austin, TX**

---

## About the Job

### Introduction
A career in IBM Software means you'll be part of a team that transforms our customers' challenges into solutions. Seeking new possibilities and always staying curious, we are a team dedicated to creating the world's leading AI-powered, cloud-native software solutions for our customers. Our renowned legacy creates endless global opportunities for our IBMers, so the door is always open for those who want to grow their career. IBM's product and technology landscape includes Research, Software, and Infrastructure. Entering this domain positions you at the heart of IBM, where growth and innovation thrive.

### Your Role and Responsibilities

As a Developer on IBM's Data Platform team, you'll build backend services and APIs that power enterprise-scale data solutions. Your work will focus on performance, scalability, and security for data ingestion, virtualization, and analytics.

**Responsibilities:**
- Develop and maintain microservices for data processing and query execution
- Implement CI/CD pipelines and automated testing
- Optimize performance for large-scale, concurrent workloads
- Collaborate with architects and product managers to deliver secure, reliable solutions

---

## Required Qualifications

**Education:**
- Bachelor's Degree

**Technical and Professional Expertise:**
- Bachelor's degree in Computer Science, Data Science, or related field
- Proficiency in Java or similar languages; familiarity with Python/SQL
- Knowledge of distributed systems and containerization (Docker, Kubernetes)
- Strong debugging and optimization skills

---

## Preferred Qualifications

**Education & Experience:**
- Master's degree in Data Science, Data Engineering, or related field
- Experience with data virtualization or lakehouse architecture
- Familiarity with hybrid-cloud environments
- Understanding of data governance and security principles

---

请你帮我做以下三件事：

**第一：相关性诊断**

判断我的这段项目经历和这个 JD 的相关程度：
- 哪些部分是直接相关的？（技术栈匹配、职责匹配）
- 哪些部分是间接相关的？（可迁移的能力）
- 哪些部分完全不相关？
- 总体判断：这段经历放在简历上投这个岗位，是强相关、一般相关、还是勉强相关？

**第二：Gap 拆解**

基于 JD 的要求，列出我这段经历中缺失或薄弱的部分：
- JD 要求了但我完全没做过的
- JD 要求了但我只是浅尝辄止的
- JD 暗示需要但没有明确写出来的（读 JD 的"字里行间"）

对每个 Gap，简单说明为什么这个能力对这个岗位重要。

**第三：增强版项目设计**

现在，假设有一个在这个 JD 背后的岗位上工作了 3-5 年的资深工程师，来做我的这个项目。结合 JD 的要求：

1. 他会怎么重新设计这个项目？会加入哪些我没做的部分？
2. 架构上会有什么不同？
3. 会用到哪些我目前不会的技术或实践？
4. 最终这个项目会达到什么水平？

但是注意几个约束：
- **项目主题不变**——还是同一个项目，不是换一个新项目
- **3-6 个月内够得着**——不要设计一个需要 5 年经验才能做的东西。我是 [你的身份]，给我 3-6 个月全职学习和实践的时间，我应该能做到的高度
- **和 JD 对齐**——增强的部分要重点覆盖 Gap 拆解中识别出的薄弱项

请按以下分层输出增强版设计：
- **核心必做**（3-5 项）：直接覆盖 JD 的 Must-Have 要求，优先级最高
- **加分项**（2-3 项）：覆盖 JD 的 Nice-to-Have，做了加分
- **理想状态**（1-2 项）：如果时间充裕可以挑战的方向

对每一项，列出：
- 具体要做什么
- 需要学习什么概念/技术
- 为什么这个对 JD 重要
