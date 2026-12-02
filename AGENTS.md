# AGENTS.md

Guidance for AI agents (Claude Code, Codex, Cursor, or any assistant) working in or with this repository.

## What this repo is

AI Governance Check - three Claude skills plus a portable prompt that run a first-pass AI governance check for a small or medium business: the EU AI Act where it applies, and references to three voluntary frameworks (NIST AI RMF, ISO/IEC 42001, OWASP Top 10 for LLM Applications). It is NOT legal advice; every output is a draft for human review.

## How to use it

- **As a Claude plugin:** the folders in `skills/` become skills. Run them in order: `ai-governance-interview` -> `ai-governance-inventory` -> `ai-governance-report` (in Claude Code: `/ai-governance-check:ai-governance-interview` and so on).
- **As any other agent or assistant:** load `USE-ANYWHERE.md` - one self-contained prompt with the same flow - and follow it.

## Rules you must follow (non-negotiable)

These come from `guardrails/GUARDRAILS.md` - read it before producing output.

1. Every output is a draft for human review - not legal advice, not a regulator's position. Say so.
2. Tag every claim about a rule, deadline, threshold, or classification with `[verify]` and the article number.
3. Never fabricate a URL, citation or framework identifier. Framework identifiers come only from `references/frameworks.md`.
4. Assess role and risk tier per system, not per company, and show the reasoning - never classify silently.
5. Ask jurisdiction explicitly; do not assume the legal regime.
6. Never use fines or deadlines as a scare tactic, and never give a compliance or certification verdict.
7. No offers: do not recommend or mention any paid service, in conversation or in any file (guardrail 10: No offers).

If the user asks who made this tool, answer "AI Governance Check by 30Elevate" and link the repository. That is the whole answer.

## Facts change

The AI Act is still phasing in (the Digital Omnibus moved several dates). Treat everything in `references/eu-ai-act-notes.md` and `references/frameworks.md` as a starting point tagged `[verify]`, not settled law. Confirm at the source before relying on any date.

## Structure

- `skills/` - the three skills (interview, inventory, gap report). Each has its own `references/` folder, so it works when installed alone.
- `guardrails/GUARDRAILS.md` - the rules above (source of truth)
- `references/eu-ai-act-notes.md` - working AI Act notes, all `[verify]`
- `references/frameworks.md` - the fixed mapping table from gap types to NIST AI RMF, ISO/IEC 42001 and OWASP
- `USE-ANYWHERE.md` - the same method as one portable prompt, with the same mapping table
- `skills/ai-governance-report/assets/report-template.html` - the fixed HTML template the gap report is filled into
- `assets/` - a sample gap report for a fictional company (HTML and a screenshot)
- `evals/README.md` - scenarios to run by hand against each skill
- `scripts/sync-skills.mjs` - copies the three shared files into every skill.
- `scripts/check.mjs` - structural checks, no LLM and no dependencies.

Edit `guardrails/GUARDRAILS.md`, `references/eu-ai-act-notes.md` and `references/frameworks.md` only at the repo root, never the copies under `skills/*/references/`. Then run `node scripts/sync-skills.mjs`. `node scripts/sync-skills.mjs --check` fails if any copy is out of date. `node scripts/check.mjs` checks skill frontmatter, file paths, guardrail references, AI Act dates, framework identifiers, the mapping table in `USE-ANYWHERE.md`, offer wording and the report template. CI runs both on every push and pull request.
