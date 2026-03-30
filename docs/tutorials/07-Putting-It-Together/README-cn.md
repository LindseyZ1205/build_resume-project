# 把所有内容串起来

> 这是「用 AI 构建你的简历」系列课程的第七节。你已经学完了理论，练习了工具——现在是时候把所有东西组装成一个完整的、模块化的简历系统。

## 课程导读

让我们退一步，看看全貌。

在过去的六节课里，你学了：
- 美国公司的招聘流程是怎么运作的（第 1-2 课）
- 不同职业阶段的简历怎么写（第 3-4 课）
- 怎么用 AI 工具写 Summary 和 Bullets（第 5-6 课）

现在，是时候把这些东西串起来了。

**这门课的目标从来不是写一份简历，而是建立一个系统。**

一个这样的系统：
- 你的每段经历都是可复用的模块
- 你的定位可以根据岗位灵活调整
- 针对任何工作定制简历只需要几分钟，而不是几小时

这节课告诉你所有的部分是怎么连接在一起的——以及以后怎么持续使用它们。

---

## 学习目标

学完这节课，你会理解：

1. **完整的工作流**——从原始素材到定制简历
2. **模块化简历系统**——Summary + Bullets 如何组合出任何申请需要的版本
3. **什么时候用哪个工具**——Writer 用来创建，Reviewer 用来优化
4. **如何维护和迭代**——你的简历随着你的成长而进化

---

## 全局视角：你建立了什么

### 真正重要的两件事

简历有很多部分，但真正决定你能不能拿到面试的只有两个：

1. **Summary**（2 行）——让人想继续看下去
2. **Bullets**（你的经历）——让人想面试你

其他的——Education、Skills、格式——都是辅助材料。Summary 吸引他们；Bullets 证明你的价值。

### 模块化思路

不要把简历当成一份整体的文档，而是把它拆成可复用的模块：

```
你的简历 = Summary（定位） + Bullets（证据）
```

- **多个 Summary** 对应不同的 Job Family（Backend、Data、ML 等）
- **通用 Bullets** 对应每个项目/经历
- **微调版 Bullets** 针对特定公司

排列组合。任意 Summary + 任意 Bullets = 一份定制简历。

---

## 设置：创建你的项目结构

在使用任何 AI 工具之前，先设置好你的工作空间。在你自己的 GitHub 仓库里创建这些目录：

```
your-resume-project/
├── profile/
│   ├── resume.md                 # 你的背景信息（详细写，乱一点没关系）
│   └── case-studies/             # 每个项目一个文件（STAR 格式）
│       ├── project-a.md
│       ├── internship-x.md
│       └── ...
├── resume/
│   ├── summary/                  # AI 生成的 Summary（按方向命名）
│   │   ├── backend.md
│   │   ├── data-engineer.md
│   │   └── ...
│   └── bullets/                  # AI 生成的 Bullets（按项目命名）
│       ├── project-a.md
│       ├── internship-x.md
│       └── ...
└── application/
    └── job-description.md        # 当前目标 JD（用于微调）
```

**这个目录结构需要你自己创建。** AI 工具会到这些位置找文件。

---

## 第零步：准备你的原始素材

**这是所有事情的前提。**

在任何 AI 工具能帮你之前，它需要信息。你输出的质量完全取决于你输入的质量。

### 你的简历/背景信息

把你的基本信息放到 `profile/resume.md`：
- 教育背景（学校、毕业时间、GPA 如果不错的话）
- 工作经历（公司、职位、时间）
- 技术栈
- 其他相关背景

这不需要写得很漂亮。这是给 AI 看的背景信息，不是最终文档。

### 你的 Case Study

对于每个项目、实习或工作经历，在 `profile/case-studies/` 里写一个详细的 Case Study。

用 STAR 格式，但要写深入：
- **Situation**：背景是什么？存在什么问题？
- **Task**：你具体负责什么？
- **Action**：你做了什么？用了什么技术？做了什么决策？遇到了什么挑战？
- **Result**：结果是什么？有没有数据？有没有影响？

**关键点**：这不是你面试时讲的那个精炼版本。这是原始的、详细的版本——每一个技术决策、每一个挑战、每一个你能记得的数字。AI 会帮你提炼。

### "Fake It Until You Make It"

