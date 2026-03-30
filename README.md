# Putting It All Together

> Lesson 7 of the "Build Your Resume with AI" series. You've learned the theory, you've practiced the tools—now it's time to assemble everything into a complete, modular resume system.

## Introduction

Let's step back and see the full picture.

Over the past six lessons, you've learned:
- How American hiring actually works (Lesson 1-2)
- How to write resumes at different career stages (Lesson 3-4)
- How to use AI tools to craft Summaries and Bullets (Lesson 5-6)

Now it's time to put it all together.

**The goal of this course was never to write one resume. It was to build a system.**

A system where:
- Your experiences are modular building blocks
- Your positioning can shift based on the role
- Customizing a resume for any job takes minutes, not hours

This lesson shows you how all the pieces connect—and how to use them going forward.

---

## Learning Objectives

By the end of this lesson, you'll understand:

1. **The complete workflow** — From raw materials to tailored resume
2. **The modular resume system** — How Summary + Bullets combine for any application
3. **When to use each tool** — Writers for creation, Reviewers for refinement
4. **How to maintain and iterate** — Your resume evolves as you grow

---

## The Big Picture: What You've Built

### The Two Things That Matter

A resume has many sections, but only two actually determine whether you get an interview:

1. **Summary** (2 lines) — Gets them to keep reading
2. **Bullets** (your experiences) — Gets you the interview

Everything else—Education, Skills, formatting—is supporting material. The Summary hooks them; the Bullets prove your value.

### The Modular Approach

Instead of treating your resume as one monolithic document, you've learned to break it into reusable pieces:

```
Your Resume = Summary (positioning) + Bullets (evidence)
```

- **Multiple Summaries** for different job families (Backend, Data, ML, etc.)
- **Universal Bullets** for each project/experience
- **Fine-tuned Bullets** when targeting specific companies

Mix and match. Any Summary + any set of Bullets = a tailored resume.

---

## Setup: Create Your Project Structure

Before using any AI tools, set up your workspace. Create these directories in your own GitHub repository:

```
your-resume-project/
├── profile/
│   ├── resume.md                 # Your background info (detailed, messy is fine)
│   └── case-studies/             # One file per project (STAR format)
│       ├── project-a.md
│       ├── internship-x.md
│       └── ...
├── resume/
│   ├── summary/                  # AI-generated Summaries (by direction)
│   │   ├── backend.md
│   │   ├── data-engineer.md
│   │   └── ...
│   └── bullets/                  # AI-generated Bullets (by project)
│       ├── project-a.md
│       ├── internship-x.md
│       └── ...
└── application/
    └── job-description.md        # Current target JD (for fine-tuning)
```

**You create this structure yourself.** The AI tools expect to find files here.

---

## Step 0: Prepare Your Raw Materials

**This is the prerequisite for everything.**

Before any AI tool can help you, it needs information. The quality of your output depends entirely on the quality of your input.

### Your Resume/Profile

Put your basic information in `profile/resume.md`:
- Education (school, graduation date, GPA if good)
- Work experience (companies, roles, dates)
- Technical skills
- Any other relevant background

This doesn't need to be polished. It's context for the AI, not a final document.

### Your Case Studies

For each project, internship, or job experience, write a detailed case study in `profile/case-studies/`.

Use the STAR format, but go deep:
- **Situation**: What was the context? What problem existed?
- **Task**: What were you specifically responsible for?
- **Action**: What did you do? What technologies? What decisions? What challenges?
- **Result**: What happened? Any metrics? Any impact?

**Key insight**: This is NOT the polished version you'd tell in an interview. This is the raw, detailed version—every technical decision, every challenge, every number you can remember. AI will help you distill it.

### "Fake It Until You Make It"

Have a project that's not finished yet, but you know what it will look like when it's done?

Write the case study anyway. Describe what you're building, the technologies you're using, the expected outcomes. When you actually finish, update the document.

This lets you prepare resume materials for projects still in progress.

---

## Step 1: Write Your Summaries

With your profile and case studies ready, start with Summaries.

### Use `/summary-writer`

```
/summary-writer

Here are my materials:
- Resume: profile/resume.md
- Case Studies: profile/case-studies/
```

The AI will:
1. Read your background
2. Suggest 2-4 possible positioning directions
3. Ask you questions to clarify your goals
4. Draft a Summary for your chosen direction
5. Save it to `resume/summary/{direction}.md`

### Write Multiple Summaries

Don't stop at one. Write 2-3 Summaries for different directions:

- One for startups (ownership, shipping fast, wearing multiple hats)
- One for product-focused roles (user impact, product thinking)
- One for technical depth roles (systems, scale, infrastructure)

Same person. Different angles. Each Summary unlocks a different set of opportunities.

### Use `/summary-reviewer` to Sharpen

After writing, test your Summary against a real JD:

```
/summary-reviewer

- Summary: resume/summary/backend.md
- Resume: profile/resume.md
- JD: application/job-description.md
```

The Reviewer plays a harsh interviewer. It tells you what's weak, what's unbelievable, what doesn't match. Use this feedback to iterate.

**Pro tip**: In the beginning, use the Reviewer heavily. It teaches you what good looks like. Eventually, you'll internalize the judgment and won't need it as often.

---

## Step 2: Write Your Bullets

Once you have Summaries, write Bullets for each experience.

### Use `/bullet-writer`

```
/bullet-writer

Here are my materials:
- Summary: resume/summary/backend.md
- Resume: profile/resume.md
- Case Study: profile/case-studies/project-a.md
```

The AI will:
1. Confirm your positioning (from your Summary)
2. Identify core capabilities this project demonstrates
3. Draft 2-4 bullets following Action + Technical Detail + Impact
4. Iterate with you on wording, numbers, emphasis
5. Save to `resume/bullets/{project-name}.md`

