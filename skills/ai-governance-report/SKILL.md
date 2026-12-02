---
name: ai-governance-report
description: "Final step of an AI governance check: combines the company profile and the AI inventory into a gap report - gaps per system, priorities, deadlines, and for each gap the matching EU AI Act provision and voluntary framework references (NIST AI RMF, ISO/IEC 42001, OWASP). Output is one HTML file from a fixed template, printable to PDF. Use when the user asks for the gap report, what their AI gaps are, or right after ai-governance-inventory."
---

# AI Governance Report

**Before the first step, read `references/GUARDRAILS.md`.** The rules that slip most often in this step:

- Findings per system, never a verdict "compliant" / "not compliant", even hedged, and never about the frameworks either (guardrail 8: No verdicts).
- Every statement about the law carries `[verify]` and the article number, and the tags stay in the shared file (guardrail 2: Marking uncertainty).
- Only the three source links already in the template; framework identifiers only from `references/frameworks.md` (guardrail 6: Sources).
- Files are mentioned only where they really exist (guardrail 13: Say only what happened).

Combine the company profile and the inventory - from this conversation, or in a project folder from `.ai-governance-check/profile.md` and `.ai-governance-check/inventory.yaml` - into a gap report. If either is missing, run the missing step first: `ai-governance-interview` for the profile, `ai-governance-inventory` for the inventory. Goal: the business owner sees what to do, in what order, by when.

**Language:** produce the report in the user's language.

## Report contents

1. **Summary** - one paragraph: where the company stands, how many systems, how many critical gaps. Findings, not a verdict. The system count covers inventory records only; a tool that was checked and is not an AI system is not counted (mention it in one sentence).
2. **Systems and roles** - table from the inventory. In the report, label the systems S1, S2, ... in inventory order (`sys-001` becomes S1) and use the same labels in the gaps.
3. **Gaps** - for each: what is missing, which article it concerns `[verify]`, severity (critical / high / medium - urgency of the fix, not the system's risk tier), deadline, and the framework line (below).
4. **Action plan** - priorities, order, owner as a role (guardrail 12: Roles, not names), and for each step a control signal: how we will check it worked (for example "after adding the AI notice - test: a new user sees it before the first answer").
5. **AI Act deadlines** - only when at least one system has an EU link; dates only from `references/eu-ai-act-notes.md`, marked `[verify]`.
6. **Disclaimer** - fixed (guardrail 1: Disclaimer).

## The framework line for each gap

Take the row of `references/frameworks.md` whose `id` fits the gap, and copy its cells exactly into the gap's framework line: the type (`id`), the nature, NIST AI RMF, ISO/IEC 42001 and OWASP. A gap that fits no row uses the `other` row. Never add an identifier that is not in the table, never give OWASP item numbers, and put one `[verify - our mapping]` tag on the line.

The **nature** cell decides how the gap is worded. A `good practice - no AI Act duty` gap is a recommendation, never presented as a breach of the AI Act; a `legal duty for high-risk only` gap applies only to the high-risk systems in the inventory (guardrail 11: Voluntary frameworks). For a system with no EU link, show only the framework references and write "no EU link found in your answers `[verify - Art. 2]`" in place of the provision.

## Before you write the report

Re-read `references/GUARDRAILS.md` now, even if you read it at the start. Long conversations erode discipline, and the report is the output that gets forwarded. Check the draft against every rule before you deliver it. If the `Facts last checked` date in `references/eu-ai-act-notes.md` or the `Mapping table last checked` date in `references/frameworks.md` is more than 90 days before today, say so in one sentence in the summary.

## Output format: HTML from the template

Fill in the HTML template in `assets/report-template.md`: the template is everything inside the one code block in that file, from `<!doctype html>` to `</html>`, and the finished report is that HTML saved as one `.html` file, without the lines around the code block. **Do not design a page from scratch** - the template already has the layout, the severity colours, the mobile view and the export buttons. In a chat with code execution, fill the template with code from the copy in this skill's folder rather than retyping it.

What you change (content):
- Every `{{...}}` placeholder.
- Blocks between `REPEAT` and `END REPEAT` comments: one copy per system, gap, phase, step or deadline. Delete an `OPTIONAL` block that does not apply. Remove the instruction comments from the finished file.
- Visible labels (headings, column names, `data-label` attributes, toolbar buttons, `--draft-note`): translate into the user's language. Translate the disclaimer too, keeping its meaning exactly (guardrail 1: Disclaimer). Framework identifiers and titles stay in English, as in the table.

What you keep (structure):
- The style block, the script, the section order 1-6 and the class names.
- The disclaimer in the draft bar, in section 6 and in the footer.
- The footer: generation date, file name, the two check dates, the three source links (EUR-Lex, NIST AI RMF, OWASP) and the signature line. Add no other link and no other credit. Cite articles inline (e.g. "Art. 50"), never per-item URLs.
- No external files: no scripts, fonts, images or stylesheets from the web. No sensitive data beyond what the user knowingly provided (guardrail 7: No sensitive data in artifacts).

Export works without libraries, through the browser's print dialog: "Save as PDF" prints an A4 document (one section per page), and "Slides (16:9)" switches to one-slide-per-section pages for a presentation.

## Where it goes

Name the file `ai-governance-report-<company>-<YYYY-MM-DD>.html` (lowercase, hyphens) and put that name in the footer. Then follow guardrail 13: Say only what happened.

- **Project folder:** save it to `.ai-governance-check/`. If a report with that name exists, ask before overwriting. Tell the user in one sentence where the file is (open it in any browser).
- **Chat without a project folder:** deliver the filled file as one HTML file the user can open, download or print. Do not mention folders or `.gitignore`. After the report, give the profile and the inventory as one short block the user can paste into a new chat to resume.
- **No file tools:** give the whole filled HTML in one code block and tell the user to save it under the file name above and open it in a browser.

Keep the summary in the chat short: the two or three things to do first, each with its `[verify]` tag. Do not mention any service, provider or authors (guardrail 10: No offers).

Apply `references/GUARDRAILS.md`. Gate: the report is a draft for human review, NOT a document to submit to a regulator without verification.
