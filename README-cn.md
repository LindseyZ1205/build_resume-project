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

简历上的 Bullets 通常是高度压缩的——一行话概括几周甚至几个月的工作。压缩的过程中，有些东西被省略了，有些被美化了，有些……说实话，可能是吹牛。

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

<!-- TODO: 第二步：Gap 诊断——你的经历离 JD 有多远 -->

<!-- TODO: 第三步：深度复盘——如果再给你 3-6 个月 -->

<!-- TODO: 第四步：思想实验——在脑子里把项目「做一遍」 -->

<!-- TODO: 第五步：压力测试——用 Mock Interview 检验自己 -->

---

<!-- TODO: 导师寄语 -->

<!-- TODO: 快速参考 -->
