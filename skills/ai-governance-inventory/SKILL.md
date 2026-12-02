---
name: ai-governance-inventory
description: >
  Builds the inventory of a company's AI systems for an AI governance check:
  for each system the company's role under the EU AI Act (provider, deployer,
  importer, distributor), a first-pass risk tier and whether it has an EU link.
  Suggests likely systems from the business type. Use when the user asks what
  AI systems the company has, to classify an AI system, which EU AI Act risk
  class applies, or right after ai-governance-interview.
argument-hint: "[list | infer | add | classify <id>]"
allowed-tools: Read, Write, Edit
---

# AI Governance Inventory

**Before the first step, read `references/GUARDRAILS.md`.** The rules that slip most often in this step:

- Every role and tier is shown with its one-sentence basis, never assigned silently (guardrail 4: No silent classification).
- Every basis carries `[verify]` and the article number, and the tag stays (guardrail 2: Marking uncertainty).
- Files are mentioned only where they really exist (guardrail 13: Say only what happened).

Build the register of AI systems and, for each, the company's role and risk tier. The rule this skill exists to enforce: **role and tier are per system, not per company.** One company can be a provider of System A, a deployer of System B, and an importer of System C - each triggers different obligations.

Classification happens in conversation, step by step. **Do not derive obligations from a hardcoded table** - the AI Act is phasing in and was amended by the Digital Omnibus (Regulation (EU) 2026/1744). Use `references/eu-ai-act-notes.md` as an aid and mark every statement about the law `[verify]` with the article number. The mapping table in `references/frameworks.md` is a different thing: it does not decide any obligation, it only attaches framework references to a gap that the conversation has already named, in the report step.

**Language:** produce output in the user's language.

## Before you start

Take the profile from this conversation (when `ai-governance-interview` ran in the same chat) or, in a project folder, from `.ai-governance-check/profile.md`. If neither exists, run the `ai-governance-interview` skill first (in Claude Code: `/ai-governance-check:ai-governance-interview`) - without it the inventory is generic guesswork.

## Dispatch

- no argument / `list` - show the inventory table.
- `infer` - run **Guided inference** (suggest likely systems from the business type).
- `add` - add a system and run the classification walk-through.
- `classify <id>` - re-run the walk-through on an existing system.

`add` appends one record and `classify <id>` changes one record. In a project folder, edit only that record in `.ai-governance-check/inventory.yaml` (use Edit, not a rewrite of the whole file), so the other records stay exactly as they were.

## Guided inference (suggest, don't assume)

