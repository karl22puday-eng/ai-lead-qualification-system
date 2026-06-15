# AI Lead Qualification & CRM Automation System — Build Guide

**Author:** Karl Chretien Puday
**Goal:** Build a portfolio-grade, end-to-end system that captures leads, qualifies them with an AI agent (RAG-backed), scores them 0–100, stores them in a CRM database, and auto-routes hot leads — using a 100% free, no-subscription stack.

> This document is both your **build process** and your **portfolio documentation**. Commit it to the repo.

---

## 0. What you're building (at a glance)

```
                ┌─────────────────────────────────────────────────────────┐
                │                  AI LEAD QUALIFICATION SYSTEM            │
                └─────────────────────────────────────────────────────────┘

  [Lead]                                                            [You / "Sales"]
    │                                                                     ▲
    ▼                                                                     │
┌─────────────┐    webhook    ┌──────────────────────────────┐           │
│ Capture Form │ ───────────▶ │            n8n               │           │
│ (GitHub      │   (JSON)     │  ┌────────────────────────┐  │  Telegram │
│  Pages)      │              │  │ 1. Receive + validate  │  │  alert    │
└─────────────┘              │  │ 2. AI Agent qualifies  │──┼──────────▶│
                              │  │    (RAG over docs)     │  │           │
┌─────────────┐              │  │ 3. Score 0–100         │  │  Email    │
│  Dashboard   │ ◀─ reads ──  │  │ 4. Save to CRM         │──┼──────────▶ Lead
│ (GitHub      │  Supabase    │  │ 5. Route hot leads     │  │
│  Pages)      │              │  └────────────────────────┘  │
└─────────────┘              └──────────────┬───────────────┘
       ▲                                     │
       │            ┌────────────────────────┼───────────────┐
       │            ▼                        ▼                ▼
       │      ┌──────────┐           ┌──────────────┐  ┌──────────┐
       └───── │ Supabase │           │ Groq / Gemini│  │ pgvector │
              │  (CRM DB)│           │    (LLM)     │  │  (RAG)   │
              └──────────┘           └──────────────┘  └──────────┘
```

**Tech stack (all free, no card required):**

| Layer | Tool | Role |
|---|---|---|
| Automation | **n8n Cloud** (hosted, v2.26.3) | Orchestrates the whole flow — public webhooks, no Docker/ngrok |
| LLM | **Groq** (Llama 3.x) or **Google Gemini** | Qualification + scoring reasoning |
| Database / CRM | **Supabase** (Postgres) | Stores leads, pipeline stages |
| RAG store | **Supabase pgvector** | Embeddings of company docs |
| Frontend | **GitHub Pages** | Capture form + dashboard |
| Notifications | **Telegram Bot** + **Gmail** | Alerts + first-touch email |
| Source control | **GitHub** | Portfolio repo |

---

## 1. Prerequisites & free accounts

Create these (all free, **no credit card**):

- [ ] **GitHub account** — you have this.
- [ ] **Docker Desktop** for Windows — https://www.docker.com/products/docker-desktop/ (free).
- [ ] **Supabase account** — https://supabase.com (free tier).
- [ ] **Groq account** — https://console.groq.com (free API key) — *primary LLM*.
- [ ] **Google AI Studio** — https://aistudio.google.com (free Gemini key) — *backup LLM + embeddings*.
- [ ] **Telegram account** + the **@BotFather** bot to create a bot token.
- [ ] **Gmail** — you have this (used for SMTP/first-touch email).

**Time budget:** ~8–12 focused hours total, spread over a few days.

---

## 2. Phase 0 — Environment (n8n Cloud — hosted)

**Karl is using n8n Cloud v2.26.3 (hosted).** No Docker, no ngrok — the workspace is
already running and webhooks are publicly reachable. This is the simpler path.

### 2.1 Confirm access
Log into the n8n Cloud workspace. Note your instance base URL — it looks like
`https://<your-subdomain>.app.n8n.cloud`.

