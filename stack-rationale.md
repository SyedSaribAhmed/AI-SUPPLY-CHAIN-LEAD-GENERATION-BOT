# Stack Rationale

For each agent, the primary tool selected, the alternatives considered, and the reasoning for the choice. This is the document a future engineer reads before proposing a stack swap.

---

## Orchestration: Make.com

**Chosen because:**
- No-code visual scenario builder accessible to non-engineers (sales ops can read the flow)
- Native error handlers, retry policies, and DLQ
- Built-in webhook intake, scheduler, and data store
- 1500+ pre-built integrations including HubSpot, Slack, Apollo, Apify, Anthropic, Instantly
- Per-scenario cost ceilings prevent runaway spend
- Scenario versioning + git-style export makes it diffable

**Considered and rejected:**

| Alternative | Why not |
|---|---|
| **Zapier** | More expensive at our volume; weaker error handling; no native data store |
| **n8n (self-hosted)** | More flexible but requires DevOps to run; team has no Kubernetes capacity |
| **Pipedream** | Strong, but smaller ecosystem on supply chain tools |
| **Custom Python (Airflow + FastAPI)** | Most flexible, but 10x build time; sales ops cannot own/modify |
| **Temporal** | Better for stateful long-running flows but significant overkill at <500 leads/week |

**When to migrate off Make.com:** when sustained volume crosses ~1000 leads/week, OR when scenarios exceed 100 modules, OR when we need stateful workflows >24h. Trigger a migration RFC at that point.

---

## Agent 1 — Intake & Scraping: Apify + Apollo.io

### Apify (LinkedIn data)

