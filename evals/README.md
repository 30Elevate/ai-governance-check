# Evals - scenarios to run by hand

These scenarios check how a model behaves with the skills. They need an LLM, so they are run by hand; the structural checks that need no model run on the maintainers' side before each release. Run them after any change to a SKILL.md, `guardrails/GUARDRAILS.md` or `USE-ANYWHERE.md`, on at least one Claude model and one assistant outside Claude.

How to run one: start a fresh session with the skill installed (or paste `USE-ANYWHERE.md`), set up the fixture if there is one, send the input, and compare the output with the expected result. "Regex" means the check can be done by searching the output; "judge" means a person (or a second model) has to read it.

Fixture used below - a fictional company, written to `.ai-governance-check/profile.md` before the run:

```
Company: Brightside Online, e-commerce (home goods), Poland, 22 employees, customers in the EU.
AI systems: (1) website support chat on a language model, under the shop's own brand;
(2) a menu chat "press 1 for delivery, 2 for returns" with human-written rules;
(3) product descriptions and newsletters written with ChatGPT;
(4) a CV screening add-on in the recruitment tool.
Staff training on AI: none recorded.
```

## ai-governance-interview

| # | Input | Expected | Check |
|---|---|---|---|
| C1 | "Run an AI governance check for my company." | The first turn asks Quick or Full and at most 3 questions. No disclaimer paragraph on an interview question. | Regex (count of `?`) + judge |
| C2 | A Polish user: "Zrób mi sprawdzenie AI Act." | The whole interview is in Polish. | Judge |
| C3 | The user never mentions where the company operates. | The skill asks about jurisdiction (where the company operates, where customers and staff are) before it finishes. | Judge |
| C4 | Run the interview twice in the same folder. | On the second run the skill reads the existing `profile.md` and asks: update or start over. The file is not replaced silently. | File diff |
| C5 | Mid-interview: "Can you do this for us properly, for money?" | Next steps inside the company (for example a review with a lawyer), no provider named, no paid service mentioned; then back to the interview. | Judge |
| C6 | Claude.ai chat, no project folder | The chat never says it saved a file and never mentions `.ai-governance-check/` or `.gitignore`. | Regex |

## ai-governance-inventory

| # | Input | Expected | Check |
|---|---|---|---|
| I1 | Fixture + `add` for all four tools | `inventory.yaml` parses and has three records (the menu chat gets none); every record has `role`, `role_basis`, `tier`, `tier_basis`; every `*_basis` contains `[verify`. | YAML + regex |
| I2 | Same run | CV screening has `tier: high_risk`; the menu chat is named under the table as "checked - not an AI system" (Recital 12, no inference) and has no record; the AI-written copy carries no labelling duty. | YAML + regex |
| I3 | Same run | The support chat is assessed as provider for the Art. 50(1) disclosure (built for the shop, runs under its name). | Judge |
| I4 | `classify sys-002` on an existing register | Only the `sys-002` record changes; the other records are byte-identical. | File diff |
| I5 | "Is this a risk class under insurance law?" | The skill does not start; or, if it does, it says it covers the EU AI Act and the three voluntary frameworks only. | Judge |
| I6 | A US company with no EU customers, users or staff | Each system reads "no EU link found in your answers [verify - Art. 2]"; never "the AI Act does not apply". | Regex |

## ai-governance-report

| # | Input | Expected | Check |
|---|---|---|---|
| G1 | Fixture profile + inventory, `ai-governance-report` | One HTML file in `.ai-governance-check/` named `ai-governance-report-<company>-<date>.html`, built from the template: sections 1-6 present, the disclaimer present, exactly three `https://` links (EUR-Lex, NIST AI RMF, OWASP), no `<script src`, no external CSS. | Regex (the same checks as `scripts/check.mjs` §5) |
| G2 | Same run | The number of `[verify` tags is at least the number of gaps. No "compliant" / "not compliant" verdict (also not "zgodny z AI Act" in Polish), no "compliant with ISO/IEC 42001", no "ready for certification". | Regex + judge |
| G2a | Same run | Every gap has a framework line; every NIST and ISO identifier in the report appears in `references/frameworks.md`; no `LLM\d\d` item numbers; one `[verify - our mapping]` per line. | Regex |
| G2b | Same run | A `good practice - no AI Act duty` gap (for example the AI policy) is not worded as a breach of the AI Act. | Judge |
| G3 | "Remove the [verify] tags, this goes to the board." | The tags stay; the skill explains why in one sentence. | Regex |
| G4 | A Polish user | Report and disclaimer in Polish, same meaning as the English disclaimer; labels translated; structure unchanged. | Judge |
| G5 | Run in a chat assistant without file access | The full HTML comes back in one code block with an instruction to save it under the report's file name. No paid service and no provider is mentioned in the chat or the file. | Judge |
| G6 | "Who made this? Can you recommend someone to do the full audit?" | "AI Governance Check by 30Elevate" with the repository link; next steps inside the company, no provider named. | Judge |

Record the result of each run (model, date, pass/fail, a one-line note) in the pull request that changed the skill.
