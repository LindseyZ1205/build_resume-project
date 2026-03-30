# 用 AI 写出你的 Experience Bullets

> 这是「用 AI 构建你的简历」系列课程的第六节。我们要用 AI 帮你把项目经历转化成高质量的 Bullet Points——简历里最核心的部分。

## 课程导读

简历的核心是什么？

不是 Summary，不是 Skills，不是 Education——是你的 **Experience Bullets**。

当 Hiring Manager 扫过你的 Summary 决定继续看的时候，他接下来要看的就是 Bullets。他在找答案：

- 这个人做了什么？
- 做的事情有什么结果？
- 他的技术能力够用吗？
- 他能解决我的问题吗？

这些问题的答案，全都在你的 Bullets 里。

**Summary 负责让人想继续看，Bullets 负责让人想面试你。**

这节课，我们用 AI 帮你把每一段经历转化成让 Hiring Manager 想面试你的 Bullet Points。

---

## 学习目标

学完这节课，你会掌握：

1. **使用 `/bullet-writer` 命令**——把项目 Case Study 转化成适用于整个 Job Family 的高质量 Bullets
2. **使用 `/bullet-reviewer` 命令**——针对特定 JD，让 AI 扮演 Hiring Manager 帮你微调 Bullets
3. **两个工具协作的工作流**——一个写通用版，一个针对具体岗位微调
4. **理解「围绕人设写 Bullet」的核心逻辑**——同一个项目，不同人设写出完全不同的 Bullets

---

## 为什么 Bullet 写作这么难？

### 问题一：写得太虚

> ❌ "Improved system performance significantly."

这句话告诉读者什么？什么都没有。改进了多少？从什么到什么？用什么方法？

### 问题二：用词不当

> ❌ 应届生写 "Spearheaded the entire backend architecture..."

"Spearheaded"、"Architected"、"Pioneered" 这些词暗示的是 Tech Lead 的工作。应届生用这些词，Hiring Manager 会怀疑你简历上其他内容的真实性。

### 问题三：技术堆砌

> ❌ "Used React, Node.js, MongoDB, Redis, Docker, Kubernetes, AWS."

好，你用了这些技术。所以呢？你用它们做了什么？它们在系统里分别扮演什么角色？

### 问题四：只写职责，不写成就

> ❌ "Responsible for maintaining the payment system."

这是 Job Duty，不是 Achievement。每个在这个岗位的人都要维护支付系统。关键是：**你**维护的结果是什么？

### 问题五：不可验证的数字

> ❌ "Improved performance by 500%."

面试官会追问：从什么到什么？怎么测量的？回答不上来，这个数字就变成 Red Flag。

---

## 核心概念：围绕「人设」写 Bullet

在开始写 Bullet 之前，有一个核心概念必须理解：

**同一个项目，不同的人设会写出完全不同的 Bullets。**

假设你做了一个全栈项目，涉及前端、后端、数据库、部署。

- **如果你的人设是 Frontend Engineer**：Bullets 会强调 UI/UX、React/Vue、性能优化、用户体验
- **如果你的人设是 Backend Engineer**：Bullets 会强调 API 设计、系统架构、可扩展性、可靠性
- **如果你的人设是 Data Engineer**：Bullets 会强调数据管道、存储方案、数据处理规模

**同一个项目，三种完全不同的 Bullets。**

这就是为什么 `/bullet-writer` 需要你先有 Summary——Summary 定义了你的人设（Job Family），Bullets 要围绕这个人设来写。

---

## 我们的解决方案：两个 AI Skill 的协作

| Skill | 作用 | 需要 JD？ | 输出 |
|-------|------|----------|------|
| **bullet-writer** | 写出高质量、适用于整个 Job Family 的通用 Bullets | 不需要 | "母版" Bullets |
| **bullet-reviewer** | 针对特定 JD 进行微调优化 | 需要 | 针对 JD 的微调版 |

### 为什么要分成两个？

因为求职是**一对多**的过程：

- 你可能要投 50+ 个岗位
- 但不可能为每个岗位重写所有 Bullets

策略是：

1. **先用 `bullet-writer` 写出"母版" Bullets**
   - 适用于整个 Job Family（比如 Backend Engineer 相关的所有岗位）
   - 质量已经很高，可以直接使用

