# Voluntary AI frameworks - working notes and mapping table

> [!WARNING]
> Working notes for a first-pass check, not an official crosswalk and not legal advice. The frameworks below are **voluntary**: following them is not compliance with any law, and none of them gives a certificate of compliance with the EU AI Act. `[verify]` every reference at the source before relying on it.

## The three frameworks

**NIST AI Risk Management Framework (AI RMF 1.0).** A free, voluntary framework from NIST, a US government agency, released on 26 January 2023 and intended for voluntary use. It groups the work into four functions: GOVERN (rules and accountability), MAP (where and what AI is used for), MEASURE (assessing risks) and MANAGE (acting on risks). Each function has numbered subcategories, such as GOVERN 1.6. There is no NIST AI RMF certificate. NIST states that AI RMF 1.0 is being revised; version 1.0 is the current one. `[verify - nist.gov/itl/ai-risk-management-framework]`

**ISO/IEC 42001:2023.** The international standard for an AI management system. Unlike NIST AI RMF, an organisation can be certified against it by an accredited certification body. A certificate gives **no** presumption of conformity with the EU AI Act: under Art. 40 of the AI Act only harmonised standards cited in the Official Journal do that, and ISO/IEC 42001 is not one of them. The standard is a paid document, so these notes give only clause and control numbers with their titles, never its text. `[verify - Art. 40]`

**OWASP Top 10 for LLM Applications 2026.** A list of the most important security risks for applications built on language models, published by OWASP, a non-profit focused on application security. The 2026 edition (August 2026) renumbered the list, and both the 2025 and 2026 editions are still in circulation. It is a technical checklist, not a law and not a certificate. These notes name the risks in words and never use item numbers. `[verify - genai.owasp.org]`

## How they relate to the EU AI Act

The EU AI Act is law. The three frameworks are tools that help a company organise its AI work and show due diligence. None of them replaces an AI Act duty, and following them does not make a company compliant with the AI Act. A good practice from a framework is not a legal gap: when the table below says "good practice - no AI Act duty", the report must not present the missing item as a breach of the AI Act.

This table does not derive obligations. Obligations are worked out per system in the conversation, with `[verify]`. The table only attaches framework references to a gap that has already been named, and says whether that element is a legal duty or a good practice.

A cell holds a framework reference only where that subcategory or control addresses the gap directly. Where a framework only touches the topic, the cell says `no mapping in this table`. Two consequences: none of the frameworks has a list of banned AI uses, so the `prohibited` row has no framework mapping; and no NIST AI RMF 1.0 subcategory requires telling people they are dealing with AI, so the `transparency` row has none for NIST.

## Mapping table

Use only the rows below. Copy the cells exactly; never add an identifier that is not in this table. A gap that fits no row uses the `other` row.

