# 让你的简历经历「坐实」——用 AI 深度复盘，把项目做到你够得着的高度

> 这是「用 AI 构建你的简历」系列课程的第八节。你已经会写 Bullets 了——但如果你的经历本身不够扎实，Bullets 写得再好也撑不住面试。这节课教你用 AI 复盘和拔高你的项目经历，让每一条 Bullet 都有底气。

<!-- TODO: 课程导读 -->

<!-- TODO: 学习目标 -->

<!-- TODO: 前置准备 -->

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
- 一份详细的 STAR Case Study 文档，保存在 `profile/case-studies/{project-name}-audit.md`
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

> **[docs/prompts/gap-analysis-cn.md](docs/prompts/gap-analysis-cn.md)**

这个提示词会让 AI 帮你做三件事：

**第一件：相关性诊断**

AI 会判断你的这段经历和 JD 的匹配程度——哪些直接相关、哪些间接相关、哪些不相关。你会得到一个总体判断：这段经历放到简历上投这个岗位，到底够不够格。

> 注意：起码要「一般相关」才值得继续。如果 AI 告诉你「基本不相关」，说明你应该换一段经历来匹配这个 JD，或者换一个和你经历更匹配的 JD。

**第二件：Gap 拆解**

AI 会列出你和 JD 之间的差距：
- JD 要求了但你完全没做过的
- JD 要求了但你只是浅尝辄止的
- JD 字里行间暗示但没有明确写出来的

每个 Gap 都会解释为什么这个能力对这个岗位重要。

**第三件：增强版项目设计**

这是最有价值的部分。AI 会假设一个在这个岗位上工作了 3-5 年的资深工程师来做你的项目：

- 他会怎么重新设计？
- 架构上会有什么不同？
- 会用到哪些你目前不会的技术？

但有一个重要的约束：**增强版必须是你 3-6 个月内够得着的高度。** 不是让你做一个完全不现实的东西。

输出会分成三层：
- **核心必做**（3-5 项）——覆盖 JD 的 Must-Have
- **加分项**（2-3 项）——覆盖 JD 的 Nice-to-Have
- **理想状态**（1-2 项）——时间充裕可以挑战的方向

### 具体操作步骤

**Step 2.1：** 找到一个你想申请的 JD，保存到 `application/job-description.md`

**Step 2.2：** 打开 [docs/prompts/gap-analysis-cn.md](docs/prompts/gap-analysis-cn.md)，把提示词复制到一个新的 AI 对话中（ChatGPT、Claude 都可以）

**Step 2.3：** 把 `[方括号]` 里的内容替换成你自己的信息：
- 你的身份
- 你的 Bullets（简历原文）
- 你的 Case Study（Step 1 的输出）
- 目标 JD（包含公司名称）

**Step 2.4：** 发送提示词，等待 AI 的诊断报告

**Step 2.5：** 把 AI 输出的诊断报告保存到 `tmp/notes/gap-analysis-{project-name}.md`

### 拿到报告之后

不要拿到报告就关掉对话。**这个对话是可以继续的。**

你可以追问：
- "核心必做的第 X 项，我完全没接触过，你能给我一个学习路线吗？"
- "你说的这个架构改进，能用更简单的语言解释一下吗？"
- "如果我只有 1 个月时间，应该优先做哪些？"
- "你说要用 Redis 做缓存，能给我一个具体的例子吗？"

**追问到你觉得你理解了每一项为止。** 不懂的概念、不熟的技术，全都在这个对话里问清楚。

### 用 CloudStep 的例子来看

假设你拿着 CloudStep 的任务管理平台经历，去匹配一个 mid-level Backend Engineer 的 JD，AI 可能会给你这样的诊断：

**相关性：一般相关**
- 直接相关：RESTful API 设计、PostgreSQL、CI/CD pipeline
- 间接相关：全栈经验说明你理解系统全貌
- 不太相关：React 前端部分对 Backend 岗位帮助有限

**Gap 拆解：**
- JD 要求 "experience with message queues" → 你没做过消息队列
- JD 要求 "monitoring and observability" → 你没有任何监控
- JD 暗示需要 "handle high traffic" → 你的项目只有 50 个用户

**增强版核心必做：**
- 加入消息队列（比如用 Redis 或 RabbitMQ 处理异步任务通知）
- 加入基础监控（logging, metrics, error tracking）
- 做一次压力测试，证明系统能处理更大的并发
- ……

看到了吗？**这就是从「一般相关」到「强相关」的路径。**

### 这一步的输入和输出

**输入：**
- 你的 Bullets（简历原文）
- 你的 Case Study（Step 1 的输出，含诚实度标记）
- 一个目标 JD（含公司名称）

**输出：**
- 一份 Gap 诊断 + 增强版项目设计报告，保存在 `tmp/notes/gap-analysis-{project-name}.md`

**用什么工具：**
- 提示词模板：[docs/prompts/gap-analysis-cn.md](docs/prompts/gap-analysis-cn.md)
- 任何通用 AI 对话工具（ChatGPT、Claude 等）

> **Key Insight:** 这一步的价值不只是「知道差距」，而是拿到一个**可执行的提升清单**。你不需要猜「我应该学什么」——AI 会基于 JD 告诉你具体要补什么、怎么补、为什么要补。你要做的是在对话中把每一项都问清楚。

<!-- TODO: 第四步：思想实验——在脑子里把项目「做一遍」 -->

<!-- TODO: 第五步：压力测试——用 Mock Interview 检验自己 -->

---

<!-- TODO: 导师寄语 -->

<!-- TODO: 快速参考 -->