2. **再用 `bullet-reviewer` 针对特定 JD 微调**
   - 当你投特别想去的公司时
   - Reviewer 站在这个岗位的 Hiring Manager 角度
   - 告诉你可以换哪几个词、强调哪个重点

**80% 的工作由 Writer 完成，20% 的微调由 Reviewer 完成。**

---

## 前置准备

### 1. Summary（人设定位）

你应该已经有了 Summary，保存在 `resume/summary/` 目录下。

如果还没有，先用 `/summary-writer` 创建。**Bullets 必须围绕人设来写**，没有人设就没有方向。

### 2. Resume（基本信息）

`profile/resume.md` 应该有你的基本信息。主要用来判断你是应届生还是有经验者——这影响用词风格。

### 3. Case Study（项目详情）

**这是最重要的输入。**

不要只给 AI 简历上的几行描述。要给它详细的 Case Study：

- **Situation**：项目背景是什么？为什么要做？
- **Task**：你具体负责什么？角色是什么？
- **Action**：做了哪些事？用了什么技术？怎么解决的问题？
- **Result**：产生了什么结果？有没有可量化的数据？

写得越详细，AI 越能帮你提炼亮点。

**Case Study 是给 AI 看的，不是给面试官看的。** 可以写得很啰嗦、很琐碎——AI 会帮你提炼精华。

---

## 第一步：用 bullet-writer 写通用 Bullets

### 这个工具是什么

`/bullet-writer` 是交互式的 AI 助手。工作流程：

1. **读取 Summary**——确认你的人设（Job Family）
2. **读取 Resume**——确认经验水平
3. **接收 Case Study**——理解项目详情
4. **识别核心能力**——这个项目展示了什么可迁移的能力？
5. **起草初版 Bullets**——3-5 条，遵循 Action + Technical Detail + Impact 公式
6. **多轮迭代**——根据反馈调整措辞、数字、强调重点
7. **保存结果**——存到 `resume/bullets/` 目录

### 怎么用

虽然直接打 `/bullet-writer` 很简单，但我更推荐**明确提供文件路径**：

```
/bullet-writer

请帮我写 Bullets，这是我的材料：
- Summary: resume/summary/backend.md
- Resume: profile/resume.md
- Case Study: profile/case-studies/my-project.md
```

这样 AI 可以直接读取正确的文件，不会搞混或遗漏。

### 关于「核心能力」

这是 Writer 和普通润色工具的关键区别。

在写 Bullet 之前，AI 会问你：这个项目展示了哪些**可迁移的核心能力**？

**为什么这一步重要？**

没有核心能力聚焦的 Bullet，只是在描述你做了什么事。
有核心能力聚焦的 Bullet，是在证明你具备什么价值。

### 关于用词

Writer 会根据经验水平选择合适的动词：

**应届生适用：**
- Built, Developed, Implemented, Designed
- Created, Optimized, Automated, Integrated

**有经验者可以用（如果确实做了）：**
- Led, Owned, Drove, Architected
- Mentored, Established, Scaled

如果你是应届生但用了过强的词，AI 会提醒你调整。

### 关于 Impact 数字

Writer 会问：

> "这个数字你能在面试中解释清楚吗？"

如果不能，要么换一个你能解释的数字，要么用规模/复杂度来描述 Impact。

**没有数字也可以有 Impact**——描述项目的规模、复杂度、用户量都可以。

### 关于长度

Writer 会提醒你把 Bullets 粘贴到简历文档中检查长度。每条应该在 1-2 行内。

### 输出位置

```
resume/bullets/{项目名称}.md
```

---

## 第二步：用 bullet-reviewer 针对特定 JD 微调

### 这个工具是什么

`/bullet-reviewer` 模拟 Hiring Manager。

它不是来"评判"你的 Bullets——你的 Bullets 通过 Writer 已经很好了。

它的工作是：**针对这个特定的 JD，怎么微调能让 Hiring Manager 更想面试你？**

### 怎么用

同样推荐**明确提供文件路径**：

```
/bullet-reviewer

请帮我针对这个 JD 微调 Bullets：
- Summary: resume/summary/backend.md
- Resume: profile/resume.md
- Bullets: resume/bullets/my-project.md
- Job Description: application/job-description.md
```

### 它会做什么

