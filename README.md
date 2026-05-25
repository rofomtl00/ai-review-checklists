# AI Review Checklists — by Industry

Industry-specific checklists for using AI (Claude, ChatGPT, Gemini, etc.) to review documents, code, designs, contracts, and other professional artifacts.

Each checklist defines a role, key question, attack angle, and 30-150 specific checks the AI should apply. They make AI review **specific** instead of generic — the AI surfaces real industry issues (governing-law mismatches, indemnification cross-reference gaps, ATR-based stop-loss assumptions, fabricated case citations) instead of vague platitudes.

## What's in here

14 industry checklists in `verticals/`:

| Industry | What it reviews |
|---|---|
| [Software Development](verticals/developer.md) | Code, PRs, architecture docs, technical specs |
| [Cybersecurity](verticals/cybersecurity.md) | Auth flows, threat models, penetration test reports, security policies |
| [Legal / Contracts](verticals/legal-contracts.md) | MSAs, NDAs, SOWs, employment agreements, M&A LOIs |
| [Finance / Accounting / Tax](verticals/finance-accounting.md) | Financial models, tax filings, audits |
| [Quantitative Research](verticals/quant-research.md) | Trading strategies, backtests, model validation, statistical claims |
| [Corporate Insurance](verticals/corporate-insurance.md) | Policy documents, claim filings, coverage analyses |
| [HR / People / Talent](verticals/hr-people.md) | Job descriptions, performance docs, compensation plans, terminations |
| [Project Management / PMO](verticals/project-management.md) | Project charters, status reports, risk registers |
| [Business Analysis / Strategy](verticals/business-analyst.md) | Strategy decks, market analyses, BRDs, FRDs |
| [Digital Services Procurement](verticals/digital-services.md) | RFPs, vendor proposals, SOW responses, platform-build estimates |
| [Ecommerce / Retail Platform](verticals/ecommerce-platform.md) | Storefront audits, conversion reviews, payment-flow analyses |
| [Design / UX / Visual Communication](verticals/design-creative.md) | UI mockups, design systems, brand guidelines, marketing creative |
| [Film & Series Production / VFX](verticals/vfx-film.md) | Production schedules, VFX bids, post-production specs |
| [Business Writing / Professional Communication](verticals/business-writing.md) | Memos, emails, proposals, executive briefings |

Also included:
- [`INDEX.md`](INDEX.md) — table of contents with checklist sizes
- [`combined.md`](combined.md) — all 14 verticals in one file (199 KB)

## Conventions

You'll see **`[C5]`** tagged next to certain checks throughout the verticals. These are **"Critical 5"** — the highest-priority checks for that domain. If you're time-boxed, do the `[C5]` items first. If you're doing a full review, do everything.

## How to use

**For a one-off review**, copy the relevant `verticals/[industry].md` content into your AI conversation as a system prompt or initial instruction. Then paste/upload the document you want reviewed.

Example for reviewing a vendor contract:

> *I'm pasting a contract for review. Apply the role, key question, attack angle, and full checklist below, then walk through findings clause by clause. Mark unverified citations as [UNVERIFIED]. Don't fabricate case names or statute references.*
>
> *[paste contents of verticals/legal-contracts.md]*
>
> *[paste your contract]*

**For multi-industry reviews** (e.g., a contract for a SaaS deal that touches Legal + Cybersecurity + Digital Services Procurement), include all relevant checklists in the same prompt. The AI applies all of them.

**For your own discipline**, read the relevant vertical before drafting. Better to think about what an opposing counsel would attack BEFORE writing the contract than after.

## What's NOT here

- **An app or product.** This is just the checklist content.
- **An enforcement mechanism.** AI can ignore the checklist; it's text in a prompt. Quality of output depends on your follow-up — push back when the AI skips items.
- **Generic AI safety rules** (don't hallucinate, etc.). Those are baked into the per-vertical "AI AGENT PITFALLS" sections where they're most actionable.
- **Universal review process** — every vertical is opinionated about what matters in that domain. Different industries demand different scrutiny.

## Quality of the content

- **Real case references**: e.g., the Legal vertical cites *Ayinde v London Borough of Haringey* (UK High Court AI hallucination sanction), *Murray v Victoria* (Australian Federal Court indemnity costs), and 1,174+ documented AI hallucination cases across 20+ countries.
- **Jurisdiction-specific knowledge**: non-compete enforceability state-by-state, Quebec Law 25 vs GDPR vs PIPEDA vs CCPA cross-references, Singapore AI disclosure rules.
- **Named failure patterns**: indemnification cross-reference gaps, auto-renewal burial, severability without reformation, force-majeure pre-2020 gaps, SLA without teeth, etc.
- **Red-team prompts**: each vertical ends with adversarial questions to stress-test the artifact.

Caveat: these are checklists, not legal advice / financial advice / engineering certifications. They surface what to check; you still verify the findings.

## License

MIT — use freely, modify freely, no warranty. Attribution appreciated but not required.

## Origin

Extracted from a larger AI critique system that prompt-injected these checklists into AI conversations. The enforcement layer didn't reliably get AI to execute the checklists (AI tends to skim long prompts), but the checklist content itself proved to be the highest-value artifact — useful as personal reference, briefing material for freelancers, and copy-paste shortcuts for AI-assisted document review.

Publishing standalone so the content is reusable without the failed wrapper.

## Contributing

Issues + PRs welcome. Particularly valuable:
- Real-world case additions (with verifiable citations)
- Jurisdiction-specific updates as laws change (especially privacy + non-compete)
- New verticals for industries not yet covered (healthcare, regulated finance, government procurement, etc.)