### 2.2 Webhook URLs (important)
Every Webhook node in Cloud exposes **two** URLs, shown in the node panel:
- **Test URL** (`/webhook-test/...`) — only live while you click **"Listen for test event"**;
  use it while building so you can watch executions.
- **Production URL** (`/webhook/...`) — live whenever the workflow is **Active**; this is
  the one the GitHub Pages form points at in the final demo.

Path convention for this project: `lead-intake` →
`https://<subdomain>.app.n8n.cloud/webhook/lead-intake`.

### 2.3 Credentials
Store every secret (Supabase service key, Groq, Gemini, Telegram, Gmail) in
**n8n → Credentials**, not in node fields. Cloud encrypts them at rest.

> **Note (cost honesty):** n8n Cloud is a paid product on a free **trial** (not
> free-forever). Fine for building/demoing the portfolio now. If the trial ends and you
> want a free always-on instance, self-host via Docker later — your exported
> `/workflows/*.json` import into either with no changes, so nothing is wasted.

---

## 3. Phase 1 — Supabase (CRM database + RAG store)

### 3.1 Create the project
New project → name it `ai-lead-crm` → set a DB password → wait ~2 min for provisioning.

### 3.2 Enable pgvector + create schema
Go to **SQL Editor** → paste and run (this file is also saved at `db/schema.sql` in the repo):

```sql
-- Enable vector extension for RAG
create extension if not exists vector;

-- LEADS: your "CRM" table
create table if not exists leads (
  id              uuid primary key default gen_random_uuid(),
  full_name       text not null,
  email           text not null,
  phone           text,
  message         text,                    -- raw inquiry from the form
  budget          text,                    -- e.g. "$1k-5k", captured or inferred
  urgency         text,                    -- "high" | "medium" | "low"
  source          text default 'website',
  score           int  default 0,          -- 0..100 from the AI scorer
  temperature     text default 'cold',     -- "hot" | "warm" | "cold"
  ai_summary      text,                    -- AI's qualification summary
  stage           text default 'new',      -- new -> qualified -> contacted -> won/lost
  created_at      timestamptz default now()
);

-- KNOWLEDGE BASE: company docs for RAG (FAQ, pricing, services)
create table if not exists kb_documents (
  id          uuid primary key default gen_random_uuid(),
  content     text not null,
  metadata    jsonb default '{}'::jsonb,
  embedding   vector(768)                  -- 768 = Gemini gemini-embedding-001 (outputDimensionality=768)
);

-- Similarity search function used by the RAG step
create or replace function match_documents (
  query_embedding vector(768),
  match_count int default 5
) returns table (id uuid, content text, metadata jsonb, similarity float)
language sql stable as $$
  select id, content, metadata,
         1 - (kb_documents.embedding <=> query_embedding) as similarity
  from kb_documents
  order by kb_documents.embedding <=> query_embedding
  limit match_count;
$$;
```

### 3.3 Grab your keys
**Project Settings → API** → copy the **Project URL** and the **service_role** key (used by n8n).

---

## 4. Phase 2 — LLM & embeddings keys

- **Groq:** Console → API Keys → create key. Model to use: `llama-3.3-70b-versatile`. (Fast + free.)
- **Gemini:** AI Studio → Get API key. Used for **embeddings** (`gemini-embedding-001` with `outputDimensionality: 768`) and as an LLM backup. *(Note: the older `text-embedding-004` was retired on this API; `gemini-embedding-001` is the current model and supports emitting 768 dims to match the `vector(768)` column.)*

Keep keys in a local `.env` (never commit it — add to `.gitignore`):

```
SUPABASE_URL=...
SUPABASE_SERVICE_KEY=...
GROQ_API_KEY=...
GEMINI_API_KEY=...
TELEGRAM_BOT_TOKEN=...
TELEGRAM_CHAT_ID=...
```

---

## 5. Phase 3 — Seed the knowledge base (RAG ingestion)

Create a few "company" docs in `kb/` (FAQ.md, pricing.md, services.md) — invent a fictional business (e.g., a web-design agency). Then build a **one-time n8n ingestion workflow**:

1. **Read files** (or paste text via a Manual Trigger).
2. **Split** into ~500-char chunks (n8n Code node or Text Splitter).
3. For each chunk → **HTTP Request** to Gemini `gemini-embedding-001` (`outputDimensionality: 768`) → get a 768-dim vector.
4. **Supabase node → Insert** into `kb_documents` (`content`, `embedding`).

> Run this once. Now your AI can answer lead questions grounded in "company" knowledge. Export this workflow as `workflows/01_kb_ingestion.json`.

---

## 6. Phase 4 — The capture form (GitHub Pages)

Create `frontend/index.html` — a clean form (name, email, phone, message, budget, urgency). On submit, `fetch()` POSTs JSON to your n8n webhook URL.

```html
<form id="leadForm">
  <input name="full_name" placeholder="Full name" required>
  <input name="email" type="email" placeholder="Email" required>
  <input name="phone" placeholder="Phone">
  <select name="budget">
    <option>Under $1k</option><option>$1k–$5k</option><option>$5k+</option>
  </select>
  <select name="urgency">
    <option value="low">Just exploring</option>
    <option value="medium">Within a month</option>
    <option value="high">ASAP</option>
  </select>
  <textarea name="message" placeholder="What do you need?"></textarea>
  <button>Submit</button>
</form>
<script>
const WEBHOOK = "https://YOUR-SUBDOMAIN.app.n8n.cloud/webhook/lead-intake";
leadForm.onsubmit = async (e) => {
  e.preventDefault();
  const data = Object.fromEntries(new FormData(leadForm));
  await fetch(WEBHOOK, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(data)
  });
  leadForm.innerHTML = "<p>✅ Thanks! We'll be in touch shortly.</p>";
};
</script>
```

Enable **GitHub Pages** (Settings → Pages → deploy from `main` / `/frontend`).

---

## 7. Phase 5 — The main n8n workflow (the brain)

Build this as `workflows/02_lead_qualification.json`. Nodes in order:

1. **Webhook** (`POST /lead-intake`) — receives the form JSON.
2. **Set / Edit Fields** — normalize input, defaults.
3. **HTTP Request → Gemini embeddings** — embed the lead's `message`.
4. **Supabase → RPC `match_documents`** — retrieve top-5 relevant KB chunks (**RAG**).
5. **AI Agent (Groq Chat model)** — prompt below. Returns strict JSON: `{ summary, budget, urgency, fit, reply }`.
6. **Code node — Lead Scoring (0–100)** — deterministic scoring (section 8).
7. **Supabase → Insert** into `leads` with score + temperature + ai_summary.
8. **IF node** — `temperature == 'hot'`?
   - **True →** Telegram alert + first-touch email (Gmail node).
   - **False →** just store (optionally a slower nurture email).
9. **Respond to Webhook** — return the AI `reply` to the form (so the lead sees an instant smart response).

### AI Agent system prompt (paste into the agent node)

```
You are a lead qualification assistant for {COMPANY}. Use ONLY the CONTEXT
below to answer questions about the company. Analyze the lead's message and
return STRICT JSON with no extra text:

{
  "summary": "<2-sentence qualification summary>",
  "budget_signal": "high|medium|low",
  "urgency_signal": "high|medium|low",
  "fit_signal": "high|medium|low",
  "reply": "<friendly 2-3 sentence reply to the lead, grounded in CONTEXT>"
}

CONTEXT:
{{ retrieved_kb_chunks }}

LEAD MESSAGE:
{{ lead_message }}
Stated budget: {{ budget }} | Stated urgency: {{ urgency }}
```

---

## 8. Phase 6 — Lead scoring logic (0–100)

Put this in a **Code node** right after the AI agent. Deterministic, explainable, recruiter-friendly:

```javascript
// inputs from form + AI agent
const map = { high: 40, medium: 22, low: 8 };
const ai = $json.ai;            // parsed JSON from the agent
const budget = map[ai.budget_signal] ?? 8;     // up to 40
const urgency = map[ai.urgency_signal] ?? 8;   // up to 40
const fit = { high: 20, medium: 12, low: 4 }[ai.fit_signal] ?? 4; // up to 20

const score = Math.min(100, budget + urgency + fit);
const temperature = score >= 70 ? 'hot' : score >= 40 ? 'warm' : 'cold';

return [{ json: { ...$json, score, temperature } }];
```

