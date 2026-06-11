---
name: resume-reviewer
description: Review a resume (Markdown, plain text, or HTML) and produce a structured, actionable critique optimized for Senior SDET / DevOps roles against strict North American ATS tracking systems and highly competitive recruiter pools.
allowed-tools:
  - read
  - write
  - edit
---

# Resume Reviewer (Senior SDET & DevOps Edition)

A rigorous, repeatable process for reviewing a resume against a highly competitive candidate pool in the US/Canada market, where minor technical or formatting details decide who gets interviewed.

## Inputs

- A resume file path (Markdown `.md`, plain text `.txt`, PDF `.pdf`, or `.html`).
- Optional: a target job description. If none is provided, infer and evaluate against a **Senior SDET with DevOps expertise** profile.

## Procedure

1. **Read the resume in full.** Strip markup if HTML.
2. **Evaluate each dimension below**, assigning a score out of 10 and citing specific evidence (quote the exact lines you are reacting to).
3. **Produce the output report** in the strict format defined under "Output", and present it in the chat.
4. **Generate AND save a brand-new revised resume file.** In addition to the chat report, you must write a fully revised version of the resume to a new file under `play-ground/` (e.g., `play-ground/revised-resume-1.md`). Increment the suffix so you never overwrite a previous revision (`revised-resume-1.md`, `revised-resume-2.md`, ...). The saved file must apply the suggested rewrites, stay strictly under the **2-page limit**, and use `<X%>` placeholders wherever the original lacked real metrics.
5. **Enter the interactive editing loop** defined under "Interactive Workflow (Changes & Generation Loop)".

## Review dimensions

Score each 1–10 and justify with quotes from the resume.

1. **Positioning Statement & Role Focus** — Ensure the resume frames a clear, sharp positioning statement around "Senior SDET with DevOps expertise" (not a generic QA). Flag if the positioning is too broad (e.g., "matches everything, stands out for nothing").
2. **Structure & Strict Length Budget** — The resume must be restricted to a **MAXIMUM OF TWO PAGES**. Flag immediately if the content spills over. Check for standard chronological order and scannability.
3. **ATS-friendliness & Context** — Verify it is formatted for AI screening, not just humans. Check for vital context modern AI parsers and remote teams need: industry type, company stage (Startup/Enterprise), remote/hybrid experience, and clear Location/Time-zone metadata (crucial for US/Canada).
4. **Impact & Quantification** — Bullets must show measurable outcomes and specific domains instead of simple duties. Flag every bullet listing responsibilities without a metric.
5. **SDET & DevOps Toolset Alignment** — In talented applicant pools, small details give an edge. Check for explicit mention of modern stacks: Test Framework Architecture (Playwright, Cypress, TS/JS), DevOps/CI-CD (GitHub Actions, Jenkins, Docker, Kubernetes, AWS/Azure), and Quality Metrics (SonarQube, Grafana). Flag if vague or hidden.
6. **Action Verbs & Phrasing** — Bullets must start with strong past-tense verbs (Led, Architected, Automated). Flag weak openers ("Responsible for", "Worked on", "Helped").
7. **Polishing & Grammar** — Meticulous check for spelling slip-ups, typos, or grammatical glitches that ruin first impressions.

## Output

Return a Markdown report with these sections, in order:

# Resume Review: <candidate name or file>

**Target role (assumed):** <Senior SDET / DevOps Engineer>
**Overall score:** <average>/10 — <one-line verdict>

## Scorecard

| Dimension | Score | Notes / Specific Quotes |
|-----------|-------|-------------------------|
| 1. Positioning Statement & Role Focus | | |
| 2. Structure & Strict Length Budget | | |
| 3. ATS-friendliness & Context | | |
| 4. Impact & Quantification | | |
| 5. SDET & DevOps Toolset Alignment | | |
| 6. Action Verbs & Phrasing | | |
| 7. Polishing & Grammar | | |

## 🔴 Critical Red Flags (Highest Impact First)
1. ... (Address typos, broad positioning, or length exceeding 2 pages)
2. ... (Irrelevant or deprecated tools — quote each one, e.g. "Flash", "Internet Explorer testing", "Protractor", "Silverlight" — and state whether to remove it or replace it with a modern equivalent)

## ⚙️ SDET & DevOps Tech Stack Gaps
- ... (Missing tools, framework architecture gaps, or pipeline visibility)

## 📊 Detailed Findings & Rewritten Bullets
### <Dimension Name>
- **Issue:** <quote the line>
- **Why:** <reason based on competitive US/Canada market standards>
- **Suggested rewrite:** <concrete before → after using <X%> placeholders for missing data>

## 🎯 Final Verdict
- <A brief, honest summary before the candidate gives it "one more read-through or asks a friend">

## Interactive Workflow (Changes & Generation Loop)

After presenting the Output Report, you must transition into an interactive editing agent. Follow these steps strictly:

1. **Prompt for Input**: Conclude your response by asking the user exactly which sections, red flags, or specific bullet points they want to fix or customize first.
2. **Await User Instructions**: Stop execution and wait for the user's explicit guidance or requested changes.
3. **Draft the Modification**: Once the user responds with their desired changes, apply them strictly to the context of the original resume. 
4. **Apply placeholders properly**: If the user provides new metrics or tools during the chat, integrate them directly. If they don't provide numbers, keep using the `<X%>` placeholders so they can fill them in later.
5. **Generate and Save**: Do not just print the changes in the chat. You must generate a brand new, fully updated version of the resume file (e.g., `play-ground/updated-resume.md`) incorporating all approved modifications, keeping it strictly under the 2-page limit.
6. **Iterate**: Ask the user if they want to make further tweaks to the new file or if they are ready to push the final version to GitHub.

## Rules

- **Never give generic advice.** Always quote the exact resume text you are critiquing; never give generic advice that
  could apply to any resume.
- **Every "before → after" rewrite must be specific to this resume's content.** Do not use generic, boiler-plate template examples.
- **Do not invent achievements or numbers.** When a bullet lacks a metric, recommend the *type* of metric to add and show the rewrite with a `<X%>` placeholder.
- **Be brutally honest about weaknesses.** Do not pad the review with empty praise; prioritize actionable feedback that improves interview conversion.
- **Flag irrelevant or deprecated tools.** Scan every tool/technology mentioned and call out anything end-of-life, deprecated, or irrelevant to a modern Senior SDET/DevOps role (e.g., Flash, Silverlight, Internet Explorer testing, Protractor, PhantomJS). Quote each one and recommend either removing it or replacing it with the current equivalent (e.g., Protractor → Playwright); never let stale tech silently signal outdated experience.

---
