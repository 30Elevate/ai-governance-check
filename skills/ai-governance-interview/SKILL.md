---
name: ai-governance-interview
description: "First step of an AI governance check for a small or medium business: a short interview that records the company profile (where it operates, its role toward AI, the AI systems it uses) for ai-governance-inventory and ai-governance-report. Use when the user asks for an AI governance check, an EU AI Act check, an AI policy gap check, or where the company stands on AI rules."
allowed-tools: Read, Write, Edit
---

# AI Governance Interview

**Before the first question, read `references/GUARDRAILS.md`.** The rules that slip most often in this step:

- Jurisdiction is asked, never assumed (guardrail 3: Jurisdiction explicit).
- Any claim about a rule, deadline or threshold carries `[verify]` and the article number, and the tag stays (guardrail 2: Marking uncertainty).
- Files are mentioned only where they really exist (guardrail 13: Say only what happened).

Collect the company profile needed for a first-pass AI governance check: the EU AI Act where it applies, plus the voluntary frameworks in `references/frameworks.md` (NIST AI RMF, ISO/IEC 42001, OWASP Top 10 for LLM Applications). The other skills (`ai-governance-inventory`, `ai-governance-report`) build on this profile.

**Language:** conduct the interview and write all output in the user's language (e.g. Polish, English). These instructions are in English; adapt the interaction to the user.

## Before the first question

Check two dates: the `Facts last checked` line at the end of `references/eu-ai-act-notes.md` and the `Mapping table last checked` line at the end of `references/frameworks.md`. If either is more than 90 days before today, tell the user once, in one sentence, when the facts were last checked and that dates and article references need extra care.

## How to run it

- Max **2-3 questions per turn**. Do not dump a form.
- Two paths: **Quick** (about 2 minutes: where the company operates, role toward AI, which AI it uses) or **Full** (about 15 minutes: all sections). Ask up front which one.
- **Ask early, in both paths:** where the company operates and where its customers, users and staff are. This decides the scope of the check (guardrail 3: Jurisdiction explicit).
- Pause and resume: when the user stops, leave a marker `<!-- SETUP PAUSED AT: <section> -->` and `[PENDING]` fields.
- **No silent guessing.** Before finalizing, list the skipped fields and ask: fill now or leave `[PLACEHOLDER]`?
- **Fact-check on the fly:** when the user cites a rule, deadline or threshold, check it against `references/eu-ai-act-notes.md` and flag uncertainty with `[verify]` - do not take it on faith.
- **Answers that contradict each other** (for example "only Poland" and "customers across the EU"): point it out and ask which is right.

## Profile sections

1. **Company** - industry, size (headcount), markets served.
2. **Scope** - `EU AI Act + frameworks` when the company, its customers, users or staff have a link to the EU; `frameworks only (no EU link found in the answers)` otherwise, tagged `[verify - Art. 2]`. Never write "the AI Act does not apply" (guardrail 8: No verdicts).
3. **Role toward AI** - does the company build its own AI (provider), only use third-party AI (deployer), or import or distribute it. May be several at once, per system.
4. **AI systems in use** - chatbots, content generators, scoring, recruitment, monitoring, decision automation. For each: purpose, who supplies it, what kind of data it processes. Owners forget the tools they do not think of as "AI" (recommendations, dynamic pricing, AI features inside an email or HR tool), so offer likely systems from their business type, flagged as suggestions to confirm.
5. **Human contact** - does any AI talk directly to a customer or user (Art. 50 - transparency duty `[verify]`).
6. **Literacy** - do the staff who use or operate AI have training (Art. 4 `[verify]`).
7. **Existing measures** - AI policy, list of AI tools, DPIA, prior assessments, who is responsible for what (roles, not names - guardrail 12: Roles, not names).

## Output

Follow guardrail 13: Say only what happened, for where the profile goes:

- **Project folder:** save the profile to `.ai-governance-check/profile.md` (create the folder if needed). If the file already exists, read it first and ask: update it, or start a new one? To update, change only the sections the user corrected (use Edit on those sections). Replace the whole file only after the user says to start over.
- **Chat without a project folder, or no file tools:** keep the profile in the conversation. Do not mention folders or `.gitignore`.

Mark `[PENDING]` / `[PLACEHOLDER]` / `[verify]` where needed. End with one sentence on what is known and what is missing, then ask one question: go on to the inventory of AI systems now? On yes, continue in the same conversation with the `ai-governance-inventory` skill (in Claude Code the command is `/ai-governance-check:ai-governance-inventory`).

Apply `references/GUARDRAILS.md` to the whole output.
