# Case Study: AI-Powered Lead Qualification & Outreach Automation

> A 6-week implementation that reclaimed ~80% of sales-rep qualification time and dropped lead response time from 54 hours to 6 hours for a US-based supply chain management company.

---

## The Company

A US-based supply chain management company offering ocean freight, FTL/LTL, intermodal, and warehousing services. ~287 employees, mid-market focus (target customer: $1M–$10M annual freight spend), with strongest network coverage on Pacific lanes (China/Vietnam → US West Coast) and US domestic FTL.

Inbound lead sources: web form on the marketing site, LinkedIn ads landing pages, partner referrals, RFP responses.

---

## The Problem

The sales team was spending **60–70% of their time** on inbound lead qualification. With ~200 leads/week arriving from web forms, the manual process per lead looked like:

| Step | Avg time | Tool |
|---|---|---|
| Read form submission | 2 min | HubSpot |
| Look up company on LinkedIn | 5 min | LinkedIn |
| Check Apollo for contact details | 3 min | Apollo |
| Search news + recent activity | 4 min | Google + LinkedIn |
| Check CRM for duplicates | 3 min | HubSpot |
| Score lead (informal) | 2 min | mental |
| Draft personalized email | 12 min | Gmail |
| Total per lead | **~31 min** | 6+ tools |

200 leads/week × 31 min = **103 hours/week** across the team. That's two full-time SDRs doing nothing but qualification.

The downstream consequences:

- **Average lead response time: 54 hours** (industry benchmark for B2B is <1 hour for best-in-class)
- **Inconsistent quality**: some leads got a hand-crafted 200-word email, some got a 2-line "happy to chat" reply, some got missed entirely
- **No systematic prioritization**: a Tier 1 enterprise lead with a $10M opportunity got the same SLA as a Tier 3 startup
- **Rep burnout**: top performers started ignoring inbound and focusing only on their own outbound, where they had control over quality
- **Lost deals**: in a Q4 win/loss review, 23% of lost-to-competitor deals cited "they responded faster" as a contributing factor

---

## The Goal (Set with Sales Lead Upfront)

Two binary success criteria, both measurable at 6-week mark:

1. **≥30% reduction in average lead response time**
2. **Measurable lift in lead-to-meeting conversion rate**

Plus three secondary goals:

3. Reclaim ≥50% of rep time from qualification
4. Eliminate lead response inconsistency (target: every Tier 1 lead gets approved outreach within 6 business hours)
5. Generate a feedback signal that lets us improve the system over time

---

## The Solution

A 5-agent Waterfall pipeline orchestrated in Make.com:

1. **Intake & Scraping** — Apify (LinkedIn) + Apollo.io (firmographics)
2. **Validation** — Perplexity API (live web checks)
3. **Deduplication** — HubSpot + custom fuzzy matcher
4. **TAM → SQL Scoring** — Claude API + custom BANT-S model
5. **Outreach** — Claude (drafting) + Slack (rep approval) + Instantly.ai (sending)

Phase gates between every agent ensure bad leads fail fast and never incur downstream costs.

A human rep approves every email before it sends. This is a hard constraint, not a temporary safety measure.

See [`ARCHITECTURE.md`](../ARCHITECTURE.md) for technical detail.

---

## Results (6 weeks post-launch)

### Primary metrics

| Metric | Before | After | Δ |
|---|---|---|---|
| Avg. lead response time | 54 hrs | **6 hrs** | **−89%** |
| Rep time on qualification | ~12 hrs/week | **~2 hrs/week** | **−83%** |
| Lead-to-meeting conversion | 11% | **17%** | **+55%** |

Both primary success criteria hit within 6 weeks. Goal was 30% response-time reduction; we delivered 89%.

### Quality & adoption metrics

| Metric | Result |
|---|---|
| Email approval rate by reps (proxy for draft quality) | 83% approved as-is or with minor edits |
| Reps' Net Promoter Score for the system (internal survey) | +47 |
| Tier 1 leads receiving outreach within 6 business hours | 96% (vs. 31% baseline) |
| Pipeline-attributed revenue (12-week trailing) | +$1.4M incremental closed-won |

### Cost & efficiency metrics