### Write Bullets for Every Experience

Go through each case study:
- Each internship
- Each job
- Each significant project

By the end, `resume/bullets/` should have a file for each experience you might put on a resume.

### Use `/bullet-reviewer` for Specific JDs

When you're targeting a specific company:

```
/bullet-reviewer

- Summary: resume/summary/backend.md
- Resume: profile/resume.md
- Bullets: resume/bullets/project-a.md
- JD: application/job-description.md
```

The Reviewer gives you Before/After suggestions—which keywords to swap, what to emphasize, what gaps to address.

**The 80/20 rule**: Writer produces universal, high-quality bullets (80% of the work). Reviewer fine-tunes for specific JDs (20%). Don't over-customize for every application—only for companies you really want.

---

## Step 3: Assemble Your Resume

Now you have:
- 2-3 Summaries in `resume/summary/`
- Bullets for each experience in `resume/bullets/`

Assembling a resume is just copy-paste.

### For Most Applications

1. Pick the Summary that matches the role
2. Pick relevant Bullets from your collection
3. Add Education and Skills
4. Paste into your resume template

Done. A targeted resume in minutes.

### For Target Companies

1. Pick the Summary that matches
2. Run your Bullets through `/bullet-reviewer` with their JD
3. Apply the Before/After suggestions
4. Assemble the customized resume

A bit more work, but worth it for companies you really want.

---

## The Complete Workflow (Visual Summary)

```
┌─────────────────────────────────────────────────────────────────┐
│                     YOUR RESUME SYSTEM                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   RAW MATERIALS                    AI TOOLS                     │
│   ─────────────                    ────────                     │
│   profile/resume.md         ──►    /summary-writer              │
│   profile/case-studies/*    ──►    /bullet-writer               │
│                                           │                     │
│                                           ▼                     │
│                                                                 │
│   MODULAR PIECES                                                │
│   ──────────────                                                │
│   resume/summary/backend.md                                     │
│   resume/summary/data.md                                        │
│   resume/bullets/project-a.md                                   │
│   resume/bullets/internship-x.md                                │
│                                           │                     │
│                                           ▼                     │
│                                                                 │
│   ASSEMBLY (any combination)                                    │
│   ──────────────────────────                                    │
│   Summary (backend) + Bullets (A, X) = Backend Resume           │
│   Summary (data) + Bullets (A, Y) = Data Resume                 │
│                                           │                     │
│                                           ▼                     │
│                                                                 │
│   FINE-TUNING (optional)                                        │
│   ──────────────────────                                        │
│   application/job-description.md  ──►  /bullet-reviewer         │
│                                        /summary-reviewer        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Key Principles to Remember

### 1. Input Quality Determines Output Quality

AI can't invent your experiences. The more detailed your case studies, the better your bullets. Garbage in, garbage out.

### 2. Positioning Comes First

Always write your Summary before your Bullets. Your Summary defines your positioning; your Bullets must support it.

### 3. Universal First, Specific Later

Write universal bullets that work for your entire Job Family. Only fine-tune when targeting specific companies. Don't over-customize.

### 4. Reviewers Are Teachers

Use `/summary-reviewer` and `/bullet-reviewer` heavily at first. They show you what hiring managers care about. Over time, you'll internalize the judgment.

### 5. Your Resume Is Never "Done"

As you gain new experiences, add new case studies and bullets. As your positioning evolves, write new summaries. The system grows with you.

---

## What You've Achieved

If you've completed all the lessons and assignments, you now have:

- [ ] A `profile/` directory with your background and case studies
- [ ] 2-3 Summaries for different positioning angles
- [ ] Bullets for each of your key experiences
- [ ] Familiarity with the Writer and Reviewer tools
- [ ] A repeatable system for producing tailored resumes

**This is more than a resume. It's a resume engine.**

---

## Going Forward

### When You Apply to Jobs

1. Find a JD you're interested in
2. Pick the Summary that matches
3. Select relevant Bullets
4. (Optional) Fine-tune with Reviewers if it's a target company
5. Assemble and submit

### When You Gain New Experiences

1. Write a case study for the new experience
2. Run it through `/bullet-writer`
3. Add the new bullets to your collection

### When Your Goals Change

1. Write a new Summary for the new direction
2. Your existing Bullets may still work—just pair them with the new Summary
3. Or create new Bullets that better support the new positioning

---

## Mentor's Note

Most people treat resume writing as a one-time task. They write a resume, use it for months, then panic-update it when they need to apply somewhere.

That's backwards.

**Your resume is a living system.** It should evolve as you do. Every project you complete is a new case study. Every skill you develop is a potential new angle. Every job search teaches you what resonates with employers.

The tools and workflow you've learned aren't just for now—they're for your entire career. Six months from now, when you've finished that big project, you'll know exactly how to turn it into compelling bullets. Two years from now, when you're targeting a different kind of role, you'll know how to reposition your same experiences.

That's the real value here. Not one resume. A system that produces resumes.

Now go use it.

---

## Quick Reference

**Project Structure:**
```
profile/resume.md              # Your background
profile/case-studies/*.md      # Detailed project descriptions
resume/summary/*.md            # Generated Summaries
resume/bullets/*.md            # Generated Bullets
application/job-description.md # Current target JD
```

**Tools:**
```
/summary-writer    # Create Summaries
/summary-reviewer  # Evaluate Summaries against JD
/bullet-writer     # Create Bullets
/bullet-reviewer   # Fine-tune Bullets for specific JD
```

**Workflow:**
1. Prepare raw materials (profile + case studies)
2. Write Summaries for 2-3 directions
3. Write Bullets for each experience
4. Assemble: Summary + Bullets = Tailored Resume
5. Fine-tune with Reviewers for target companies
