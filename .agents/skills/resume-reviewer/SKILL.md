---
name: resume-reviewer
description: Review a resume (Markdown, plain text, or HTML) and produce a structured, actionable critique. Use when asked to review, score, or improve a resume, e.g. "/resume-reviewer on <file>".
---

# Resume Reviewer

A repeatable process for reviewing a resume and returning a structured, prioritized
critique. The goal is concrete, actionable feedback — not vague praise.

## Inputs

- A resume file path (Markdown `.md`, plain text `.txt`, or `.html`).
- Optional: a target role / job description to tailor the review against. If none is
  provided, review against general best practices and infer the target role from the
  resume's own content.

## Procedure

1. **Read the resume in full.** For `.html`, strip tags/`<style>`/`<script>` and review
   the rendered text content, not the markup.
2. **Identify the target role** from the summary/most recent titles if not supplied.
3. **Evaluate each dimension below**, assigning a score out of 10 and citing specific
   evidence (quote the exact lines you are reacting to).
4. **Produce the output report** in the format defined under "Output".

## Review dimensions

Score each 1–10 and justify with quotes from the resume.

1. **Contact & header** — name, email, phone, location, LinkedIn/GitHub/portfolio
   present and consistent. Flag missing or unprofessional contact info.
2. **Professional summary** — concise (2–4 lines), role-targeted, leads with seniority
   and specialization. Flag clichés, first person, and walls of text.
3. **Impact & quantification** — bullets show measurable results (%, $, time saved,
   scale) rather than only responsibilities. Flag every bullet that lists duties with
   no outcome.
4. **Action verbs & phrasing** — bullets start with strong past-tense verbs (Led, Built,
   Reduced, Automated). Flag weak openers ("Responsible for", "Worked on", "Helped").
5. **Skills section** — relevant, grouped, not an overwhelming undifferentiated dump;
   no obviously outdated tech unless intentional.
6. **Structure & length** — logical section order, reverse-chronological experience,
   appropriate length (1 page <10 yrs, 2 pages otherwise), consistent date formats.
7. **Formatting & consistency** — consistent tense, punctuation, capitalization, and
   bullet style; no typos or spacing errors.
8. **ATS-friendliness** — standard section headings, no critical info trapped only in
   images/tables, keywords matching the target role present.
9. **Grammar & spelling** — flag concrete errors with the correct fix.
10. **Tailoring** (only if a job description is provided) — coverage of the JD's must-have
    keywords and requirements; list missing ones.

## Output

Return a Markdown report with these sections, in order:

```
# Resume Review: <candidate name or file>

**Target role (assumed):** <role>
**Overall score:** <average>/10 — <one-line verdict>

## Scorecard
| Dimension | Score | Notes |
|-----------|-------|-------|
| ... one row per dimension above ... |

## Top 5 fixes (highest impact first)
1. ...

## Detailed findings
### <Dimension>
- **Issue:** <quote the line>
- **Why:** <reason>
- **Suggested rewrite:** <concrete before → after>

## What's working well
- ...
```

## Rules

- Always quote the exact resume text you are critiquing; never give generic advice that
  could apply to any resume.
- Every "before → after" rewrite must be specific to this resume's content.
- Prioritize: lead with the changes that most improve the candidate's chances.
- Be honest about weaknesses; do not pad the review with empty praise.
- Do not invent achievements or numbers — when a bullet lacks a metric, recommend the
  *type* of metric to add and show the rewrite with a `<X%>` placeholder.
