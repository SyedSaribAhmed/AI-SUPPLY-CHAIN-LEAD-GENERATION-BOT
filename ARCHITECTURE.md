# Architecture

## System Overview

This is a **5-agent Waterfall pipeline** orchestrated in Make.com. Each agent is a self-contained logical unit with a typed input contract, a typed output contract, and a phase gate that must pass before the next agent fires.

---

## End-to-End Flow

```mermaid
flowchart TD
    A[Web Form Submission<br/>Typeform / HubSpot Form] -->|webhook| B[Make.com Scenario]
    B --> C[Agent 1: Intake & Scraping<br/>Apify + Apollo.io]
    C --> G1{Gate 1<br/>Record count ≥ N<br/>+ schema valid}
    G1 -->|fail| ERR[Error Router]
    G1 -->|pass| D[Agent 2: Lead Validation<br/>Perplexity API]
    D --> G2{Gate 2<br/>Validation score > 60}
    G2 -->|fail| LOG[Log to nurture queue]
    G2 -->|pass| E[Agent 3: Deduplication<br/>HubSpot + fuzzy match]
    E --> G3{Gate 3<br/>0 duplicates<br/>+ domain hash unique}
    G3 -->|dup| MERGE[Merge into existing CRM record]
    G3 -->|pass| F[Agent 4: TAM → SQL Scoring<br/>Claude API + BANT-S]
    F --> G4{Gate 4<br/>SQL score > 70<br/>+ sales-lead approval}
    G4 -->|fail| NUR[HubSpot nurture sequence]
    G4 -->|pass| H[Agent 5: Outreach Drafting<br/>Claude + Instantly.ai]
    H --> G5{Gate 5<br/>Rep approves in Slack}
    G5 -->|edit| LOOP[Capture diff → feedback sheet]
    G5 -->|approve| SEND[Instantly.ai sends email]
    G5 -->|reject| ARCHIVE[Archive + log reason]
    LOOP --> SEND
    SEND --> CRM[HubSpot: Deal created<br/>Rep assigned<br/>Activity logged]
    ERR --> ALERT[Slack alert to ops]

    style C fill:#e3f2fd,stroke:#1976d2
    style D fill:#f3e5f5,stroke:#7b1fa2
    style E fill:#e8f5e9,stroke:#388e3c
    style F fill:#fff3e0,stroke:#f57c00
    style H fill:#fce4ec,stroke:#c2185b
    style G1 fill:#fffde7,stroke:#f9a825
    style G2 fill:#fffde7,stroke:#f9a825
    style G3 fill:#fffde7,stroke:#f9a825
    style G4 fill:#fffde7,stroke:#f9a825
    style G5 fill:#fffde7,stroke:#f9a825
```

---

## Agent 1 — Intake & Scraping

**Purpose:** Receive raw form submission, normalize fields, enrich with firmographic data.

**Input contract:**
```json
{
  "form_id": "string",
  "submitted_at": "ISO-8601",
  "raw_fields": { "company": "string", "email": "string", "...": "..." }
}
```

**Output contract:** See `LeadRecord.intake` in `config/system_schema.json`.

```mermaid
sequenceDiagram
    participant F as Form (Typeform)
    participant M as Make.com
    participant Ap as Apify
    participant Ao as Apollo.io
    participant S as Storage (Sheet)

    F->>M: webhook POST /lead
    M->>M: normalize fields (trim, lowercase email, parse phone)
    M->>Ap: trigger LinkedIn company actor
    Ap-->>M: company size, industry, HQ, tech stack
    M->>Ao: enrich domain
    Ao-->>M: revenue band, employee count, funding, key contacts
    M->>S: write intake_record.json
    M->>M: emit Gate 1 check
```

**Phase gate 1:**
- All required fields present (`company`, `email`, `mode_of_freight`)
- Domain resolves to a real company (not a personal Gmail)
- ≥1 enrichment source returned data

---

## Agent 2 — Lead Validation

**Purpose:** Verify the company actually exists, is operating, and matches our ICP signals using **live web data** (not stale embeddings).

```mermaid
flowchart LR
    IN[Enriched record] --> Q[Build 4 Perplexity queries:<br/>1. Is COMPANY currently operating?<br/>2. Does COMPANY ship via MODE?<br/>3. What is COMPANY's stated logistics scale?<br/>4. Recent news / RFP signals?]
    Q --> P[Perplexity API<br/>sonar-large model]
    P --> J[Parse JSON responses]
    J --> S[Compute validation score<br/>0–100]
    S --> G{Score > 60?}
    G -->|yes| OUT[Pass to Agent 3]
    G -->|no| NQ[Nurture queue<br/>+ reason logged]
```

**Phase gate 2:** validation score > 60 AND no red flags (bankruptcy, acquisition, "shut down" keywords).

**Why Perplexity over RAG/embeddings:** supply chain companies change parents/brands constantly (M&A is heavy). Embedding indexes go stale within weeks. Live web is the only reliable source.

---

## Agent 3 — Deduplication

**Purpose:** Prevent duplicate outreach to existing CRM contacts. Critical for brand trust.

```mermaid
flowchart TD
    IN[Validated lead] --> H[Compute domain hash<br/>SHA-256 of normalized domain]
    H --> Q1[Query HubSpot by domain_hash]
    Q1 --> E1{Exact match?}
    E1 -->|yes| MERGE[Merge: append form data<br/>to existing contact + alert owner rep]
    E1 -->|no| F[Fuzzy match on company name<br/>Levenshtein + token sort ratio<br/>threshold = 88]
    F --> E2{Fuzzy match?}
    E2 -->|yes| REVIEW[Flag for human review<br/>Slack: 'possible dup, confirm']
    E2 -->|no| OUT[Pass to Agent 4 as net-new]
```