| Metric | Before | After |
|---|---|---|
| Cost per qualified lead | $42 | **$11** |
| Monthly tool spend (Apify+Apollo+Perplexity+Claude+Instantly+Make) | — | $4,800 |
| Reclaimed FTE-equivalent (qualification time) | — | ~2.0 FTEs redeployed to outbound |

The reclaimed rep time was redirected to outbound prospecting and existing-customer expansion. Outbound meetings booked rose 34% in the same 6-week window.

---

## What Worked

1. **Setting binary success criteria with sales upfront.** No ambiguity at week 6 about whether the project worked.
2. **Phase gates.** Validation failures never hit Claude scoring — saved ~$1,800/month in token spend that would have been wasted on dead leads.
3. **Human-in-the-loop on sending.** Built rep trust quickly. By week 4, 83% of drafts went out with no edits, but the existence of the gate kept rep buy-in high.
4. **Per-rep mailbox routing.** Emails come from the actual SDR, not a generic alias. Open rates were 2.3x our prior outbound benchmark.
5. **The feedback loop (eventually).** Once we wired diff capture to a sheet, prompt iteration became data-driven. Top patterns: reps shorten subjects, remove "I noticed that," add lane references. Each became a prompt patch.

## What Didn't Work (Lessons)

1. **First version of the scoring model was too strict** (SQL threshold = 80). Recall was poor; we missed Tier 2 leads that would have converted. Lowered to 75, then 70 over two iterations.
2. **First prompt for outreach was a single mega-prompt.** Hallucinations were frequent. Splitting into extract-then-draft-then-audit cut hallucinations by ~85%.
3. **Initial dedup used only domain match.** Missed ~12% of dupes (M&A cases, subsidiary domains). Adding fuzzy + parent-company lookup closed the gap.
4. **We didn't capture the diff for the first month.** Lost a month of free training signal. Now logged from day one on every new project.

---

## What I'd Do Differently

If I were starting over today:

1. **Capture rep edits from week 1.** Don't wait until you "have time to set up the sheet."
2. **Use a vector embedding similarity check for dedup, not just fuzzy matching.** Catches more "same company, different entity" cases.
3. **Add an intent-monitoring agent** that watches G2, Capterra, and trade publications for buying signals between form submissions. Often the form is a lagging indicator of intent that started 2-3 weeks earlier.
4. **Move from Make.com to a hybrid (Make for orchestration, Temporal for stateful long-running flows)** once volume crosses ~1000 leads/week. Make is great at <500 leads/week; it strains beyond that.
5. **Build the LLM-as-judge eval harness on day one.** We rebuilt prompts by feel for the first 4 weeks before formalizing offline evals. Painful in retrospect.

---

## Tips for Adapting This to Your Own Domain

- **Swap the stack for tools you've actually used** — authenticity matters more than the specific tools listed
- **Lead with the business pain, not the tech.** "Reps spent 12 hrs/week on qualification" lands harder than "we used Claude with structured JSON outputs"
- **Quantify everything**, even rough numbers. "$40-80K/quarter in expedites" signals analytical thinking
- **Mention a tradeoff or lesson learned** (like our feedback loop gap) — shows maturity, not just success theater
- **Match your Phase Gates to your domain.** Supply chain has compliance gates; healthcare has HIPAA gates; fintech has KYC gates. The waterfall structure is universal; the gates are domain-specific.

---

## Appendix: Team & Timeline

**Team (part-time across 6 weeks):**
- 1 AI Ops engineer (me) — full-time on the build
- Sales Lead — 2 hrs/week for sign-offs and feedback
- Marketing Lead — 1 hr/week for template review
- 4 SDRs — 30 min/week for testing and feedback during build; ongoing approvals after launch

**Timeline:**
- Week 1: Discovery, success criteria, schema design
- Week 2: Agents 1+2 (intake, validation) live in staging
- Week 3: Agents 3+4 (dedup, scoring) live in staging
- Week 4: Agent 5 (outreach) live in staging; first test sends to internal addresses
- Week 5: Limited production rollout (50 leads/day); rep training; tuning
- Week 6: Full production (200+ leads/week); first metrics report
- Weeks 7-12: Iteration based on feedback loop; feature additions