**Chosen because:**
- Pre-built actors specifically for LinkedIn company pages, G2, and Crunchbase
- Pay-per-run pricing aligns with our spiky volume
- Anti-detection handled by Apify (we don't run our own proxies)
- Actor maintenance is Apify's problem, not ours

**Considered and rejected:**
| Alternative | Why not |
|---|---|
| **Bright Data** | Powerful but priced for enterprise; complex setup |
| **PhantomBuster** | Simpler but actor library narrower |
| **Custom Playwright + proxy pool** | We'd own the cat-and-mouse with LinkedIn forever |

### Apollo.io (firmographic enrichment)

**Chosen because:**
- 275M+ contact database with strong B2B coverage in US mid-market (our ICP)
- Revenue band data is reasonably accurate for $1-100M companies (our sweet spot)
- API rate limits adequate for 200 leads/week
- Native HubSpot sync simplifies data flow

**Considered and rejected:**
| Alternative | Why not |
|---|---|
| **ZoomInfo** | Best data quality but 5-7x cost; overkill at our volume |
| **Clearbit** | Acquired by HubSpot; product direction uncertain |
| **Lusha** | Cheaper but weaker on supply-chain industry coverage |
| **6sense** | Strong intent data but priced for enterprise |

---

## Agent 2 — Validation: Perplexity API

**Chosen because:**
- **Live web data, not stale embeddings** — critical for supply chain where M&A and bankruptcy are common
- Sonar-large-online model returns citations, which we log for auditability
- Fast (typical query: 8-12 seconds) and cheap ($0.005-0.020 per query)
- Handles natural-language queries without prompt engineering gymnastics

**Considered and rejected:**

| Alternative | Why not |
|---|---|
| **Tavily Search** | Strong but less accurate on niche industries |
| **SerpAPI + Claude** | More steps, similar cost, no built-in synthesis |
| **Bing Search API + Claude** | Microsoft moved this to Azure; pricing changed; vendor risk |
| **Custom RAG over news indexes** | Stale within weeks; ongoing pipeline maintenance |
| **Crunchbase API alone** | Good for funding/M&A but misses operational signals |

**Why not just embed Apollo's news data?** We tested it. Recency was our killer requirement — supply chain news ages out in 2-4 weeks (carrier rate changes, port strikes, Red Sea reroutes, etc.). Embeddings refreshed weekly were still too stale.

---

## Agent 3 — Deduplication: HubSpot API + Custom Fuzzy Matcher

**Chosen because:**
- HubSpot is already our CRM — single source of truth, no sync drift
- Domain-hash check is O(1) with an index — runs in <100ms
- Fuzzy matching needs ≥88 token-sort ratio; tuned against 6 months of historical dups
- Custom code (Python in Make.com Run JS module) makes it easy to add parent-company lookup

**Considered and rejected:**

| Alternative | Why not |
|---|---|
| **HubSpot native dedup** | Only matches on email or phone; misses company-level dups |
| **Pinecone vector similarity** | Better recall but adds infra to maintain; revisit at scale |
| **Reltio / Tamr (MDM platforms)** | Overkill; priced for enterprise data quality programs |

**Future direction:** vector embedding similarity check (probably Pinecone or pgvector) once we hit 5K+ contacts/year and fuzzy matching's recall starts dropping.

---

## Agent 4 — TAM → SQL Scoring: Claude API + BANT-S Model

### Why Claude (vs GPT-4 / Gemini / Llama)

**Chosen because:**
- Strong instruction-following on structured JSON output (critical for our schema validation)
- 200K context window handles the full lead record + validation results + scoring rubric in one call
- Tool use is solid (used downstream in HubSpot writebacks)
- Pricing competitive at our token volume
- Anthropic's safety posture aligns with our human-in-the-loop philosophy

**Considered and rejected:**

| Alternative | Why not |
|---|---|
| **GPT-4 / GPT-5** | Comparable quality; we A/B tested and Claude won on JSON adherence in our tests |
| **Gemini 1.5/2.0 Pro** | Strong but our experience showed less consistency on schema enforcement at the time of build |
| **Llama 3.1 405B (self-hosted)** | Latency and cost made no sense at our volume; revisit if volume 10x's |
| **Smaller models (Haiku, GPT-4o-mini)** | Used as fallback only; primary scoring needs the bigger model's reasoning |

We use **claude-sonnet-4** as primary and **claude-haiku-4-5** as fallback for the BANT-S extraction step (cheaper, faster) when the primary is rate-limited.

### Why BANT-S (custom) vs MEDDIC / SPIN / etc.

**Chosen because:**
- BANT is the framework reps already understand and can verbally explain to AEs and managers
- The "S" extension (Supply-chain fit) is the differentiator — no off-the-shelf framework captures lane/mode/commodity match
- All 5 axes can be deterministically scored 0-100, then weighted — no fuzzy "qualitative" steps
- The weights are tunable per quarter as the GTM strategy shifts

---

## Agent 5 — Outreach: Claude (drafting) + Instantly.ai (sending)

### Claude for drafting

**Chosen because:**
- Same reasons as scoring (JSON adherence, instruction-following)
- Drafting at temperature=0.7 produces variation without veering
- Fact-grounding audit step (second Claude call at temp=0) catches hallucinations
- Bonus: same provider for scoring + drafting = unified cost dashboard, single safety policy

### Instantly.ai for sending

**Chosen because:**
- **Best-in-class deliverability infrastructure**: warmup, mailbox rotation, DMARC/SPF/DKIM enforcement
- Per-mailbox sending caps prevent spam complaints
- Reply detection + auto-pause on negative signal
- Native unsubscribe + suppression list management (CAN-SPAM compliance)
- API-first; integrates cleanly with Make.com

**Considered and rejected:**

| Alternative | Why not |
|---|---|
| **HubSpot Sequences (native)** | OK for 1-to-1, weak warmup, no per-mailbox caps |
| **Outreach.io / Salesloft** | Enterprise pricing; overkill at our SDR count |
| **lemlist** | Comparable; we picked Instantly for slightly better deliverability scores in our 30-day pilot |
| **SendGrid / Postmark + custom** | Transactional infra; not built for cold outreach deliverability practices |

---

## Cross-Cutting Choices

### Why Slack for human-in-the-loop (vs email, vs custom UI)

- Reps already live in Slack; zero adoption friction
- Interactive blocks support buttons + edit modals natively
- Approval action triggers webhook back to Make.com — clean event flow
- Audit log built in (every action timestamped + attributed)

### Why BigQuery for logging (vs Postgres, vs Snowflake)

- We already had BigQuery for marketing analytics
- Per-scan pricing fits low-frequency ops queries
- BI layer (Looker) already connected
- Streaming inserts from Make.com via the BigQuery connector

### Why Google Sheets for the feedback loop (vs proper DB)

- Sales lead and SDRs can read/comment on diffs without engineering involvement
- Cheap, fast to set up, fast to iterate
- Migrate to BigQuery + Looker dashboard once weekly review process matures (likely Q3 2026)

---

## Total Stack Cost (~$4,800/month, 200 leads/week)

| Tool | Monthly cost | Notes |
|---|---|---|
| Make.com (Pro plan) | $99 | 10K ops/month, well within limits |
| Apify | $250 | Pay-per-actor-run, ~800 runs/month |
| Apollo.io (Pro) | $499 | 5K credits/month |
| Perplexity API | $400 | ~80K queries/month |
| Anthropic API (Claude) | $1,800 | ~12M input + 3M output tokens/month |
| Instantly.ai (Hyperflow) | $97 | 8 mailboxes |
| HubSpot (Sales Hub Pro) | $1,500 | already in spend |
| Slack | $0 | already in spend |
| BigQuery | $80 | low-frequency queries |
| Google Sheets | $0 | already in spend |
| **Total incremental** | **~$3,300** | (excluding HubSpot/Slack already paid) |

vs. fully-loaded cost of 2 FTE SDRs doing manual qualification (~$15K/month). ~80% cost reduction on the qualification function alone.

---

## What I'd Reconsider in 12 Months

- **Replace Apollo with a more SC-native data provider** if one matures (current SC-specific firmographic tools are immature)
- **Move scoring + drafting to a fine-tuned smaller model** if we accumulate enough labeled examples (current estimate: ~5K labeled leads needed)
- **Add a dedicated intent layer** (Bombora, G2 buyer intent) for pre-form signal capture
- **Self-host Apify actors** if cost or reliability becomes an issue
