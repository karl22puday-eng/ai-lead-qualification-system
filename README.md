# AI Lead Qualification & CRM Automation System

> Capture a lead → qualify it with a **RAG-grounded AI agent** → score it **0–100** → store it in a **Supabase CRM** → auto-route **hot leads to Telegram** — all orchestrated in **n8n**, on a 100% free stack.

<p>
  <img alt="n8n" src="https://img.shields.io/badge/n8n-workflow_automation-EA4B71" />
  <img alt="Groq" src="https://img.shields.io/badge/Groq-Llama_3.3_70B-F55036" />
  <img alt="Gemini" src="https://img.shields.io/badge/Gemini-embeddings_768d-4285F4" />
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-pgvector-3ECF8E" />
  <img alt="RAG" src="https://img.shields.io/badge/RAG-vector_search-8b7cff" />
  <img alt="GitHub Pages" src="https://img.shields.io/badge/GitHub_Pages-live_demo-222" />
</p>

**🔗 Live demo**
- **Capture form:** https://karl22puday-eng.github.io/ai-lead-qualification-system/
- **Lead dashboard:** https://karl22puday-eng.github.io/ai-lead-qualification-system/dashboard.html

Submit the form as a high-intent lead and watch it get qualified, scored, stored, and surfaced on the dashboard in seconds.

<p align="center">
  <img src="assets/demo.gif" alt="End-to-end demo: capture form → AI qualification → scored lead on the dashboard" width="800" />
</p>

---

## ✨ What it does

A fictional AI-automation agency (**Xenogliph**) needs to qualify inbound leads instantly. This system:

1. **Captures** a lead from a public web form.
2. **Validates** the input at the edge and **deduplicates** it (idempotent — a double-submit never creates a second lead or a second alert).
3. **Retrieves** relevant company knowledge via **RAG** (vector search over embedded company docs) so the AI answers grounded in real pricing/services — not hallucinations.
4. **Qualifies** the lead with an LLM agent that emits **structured JSON signals** (budget / urgency / fit).
5. **Scores** the lead **0–100 deterministically in code** (the model only emits signals; the math is auditable), and labels it `hot` / `warm` / `cold`.
6. **Stores** it in a Supabase CRM via an idempotent upsert.
7. **Routes** hot leads to **Telegram** instantly, and returns a friendly AI reply to the visitor.
8. **Displays** everything on a live, read-only dashboard sorted by score.

---

## 🏗 Architecture

<!-- Swap this ASCII diagram for a real image once drawn: ![architecture](assets/architecture.png) -->

```
   Visitor                          n8n workflow (lead-intake webhook)                        Sales
     │                                                                                          ▲
     ▼                ┌──────────────────────────────────────────────────────────┐             │
┌──────────┐  POST    │  Validate ─► Dedup check ─► [exists?] ─► (short-circuit)   │   🔥 Telegram│
│  Capture │ ───JSON─►│      │                          │                          │   alert      │
│   form   │          │      ▼ new lead                 ▼                          │─────────────►│
│ (Pages)  │◄─reply───│  Embed (Gemini) ─► RAG match_documents (pgvector)          │             │
└──────────┘          │      └─► Groq agent (JSON) ─► Score 0–100 ─► Upsert lead ──┼──► hot? ─────┘
                      └───────────────────────────────────────────┬──────────────┘
┌──────────┐   reads (anon, RLS)                                  ▼
│Dashboard │◄────────────────────────────  Supabase  ◄──── leads (CRM) + kb_documents (vectors)
│ (Pages)  │       leads_public view        (Postgres)
└──────────┘
```

---

## 🧱 Tech stack (100% free, no credit card)

| Layer | Tool | Role |
|---|---|---|
| Orchestration | **n8n Cloud** | Webhook intake, branching, retries, the whole pipeline |
| Reasoning LLM | **Groq — Llama 3.3 70B** | Lead qualification, structured-JSON output |
| Embeddings | **Google Gemini — `gemini-embedding-001`** (768-dim) | Vectorizing docs + lead messages for RAG |
| Database / CRM | **Supabase (Postgres)** | Leads table, pipeline stages |
| Vector store | **Supabase pgvector** | Cosine similarity retrieval (`match_documents`) |
| Frontend | **GitHub Pages** | Capture form + dashboard (static, deployed via Actions) |
| Notifications | **Telegram Bot** | Real-time hot-lead alerts |

---

## 🔬 How it works

### Deterministic scoring (explainable, not a black box)
The LLM is **only** allowed to emit three signals. The score is computed in code, so every number is reproducible and defensible:

| Signal | high | medium | low |
|---|---|---|---|
| Budget | 40 | 22 | 8 |
| Urgency | 40 | 22 | 8 |
| Fit | 20 | 12 | 4 |

