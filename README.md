# AI Governance Check

**A free first check of how your business uses AI: what the EU AI Act asks of you, and where you stand against three voluntary frameworks (NIST AI RMF, ISO/IEC 42001, OWASP Top 10 for LLM Applications).** Say *"Run an AI governance check for my company"*, answer a short interview, and get back a list of your AI tools, your role for each one, and a gap report: what to fix first, by when, and which framework items each gap relates to.

> [!IMPORTANT]
> This tool produces a **draft for human review**, prepared with an AI assistant. It is not legal advice and not a substitute for a lawyer or compliance specialist. The frameworks it refers to are voluntary: they are not law and give no certificate of compliance. AI Act obligations and deadlines are still changing - treat every output as a starting point, not a binding position.

[![Sample gap report for a fictional logistics company](assets/report-sample.png)](assets/report-sample.html)

*A sample gap report for a fictional company. [Open the HTML file](assets/report-sample.html) (download it and open it in a browser). The buttons at the top save it as an A4 PDF or as 16:9 slides.*

## Try it

Three ways to start, in any language:

1. *"Run an AI governance check for my company - we are a 20-person online shop in Poland."*
2. *"We have an AI chatbot on our website and a tool that ranks job applications. What do we need to do under the EU AI Act?"*
3. *"Map our AI gaps to NIST AI RMF and ISO/IEC 42001."*

The check runs in three steps, each a skill: `ai-governance-interview` (company profile) -> `ai-governance-inventory` (AI systems, your role and a first-pass risk tier for each) -> `ai-governance-report` (gaps, priorities, deadlines, framework references). In a chat they run one after another in the same conversation.

## Where it works and what it does with your data

| Where | What happens to your answers |
|---|---|
| **Claude.ai chat** | Everything stays in the conversation. The report arrives as one HTML file you can open, download or print to PDF. At the end you get a short block to paste into a new chat if you want to continue later. |
| **Claude app working in a folder, Claude Code** | The profile, the inventory and the report are saved to `.ai-governance-check/` in that folder. If the folder is a git repository, add `.ai-governance-check/` to your `.gitignore` - it holds company data. |
| **ChatGPT, Gemini, Copilot, other assistants** | Use [`USE-ANYWHERE.md`](USE-ANYWHERE.md), the same method as one prompt. Everything stays in your conversation. |

The plugin contains no hooks, no MCP servers and makes no network calls. The `scripts/` folder only checks this repository's consistency and is not used when the skills run. The report template has one small script (print and slide view) and three fixed source links: EUR-Lex, NIST AI RMF and OWASP. Your answers stay in your own AI session; the authors of this tool never see them.

## Install

**Claude.ai:** download the plugin zip from the latest [Release](https://github.com/30Elevate/ai-governance-check/releases), then in Claude.ai open Customize -> Plugins -> Upload plugins and upload it. Start a new chat and say *"Run an AI governance check for my company"*.

**Claude Code:** add this repo as a plugin marketplace and install it:

```
/plugin marketplace add 30Elevate/ai-governance-check
/plugin install ai-governance-check@ai-governance-check
```

Restart Claude Code, then run the steps in order (or just ask for an AI governance check):

```
/ai-governance-check:ai-governance-interview
/ai-governance-check:ai-governance-inventory
/ai-governance-check:ai-governance-report
```

**Codex, Gemini CLI and other agents that read SKILL.md:** the three folders in `skills/` are plain [Agent Skills](https://agentskills.io). Install them with your agent's own skill installer, or copy the folders where your agent loads skills from. Each skill carries its own copy of the guardrails, the AI Act notes and the framework table, so it works on its own.

**No install:** paste the prompt from [`USE-ANYWHERE.md`](USE-ANYWHERE.md) into any assistant.

**Language:** the instructions are in English; the interview and every output follow the user's language. A Polish business gets a Polish conversation and a Polish report.

## How we check the facts

- The AI Act statements live in [`references/eu-ai-act-notes.md`](references/eu-ai-act-notes.md). Each pass is checked against the text of Regulation (EU) 2024/1689 as amended by the Digital Omnibus (Regulation (EU) 2026/1744) and the Commission's published guidance, and the date of the check is written in the file. **AI Act notes last checked: 2 December 2026.**
- The framework references come from one fixed table, [`references/frameworks.md`](references/frameworks.md). A cell names a NIST AI RMF subcategory, an ISO/IEC 42001 clause or control, or an OWASP risk only where it addresses the gap directly; otherwise it says "no mapping in this table". ISO/IEC 42001 is a paid standard, so the table gives numbers and titles only. **Mapping table last checked: 2 December 2026.**
- Every legal statement in an output carries a `[verify]` tag with the article number, and every framework line carries `[verify - our mapping]`. The tags stay in shared files.
- Found a wrong date, article or mapping? Open a [fact correction](https://github.com/30Elevate/ai-governance-check/issues/new?template=fact-correction.yml).

## Guardrails

Every output follows [`guardrails/GUARDRAILS.md`](guardrails/GUARDRAILS.md): a disclaimer, `[verify]` on uncertain claims, jurisdiction asked rather than assumed, no silent classification, no invented links or framework identifiers, no compliance or certification verdicts, voluntary frameworks never presented as law, roles instead of names, no fear-selling, no offers, and a hard stop before anything goes to a regulator.

## Structure

```
ai-governance-check/
├── .claude-plugin/                  # plugin manifest, marketplace entry, icon
├── .github/                         # CI and the fact-correction issue form
├── assets/                          # sample gap report (HTML + screenshot)
├── evals/README.md                  # scenarios to run by hand against each skill
├── skills/
│   ├── ai-governance-interview/     # SKILL.md + references/ (copies of the three files below)
│   ├── ai-governance-inventory/
│   └── ai-governance-report/        # + assets/report-template.html
├── guardrails/GUARDRAILS.md         # rules for every output (source of truth)
├── references/eu-ai-act-notes.md    # working AI Act notes, all [verify]
├── references/frameworks.md         # NIST / ISO / OWASP mapping table
├── scripts/sync-skills.mjs          # copies the three files above into each skill
├── scripts/check.mjs                # structural checks, no LLM, no dependencies
├── USE-ANYWHERE.md                  # the same method as one portable prompt
└── AGENTS.md                        # guidance for AI agents working in this repo
```

## Author

AI Governance Check by [30Elevate](https://30elevate.com). If you want to set up AI governance in your company step by step, our free [AI Governance Starter Kit](https://30elevate.com/en/blog/ai-governance-framework/) covers the policy, the register and the review routine.

## License

[MIT](LICENSE). Copyright (c) 2026 30Elevate.
