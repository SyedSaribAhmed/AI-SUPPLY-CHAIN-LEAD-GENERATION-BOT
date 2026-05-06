# AI-Powered Lead Qualification & Outreach Automation

> A 5-agent Waterfall pipeline that qualifies, scores, and routes inbound supply-chain leads — built on Make.com, Claude/GPT-4, Apify, Apollo.io, Perplexity API, HubSpot, and Instantly.ai.

---

## TL;DR

A US-based **supply chain management company** was drowning in inbound web-form leads. Sales reps spent **60–70% of their time** manually qualifying ~200 leads/week — reading submissions, checking LinkedIn, scoring fit, drafting outreach. Average response time was **48–72 hours** and quality was inconsistent.

I designed and shipped an autonomous 5-agent pipeline orchestrated in **Make.com** that:

- Cuts average lead response time from **54 hrs → 6 hrs**
- Reduces sales-rep qualification time from **~12 hrs/week → ~2 hrs/week**
- Lifts lead-to-meeting conversion from **11% → 17%**
- Keeps a **human-in-the-loop** approval step before any external email is sent (83% rep approval rate as a quality proxy)

The system uses **Waterfall methodology** (not Agile) because each agent's output is the strict prerequisite for the next: you cannot score TAM without deduped leads, you cannot dedupe before validating, you cannot outreach without SQL scoring. The pipeline is fundamentally linear and phase-gated.

---

## The Problem (Domain-Specific)

Supply chain inbound leads carry signals that generic SDR tooling misses:

| Signal | Why it matters | Where it lives |
|---|---|---|
| Annual freight spend | Determines TAM tier (Tier 1: >$10M, Tier 2: $1–10M, Tier 3: <$1M) | Form + enrichment |
| Shipment modes | Ocean/Air/FTL/LTL/Parcel — defines product fit | Form + LinkedIn + website |
| Lanes (origin → destination) | Capacity match against our network | Form + Apollo enrichment |
| Commodity type | Hazmat / cold-chain / oversized → specialist routing | Form free-text |
| Current 3PL provider | Displacement opportunity vs. greenfield | Perplexity live web check |
| Decision-maker title | VP Supply Chain, Director Logistics, COO = SQL-eligible | LinkedIn enrichment |
| Buying trigger | RFP open, contract renewal date, peak-season ramp | Form + intent data |

Manual qualification meant a rep had to open 6+ tabs per lead. The pipeline collapses that into a structured JSON record before a human ever sees it.

---

## Architecture (5-Agent Waterfall)

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  1. Intake &    │ →  │  2. Validation  │ →  │ 3. Deduplication│
│     Scraping    │    │   (live web)    │    │   (CRM check)   │
│  Apify+Apollo   │    │   Perplexity    │    │ HubSpot+fuzzy   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
       Gate 1 ↓              Gate 2 ↓              Gate 3 ↓
   ≥record count        validation > 60         0 duplicates
                                                       ↓
                       ┌─────────────────┐    ┌─────────────────┐
                       │  5. Outreach &  │ ←  │ 4. TAM → SQL    │
                       │   Human Review  │    │   Scoring       │
                       │ Instantly+Claude│    │ Claude + BANT-S │
                       └─────────────────┘    └─────────────────┘
                            Gate 5 ↑              Gate 4 ↑
                       rep approval         SQL > 70 + sales-lead OK
```

See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for detailed Mermaid diagrams of each agent.

---

## Stack

| Agent | Primary tool | Why this tool |
|---|---|---|
| 1. Intake & Scraping | **Apify + Apollo.io** | Pre-built actors for LinkedIn / company websites; Apollo for firmographic enrichment |
| 2. Lead Validation | **Perplexity API** | Live web data, not stale embeddings — critical for "is this company still operating in our lanes" |
| 3. Deduplication | **HubSpot API + custom fuzzy matcher** | Domain hash is fast; fuzzy handles "Acme Logistics LLC" vs "Acme Logistics, Inc." |
| 4. TAM → SQL Scoring | **Claude API + BANT-S model** | Structured JSON scoring, explainable, supports tool-use for HubSpot writeback |
| 5. Outreach | **Instantly.ai + Claude** | Best-in-class deliverability + LLM personalization at scale |
| Orchestration | **Make.com** | No-code waterfall, native error handlers, scheduler, webhook intake |

See [`docs/stack-rationale.md`](./docs/stack-rationale.md) for full reasoning and alternatives considered.

---

## Repo structure

```
supply-chain-lead-automation/
├── README.md                          ← you are here
├── ARCHITECTURE.md                    ← Mermaid diagrams + agent specs
├── WORKFLOW.md                        ← Step-by-step pipeline walkthrough
├── RISK_ASSESSMENT.md                 ← Risk matrix + mitigations
├── docs/
│   ├── case-study.md                  ← Before/after metrics, ROI
│   ├── stack-rationale.md             ← Tool selection deep-dive
│   └── prompts.md                     ← All LLM prompts (versioned)
├── config/
│   ├── make_blueprint.json            ← Importable Make.com scenario
│   ├── system_schema.json             ← Full data model (JSON Schema)
│   ├── lead_scoring_model.json        ← BANT-S weights + thresholds
│   └── prompts.json                   ← Structured prompt registry
├── examples/
│   └── sample_lead.json               ← Worked example (input → output)
└── diagrams/
    ├── waterfall-flow.mmd             ← End-to-end flow
    ├── agent-1-intake.mmd
    ├── agent-2-validation.mmd
    ├── agent-3-dedup.mmd
    ├── agent-4-scoring.mmd
    ├── agent-5-outreach.mmd
    └── error-handling.mmd
