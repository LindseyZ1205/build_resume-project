# Writing Experience Bullets with AI

> Lesson 6 of the "Build Your Resume with AI" series. Transform your project experiences into high-impact bullet points—the most critical part of any resume.

## Introduction

What's the heart of your resume?

Not the Summary. Not Skills. Not Education. It's your **Experience Bullets**.

When a Hiring Manager scans past your Summary and decides to keep reading, they're looking at your bullets. They're asking:

- What did this person actually do?
- What results did they deliver?
- Do they have the technical chops?
- Can they solve my problems?

Your bullets answer all of these questions.

**Your Summary gets them to keep reading. Your bullets get you the interview.**

In this lesson, you'll use AI to turn each experience into bullet points that make Hiring Managers want to talk to you.

---

## Learning Objectives

By the end of this lesson, you'll be able to:

1. **Use `/bullet-writer`** — Transform project case studies into high-quality bullets for your entire Job Family
2. **Use `/bullet-reviewer`** — Fine-tune bullets for specific job descriptions with a Hiring Manager's perspective
3. **Master the two-tool workflow** — One creates universal bullets, one tailors for specific roles
4. **Understand positioning-first bullets** — The same project written completely differently for different career directions

---

## Why Bullet Writing Is So Hard

### Problem 1: Too Vague

> ❌ "Improved system performance significantly."

What does this tell the reader? Nothing. By how much? From what to what? Using what method?

### Problem 2: Wrong Verb Choices

> ❌ A new grad writing "Spearheaded the entire backend architecture..."

Words like "Spearheaded," "Architected," and "Pioneered" signal Tech Lead-level work. When a new grad uses them, Hiring Managers start questioning everything else on the resume.

### Problem 3: Technology Dumping

> ❌ "Used React, Node.js, MongoDB, Redis, Docker, Kubernetes, AWS."

Great, you touched these technologies. So what? What did you actually build with them? What role did each one play?

### Problem 4: Duties Instead of Achievements

> ❌ "Responsible for maintaining the payment system."

This is a job duty, not an achievement. Everyone in that role maintains the payment system. The question is: what did **you** accomplish while doing it?

### Problem 5: Unverifiable Numbers

> ❌ "Improved performance by 500%."

An interviewer will ask: from what to what? How did you measure it? If you can't answer confidently, this number becomes a red flag.

---

## Core Concept: Bullets Follow Your Positioning

Before writing any bullets, understand this:

**The same project produces completely different bullets depending on your positioning.**

Say you built a full-stack project involving frontend, backend, database, and deployment.

- **Positioning as Frontend Engineer**: Bullets emphasize UI/UX, React/Vue, performance optimization, user experience
- **Positioning as Backend Engineer**: Bullets emphasize API design, system architecture, scalability, reliability
- **Positioning as Data Engineer**: Bullets emphasize data pipelines, storage solutions, data processing scale

**Same project. Three completely different sets of bullets.**

This is why `/bullet-writer` needs your Summary first—your Summary defines your positioning (Job Family), and your bullets must support that positioning.

---

## Our Solution: Two AI Tools Working Together

| Tool | Purpose | Needs JD? | Output |
|------|---------|-----------|--------|
| **bullet-writer** | Create high-quality bullets for your entire Job Family | No | "Master" bullets |
| **bullet-reviewer** | Fine-tune for specific job descriptions | Yes | JD-optimized version |

### Why Two Separate Tools?

Because job searching is a **one-to-many** process:

- You might apply to 50+ positions
- You can't rewrite all your bullets for each one

The strategy:

1. **Use `bullet-writer` to create "master" bullets**
   - Work for your entire Job Family (e.g., all Backend Engineer roles)
   - Already high quality—ready to use as-is

2. **Use `bullet-reviewer` to fine-tune for specific JDs**
   - When you're targeting a company you really want
   - The Reviewer acts as that role's Hiring Manager
   - Tells you which words to swap, what to emphasize