| id | Gap, as it shows up in a company | EU AI Act | Nature | NIST AI RMF 1.0 | ISO/IEC 42001:2023 | OWASP Top 10 for LLM Applications 2026 |
|---|---|---|---|---|---|---|
| `register` | No list of the AI systems the company uses, with an owner for each | Supports Art. 6 + Annex III (classifying) and Art. 50. No general register duty for private deployers | good practice - no AI Act duty | GOVERN 1.6, MAP 1.1, MAP 4.1 | 7.5 Documented information; A.4.2 Resource documentation; A.10.3 Suppliers | no mapping in this table |
| `oversight` | No named person who checks or can stop what an AI system does; no threshold for actions an AI takes on its own | Art. 14(4), Art. 26(2). High-risk (Annex III) only, from 2 Dec 2027 | legal duty for high-risk only | GOVERN 3.2, MAP 3.5, MANAGE 2.4 | A.3.2 AI roles and responsibilities; A.9.2 Processes for responsible use of AI systems; A.9.4 Intended use of the AI system | no mapping in this table |
| `policy` | No written rules for how staff may use AI | Art. 4 (related). No explicit policy duty for deployers | good practice - no AI Act duty | GOVERN 1.1, GOVERN 1.2, GOVERN 1.4 | 5.2 AI policy; A.2.2 AI policy; A.2.3 Alignment with other organizational policies; A.2.4 Review of the AI policy | no mapping in this table |
| `review` | No regular review of how AI systems perform, and no route for reporting incidents | Art. 26(5). High-risk only | legal duty for high-risk only | GOVERN 1.5, MANAGE 4.1, MANAGE 4.3 | 9.1 Monitoring, measurement, analysis and evaluation; 9.3 Management review; A.8.4 Communication of incidents | no mapping in this table |
| `training` | No recorded AI training for the staff who use or operate AI | Art. 4: measures to support AI literacy | legal duty | GOVERN 2.2, MAP 3.4 | 7.2 Competence; 7.3 Awareness; A.4.6 Human resources | no mapping in this table |
| `transparency` | People are not told they are dealing with an AI system, or realistic AI images, audio or video are published without a label | Art. 50(1) (provider: tell people they are dealing with AI), Art. 50(4) (deployer: label deepfakes and public-interest text). From 2 Aug 2026 | legal duty | no mapping in this table | A.8.2 System documentation and information for users | no mapping in this table |
| `prohibited` | An AI use that may fall under a ban, for example emotion recognition at work or social scoring | Art. 5. In force since 2 Feb 2025; two bans added by the Digital Omnibus apply from 2 Dec 2026 | legal duty - stop the use | no mapping in this table | no mapping in this table | no mapping in this table |
| `high-risk-system` | A high-risk (Annex III) system used without the deployer measures: use as instructed, a competent person overseeing it, monitoring, keeping its logs | Art. 26, Art. 6 + Annex III. From 2 Dec 2027 | legal duty for high-risk only | GOVERN 3.2, MAP 3.5, MEASURE 2.4, MANAGE 4.1 | A.6.2.6 AI system operation and monitoring; A.6.2.8 AI system recording of event logs; A.9.2 Processes for responsible use of AI systems; A.9.4 Intended use of the AI system | no mapping in this table |
| `modification` | A vendor AI system the company rebranded, retrained or put to a new purpose, without checking whether that makes the company its provider | Art. 25(1) (high-risk systems), Art. 3(3) (any system put into service under the company's own name) | legal duty if the change makes the company the provider | MAP 3.3, MAP 4.1, MANAGE 3.2 | A.10.2 Allocating responsibilities; A.10.3 Suppliers | no mapping in this table |
| `chatbot-security` | A chat or AI agent open to customers that was never tested against misuse: instructions hidden in user input, leaking data, taking actions it should not | No AI Act duty for an ordinary chat. For high-risk systems, Art. 15 (robustness, cybersecurity) binds the provider | good practice - no AI Act duty | MEASURE 2.7, MEASURE 2.10 | no mapping in this table | Prompt Injection; Sensitive Information Disclosure; Excessive Agency |
| `other` | A gap that fits none of the rows above | the article that applies, if any | as worked out in the conversation | no mapping in this table | no mapping in this table | no mapping in this table |

## NIST AI RMF subcategories used above, in plain words

- **GOVERN 1.1** - legal and regulatory requirements involving AI are understood, managed and documented.
- **GOVERN 1.2** - the characteristics of trustworthy AI are built into the organisation's policies and procedures.
- **GOVERN 1.4** - risk management is set up through transparent policies, procedures and other controls.
- **GOVERN 1.5** - ongoing monitoring and periodic review of the risk management process are planned.
- **GOVERN 1.6** - there is a way to keep an inventory of AI systems.
- **GOVERN 2.2** - staff and partners receive AI risk management training.
- **GOVERN 3.2** - roles and responsibilities for human oversight of AI systems are defined.
- **MAP 1.1** - the intended purpose, context and applicable laws of each AI system are understood and documented.
- **MAP 3.3** - the scope the AI system is meant for is specified and documented, based on what it can do and where it is used.
- **MAP 3.4** - there are processes for operator proficiency with the AI system.
- **MAP 3.5** - processes for human oversight are defined, assessed and documented.
- **MAP 4.1** - legal and technology risks of AI components, including third-party data or software, are mapped.
- **MEASURE 2.4** - the AI system's behaviour is monitored when it is in production.
- **MEASURE 2.7** - the AI system's security and resilience are evaluated and documented.
- **MEASURE 2.10** - the AI system's privacy risk is examined and documented.
- **MANAGE 2.4** - mechanisms exist to supersede, disengage or deactivate an AI system that does not perform as intended.
- **MANAGE 3.2** - pre-trained models used to build a system are monitored as part of its regular maintenance.
- **MANAGE 4.1** - post-deployment monitoring plans are implemented.
- **MANAGE 4.3** - incidents and errors are communicated to the people affected.

## OWASP risks used above, in plain words

- **Prompt Injection** - someone hides instructions in what they type or upload, and the system follows them.
- **Sensitive Information Disclosure** - the system reveals personal data, business data or its own configuration.
- **Excessive Agency** - the system can take actions (send, buy, delete, change records) beyond what its job needs.

## Sources and review

Our mapping, not an official crosswalk. EU AI Act = Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744; NIST AI RMF 1.0 (NIST AI 100-1) and its Playbook; ISO/IEC 42001:2023 (clause and control titles only, as listed by two independent secondary sources); OWASP Top 10 for LLM Applications 2026.

- NIST AI RMF: https://www.nist.gov/itl/ai-risk-management-framework
- OWASP GenAI Security Project: https://genai.owasp.org/
- ISO/IEC 42001:2023: cited by name only (paid standard).

**Mapping table last checked:** 2 December 2026.
