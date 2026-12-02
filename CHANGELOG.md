# Changelog

## 0.3.1 - 2026-12-02

Repository layout only. The interview, the inventory, the report and the guardrails are unchanged.

- The skills no longer pre-approve the Write and Edit tools (`allowed-tools` removed). In Claude Code the assistant now asks before it saves a file.
- The report template is stored as Markdown (`assets/report-template.md`) with the same HTML inside one code block. The finished report is still one HTML file, with the same layout, buttons and links. The sample report in the README is now a screenshot only.
- The repository holds only what the plugin needs to run: the maintainer scripts and the CI workflow moved out, and the guidance for contributors is now `CONTRIBUTING.md`.

## 0.3.0 - 2026-12-02

First release.

- Three skills: `ai-governance-interview` (company profile), `ai-governance-inventory` (AI systems with EU AI Act roles and risk tiers) and `ai-governance-report` (gap report). `USE-ANYWHERE.md` holds the same method as one portable prompt for assistants without plugins.
- `references/frameworks.md`: a fixed table from gap types to the EU AI Act provision, the nature of the gap (legal duty or good practice), NIST AI RMF 1.0 subcategories, ISO/IEC 42001:2023 clauses and controls, and OWASP Top 10 for LLM Applications 2026 risks. Eleven rows including `other`. The report copies one row per gap, with one `[verify - our mapping]` tag.
- The report is filled into a fixed HTML template: a scope line (EU AI Act and frameworks, or frameworks only), a framework line under every gap, the AI Act deadlines section only when a system has an EU link, a file name, the check dates and three fixed source links (EUR-Lex, NIST AI RMF, OWASP) in the footer. It exports through the browser's print dialog as an A4 PDF or as 16:9 slides.
- Thirteen guardrails in `guardrails/GUARDRAILS.md`, copied into each skill: the disclaimer (a draft prepared with an AI assistant, voluntary frameworks, not legal advice), no offers of paid services, roles instead of names, and no claims about saved files or `.gitignore` in a chat without a project folder.
- A tool that is not an AI system (for example a rules-only menu chat) gets no record and is not counted.
- AI Act notes checked against the Official Journal text, the Digital Omnibus (Regulation (EU) 2026/1744), the Commission's Art. 50 Q&A and the Polish Act (Dz.U. 2026 poz. 1003). Each skill warns when the last fact check is older than 90 days.
- CI without an LLM (`.github/workflows/check.yml`): `sync-skills.mjs --check` and `scripts/check.mjs`. Scenarios for manual runs in `evals/README.md`.
- `.github/ISSUE_TEMPLATE/fact-correction.yml` for reporting a wrong date, article or mapping.