**80% of the work happens in Writer. 20% is fine-tuning with Reviewer.**

---

## Prerequisites

### 1. Summary (Your Positioning)

You should already have a Summary saved in `resume/summary/`.

If not, create one first with `/summary-writer`. **Bullets must support your positioning**—no positioning means no direction.

### 2. Resume (Background Info)

Your `profile/resume.md` should contain your background info. This helps determine if you're a new grad or experienced—which affects verb choices and tone.

### 3. Case Study (Project Details)

**This is the most important input.**

Don't just give AI a few lines from your existing resume. Give it a detailed case study:

- **Situation**: What was the project about? Why was it needed?
- **Task**: What were you specifically responsible for? What was your role?
- **Action**: What did you do? What technologies did you use? How did you solve problems?
- **Result**: What outcomes did you achieve? Any quantifiable metrics?

The more detail you provide, the better AI can extract highlights.

**Your case study is for AI, not for interviewers.** It can be messy, verbose, detailed—AI will distill the good stuff.

---

## Step 1: Create Universal Bullets with bullet-writer

### What This Tool Does

`/bullet-writer` is an interactive AI assistant. The workflow:

1. **Reads your Summary** — Confirms your positioning (Job Family)
2. **Reads your Resume** — Determines experience level
3. **Receives your Case Study** — Understands project details
4. **Identifies Core Capabilities** — What transferable skills does this project demonstrate?
5. **Drafts Initial Bullets** — 3-5 bullets following Action + Technical Detail + Impact
6. **Iterates with You** — Adjusts wording, numbers, emphasis based on your feedback
7. **Saves Results** — Outputs to `resume/bullets/`

### How to Use

While just typing `/bullet-writer` works, I recommend **explicitly providing file paths**:

```
/bullet-writer

Please help me write bullets. Here are my materials:
- Summary: resume/summary/backend.md
- Resume: profile/resume.md
- Case Study: profile/case-studies/my-project.md
```

This ensures AI reads the right files without confusion.

### About Core Capabilities

This is what separates bullet-writer from generic polishing tools.

Before writing bullets, AI asks: what **transferable core capabilities** does this project demonstrate?

**Why does this matter?**

Bullets without capability focus just describe what you did.
Bullets with capability focus prove what value you bring.

### About Verb Choices

The tool selects appropriate verbs based on experience level:

**Good for New Grads:**
- Built, Developed, Implemented, Designed
- Created, Optimized, Automated, Integrated

**Okay for Experienced Professionals (if actually true):**
- Led, Owned, Drove, Architected
- Mentored, Established, Scaled

If you're a new grad using overly strong verbs, AI will flag it for adjustment.

### About Impact Numbers

The tool will ask:

> "Can you confidently explain this number in an interview?"

If not, either find a number you can defend, or describe impact through scale/complexity instead.

**No hard numbers? Impact can still exist** — describe project scale, complexity, or user reach.

### About Length

The tool will remind you to paste bullets into your actual resume document to check length. Each bullet should fit on 1-2 lines.

### Output Location

```
resume/bullets/{project-name}.md
```

---

## Step 2: Fine-Tune with bullet-reviewer

### What This Tool Does

`/bullet-reviewer` simulates a Hiring Manager.

It's not here to judge your bullets—your bullets are already solid from the Writer.

Its job is: **How can we tweak these bullets to make THIS specific Hiring Manager more excited to interview you?**

### How to Use

Same recommendation—**explicitly provide file paths**:

```
/bullet-reviewer

Please help me fine-tune bullets for this JD:
- Summary: resume/summary/backend.md
- Resume: profile/resume.md
- Bullets: resume/bullets/my-project.md
- Job Description: application/job-description.md
```

### What It Does