Before asking "what AI systems do you have?" (owners answer that badly - they forget the tools they don't think of as "AI"), infer likely systems from the business type in the profile and offer them for confirmation.

This is a **suggestion layer, not a scan of their systems** - say so out loud. Below is a starter table by sector - extend it for sectors not listed:

| Business | Likely AI systems | First flag |
|---|---|---|
| E-commerce / retail | support chat; product recommendations; dynamic pricing; AI in email marketing | chat -> Art. 50 **only if a model drives it** (a rules-only menu is not an AI system); AI-written mail copy -> no label; recommendations and pricing -> usually minimal |
| Recruitment / HR | CV screening; candidate ranking; workforce monitoring | CV screening and ranking -> **high-risk** (Annex III) |
| Marketing / agency | text generators; image/video generation; ad targeting | AI-written copy -> **no label**; realistic synthetic faces, voices or footage that would pass as authentic -> Art. 50 (deepfake) |
| Services / SaaS | in-app assistant; lead scoring; churn prediction | assistant -> Art. 50 **only if a model drives it**; lead or churn scoring is not an Annex III use as such |
| Clinic / finance | booking assistant; credit or risk scoring | credit scoring of individuals -> **high-risk** (Annex III 5(b)) |
| Manufacturing / production | predictive maintenance; visual quality control; shift scheduling / worker monitoring | machine-facing tools -> usually minimal; anything that allocates tasks to or monitors **people** -> check Annex III (worker management); emotion recognition at work -> **prohibited** (Art. 5) |
| Hospitality / gastronomy / local services | booking or ordering assistant; AI replies to reviews; demand forecasting | assistant -> Art. 50 **only if a model drives it**; AI-written review replies -> no label; forecasting -> usually minimal |
| Transport / logistics / construction | quote or booking chatbot; route optimization; fleet telematics; driver / site-worker monitoring | chatbot -> Art. 50 **only if a model drives it**; routing and telematics -> usually minimal; monitoring or scoring of drivers / workers -> check Annex III; emotion recognition at work -> **prohibited** (Art. 5) |

Present as: *"Businesses like yours usually run these - which do you actually have?"* Every suggestion carries `[verify]` and the note: **these are inferences from your description, not a scan of your systems.** Also ask once about AI the owner may not count as AI: features inside tools they already use (email marketing, HR, accounting, customer service software).

## Classification walk-through (per system)

Produces `eu_nexus`, `role`, `role_basis`, `tier`, `tier_basis`. Both bases tagged `[verify]` - not hedging, the point: the article mapping is complex and still phasing in.

### Step 1 - EU link

Is the system placed on the EU market, used in the EU, or does its output affect people in the EU? Record `eu_nexus: true` or `false`. When the answers show no EU link for a system, write "no EU link found in your answers `[verify - Art. 2]`" for that system - never "the AI Act does not apply" (guardrail 3: Jurisdiction explicit, and guardrail 8: No verdicts). The voluntary frameworks still apply to that system in the report.

### Step 2 - Role

Who does what to this system?

- **Provider** - you develop it (or have it developed) and put it on the EU market or into service under your own name or brand.
- **Deployer** - you use it under your own authority, professionally. Most common for SMBs.
- **Importer** - you are based in the EU and place on the EU market a system bearing the name or brand of a company outside the EU.
- **Distributor** - you make a system available on the EU market without being provider or importer.

**Dual-role flag.** A deployer becomes the **provider** of a high-risk system when it puts its own name or brand on it, makes a substantial modification and the system stays high-risk, or changes the purpose of another system so that it becomes high-risk (Art. 25(1)). For any other system, whoever has it developed and puts it into service under its own name is its provider (Art. 3(3)). Raise this on any rebranding, retraining or change of purpose. `[verify - Art. 3(3), Art. 25(1)]`

Write `role` + a one-sentence `role_basis`.

### Step 3 - Risk tier

Check in order. Summaries, not legal text - each tagged `[verify]` with the article.

**A. Prohibited (Art. 5)** - STOP if matched. Subliminal or deceptive techniques distorting behaviour; exploiting vulnerabilities (age, disability, a specific social or economic situation); social scoring that leads to detrimental or unjustified treatment (by any actor, not only public authorities); real-time remote biometric identification in publicly accessible spaces for law enforcement (narrow exceptions); biometric categorization inferring sensitive traits; emotion recognition at work or in education (medical or safety exceptions); untargeted facial-image scraping; predicting crime risk based solely on profiling; and, added by the Digital Omnibus, non-consensual intimate deepfakes of identifiable people and AI-generated child sexual abuse material. `[verify - Art. 5]`

**B. High-risk (Annex III)** - heaviest obligations. Biometrics; critical infrastructure; education / vocational training; employment and worker management (recruitment, selection, promotion, termination, task allocation, monitoring); access to essential private and public services (public benefits, credit scoring of individuals, life and health insurance pricing, emergency dispatch); law enforcement; migration / asylum / border control; administration of justice and democratic processes. Note the matching area - and who carries what: the **provider** bears the bulk (Art. 16 ff.); a **deployer** has a narrower set (Art. 26: use as instructed, human oversight, monitoring, keeping logs). `[verify - Annex III]`

**C. Limited risk (Art. 50)** - transparency duty, applying since 2 Aug 2026. Who carries it depends on the paragraph: the chat disclosure (Art. 50(1)) and machine marking (Art. 50(2)) are provider duties, the deepfake and public-interest-text labels (Art. 50(4)) are deployer duties - record the role per system before naming the duty. Two things trigger it: a chat that **infers** (a language model composing its own answers - a rules-only menu is not an AI system at all, Recital 12) and **deepfakes** (realistic content that would falsely appear authentic). Text is in scope only when published to inform the public on matters of public interest - so ordinary AI-written business copy needs **no** label. Full scope: `references/eu-ai-act-notes.md`. `[verify - Art. 50]`

**D. Minimal** - everything else. No obligations specific to this tier; the Art. 5 bans and Art. 4 AI literacy apply to every use of AI. `[verify - Art. 4]`

**E. GPAI (general-purpose AI model)** - the system IS a general-purpose model that the company provides. Separate regime; an extra systemic-risk tier for the largest models. Most small and medium businesses are users of GPAI, not providers of it. `[verify - Art. 51]`

Write `tier` + a one-sentence `tier_basis` citing the article or Annex entry that matched.

### Step 4 - Next steps

Offer: walk through obligations in conversation (not from a table); set a review date; go on to the `ai-governance-report` skill in the same conversation once the inventory is complete (in Claude Code: `/ai-governance-check:ai-governance-report`).

## Record format (per system)

```yaml
- id: sys-001
  name: "Support chatbot"
  supplier: "VendorX"          # who supplies it
  purpose: "Answers customer questions on the site"
  eu_nexus: true               # placed or used in the EU, or affects people in the EU
  role: deployer               # provider | deployer | importer | distributor
  role_basis: "We license it and run it under VendorX's name [verify - Art. 3(4)]"
  tier: limited                # prohibited | high_risk | limited | minimal | gpai
  tier_basis: "Art. 50(1) - a chatbot talking to customers must disclose it is AI; a provider duty, so confirm VendorX does it [verify]"
  owner: "customer service lead"   # a role, never a name (guardrail 12: Roles, not names)
  next_review: "2027-04-01"
```

## Output (list)

Compact table: `System | Supplier | EU link | Role | Risk tier | Key obligation | [verify]`. Under it: counts by tier, and a list of systems needing urgent attention (prohibited / high-risk / missing transparency).

A tool that turns out not to be an AI system (for example a rules-only menu) gets no record, no role and no tier. Name it in one line under the table as "checked - not an AI system", with the reason. Counts cover records only.

Follow guardrail 13: Say only what happened, for where the register goes. In a project folder, save it to `.ai-governance-check/inventory.yaml`; if the file exists, read it first and change only the records this run added or reclassified, and replace the whole file only after the user says to start over. In a chat without a project folder, keep the register in the conversation.

## Why this skill does NOT auto-derive obligations

It stores role, tier and the basis for each - NOT a role x tier -> obligations table. When asked "what are my obligations for System X?", do the analysis in conversation, tagged `[verify]`, and route heavier cases to a human. Reasons: the article mapping is complex, the Act phases in through 2028, and being confidently wrong about a compliance duty carries real business risk.

Apply `references/GUARDRAILS.md`. This is a first-pass classification to confirm with a human, not a final legal qualification.
