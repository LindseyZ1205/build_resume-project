# Deepen Your Resume Bullets — Make Every Bullet Interview-Proof

## Objective

Systematically strengthen one project experience on your resume using a 4-step AI-guided process: honest audit, gap diagnosis, thought experiment, and mock interview. By the end, you'll have deep understanding of an enhanced version of your project and be able to discuss it confidently in interviews.

Read the tutorial: [Build Your Resume with AI - Lesson 08](https://github.com/easyscale-academy/learn_build_resume-project/tree/08-Deepen-Bullets/)

## Actionable Items

1. **Step 1 — Honest Audit:** Pick one project experience from your resume. Using the "Create Your Self Assessment Interview Tool" module, expand each bullet into a detailed STAR case study. Tag every bullet as Solid, Inflated, or Unclear. Save as `case-study.md`
2. **Step 2 — Gap Diagnosis + Enhanced Design:** Find a target JD you're genuinely interested in. Use the prompt in `docs/prompts/step2-gap-analysis-cn.md` with AI to generate a 6-part diagnosis report (relevance, gaps, enhanced case study, learning checklist, timeline, before/after comparison). Polish it until satisfied. Save as `gap-analysis-report.md`
3. **Step 3 — Thought Experiment:** Use the prompt in `docs/prompts/step3-thought-experiment-cn.md` with your 3 files (case study, JD, report). Work through each concept in the learning checklist with AI one by one. Save study notes to `tmp/notes/concept-{name}.md`
4. **Step 4 — Mock Interview:** Use the prompt in `docs/prompts/step4-mock-interview-cn.md` with 2 files (JD, report). Complete at least one full mock interview round. Save assessment report to `tmp/notes/mock-interview-1.md`
5. **Loop:** Review the ❌ items from your mock interview assessment. Go back to Step 3 to re-learn those concepts. Run another mock interview round

**Estimated time:** 3-5 hours (across multiple sessions)

## Checklist

- [ ] **Case study completed** - `case-study.md` exists with detailed STAR content and honesty tags (Solid/Inflated/Unclear) for every bullet
- [ ] **Target JD selected** - `application/job-description.md` contains a real JD at an appropriate level (not too senior, not too junior)
- [ ] **Gap diagnosis report generated** - `gap-analysis-report.md` contains all 6 parts: relevance diagnosis, gap breakdown, enhanced case study, learning checklist, timeline, before/after comparison
- [ ] **Thought experiment completed** - At least 3 concept study notes saved in `tmp/notes/` with meaningful content (not just copied from AI — you answered the follow-up questions)
- [ ] **Mock interview completed** - At least 1 mock interview assessment report saved in `tmp/notes/mock-interview-1.md` with weakness checklist
- [ ] **Learning loop demonstrated** - Evidence of returning to Step 3 to study ❌ concepts from the mock interview (e.g., updated study notes or a second mock interview report)

## Grading Rubric

- **Case study quality:** Check that `case-study.md` uses STAR format, includes specific technical details (not vague descriptions), and has honest tags. At least one bullet should be tagged Inflated or Unclear (if everything is Solid, the student may not be self-aware enough)
- **JD selection:** JD should be from a real company at an appropriate level for the student. It should be specific enough to drive meaningful gap analysis (not a generic "software engineer" listing)
- **Report completeness:** `gap-analysis-report.md` should contain all 6 parts. The enhanced case study (Part 3) should maintain the same business context as the original while meaningfully deepening technical complexity. The learning checklist (Part 4) should have items across at least 3 priority tiers
- **Thought experiment depth:** Study notes in `tmp/notes/` should demonstrate genuine understanding, not just AI-generated summaries. Look for personalized content that references the student's specific project scenario
- **Mock interview engagement:** Assessment report should show the student actually attempted to answer questions (not just typed "I don't know" for everything). Look for a mix of ✅ and ❌ — pure ✅ suggests the interview wasn't challenging enough
- **Loop evidence:** Student should show at least one iteration of the Step 3 ↔ Step 4 loop. This could be a second mock interview report showing improvement, or updated study notes addressing previously-failed concepts