1. **Analyzes the JD**: Extracts must-haves, nice-to-haves, and "reading between the lines" requirements
2. **6-Second Scan**: Gives first impression
3. **Bullet-by-Bullet Suggestions**: Provides specific Before/After recommendations
4. **Skills Transfer Analysis**: Maps your experience A to their requirement B
5. **Gap Analysis**: What the JD wants but your bullets don't show

### Feedback Style

The Reviewer acts as a Hiring Manager, giving you concrete Before/After suggestions—not vague feedback.

---

## Two-Tool Workflow

1. **Use Writer to create bullets for all your projects**
   - One project at a time
   - 2-4 bullets per project
   - Save to `resume/bullets/`

2. **Assemble your universal resume**
   - Summary + Bullets + Education + Skills
   - Ready to use for most applications

3. **For target companies, use Reviewer to fine-tune**
   - Drop the JD into `application/job-description.md`
   - Apply Before/After suggestions
   - Get a customized version for that specific role

**Pro tip: Open two Terminal windows** — one running Writer, one running Reviewer. Bullets from Writer can go straight to Reviewer for evaluation.

---

## Final Output Structure

```
project/
├── profile/
│   ├── resume.md                 # Background info
│   └── case-studies/             # Case study files
├── resume/
│   ├── summary/
│   │   └── {direction}.md        # Positioning
│   └── bullets/
│       └── {project-name}.md     # Project bullets
└── application/
    └── job-description.md        # Target JD
```

Your resume is simply Summary + Bullets, mixed and matched.

---

## Assignment

For this lesson:

1. **Pick your most impressive experience** (project, internship, job—anything works)

2. **Use `/bullet-writer` to create Baseline Bullets**
   - 2-3 bullets
   - Universal version for your Job Family

3. **Find a Job Description you'd actually apply to**

4. **Use `/bullet-reviewer` to create Fine-Tuned Bullets**
   - At least 1 bullet showing clear Before/After changes

5. **Submit**: Leave a comment on the assignment card with:
   - Your Summary
   - Baseline Bullets (2-3)
   - Job Description (link or content)
   - Fine-Tuned Bullet (at least 1)

Your instructor will review and provide feedback.

---

## Key Takeaways

**First, bullets are your evidence.** Summary gets them reading; bullets get you interviewed.

**Second, bullets follow positioning.** Same project, different positioning = different bullets. Nail your positioning first.

**Third, two tools, clear division.** Writer handles 80% (universal quality), Reviewer handles 20% (JD-specific tuning).

**Fourth, numbers must be defensible.** If you can't explain it in an interview, it becomes a red flag.

**Fifth, verbs match experience level.** New grads use Built/Developed; experienced folks can use Led/Architected.

**Sixth, efficiency matters.** Create all universal versions first; only fine-tune for target companies.

---

## Mentor's Note

Most people write bullets thinking "let me list what I did."

Hiring Managers read bullets thinking "can this person solve my problems?"

These are two completely different perspectives.

**Great bullets don't describe what you did. They prove what you can do.**

AI helps you transform "what I did" into "what I can do." But you need to give it rich material (detailed case studies), iterate with it (don't expect perfection on round one), and make the final call yourself (AI is just a tool).

Go write bullets that make Hiring Managers want to interview you.

---

## Quick Reference

**Write Bullets:**
```
/bullet-writer

Please help me write bullets:
- Summary: resume/summary/{direction}.md
- Resume: profile/resume.md
- Case Study: {your case study path}
```

**Fine-Tune for JD:**
```
/bullet-reviewer

Please help me fine-tune bullets:
- Summary: resume/summary/{direction}.md
- Resume: profile/resume.md
- Bullets: resume/bullets/{project}.md
- Job Description: application/job-description.md
```

**Core Formula:**
```
Action + Technical Detail + Measurable Impact
```

**New Grad Verbs:** Built, Developed, Implemented, Designed, Created, Optimized

**Experienced Verbs:** Led, Owned, Drove, Architected, Mentored, Scaled