`score = min(100, budget + urgency + fit)` → `hot ≥ 70`, `warm ≥ 40`, else `cold`.

### RAG grounding
The lead's message is embedded (768-dim) and matched against company docs (`kb/`) stored as `vector(768)` in pgvector via a cosine-distance `match_documents` RPC. The top-5 chunks are injected as **CONTEXT**, and the agent is instructed to answer *only* from that context — so replies cite real pricing and services.

### Idempotency by design
Every lead gets a stable `dedup_key` (hash of email + message). An **early existence check** short-circuits duplicates *before* any AI calls run — so a re-submit returns in ~1s with no embedding cost, no second row, and no duplicate Telegram alert. The final write is an `on_conflict` **upsert** as a second line of defense against races.

### Security
- Secrets live in **n8n credentials** / a gitignored `.env` — never in code.
- The database uses **Row-Level Security**; the public dashboard's anon key can read **only** a **sanitized view** (`leads_public`) exposing first name, score, temperature, stage, and date — **no email or phone**.

---

## 📂 Repository structure

```
ai-lead-qualification-system/
├─ frontend/
│  ├─ index.html              # Capture form (POSTs to the n8n webhook)
│  └─ dashboard.html          # Read-only CRM dashboard (Supabase anon + RLS)
├─ workflows/
│  ├─ 01_kb_ingestion.json    # One-time RAG ingestion (chunk → embed → store)
│  └─ 02_lead_qualification.json  # The main brain (17 nodes)
├─ scripts/
│  ├─ build-ingestion-workflow.ps1     # Reproducibly generate the workflow JSON
│  └─ build-qualification-workflow.ps1  # …from source, instead of hand-editing
├─ db/
│  └─ schema.sql              # pgvector, leads, RLS, sanitized view, RPCs
├─ kb/                        # Company docs (FAQ, pricing, services) for RAG
├─ docs/
│  └─ BUILD_GUIDE.md          # Full build walkthrough
└─ .github/workflows/
   └─ deploy-pages.yml        # CI: deploy the frontend to GitHub Pages
```

> The n8n workflows are **generated by scripts**, not hand-authored — so the source of truth (KB docs, node config) lives in version control and the JSON is reproducible.

---

## 🚀 Run it yourself

1. **Supabase** — create a project, run [`db/schema.sql`](db/schema.sql) in the SQL editor (enables pgvector + creates tables, RLS, the sanitized view, and RPCs).
2. **Keys** — copy [`.env.example`](.env.example) → `.env` and fill in Supabase, Groq, Gemini, and Telegram values.
3. **Workflows** — import the two files from [`workflows/`](workflows/) into n8n and attach credentials (Gemini header auth, Groq header auth, Supabase, Telegram).
4. **Knowledge base** — run `01_kb_ingestion` once to embed the `kb/` docs.
5. **Frontend** — point the webhook URL in `frontend/index.html` at your n8n instance; GitHub Pages auto-deploys via the included Action.

Full details in [`docs/BUILD_GUIDE.md`](docs/BUILD_GUIDE.md).

---

## 🧠 Engineering decisions & what I learned

- **The LLM emits signals; code computes the score.** Letting a model output a raw 0–100 is unauditable and drifts. Constraining it to `high/medium/low` signals and scoring deterministically makes every result explainable — and survives the model returning inconsistent casing (normalized in code).
- **Raw HTTP nodes over pre-built integrations.** Using `HTTP Request` nodes for Gemini, Groq, and Supabase gave full control over payloads — critical for the pgvector quirk where embeddings must be inserted as a `'[...]'` string, and for forcing Groq's JSON mode.
- **An empty array stops an n8n branch.** A duplicate insert with `ignore-duplicates` returned `[]`, which silently halted the response node. I switched to an **upsert that always returns the row**, so the response fires for new and duplicate leads alike — and added the early dedup short-circuit so duplicates never reach the AI at all.
- **Model availability changes.** `text-embedding-004` was retired mid-build; I queried the live model list, migrated to `gemini-embedding-001`, and kept the `vector(768)` schema intact via `outputDimensionality`.
- **Sanitized view > exposing the table.** Rather than poke RLS policies to let the dashboard read leads, the anon key reads a dedicated PII-free view — least privilege by construction.
- **Reproducible infra.** Generating workflow JSON from scripts (vs. clicking in the UI) means the logic is reviewable in diffs and rebuildable from source.

---

## 🗺 Roadmap

- [ ] First-touch **Gmail** email to the lead (Google OAuth).
- [ ] Architecture diagram image + 30-second demo GIF.
- [ ] Lead lifecycle (stage transitions: `new → contacted → won/lost`).
- [ ] Global error-trigger workflow with alerting.

---

*Built with a 100% free, no-subscription stack — n8n · Groq · Gemini · Supabase · GitHub Pages · Telegram.*
