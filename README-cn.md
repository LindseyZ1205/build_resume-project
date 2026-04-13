# 让你的简历经历「坐实」——用 AI 深度复盘，把项目做到你够得着的高度

> 这是「用 AI 构建你的简历」系列课程的第八节。你已经会写 Bullets 了——但如果你的经历本身不够扎实，Bullets 写得再好也撑不住面试。这节课教你用 AI 复盘和拔高你的项目经历，让每一条 Bullet 都有底气。

## 课程导读

前面的课程教你怎么把经历「写好」——用对动词、量化结果、对齐 JD。

但有一个问题是写作技巧解决不了的：**如果你的经历本身不够扎实，Bullets 写得再漂亮也撑不住面试。**

面试官看到你简历上写「Deployed on Kubernetes with CI/CD pipeline」，他不会觉得「哇好厉害」——他会问：「你们的 CI/CD 里具体跑了什么？为什么选 K8s 而不是 ECS？出了故障怎么排查？」

如果你答不上来，这行 Bullet 在面试官眼里就从「亮点」变成了「Red Flag」。

**这节课要解决的就是这个问题：不是让你重新做一个项目，而是用 AI 帮你把现有的项目经历「做深」——在脑子里把它做到你够得着的高度。**

整个过程分成 4 步，每一步都有对应的 AI 提示词。听起来可能有点抽象，没关系——后面我们会用一个[具体的例子](#具体例子用一个软件开发实习生的经历走一遍完整流程)走一遍完整流程，你会看到每一步实际产出什么。

---

## 学习目标

学完这节课，你会掌握：

1. **诚实审计的方法**——用 STAR Framework 把简历 Bullets 还原成详细的 Case Study，区分哪些是实打实的、哪些有水分
2. **Gap 诊断 + 增强版项目设计**——对比目标 JD，找到差距，设计一个「增强版」项目（同一个项目，但做得更深更专业）
3. **思想实验**——跟 AI 一个概念一个概念地学习增强版项目的技术点，在脑子里把项目「做一遍」
4. **Mock Interview 压力测试**——用 AI 模拟面试检验学习成果，暴露薄弱点，然后循环补课

最终目标：**面试中能自信地谈论这些提升方向，像真的做过一样。**

---

## 前置准备

开始之前，你需要：

1. **学完「Create Your Self Assessment Interview Tool」模块**——这个模块教你怎么用 AI 把项目经历写成 STAR Case Study。如果没学过，请先找老师补上这一课
2. **一段你想要提升的项目经历**——简历上已有的，不是从零开始编造
3. **一个目标 Job Description**——你真正想申请的岗位（怎么选后面会讲）
4. **一个 AI 对话工具**——ChatGPT、Claude 等都可以

---

## 第一步：诚实审计——搞清楚你到底做了什么

### 为什么要从这一步开始？

很多人改简历的时候，上来就想「怎么把 Bullet 写得更好看」。

但问题是：**如果你自己都说不清楚这个项目到底做了什么，AI 也帮不了你。**
一行话概括几周甚至几个月的工作。压缩的过程中，有些东西被省略了，有些被美化了，有些……说实话，可能是吹牛。

这一步的目标很简单：**把你简历上的每一条 Bullet，还原成一个完整的、诚实的故事。**

### 我们用一个例子来说明

假设你的简历上有这样一段经历：

**Software Engineer Intern** | CloudStep Inc. | Remote, US
May 2025 -- Aug 2025

- Built a full-stack task management platform using React and Node.js, enabling teams to track project progress with real-time updates, improving team productivity by 30%.
- Designed and implemented RESTful APIs with Express.js and PostgreSQL, handling CRUD operations for 500+ tasks and supporting role-based access control for 50+ users.
- Integrated third-party notification service (SendGrid) for automated email alerts on task deadlines, reducing missed deadlines by 25%.
- Deployed the application on AWS EC2 with Docker, setting up CI/CD pipeline using GitHub Actions for automated testing and deployment.

看起来还不错？技术栈清晰，有数字，有 Impact。

但是，如果面试官问你：

> "你说 improving team productivity by 30%，这个 30% 是怎么测量的？"

> "500+ tasks 是什么意思？是数据库里有 500 条记录？还是并发处理 500 个请求？"

> "role-based access control 你具体做了几种角色？权限模型是怎么设计的？"

你能答上来吗？

**如果答不上来，这些数字在面试官眼里就不是亮点，而是 Red Flag。**

### 怎么做：把 Bullets 还原成详细的 Case Study

你需要把每条 Bullet 展开成一个详细的背景文档，使用 STAR Framework（Situation, Task, Action, Result）。

**但这不是写面试答案。** 这是写给你自己看的「项目复盘文档」——越详细越好，越诚实越好。

我们之前有一个专门的模块，教你怎么把项目经历写成详细的 Case Study：

> **"Create Your Self Assessment Interview Tool"**
>
> 这个模块会引导你通过 AI 对话，把每一段经历拆解成完整的 STAR 格式 Case Study。如果你还没有学过这个模块，**请先找老师补上这一课**，然后再回来继续。

### 你要写什么

针对上面的例子，你的 Case Study 应该回答这些问题：

**Situation（背景）：**
- 这个项目的背景是什么？为什么公司/团队需要一个任务管理平台？
- 团队有多少人？你在团队里是什么角色？
- 项目开始的时候是什么状态？是从零开始还是基于已有代码？

**Task（任务）：**
- 你具体负责哪些部分？前端？后端？部署？全都是你？
- 有没有 Tech Lead 或者 Senior Engineer 带你？还是你自己独立决策？
- 需求是谁定的？你参与了需求讨论吗？

**Action（行动）：**
- 你做的每一个技术决策，要说清楚 **为什么**
  - 为什么选 React 而不是 Vue？是你决定的还是团队已经定好了？
  - RESTful API 的设计过程是怎样的？有没有做 API 文档？
  - role-based access control 具体有几种角色？权限是怎么管理的？用了什么库？
  - SendGrid 是怎么集成的？为什么选 SendGrid？
  - CI/CD pipeline 里具体跑了什么？有哪些 test？
- 过程中遇到了什么困难？怎么解决的？
- 有没有做 Code Review？有没有写测试？

**Result（结果）：**
- 那个 30% 的 productivity improvement 是怎么来的？
  - 是真的测量了吗？用什么指标？
  - 还是你估计的？基于什么估计？
  - 还是……根本没有测量，你就写了个好看的数字？
- 500+ tasks 是什么意思？数据库里存了 500 条测试数据？
- 25% reduced missed deadlines——这个数据从哪来的？
- 项目最终上线了吗？有真实用户吗？还是只是一个 Demo？

### 诚实审计：区分「真实」和「吹牛」

写完 Case Study 之后，做一个诚实的自我审计。把每条 Bullet 标记为：

**实打实的（Solid）：**
- 你确实做了这件事
- 数字可以解释清楚
- 面试被追问你能答上来

**有水分的（Inflated）：**
- 你做了，但数字是估的或者夸大的
- 你参与了，但不是主要负责人
- 用词过强（比如 "Architected" 但其实是跟着教程搭的）

**说不清的（Unclear）：**
- 你自己也记不太清细节了
- 不确定某个技术决策是你做的还是别人做的
- Impact 数字完全是编的

**标记为「有水分」或「说不清」不丢人。** 这恰恰是你需要提升的地方——后面的步骤就是帮你把这些「水分」变成「实力」。

### 这一步的输入和输出

**输入：**
- 你简历上的一段 Experience（Bullets）

**输出：**
- 一份详细的 STAR Case Study 文档，保存为 `case-study.md`
- 每条 Bullet 的诚实度标记（Solid / Inflated / Unclear）

**用什么工具：**
- 使用 "Create Your Self Assessment Interview Tool" 模块中的 AI 工具来引导你写 Case Study
- 如果没有学过，请先找老师补课

> **Key Insight:** 这一步不是在「写」简历，而是在「读」你自己的简历。你需要像一个挑剔的面试官一样审视自己的每一条 Bullet，问自己：「如果有人追问，我能说清楚吗？」说不清楚的地方，就是你需要提升的地方。

---

## 第二步：Gap 诊断 + 深度复盘——找到差距，设计你够得着的「增强版」

### 这一步要做什么？

Step 1 让你搞清楚了「我到底做了什么」。但光知道自己做了什么还不够——你还需要知道：

1. **我做的这些事，和我想申请的岗位有多相关？**
2. **差距在哪里？**
3. **如果一个牛人来做我的项目，他会怎么做？**

这一步把原来的「Gap 诊断」和「深度复盘」合成了一个连贯的动作。因为诊断完 Gap，你自然就会想：那我怎么补？——所以我们一口气做完。

### 你需要准备什么

在开始之前，你需要三样东西：

1. **你的 Bullets**——简历上这段经历的原文
2. **你的 Case Study**——Step 1 的输出，包含诚实度标记（Solid / Inflated / Unclear）
3. **一个目标 Job Description**——你真正想申请的岗位

### 怎么选 JD？

JD 的选择直接决定了后面所有分析的方向，所以要认真选：

- **选一个你真正感兴趣的岗位**——不是随便找一个凑数
- **级别要合适**——太高了（Staff Engineer、Principal）你够不到，分析了也没用；太低了（纯实习、纯切页面）提升空间有限
- **选你觉得"努力一下能够到"的**——比如你是应届生，选一个 Junior 到 Mid-level 的岗位
- **记得包含公司名称**——Google 的 SDE 和一个 50 人 startup 的 SDE，要求差别非常大。AI 需要知道这个上下文

### 怎么做：使用 Gap 诊断提示词

我们为你准备了一个提示词模板。打开这个文件：

> **[docs/prompts/step2-gap-analysis-cn.md](docs/prompts/step2-gap-analysis-cn.md)**

AI 可能会先问你 2-3 个澄清问题（比如你的角色细节、某些技术经验的深度），回答完之后会一次性输出一份完整的诊断报告。

这份报告包含 6 个部分：

**第一部分：相关性诊断**

AI 会判断你的这段经历和 JD 的匹配程度——哪些直接相关、哪些间接相关、哪些不相关。你会得到一个总体判断：这段经历放到简历上投这个岗位，到底够不够格。

> 注意：起码要「一般相关」才值得继续。如果 AI 告诉你「基本不相关」，说明你应该换一段经历来匹配这个 JD，或者换一个和你经历更匹配的 JD。

**第二部分：Gap 拆解**

AI 会列出你和 JD 之间的每一个差距，按严重程度标记（🔴 核心缺口 / 🟡 重要缺口 / 🟠 Nice-to-have），并解释为什么这个能力对这个岗位重要。

**第三部分：增强版 Case Study（最关键）**

这是整份报告最核心的部分。AI 会基于你的 Gap，设计一个「增强版」的项目——**同一个项目的升级版本**。

关键约束：
- **Business Context 不变**——公司、时间、地点、你的角色，和原始 Case Study 完全一样
- **项目主题不变**——还是同一个项目，不是换一个新项目
- Use Case 可以小幅扩展，上下游协作的人可以小幅变化，数据规模和系统复杂度可以提升
- **增强版必须是你 3-6 个月内够得着的高度**

输出是一份用 STAR Framework 写的增强版 Case Study，读起来像一个真实的项目复盘——不是学习计划，而是「如果你真的做了这些提升，你的项目长什么样」。

**第四部分：学习提升清单**

基于增强版 Case Study，拆解出你需要学习的所有技能点，分层输出：
- **核心必做**（3-5 项）——覆盖 JD 的 Must-Have
- **加分项**（2-3 项）——覆盖 JD 的 Nice-to-Have
- **理想状态**（1-2 项）——时间充裕可以挑战的方向
- **软技能**（1-2 项）——团队协作、跨组沟通等，结合增强版中的具体场景

这个清单就是你后续 Step 3（思想实验）跟着学的内容。

**第五部分：增强路径的优先级**

把学习清单排成一个 3-6 个月的时间线——每个月该学什么、为什么这个顺序。让你知道如果时间有限，应该优先做哪些。

**第六部分：增强前后对比**

帮你直观看到「提升了什么」：
- **定位与人设对比**——增强前后你在 Hiring Manager 眼中的形象变化
- **项目成熟度对比**——架构、工程实践、数据处理、部署运维各维度的升级
- **简历 Bullet 对比**——增强前后的 Bullet 示例，让你直接看到学完之后简历能变成什么样

### 具体操作步骤

**Step 2.1：** 找到一个你想申请的 JD，保存到 `application/job-description.md`

**Step 2.2：** 打开 [docs/prompts/step2-gap-analysis-cn.md](docs/prompts/step2-gap-analysis-cn.md)，把提示词复制到一个新的 AI 对话中（ChatGPT、Claude 都可以）

**Step 2.3：** 把 `[方括号]` 里的内容替换成你自己的信息：
- 你的身份
- 你的 Bullets（简历原文）
- 你的 Case Study（Step 1 的输出）
- 目标 JD（包含公司名称）

**Step 2.4：** 发送提示词，等待 AI 的诊断报告

**Step 2.5：** 把 AI 输出的诊断报告保存为 `gap-analysis-report.md`

### 拿到报告之后

拿到报告后，先通读一遍，重点检查：

- **增强版 Case Study 是否真实可信**——读起来像不像你真的做过的项目？Business Context 是不是跟原始 Case Study 一致？
- **难度是否合适**——增强版是不是 3-6 个月内够得着的？太难了就让 AI 降低难度
- **学习清单是否覆盖了主要 Gap**——有没有遗漏的重要技能点？

如果不满意，直接在同一个对话里让 AI 修改。比如：
- "增强版 Case Study 里微服务拆成 5 个太多了，改成 3 个"
- "学习清单里的数据虚拟化对我来说太难了，放到理想状态里"
- "增强版里没有提到测试，但 JD 要求了 automated testing，加上"

**打磨到你满意再保存。** 这份报告是后续所有步骤的基础。

### 用 CloudStep 的例子来看

我们拿 CloudStep 的任务管理平台经历，去匹配 IBM 的 Entry-Level Software Developer 岗位（Austin, TX），AI 给出的诊断是这样的：

**相关性：一般相关，偏弱**
- 直接相关：CI/CD pipeline（你主导配置的）、Docker（multi-stage build 优化）、API 开发、团队协作
- 间接相关：API 文档化能力（Swagger）、第三方服务集成（SendGrid 的完整调研→选型→实现流程）、RBAC 权限控制
- 核心缺口：JD 要求 Java，你全栈 JavaScript；JD 要求分布式系统知识，你是单体架构

**Gap 拆解（节选）：**
- JD 要求 "Proficiency in Java or similar languages" → 你没有任何 Java 经验，而 IBM 数据平台大量基于 JVM 生态 🔴
- JD 要求 "Knowledge of distributed systems" → 你的项目是单体应用、单节点部署 🔴
- JD 要求 "Docker, Kubernetes" → Docker 你很扎实，但 K8s 完全空白 🟡
- JD 暗示需要消息队列 → 微服务间的异步通信是数据平台的核心基础设施，你没接触过 🟡

**增强版 Case Study（节选）：**

同样的 CloudStep 公司、同样的 Internal Tools 组、同样的 5 人团队——但这次项目升级了。CTO 决定把内部任务管理平台的后端用 Java (Spring Boot) 重写，并拆分为微服务架构。你主动承担了 Task Service 的重写和 RabbitMQ 消息队列的集成，跟 SRE 同事协作完成了 Kubernetes 部署……

Business Context 完全一样，但项目的技术深度和工程规范都提升了一个档次。

**学习提升清单（节选）：**
- 🔴 核心必做：Java + Spring Boot 语言切换、微服务拆分 + 消息队列、Kubernetes 部署、数据处理能力提升
- 🟡 加分项：测试工程化（JUnit 5 + Testcontainers）、数据治理与安全基础
- 🤝 软技能：跟 SRE 团队协作做 K8s 部署、主导 API 设计评审

**增强前后对比（节选）：**

增强前的 Bullet：
> Built a full-stack task management platform using React and Node.js, enabling teams to track project progress with real-time updates, improving team productivity by 30%.

增强后的 Bullet：
> Architected a task management platform as 3 Java Spring Boot microservices (Task, Notification, Auth) communicating via RabbitMQ, deployed on Kubernetes with CI/CD, Prometheus monitoring, and distributed tracing — processing 100K+ task records with sub-200ms P95 API latency.

关键变化：从「我用流行技术做了一个 CRUD 应用」变成了「我用 JD 要求的技术栈解决了数据处理、可扩展性和可观测性的工程问题」。

> 好消息是：这是 entry-level 岗位，JD 写的是 "proficiency in Java or **similar languages**" 和 "**knowledge of** distributed systems"——要求的是基础能力和知识储备，不是多年实战经验。3-6 个月的有方向性学习完全可以补上。

完整的诊断示例可以参考：[docs/08-Deepen-Bullets/example/04-gap-analysis-report-cn.md](docs/08-Deepen-Bullets/example/04-gap-analysis-report-cn.md)

看到了吗？**增强版 Case Study 给你一个可以「讲述」的故事，学习清单给你一条可以「跟着走」的路径，Bullet 对比让你看到终点在哪。**

### 这一步的输入和输出

**输入：**
- 你的 Bullets（简历原文）
- 你的 Case Study（Step 1 的输出，含诚实度标记）
- 一个目标 JD（含公司名称）

**输出：**
- 一份完整的诊断报告（6 个部分：相关性诊断 + Gap 拆解 + 增强版 Case Study + 学习提升清单 + 增强路径优先级 + 增强前后对比），保存为 `gap-analysis-report.md`

**用什么工具：**
- 提示词模板：[docs/prompts/step2-gap-analysis-cn.md](docs/prompts/step2-gap-analysis-cn.md)
- 任何通用 AI 对话工具（ChatGPT、Claude 等）

> **Key Insight:** 这一步的产出是你整个提升过程的地基。增强版 Case Study 给你一个可以「讲述」的故事，学习清单给你一条可以「跟着走」的路径，前后对比让你知道终点长什么样。后续的思想实验、Mock Interview、重写 Bullets——全都建立在这份报告上。花时间打磨它。

---

## 第三步：思想实验——在脑子里把增强版项目「做一遍」

### 这一步要做什么？

到这里，你已经有了：
- Step 1 的 Case Study（你到底做了什么，哪些实，哪些虚）
- Step 2 的诊断报告 `gap-analysis-report.md`（差距在哪，增强版项目长什么样，学什么能补上）

接下来就是这门课**最核心的一步**：**把增强版项目设计里的每一个概念，都在脑子里「做一遍」。**

注意：我们不是要你真的去重写代码。我们要的是——**你能像一个真正做过这些事的人一样，讲清楚每一个技术决策。**

为什么这样有用？

因为面试官不会让你当场写一个消息队列。他会问："你为什么选 RabbitMQ 而不是 Kafka？" "如果消息丢了怎么办？" "你们的监控是怎么搭的？"

**能回答这些问题的人，和真正做过的人，在面试中几乎没有区别。**

而这正是思想实验的目标：通过 AI 引导的深度学习，让你对增强版项目的每一个部分都有「做过」的理解深度。

### 你需要准备 3 个文件

在开始之前，把以下 3 个文件准备好。文件名是模糊匹配的——提示词里引用的名字只是大致叫法，AI 会根据文件内容来识别哪个是哪个，不要求完全一致。

1. **case-study.md** — Step 1 的输出：详细的 STAR Case Study，含诚实度标记
2. **job-description.md** — 你的目标 JD（含公司名称）
3. **gap-analysis-report.md** ⭐ — Step 2 的输出：完整的诊断报告（6 个部分）。**这是最关键的文件**——其中第四部分「学习提升清单」就是这个对话的学习路线图

### 怎么做：使用思想实验提示词

打开这个文件：

> **[docs/prompts/step3-thought-experiment-cn.md](docs/prompts/step3-thought-experiment-cn.md)**

操作步骤：

**Step 3.1：** 开一个新的 AI 对话（ChatGPT、Claude 都可以）

**Step 3.2：** 把上面 3 个文件的内容上传或粘贴进去

**Step 3.3：** 把提示词复制进去，替换 `[方括号]` 里的身份信息

**Step 3.4：** 发送，AI 会开始引导你学习

### AI 会怎么引导你？

这个提示词和前面的不一样。前面的提示词是「你问 AI 答」，**这个提示词是让 AI 主动引导你**。

具体来说，AI 会：

**1. 开场确认**

AI 会先通读所有文件，然后用 2-3 段话总结它的理解：你的项目是什么、核心差距是什么、增强版长什么样、这次对话要学什么。你确认它理解正确后才开始。

**2. 展示学习路线图**

AI 会基于报告第四部分（学习提升清单），列出所有要学的概念，按掌握程度标记：

- 🟢 已掌握——跳过
- 🟡 知道但没实践——需要深入
- 🔴 完全不了解——需要从头学

按分层展示（先核心必做，再加分项，最后理想状态和软技能）。你可以选从哪个开始。

**3. 一个一个概念地教你**

对每个概念，AI 会按这个流程走：

- **大白话解释**——假设你完全不懂，用生活中的比喻讲
- **结合增强版 Case Study 解释**——引用报告第三部分的具体场景，不是通用教程
- **解释不做会怎样**——让你理解价值，不是死记硬背
- **给实现思路**——在你的项目场景下怎么落地
- **检验你的理解**——给你 2-3 个追问（概念题、设计题、面试模拟题）
- **输出 Markdown 学习笔记**——每个概念讲完后，AI 会生成一份结构化的 Markdown 文档，包含概念解释、项目中的应用、实现思路、关键代码。你可以直接保存下来，这就是你的学习产出

**4. 根据你的回答判断**

- 答得好 → 标记 ✅，进入下一个概念
- 答得不好 → 换个角度再解释，直到你真正理解
- 如果暴露了更基础的知识盲点 → 先补基础，再回来

**5. 定期串讲 + 进度更新**

每学完 3-5 个概念，AI 会帮你把学到的东西串起来：这些概念之间是什么关系？在增强版项目中怎么配合？同时更新你的学习进度——已掌握哪些，还剩哪些。

**6. 最终收尾**

全部学完后，AI 会回顾报告第六部分（增强前后对比），确认你能讲清楚增强版 Bullet 背后的每个技术决策，然后做一个 3-5 题的面试模拟。

### 为什么这个提示词要让 AI 主动引导？

因为**你不知道自己不知道什么。**

如果让你自己提问，你大概率会问："什么是 Redis？" 然后得到一个百科式的回答。但你不会想到问："Redis 在我的场景下用 pub/sub 还是用 list 做消息队列更合适？"——因为你不知道有这个区别。

这个提示词的设计就是让 AI 替你问这些「你不知道要问的问题」。它会根据你的项目和 JD，主动把你需要了解的点一个个喂给你。

### 这个对话会很长

这不是 5 分钟能做完的事。根据你的增强版设计有多少个概念，这个对话可能持续 1-2 小时甚至更久。

几个建议：

- **不用一次做完**——可以分几次。在同一个对话里，AI 会记住上下文
- **认真回答 AI 的检验问题**——不要敷衍。这些追问就是在模拟面试，你现在答不好，面试时也答不好
- **遇到不懂的不要跳过**——跟 AI 说"我完全不理解，能从更基础的地方讲起吗？"
- **保存学习笔记**——AI 每讲完一个概念，会输出一份 Markdown 文档。把它保存到 `tmp/notes/` 目录下（比如 `tmp/notes/concept-rabbitmq.md`）。这些笔记就是你的学习产出，后面改简历和面试复习都会用到

### 怎么知道这一步做完了？

退出条件：**你能不看笔记，用自己的话，把增强版项目的每个关键设计决策讲清楚——是什么、为什么选它、怎么实现。**

如果有人问你"你为什么用 RabbitMQ？"，你能回答的不是"因为 JD 要求了"，而是"因为我们的场景需要异步处理任务通知，RabbitMQ 的 routing 机制比 Redis pub/sub 更适合，因为……"

**能说到这个程度，面试官就会认为你真的做过。**

### 这一步的输入和输出

**输入（3 个文件）：**
- `case-study.md` — 详细 Case Study（Step 1 输出）
- `job-description.md` — 目标 JD
- `gap-analysis-report.md` ⭐ — 完整诊断报告（Step 2 输出，6 个部分）

**输出：**
- 每个概念的学习笔记（Markdown 文档），保存在 `tmp/notes/` 目录下（如 `concept-rabbitmq.md`、`concept-kubernetes.md`）
- 更重要的是：**你脑子里对增强版项目的深度理解**

**用什么工具：**
- 提示词模板：[docs/prompts/step3-thought-experiment-cn.md](docs/prompts/step3-thought-experiment-cn.md)
- 任何通用 AI 对话工具（ChatGPT、Claude 等）

> **Key Insight:** 这一步是整个流程的核心。Step 1 让你看清自己，Step 2 让你看清差距，但只有 Step 3 让你**真正学到东西**。你不需要真的花 3-6 个月重做项目——通过思想实验，你可以在几个小时内获得「做过」的理解深度。这不是作弊，这是高效学习。

---

## 第四步：压力测试——用 Mock Interview 检验自己

### 这一步要做什么？

Step 3 是在安全的环境里「学」——AI 耐心地教你、解释给你听、确认你理解了。

但面试不是这样的。

面试是有压力的。面试官不会给你提示，不会换个角度再解释一遍，不会等你查完资料再回答。他问一个问题，你有 30 秒到 1 分钟的时间组织语言，然后用嘴说出来。

**Step 4 就是在模拟这个压力环境。**

AI 会扮演这个 JD 公司的面试官，围绕你的增强版项目进行一场深度技术面试。它会追问、会挖细节、会考察你的设计决策——但不会教你。

答不上来的地方，它会记录下来。面试结束后，你会得到一份「薄弱点清单」。

### Step 3 ↔ Step 4：学和考的循环

这两步是配合使用的：

1. **Step 3（思想实验）**：学习增强版项目中的概念
2. **Step 4（Mock Interview）**：检验你是否真的学会了
3. **拿着薄弱点清单回到 Step 3**：重新学那些 ❌ 的概念
4. **再回到 Step 4**：做下一轮 Mock Interview
5. **重复**，直到所有核心概念都 ✅

**不要指望一轮就全过。** 第一轮暴露的是「完全不懂」的概念，第二轮暴露的是「似懂非懂」的细节，第三轮才是真正的打磨。每一轮你都会变得更强。

### 一个重要的技巧：用语音输入

**强烈建议用手机的语音转文字功能来回答面试问题。**

为什么？因为面试是用嘴说的，不是用键盘打的。

打字的时候你有时间组织语言、删掉重写、查一下资料。但说话没有——你只有几秒钟反应时间，然后就要开口。

很多人学习的时候觉得自己都懂了，但一开口说就乱了。**这个差距只有通过用嘴说来练习才能缩小。**

语音转文字可能不完美（错别字、断句奇怪），但没关系——AI 能理解。重要的是你在练习「用嘴说技术概念」这个能力。

### 你需要准备的文件

只需要 2 个文件（比 Step 3 少一个）：

1. **job-description.md** — 你的目标 JD
2. **gap-analysis-report.md** ⭐ — Step 2 的输出（**这是最关键的文件**）

**为什么不需要上传 Case Study？** 因为真实面试中，面试官只能看到你简历上的几行 Bullets，看不到你的详细项目文档。诊断报告里已经包含了原始 Bullets 和增强版 Case Study——前者是面试官「看到」的，后者是你「学过」的，这就够了。

文件名是模糊匹配的，AI 会根据内容识别。

### 怎么做：使用 Mock Interview 提示词

打开这个文件：

> **[docs/prompts/step4-mock-interview-cn.md](docs/prompts/step4-mock-interview-cn.md)**

操作步骤：

**Step 4.1：** 开一个新的 AI 对话

**Step 4.2：** 上传 2 个文件（JD + 诊断报告）

**Step 4.3：** 复制提示词，替换 `[方括号]` 里的身份信息

**Step 4.4：** 发送，面试开始

### 面试是怎么进行的？

这和 Step 3 的体验完全不同。Step 3 是温和的导师，**Step 4 是认真的面试官**。

**开场：** 面试官让你用 2 分钟介绍你的项目（增强版）。这是练习 elevator pitch 的机会。

**技术深挖：** 面试官会围绕你的学习清单（报告第四部分），一个概念一个概念地考你。重点是：

- 不是问"什么是 X"——而是问"你们项目里 X 是怎么做的？为什么这么选？出了问题怎么办？"
- **会追问 2-3 层**——你回答了第一层，它会基于你的回答继续挖。像真实面试一样
- **不会教你**——答不上来就标记 ❌，跳过，继续下一个。这不是学习环节
- **不会给提示**——不会说"你是不是想说 X？"。真实面试没有提示

**软技能考察：** 1-2 个行为面试题（"Tell me about a time when..."）。

**收尾：** 问你"你有什么问题想问我？"——这也是面试的一部分。

### 随时可以退出

如果你觉得已经暴露了足够多的薄弱点，不需要继续了，随时输入 **"结束面试"** 或 **"exit"**。AI 会立即停止面试，直接输出评估报告。

### 面试结束后：你会得到什么

面试结束后，AI 会输出一份 **Mock Interview 评估报告**，核心内容是：

**薄弱点清单**——对齐报告第四部分的学习提升清单，标注每个概念：
- ✅ 过关——你能讲清楚
- ❌ 需要回去学——标注具体哪里答不上来
- ⏭️ 未考察——这轮没问到

**优先补课建议**——3-5 个最应该先回去学的概念，按紧急程度排序。

**面试技巧反馈**——你的表达方式、回答结构、时间把控等方面的建议。

### 拿到评估报告后怎么办？

1. **看薄弱点清单里的 ❌**——这些就是你还没掌握的概念
2. **回到 Step 3（思想实验）的对话**——告诉 AI："我 Mock Interview 没过的概念是 X、Y、Z，帮我重新讲这几个"
3. **重新学完后，再开一轮 Step 4**——看看这次能不能过
4. **重复**，直到核心必做的概念全部 ✅

### 这一步的输入和输出

**输入（2 个文件）：**
- `job-description.md` — 目标 JD
- `gap-analysis-report.md` ⭐ — 完整诊断报告（Step 2 输出，6 个部分）

**输出：**
- Mock Interview 评估报告（含薄弱点清单），保存到 `tmp/notes/mock-interview-{n}.md`（n 是轮次）
- 薄弱点清单可以直接带回 Step 3 作为补课输入

**用什么工具：**
- 提示词模板：[docs/prompts/step4-mock-interview-cn.md](docs/prompts/step4-mock-interview-cn.md)
- 任何通用 AI 对话工具（ChatGPT、Claude 等）
- 手机语音转文字功能（强烈推荐）

> **Key Insight:** Step 3 和 Step 4 是一个循环——学了就考，考了不会就回去学，学完再考。每一轮你都更强。不要追求一次全过，追求的是每一轮都有进步。当你的核心必做概念全部 ✅ 的时候，你已经准备好面对真实面试了。

---

## 具体例子：用一个软件开发实习生的经历走一遍完整流程

前面讲了四个步骤的流程，可能还是有点抽象。我们来看一个具体的例子——一个 CS 应届生 Alex Chen 在 CloudStep Inc. 做了一段软件开发实习，然后用这四步把这段经历「做深」，对标 IBM Entry-Level Software Developer 的 JD。

这个例子的所有文件都在 [docs/08-Deepen-Bullets/example/](docs/08-Deepen-Bullets/example/) 目录下：

1. **[01-original-bullets.md](docs/08-Deepen-Bullets/example/01-original-bullets.md)** — 原始简历 Bullets（Step 1 的输入）
2. **[02-case-study-cn.md](docs/08-Deepen-Bullets/example/02-case-study-cn.md)** — 详细的 STAR Case Study + 诚实度标记（Step 1 的输出）
3. **[03-job-description.md](docs/08-Deepen-Bullets/example/03-job-description.md)** — IBM Entry-Level SDE 的 JD（Step 2 的输入之一）
4. **[04-gap-analysis-report-cn.md](docs/08-Deepen-Bullets/example/04-gap-analysis-report-cn.md)** — 完整的 Gap 诊断 + 增强版项目设计报告（Step 2 的输出，Step 3/4 的核心输入）

你可以打开这些文件，对照前面讲的四个步骤，看看每一步的输入是什么、输出是什么、AI 实际产出了什么内容。读完你会对整个流程有一个非常具象的理解。

---

## 导师寄语

你可能已经注意到了：我们这节课，**没有让你真的去写代码、搭项目、部署服务。**

我们做的事情，是把「提升一段项目经历」这个原本模糊的、可能需要 3-6 个月的过程，**拆成了 4 个清晰的步骤**——诚实审计、Gap 诊断、思想实验、压力测试。然后在每一步里，用 AI 作为工具来加速执行。

**这才是真正重要的事情。**

AI 的能力是把抽象的问题具象化——你给它一个提示词，它能帮你生成报告、教你概念、模拟面试。但 AI 做不到的事情是：**定义这个过程本身。**

是谁决定了要先做诚实审计？是谁设计了 Gap 诊断的 6 个部分？是谁想到了思想实验和 Mock Interview 要形成循环？不是 AI。是一个**思考者**，把一个复杂的问题拆解成了可操作的步骤。

**学会定义过程，比学会使用工具重要得多。**

在 AI 时代，工具会越来越强、越来越好用。但能够站在更高的层面，看清楚一个问题的本质，然后把它拆解成一系列清晰的步骤——这个能力是你的，是 AI 替代不了的。

而且，因为我们的方法是基于你**已有的**项目经历，不是空中楼阁从头编造——你有根基、有上下文、有真实的体验可以调用。所以学起来自然、快，不费劲。这就是为什么 3-6 个月的提升可以压缩到几个小时的思想实验：不是因为你走了捷径，而是因为你本来就有基础，只是需要一个系统的方法来把它做深。

**去练吧。从你最想提升的那段经历开始。**

---

## 快速参考

### 四步流程一览

| 步骤 | 做什么 | 输入 | 输出 | 提示词 |
|------|--------|------|------|--------|
| Step 1 | 诚实审计 | 简历 Bullets | `case-study.md`（STAR + 诚实度标记） | "Create Your Self Assessment Interview Tool" 模块 |
| Step 2 | Gap 诊断 + 增强版设计 | Bullets + Case Study + JD | `gap-analysis-report.md`（6 部分诊断报告） | [step2-gap-analysis-cn.md](docs/prompts/step2-gap-analysis-cn.md) |
| Step 3 | 思想实验 | Case Study + JD + 诊断报告 | 学习笔记（每个概念一份 Markdown） | [step3-thought-experiment-cn.md](docs/prompts/step3-thought-experiment-cn.md) |
| Step 4 | Mock Interview | JD + 诊断报告 | 评估报告（薄弱点清单） | [step4-mock-interview-cn.md](docs/prompts/step4-mock-interview-cn.md) |

### 文件保存建议

```
your-project/
  case-study.md              ← Step 1 输出
  job-description.md         ← 目标 JD
  gap-analysis-report.md     ← Step 2 输出（最关键的文件）
  tmp/notes/
    concept-xxx.md           ← Step 3 的学习笔记
    mock-interview-1.md      ← Step 4 的评估报告
    mock-interview-2.md      ← 第二轮评估报告
```

### Step 3 ↔ Step 4 循环

```
Step 3（学） → Step 4（考） → 看薄弱点 → 回到 Step 3 补课 → 再来一轮 Step 4 → 重复直到 ✅
```