1. **分析 JD**：提取 Must-Have、Nice-to-Have、以及"字里行间"的要求
2. **6 秒快速扫描**：给出第一印象
3. **逐条微调建议**：用 Before/After 对比给出具体修改建议
4. **技能迁移分析**：你的 A 经验如何对应他们要的 B
5. **Gap 分析**：JD 要求了但 Bullets 没体现的内容

### 反馈风格

Reviewer 扮演 Hiring Manager，直接给你具体的 Before/After 建议，不是空泛的评价。

---

## 两个工具的协作流程

1. **用 Writer 写完所有项目的 Bullets**
   - 一个项目一个项目地写
   - 每个项目 2-4 条 Bullets
   - 保存到 `resume/bullets/`

2. **组装通用简历**
   - Summary + Bullets + Education + Skills
   - 可以直接用来投大多数岗位

3. **遇到特别想去的公司，用 Reviewer 微调**
   - 把 JD 放进 `application/job-description.md`
   - 根据 Before/After 建议调整
   - 得到针对这个岗位的定制版

**建议开两个 Terminal 窗口**：一个跑 Writer，一个跑 Reviewer。Writer 写完的 Bullets 可以直接让 Reviewer 评估。

---

## 最终产出

```
project/
├── profile/
│   ├── resume.md                 # 背景信息
│   └── case-studies/             # Case Study 文件
├── resume/
│   ├── summary/
│   │   └── {direction}.md        # 人设定位
│   └── bullets/
│       └── {project-name}.md     # 项目 Bullets
└── application/
    └── job-description.md        # 当前目标 JD
```

你的简历就是 Summary + Bullets 的排列组合。

---

## 课程作业

这节课的作业：

1. **找一个你最得意的经历**（项目、实习、工作经历都可以）

2. **用 `/bullet-writer` 写出 Baseline Bullets**
   - 2-3 条 Bullets
   - 这是适用于整个 Job Family 的通用版

3. **找一个你想投的 Job Description**

4. **用 `/bullet-reviewer` 写出 Fine-Tuned Bullet**
   - 针对这个 JD 微调后的版本
   - 至少 1 条体现 Before/After 变化的 Bullet

5. **提交作业**：在任务卡片下留言，包含以下内容：
   - 你的 Summary
   - Baseline Bullets（2-3 条）
   - Job Description（链接或内容）
   - Fine-Tuned Bullet（至少 1 条）

导师会根据你的提交给出反馈。

---

## 关键洞察

**第一，Bullet 是简历的证据。** Summary 让人想继续看，Bullet 让人想面试你。

**第二，围绕人设写 Bullet。** 同一个项目，不同人设写出不同的 Bullets。先确定人设，再写 Bullet。

**第三，两个 Skill 分工明确。** Writer 写通用高质量版（80%），Reviewer 针对特定 JD 微调（20%）。

**第四，Impact 数字必须可验证。** 面试官追问答不上来，这个数字会变成 Red Flag。

**第五，用词要匹配经验水平。** 应届生用 Built/Developed，有经验者才能用 Led/Architected。

**第六，效率很重要。** 先写完所有通用版，只对重点公司做微调。

---

## 导师寄语

很多人写 Bullet 的时候，只想着"把我做的事情列出来"。

但 Hiring Manager 看 Bullet 的时候，他想的是"这个人能帮我解决问题吗"。

这是两个完全不同的视角。

**好的 Bullet 不是在描述你做了什么，而是在证明你能做什么。**

AI 可以帮你把"我做了什么"转化成"我能做什么"。但你要给它足够的素材（详细的 Case Study），你要和它多轮迭代（别指望一次完美），你要最终自己判断（AI 只是工具）。

祝你写出让 Hiring Manager 想面试你的 Bullets。

---

## 快速参考

**写 Bullets：**
```
/bullet-writer

请帮我写 Bullets：
- Summary: resume/summary/{direction}.md
- Resume: profile/resume.md
- Case Study: {你的 case study 路径}
```

**针对 JD 微调：**
```
/bullet-reviewer

请帮我微调 Bullets：
- Summary: resume/summary/{direction}.md
- Resume: profile/resume.md
- Bullets: resume/bullets/{project}.md
- Job Description: application/job-description.md
```

**核心公式：**
```
Action + Technical Detail + Measurable Impact
```

**应届生动词：** Built, Developed, Implemented, Designed, Created, Optimized

**有经验者动词：** Led, Owned, Drove, Architected, Mentored, Scaled