> Document the weighting in your README — showing *why* a lead scored what it did is what makes this look senior.

---

## 9. Phase 7 — Notifications

- **Telegram alert (hot leads):** HTTP Request or Telegram node →
  `Bot {TOKEN} sendMessage` to your `chat_id`:
  `🔥 HOT LEAD ({score}/100): {name} — {summary}`.
  (Get your `chat_id` by messaging the bot then calling `getUpdates`.)
- **First-touch email:** Gmail node → send a templated welcome email to the lead's address using the AI `reply` as the body.

---

## 10. Phase 8 — Dashboard (GitHub Pages)

`frontend/dashboard.html` — uses the Supabase JS client (anon key, read-only) to list leads sorted by score, color-coded by temperature. Simple table: Name · Score · Temp · Stage · Date. This gives reviewers a live "CRM" view.

> Lock the table with a read-only RLS policy so the anon key can only `select`.

---

## 11. Phase 9 — Make it a portfolio piece

This is what turns a project into a *hire signal*:

- [ ] **README.md** (top level): one-paragraph pitch → architecture diagram → demo GIF → free-stack table → setup steps → "what I learned."
- [ ] **Export every workflow** (n8n → ⋯ → Download) into `/workflows` as JSON. *Visible proof even without running.*
- [ ] **Record a 30-sec GIF**: submit form → Telegram ping fires → lead appears on dashboard. (ScreenToGif, free.)
- [ ] **Architecture diagram** as a real image (draw.io / Excalidraw, free) — embed in README.
- [ ] **Redact secrets**, commit `.env.example` (not `.env`).
- [ ] **Pin the repo** on your GitHub profile.
- [ ] Add the repo link to your CV (I can drop it into the HTML).

### Suggested repo structure
```
ai-lead-qualification-system/
├─ README.md
├─ .env.example
├─ .gitignore
├─ docs/
│  └─ BUILD_GUIDE.md          ← this file
├─ db/
│  └─ schema.sql
├─ kb/                        ← company docs for RAG
│  ├─ faq.md  pricing.md  services.md
├─ workflows/                 ← exported n8n JSON
│  ├─ 01_kb_ingestion.json
│  └─ 02_lead_qualification.json
├─ frontend/
│  ├─ index.html              ← capture form
│  └─ dashboard.html          ← CRM view
└─ assets/
   ├─ architecture.png
   └─ demo.gif
```

---

## 12. Build order checklist (do it in this sequence)

1. [ ] n8n Cloud workspace open; webhook base URL noted
2. [ ] Supabase project + `schema.sql` applied
3. [ ] Groq + Gemini + Telegram keys collected into `.env`
4. [ ] KB docs written → ingestion workflow → vectors stored
5. [ ] Capture form on GitHub Pages, POSTing to the webhook
6. [ ] Main qualification workflow (webhook → RAG → agent → score → save)
7. [ ] Telegram + email routing for hot leads
8. [ ] Dashboard reading from Supabase
9. [ ] README + diagram + demo GIF + exported workflows
10. [ ] Pin repo, add link to CV

---

## 13. What this project proves (map to your CV)

| Skill on your CV | Where it shows here |
|---|---|
| n8n workflow design + error handling | The whole orchestration |
| REST APIs / Webhooks / JSON / Auth | Form→webhook, LLM/Supabase HTTP calls |
| AI Agents | Qualification agent |
| RAG + Vector DB (pgvector) | KB ingestion + retrieval |
| Lead-scoring algorithm (0–100) | Code node scoring |
| CRM + pipeline stages | Supabase leads table |
| Email + chat integrations | Gmail + Telegram routing |
| End-to-end ownership | Capture → qualify → store → route → display |

---

*Built with a 100% free, no-subscription stack. No credit card required.*