**Phase gate 3:** Lead is confirmed **net-new** OR has been merged into an existing record (in which case the pipeline halts and the existing rep is notified — no duplicate outreach).

**Edge cases handled:**
- Same company, different TLDs (acme.com vs acme.us) → caught by fuzzy + parent-company lookup
- Same company, post-acquisition (Old-Co → New-Co) → flagged via Perplexity acquisition check from Agent 2
- Different employees of same company submitting forms → merged at company level, both contacts retained

---

## Agent 4 — TAM → SQL Scoring

**Purpose:** Apply a domain-specific scoring model (BANT-S: Budget, Authority, Need, Timeline, Supply-chain fit) and decide if this is a Sales-Qualified Lead.

```mermaid
flowchart LR
    IN[Net-new validated lead] --> P1[Prompt 1: Extract<br/>structured BANT-S signals<br/>as JSON]
    P1 --> C1[Claude API<br/>temp=0.2]
    C1 --> J1[Parsed JSON:<br/>budget_band, authority_tier,<br/>need_signals[], timeline_window,<br/>sc_fit_score]
    J1 --> P2[Prompt 2: Score lead 0–100<br/>using weighted BANT-S formula<br/>+ explanation]
    P2 --> C2[Claude API<br/>temp=0]
    C2 --> J2[score: 0–100<br/>tier: Hot/Warm/Cold<br/>reasoning: string]
    J2 --> G{Score > 70?<br/>+ sales-lead<br/>weekly approval}
    G -->|yes| HUB[HubSpot:<br/>Create Deal<br/>Stage = SQL<br/>Owner = round-robin]
    G -->|no| NUR[HubSpot:<br/>Add to nurture<br/>Owner = marketing]
    HUB --> OUT[Pass to Agent 5]
```

**BANT-S weighting (configurable in `config/lead_scoring_model.json`):**
- Budget (annual freight spend): 25%
- Authority (decision-maker title): 20%
- Need (pain signals: capacity, cost, visibility): 20%
- Timeline (RFP open / contract renewal in <90 days): 15%
- Supply-chain fit (mode + lane match): 20%

**Phase gate 4:** Composite score > 70 **AND** weekly batch sign-off by sales lead (compliance + quality control).

---

## Agent 5 — Outreach Drafting & Send

**Purpose:** Draft a personalized first-touch email, route through human approval, send via Instantly.ai.

```mermaid
sequenceDiagram
    participant A4 as Agent 4 output
    participant CL as Claude (drafting)
    participant SL as Slack (rep)
    participant FB as Feedback Sheet
    participant IN as Instantly.ai
    participant HU as HubSpot

    A4->>CL: pass scored lead JSON + outreach template
    CL->>CL: draft subject + body + 2 variants
    CL->>SL: post to #lead-approvals channel<br/>with Approve/Edit/Reject buttons
    SL-->>SL: rep reviews (target: <30 min SLA)
    alt Approved as-is
        SL->>IN: send via assigned mailbox
    else Edited
        SL->>FB: log diff (original vs edited)
        SL->>IN: send edited version
    else Rejected
        SL->>HU: archive + log rejection reason
    end
    IN->>HU: log activity
    IN-->>SL: notify on reply/open
```

**Phase gate 5:** Explicit rep action (approve / edit / reject). No email leaves the system without human approval — this is non-negotiable for brand and compliance.

**Personalization signals injected into prompt:**
- Recent company news (from Perplexity)
- Specific lane/mode pain points from form
- Mutual LinkedIn connections (from Apollo)
- Reference to a relevant case study from our library (if commodity match)

---

## Error Handling & Observability

```mermaid
flowchart TD
    AGENT[Any Agent] -->|exception| EH[Error Handler Module]
    EH --> CLASS{Classify}
    CLASS -->|API rate limit| BACK[Exponential backoff<br/>retry 3x]
    CLASS -->|API down| QUEUE[Park in retry queue<br/>cron retries every 15min]
    CLASS -->|Schema fail| QUAR[Quarantine record<br/>alert ops in Slack]
    CLASS -->|LLM refusal| FB2[Fall back to template<br/>flag for review]
    CLASS -->|Unknown| PAGE[PagerDuty alert<br/>+ full payload to Sentry]

    BACK --> RESUME[Resume pipeline]
    QUEUE --> RESUME
    QUAR --> HUMAN[Human triage]
    FB2 --> HUMAN
```

**What we log per record:**
- Full input + output of every agent
- Latency per agent
- Cost per agent (token count × model price)
- Gate decisions + reasoning
- Final outcome (sent / nurture / rejected / errored)

Stored in BigQuery, dashboarded in Looker. Weekly review with sales ops.

---

## Why Waterfall Fits Here (and Agile Doesn't)

Waterfall is the right call because each agent's output is the **strict prerequisite** for the next:

- You cannot score TAM without **deduped leads** (Agent 4 needs Agent 3 done)
- You cannot dedupe before **validating** (Agent 3 needs Agent 2 confirming the company exists)
- You cannot validate without **enriched data** (Agent 2 needs Agent 1's firmographics)
- You cannot outreach without **SQL scoring** (Agent 5 needs Agent 4's tier)

The pipeline is fundamentally linear and phase-gated — exactly what Waterfall was designed for. Agile loops would create race conditions (e.g., scoring a lead that's actually a duplicate of a customer the rep already owns).

The classic Waterfall weakness (no feedback) is solved by the **feedback loop in Agent 5**: rep edits flow back to retune Agent 4's prompts each sprint. This turns the one-way waterfall into a self-improving pipeline without breaking the linear contract.