有一个项目还没做完，但你知道做完以后会是什么样子？

那就先把 Case Study 写出来。描述你在做什么、用什么技术、预期的结果。等你真正做完了，再更新文档。

这让你可以为还在进行中的项目提前准备简历素材。

---

## 第一步：写你的 Summary

有了背景信息和 Case Study，先从 Summary 开始。

### 使用 `/summary-writer`

```
/summary-writer

这是我的材料：
- Resume: profile/resume.md
- Case Studies: profile/case-studies/
```

AI 会：
1. 读取你的背景
2. 建议 2-4 个可能的定位方向
3. 问你问题来明确你的目标
4. 为你选择的方向起草一个 Summary
5. 保存到 `resume/summary/{方向}.md`

### 写多个 Summary

不要只写一个。写 2-3 个针对不同方向的 Summary：

- 一个针对创业公司（Ownership、快速交付、身兼多职）
- 一个针对产品导向的岗位（用户影响、产品思维）
- 一个针对技术深度岗位（系统、规模、基础设施）

同一个人。不同的角度。每个 Summary 打开一组不同的机会。

### 使用 `/summary-reviewer` 来打磨

写完之后，用一个真实的 JD 来测试你的 Summary：

```
/summary-reviewer

- Summary: resume/summary/backend.md
- Resume: profile/resume.md
- JD: application/job-description.md
```

Reviewer 扮演一个挑剔的面试官。它会告诉你哪里弱、哪里不可信、哪里和 JD 不匹配。用这些反馈来迭代。

**小技巧**：刚开始的时候，多用 Reviewer。它会教你什么是好的 Summary。慢慢地，你会把这种判断力内化，以后就不需要它那么多了。

---

## 第二步：写你的 Bullets

有了 Summary 之后，为每段经历写 Bullets。

### 使用 `/bullet-writer`

```
/bullet-writer

这是我的材料：
- Summary: resume/summary/backend.md
- Resume: profile/resume.md
- Case Study: profile/case-studies/project-a.md
```

AI 会：
1. 确认你的定位（从你的 Summary）
2. 识别这个项目展示了什么核心能力
3. 起草 2-4 条 Bullets，遵循 Action + Technical Detail + Impact 公式
4. 和你迭代措辞、数字、强调重点
5. 保存到 `resume/bullets/{项目名}.md`

### 为每段经历写 Bullets

过一遍你的每个 Case Study：
- 每段实习
- 每份工作
- 每个重要项目

最后，`resume/bullets/` 里应该有你可能放到简历上的每段经历的文件。

### 针对特定 JD 使用 `/bullet-reviewer`

当你瞄准一个特定的公司时：

```
/bullet-reviewer

- Summary: resume/summary/backend.md
- Resume: profile/resume.md
- Bullets: resume/bullets/project-a.md
- JD: application/job-description.md
```

Reviewer 会给你 Before/After 建议——换哪些关键词、强调什么、解决什么 Gap。

**80/20 法则**：Writer 产出通用的高质量 Bullets（80% 的工作）。Reviewer 针对特定 JD 微调（20%）。不要为每个申请都过度定制——只针对你真正想去的公司。

---

## 第三步：组装你的简历

现在你有了：
- 2-3 个 Summary 在 `resume/summary/`
- 每段经历的 Bullets 在 `resume/bullets/`

组装简历就是复制粘贴。

### 对于大多数申请

1. 选择和岗位匹配的 Summary
2. 从你的收藏里选择相关的 Bullets
3. 加上 Education 和 Skills
4. 粘贴到你的简历模板里

搞定。几分钟就能产出一份定制简历。

### 对于目标公司

1. 选择匹配的 Summary
2. 把你的 Bullets 用 `/bullet-reviewer` 跑一遍
3. 应用 Before/After 建议
4. 组装定制版简历

多花一点时间，但对于你真正想去的公司是值得的。

---

## 完整工作流（可视化总结）

