# Workflow

A step-by-step walkthrough of how a single inbound lead moves through the system, from form submission to either a sent email or a logged outcome.

---

## Trigger: Web Form Submission

Form lives on `company.com/get-quote`. Built in Typeform, posts via webhook to a Make.com scenario.

**Captured fields (canonical):**
- `company_name` (required)
- `business_email` (required, validated against personal-email blocklist)
- `contact_name`, `title`, `phone`
- `mode_of_freight` (multi-select: Ocean / Air / FTL / LTL / Parcel / Intermodal / Warehousing)
- `annual_freight_spend_band` (<$500K / $500K–1M / $1–5M / $5–10M / $10M+)
- `lanes` (free text, e.g. "China → US West Coast")
- `commodity_type` (Standard / Hazmat / Cold-chain / Oversized / Other)
- `current_provider` (free text, optional)
- `pain_point` (free text, required, 50-char min)
- `timeline` (Immediate / 1–3 months / 3–6 months / Exploring)

---

## Step-by-Step Flow

### Step 1 — Webhook Receipt (T+0s)

Make.com receives POST. First module: **idempotency check**.
- Compute `dedupe_key = SHA256(email + form_id + floor(timestamp / 300s))`
- If key exists in Make.com data store → reject as duplicate, exit.
- Else → store key, proceed.

**Output:** raw form payload + `lead_id` (UUID).

---

### Step 2 — Agent 1: Intake & Scraping (T+10s → T+45s)

**2a. Field normalization**
- Lowercase email, strip whitespace, validate phone format (libphonenumber).
- Extract domain from email; check against personal-email blocklist (gmail, yahoo, outlook, hotmail, proton, icloud, aol).
- If personal email: tag `lead_quality: personal_email`, deduct 30 from base score.

**2b. Apify enrichment (parallel)**
- Trigger LinkedIn company actor with domain.
- Returns: company size, industry, HQ location, founded year, key employee titles.

**2c. Apollo.io enrichment (parallel)**
- Lookup by domain.
- Returns: revenue band, employee count, funding stage, technologies used, decision-maker contacts.

**2d. Merge into `intake_record`** — see schema in `config/system_schema.json`.

**Phase Gate 1:**
- ✅ Required fields present
- ✅ Domain resolves to corporate entity
- ✅ At least one enrichment source returned data
- ❌ → route to `quarantine` table; alert ops if quarantine rate >5%/day

---

### Step 3 — Agent 2: Lead Validation (T+45s → T+1m30s)

**3a. Build 4 Perplexity queries**

```text
Q1: "Is {company_name} ({domain}) currently operating? Recent news from last 90 days only."
Q2: "Does {company_name} ship via {mode_of_freight}? Any public evidence?"
Q3: "What is {company_name}'s stated logistics scale (annual revenue, shipment volume, # warehouses)?"
Q4: "Has {company_name} issued an RFP for logistics or 3PL services in last 6 months? Any contract renewal signals?"
```

**3b. Parse responses** — Perplexity returns text + citations. We extract:
- Boolean: `is_operating` (Q1)
- Boolean: `mode_match` (Q2)
- Numeric: `revenue_estimate_usd`, `shipment_volume_band` (Q3)
- Boolean: `rfp_open`, `contract_renewal_window_days` (Q4)

**3c. Compute validation score (0–100)**
```
validation_score =
    (is_operating ? 30 : 0) +
    (mode_match ? 25 : 0) +
    (revenue_in_target_band ? 20 : 0) +
    (rfp_open ? 25 : (contract_renewal_window_days < 90 ? 15 : 0))
```

**Phase Gate 2:**
- ✅ `validation_score > 60`
- ✅ No red-flag keywords detected (`bankruptcy`, `chapter 11`, `shut down`, `ceased operations`)
- ❌ → write to HubSpot `nurture` list with reason; pipeline ends here for this lead.

---

### Step 4 — Agent 3: Deduplication (T+1m30s → T+1m45s)

**4a. Domain hash check**
- `domain_hash = SHA256(normalize_domain(email_domain))`
- Query HubSpot: `GET /contacts?domain_hash={hash}`
- If exact match found:
  - Append form data as new activity on existing contact
  - Notify owning rep in Slack
  - Pipeline ends (no new outreach — they already have a relationship)

**4b. Fuzzy company-name check**
- Run Levenshtein + token-sort ratio against last 18 months of HubSpot company records
- Threshold: ratio >= 88
- If fuzzy match found:
  - Post to `#dedup-review` Slack channel with side-by-side comparison
  - Pipeline pauses awaiting human decision (5-min SLA)
  - Default if no response in 30 min: treat as net-new but flag for follow-up

**4c. Parent-company lookup** (catches M&A cases)
- Query Crunchbase API: is this domain owned by a parent already in our CRM?
- If yes → route as in 4a.

**Phase Gate 3:** Lead is confirmed **net-new** OR has been merged.

---

### Step 5 — Agent 4: TAM → SQL Scoring (T+1m45s → T+2m30s)

**5a. Prompt 1 — BANT-S signal extraction (Claude, temp=0.2)**

Claude receives the full enriched + validated record and returns:

```json
{
  "budget_band": "1M_to_5M",
  "budget_evidence": "Annual freight spend self-reported as $1-5M; Apollo revenue band $50-100M aligns",
  "authority_tier": "decision_maker",
  "authority_evidence": "Title 'VP of Supply Chain' at company with <500 employees",
  "need_signals": ["capacity_constraint", "visibility_gap"],
  "need_evidence": "Pain point text mentions 'losing track of containers in Pacific transit' and 'peak season capacity issues'",
  "timeline_window_days": 60,
  "timeline_evidence": "Self-reported '1-3 months'; Perplexity Q4 confirmed RFP issued 30 days ago",
  "sc_fit_score": 85,
  "sc_fit_evidence": "Mode (Ocean) matches our Pacific lane network; commodity (standard) is core competency"
}
```

**5b. Prompt 2 — Composite scoring (Claude, temp=0)**

Apply weighted formula from `config/lead_scoring_model.json`:

```
sql_score = (budget_score × 0.25)
          + (authority_score × 0.20)
          + (need_score × 0.20)
          + (timeline_score × 0.15)
          + (sc_fit_score × 0.20)
```

Returns:
```json
{
  "sql_score": 82,
  "tier": "Hot",
  "reasoning": "Strong on all five axes. Decision-maker confirmed, budget in target band, active RFP creates urgency, mode/lane perfect fit. Recommend SDR1 (Pacific lanes specialist) for immediate outreach.",
  "recommended_owner": "SDR_pacific_lanes",
  "recommended_play": "displacement_play_v3"
}
```

**Phase Gate 4:**
- ✅ `sql_score > 70`
- ✅ Weekly batch sign-off by sales lead (sales lead reviews aggregated batch every Monday 9am)
- ✅ HubSpot deal created in `SQL` stage, owner assigned via round-robin within tier
- ❌ → Add to nurture sequence; marketing owns from here.

---

### Step 6 — Agent 5: Outreach Drafting & Send (T+2m30s → T+5m, then human SLA)

**6a. Draft generation (Claude, temp=0.7)**

Prompt assembles:
- Scored lead JSON (from Agent 4)
- Recent company news snippets (from Agent 2 Perplexity)
- Lane/mode-specific case study from our library (matched by metadata)
- Mutual LinkedIn connections (from Apollo)
- Outreach template guardrails (no superlatives, no fake urgency, mention specific pain point)

Returns 2 variants: **Variant A** (case-study angle), **Variant B** (peer-comparison angle).

**6b. Fact-grounding audit (Claude, temp=0)**

Second Claude call: "For each factual claim in this email, point to the exact source field in the input JSON. Reject if any claim is unsourced." If audit fails → regenerate up to 2x; if still failing → fall back to template.

**6c. Slack approval**

Post to `#lead-approvals`:
```
🔥 New SQL: Acme Logistics (Score: 82, Owner: @sdr_pacific)
Variant A: [link to draft]
Variant B: [link to draft]
[Approve A] [Approve B] [Edit] [Reject]
```

Rep SLA: 30 minutes during business hours, 2 hours otherwise.

**6d. Diff capture (the feedback loop)**

If rep edits, the diff (original → final) is logged to a Google Sheet:
| timestamp | lead_id | variant | original | final | diff_summary |

Weekly: AI Ops mines top-N diffs to identify prompt improvement opportunities. This is what turns the one-way waterfall into a self-improving system.

**6e. Send via Instantly.ai**

- Mailbox selected from rep's connected pool
- Pre-flight: SPF/DKIM/DMARC pass, unsubscribe link present, physical address in footer
- Send
- Activity logged to HubSpot deal
- Reply monitoring active for 14 days

**Phase Gate 5:** Explicit rep action. No email leaves the system without it.

---

## End State

After Step 6, one of four terminal states:

1. **Sent + tracked** — email out, reply monitoring on, deal in `SQL_Contacted` stage
2. **Nurture** — email not sent (gate failure), contact in nurture sequence, marketing owns
3. **Merged** — duplicate of existing contact, activity appended, original rep notified
4. **Quarantined** — failed earlier gates, awaiting human triage

Every state is logged. Every record is queryable. Every cost is attributed.

---

## SLAs

| Stage | Target | P95 |
|---|---|---|
| Form → Agent 1 complete | 60 sec | 90 sec |
| Form → Agent 4 complete (Slack notification) | 5 min | 10 min |
| Slack notification → rep approval | 30 min (biz hrs) | 2 hr |
| Approval → email sent | 60 sec | 3 min |
| **Total: form → email** | **6 min + rep SLA** | **~30 min biz hrs** |

vs. baseline of **48–72 hours** manual.

---

## What This Workflow Is *Not*

- Not a replacement for human judgment. Reps are the final gate, always.
- Not a one-time setup. Prompts, scoring weights, and templates are tuned weekly based on the feedback loop.
- Not a silver bullet for bad leads. Garbage in (personal email, vague form) → garbage tagged and routed to nurture, never to a rep's inbox.
- Not autonomous. Five phase gates exist precisely to keep the system human-controlled at every consequential decision point.