```

---

## Key Engineering Decisions

1. **Waterfall, not Agile** — agent N+1 has zero value without agent N's output. Phase gates fail-fast and prevent garbage flowing downstream.
2. **Prompt chaining over single mega-prompt** — first prompt extracts structured JSON (firmographics, intent signals); second prompt scores; third drafts outreach. Each output is parseable and inspectable.
3. **Human-in-the-loop on outreach** — reps approve/edit drafts in Slack before send. Builds trust, catches edge cases, generates a feedback signal we use to retune prompts.
4. **Phase-gated cost control** — each gate stops bad leads before they incur the next agent's API cost. Validation failures never hit Claude scoring.
5. **Feedback loop** — when a rep edits a draft, the diff is logged to a Google Sheet. Weekly, top-N edits are mined for prompt improvements. This turns the one-way waterfall into a self-improving pipeline.

---

## Success Metrics (6 weeks post-launch)

| Metric | Before | After | Δ |
|---|---|---|---|
| Avg. lead response time | 54 hrs | 6 hrs | **−89%** |
| Rep time on qualification | ~12 hrs/week | ~2 hrs/week | **−83%** |
| Lead-to-meeting conversion | 11% | 17% | **+55%** |
| Email approval rate by reps | — | 83% | (proxy for quality) |
| TAM coverage (% ICP scraped) | — | >30% target | tracked weekly |
| Cost per qualified lead | $42 | $11 | **−74%** |

Success criteria were defined upfront with the sales manager: ≥30% reduction in response time and a measurable lift in conversion. We hit both within 6 weeks.

---

## Risk Assessment Summary

The full matrix is in [`RISK_ASSESSMENT.md`](./RISK_ASSESSMENT.md). Top 3 risks and mitigations:

1. **LLM hallucination in outreach** → human-in-the-loop approval + structured JSON intermediate step + temperature=0.2 for scoring, 0.7 only for prose
2. **Email deliverability collapse** → Instantly.ai warmup + per-mailbox sending caps + DMARC/SPF/DKIM enforced + reply monitoring
3. **CAN-SPAM / GDPR violations on international leads** → geo-routing at intake; EU/UK leads route to a separate compliance flow with explicit opt-in check

---

## What I'd Do Differently (Honest Reflection)

We left a feedback loop on the table for the first month. When a rep edits a Claude-drafted email before sending, that diff is gold — it's a labeled training signal for prompt improvement. We weren't capturing it systematically. Once we wired the diff capture to a sheet, weekly prompt iterations became data-driven instead of vibes-driven.

If I rebuilt this today I'd also:
- Replace HubSpot's native dedup with a vector embedding similarity check (Pinecone) — catches more "same company, different entity" cases
- Add a dedicated **intent agent** that watches G2, Capterra, and trade publications for buying signals between form submissions
- Move from Make.com to a hybrid (Make for orchestration, Temporal for stateful long-running flows) once volume crosses ~1000 leads/week

---

## How to Use This Repo

1. Read [`docs/case-study.md`](./docs/case-study.md) for the business context.
2. Walk [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the technical design.
3. Import [`config/make_blueprint.json`](./config/make_blueprint.json) into Make.com to see the live scenario structure.
4. Inspect [`config/system_schema.json`](./config/system_schema.json) for the canonical data model.
5. Review [`RISK_ASSESSMENT.md`](./RISK_ASSESSMENT.md) for what can go wrong and how it's contained.

---

## License

MIT — adapt freely. Attribution appreciated.