```
┌─────────────────────────────────────────────────────────────────┐
│                       你的简历系统                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   原始素材                           AI 工具                      │
│   ────────                           ───────                    │
│   profile/resume.md           ──►    /summary-writer            │
│   profile/case-studies/*      ──►    /bullet-writer             │
│                                             │                   │
│                                             ▼                   │
│                                                                 │
│   模块化组件                                                      │
│   ──────────                                                    │
│   resume/summary/backend.md                                     │
│   resume/summary/data.md                                        │
│   resume/bullets/project-a.md                                   │
│   resume/bullets/internship-x.md                                │
│                                             │                   │
│                                             ▼                   │
│                                                                 │
│   组装（任意组合）                                                 │
│   ────────────────                                              │
│   Summary (backend) + Bullets (A, X) = Backend 简历              │
│   Summary (data) + Bullets (A, Y) = Data 简历                    │
│                                             │                   │
│                                             ▼                   │
│                                                                 │
│   微调（可选）                                                    │
│   ──────────                                                    │
│   application/job-description.md  ──►  /bullet-reviewer         │
│                                        /summary-reviewer        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 要记住的核心原则

### 1. 输入质量决定输出质量

AI 不能凭空编造你的经历。你的 Case Study 越详细，你的 Bullets 越好。垃圾进，垃圾出。

### 2. 定位先行

永远先写 Summary 再写 Bullets。你的 Summary 定义了你的定位；你的 Bullets 必须支撑这个定位。

### 3. 先通用，后具体

写适用于整个 Job Family 的通用 Bullets。只有针对特定公司时才微调。不要过度定制。

### 4. Reviewer 是老师

刚开始的时候多用 `/summary-reviewer` 和 `/bullet-reviewer`。它们会告诉你 Hiring Manager 关心什么。慢慢地，你会把这种判断力内化。

### 5. 你的简历永远不会"完成"

当你有了新的经历，添加新的 Case Study 和 Bullets。当你的定位变化，写新的 Summary。系统随着你成长。

---

## 你达成了什么

如果你完成了所有课程和作业，你现在有：

- [ ] 一个 `profile/` 目录，里面有你的背景信息和 Case Study
- [ ] 2-3 个针对不同方向的 Summary
- [ ] 每段关键经历的 Bullets
- [ ] 熟悉 Writer 和 Reviewer 工具的使用
- [ ] 一个可重复使用的、能产出定制简历的系统

**这不只是一份简历。这是一个简历引擎。**

---

## 往后怎么做

### 当你申请工作时

1. 找到一个你感兴趣的 JD
2. 选择匹配的 Summary
3. 选择相关的 Bullets
4. （可选）如果是目标公司，用 Reviewer 微调
5. 组装并投递

### 当你有新的经历时

1. 为新的经历写一个 Case Study
2. 用 `/bullet-writer` 处理它
3. 把新的 Bullets 加入你的收藏

### 当你的目标改变时

1. 为新的方向写一个新的 Summary
2. 你现有的 Bullets 可能还能用——只需要和新的 Summary 搭配
3. 或者创建新的 Bullets 来更好地支撑新的定位

---

## 导师寄语

大多数人把写简历当成一次性的任务。他们写一份简历，用几个月，然后在需要投递时恐慌地更新。

这是反的。

**你的简历是一个活的系统。** 它应该随着你的成长而进化。你完成的每个项目都是一个新的 Case Study。你发展的每个技能都是一个潜在的新角度。每次求职都教会你什么内容能打动雇主。

你学到的工具和工作流不只是为了现在——它们是为了你的整个职业生涯。六个月后，当你完成了那个大项目，你会确切地知道怎么把它变成有说服力的 Bullets。两年后，当你瞄准一种不同的岗位，你会知道怎么重新定位你同样的经历。

这才是真正的价值。不是一份简历。是一个能产出简历的系统。

去用它吧。

---

## 快速参考

**项目结构：**
```
profile/resume.md              # 你的背景
profile/case-studies/*.md      # 详细的项目描述
resume/summary/*.md            # 生成的 Summary
resume/bullets/*.md            # 生成的 Bullets
application/job-description.md # 当前目标 JD
```

**工具：**
```
/summary-writer    # 创建 Summary
/summary-reviewer  # 用 JD 评估 Summary
/bullet-writer     # 创建 Bullets
/bullet-reviewer   # 针对特定 JD 微调 Bullets
```

**工作流：**
1. 准备原始素材（profile + case studies）
2. 写 2-3 个方向的 Summary
3. 为每段经历写 Bullets
4. 组装：Summary + Bullets = 定制简历
5. 对目标公司用 Reviewer 微调
