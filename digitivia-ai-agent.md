# Digitivia AI Agent: a multi-tenant AI messaging platform

I am the main engineer behind Digitivia AI Agent ([ai-agent.digitivia.com](https://ai-agent.digitivia.com)), a SaaS that answers customer messages with AI across WhatsApp, Messenger, Instagram, Telegram and web chat, and hands the conversation to a human when it should. It is sold in two editions: Cartiva AI for e-commerce and Opsy AI for service businesses.

The production code is private. This page explains what the system does, how it is built and the decisions behind it. No client data is shown.

## Results so far

- 52,000+ AI conversations, 7,500+ captured leads, 200+ confirmed orders.
- An automotive dealer ran 42,000+ Messenger conversations in 3 weeks (2,000+ a day) with zero missed campaign messages.
- An online retailer reached 129 confirmed orders and 99% WhatsApp response coverage in under 4 weeks.
- A B2B food supplier captured 7,400+ leads into its CRM automatically.

## The problem

Small and mid-size businesses in Egypt sell and support customers through chat, mostly WhatsApp and Messenger, in Arabic, English and a mix of both. Messages arrive in bursts after campaigns, at night and on weekends. Teams miss them, reply late or reply inconsistently, and leads are lost. Each business needs answers grounded in its own catalog and policies, and its data must never leak to another business on the same platform.

## Architecture

```mermaid
flowchart LR
  subgraph Channels
    WA[WhatsApp Business Platform]
    MS[Messenger]
    IG[Instagram Direct]
    TG[Telegram]
    WEB[Web chat widget]
  end
  Channels --> GW[Webhook gateway<br/>HMAC-SHA256 verify, dedupe, idempotency]
  GW --> Q[Burst buffer<br/>Redis, drain locks]
  Q --> WF[Orchestration<br/>n8n production workflow]
  WF --> AI
  subgraph AI[AI layer]
    CL[Intent, sentiment, urgency classification]
    RAG[RAG over tenant knowledge<br/>pgvector]
    RT[LLM routing<br/>OpenAI, Anthropic, OpenRouter]
    STT[Voice notes<br/>Whisper]
  end
  AI --> DB[(Supabase / PostgreSQL<br/>row-level security per tenant)]
  AI --> HO[Human handoff<br/>shared inbox]
  DB --> JUDGE[Weekly LLM-as-judge<br/>quality scoring]
  DB --> COST[Per-tenant cost ledger]
```

- **Backend:** Supabase/PostgreSQL with 100+ tables, 379 versioned migrations and 49 TypeScript (Deno) edge functions.
- **Channels:** one shared inbox for five channels, AI-first replies and instant human takeover.
- **Meta platform:** passed Meta App Review; the platform is an approved Meta Tech Provider. WhatsApp Embedded Signup with server-side token exchange, template submission and approval tracking, and consent-aware bulk campaigns of up to 500 recipients per dispatch.
- **Commerce:** an embedded Shopify app (Next.js, Polaris, OAuth, Billing API, App Proxy; 83 API routes) sends WhatsApp messages for 9 order events, from abandoned checkout to delivery, with COD confirmation written back to the order. Salla and Zid OAuth and catalog sync.
- **Quality:** 4,000+ automated test cases in 265 test files gate every deploy in GitHub Actions. Sentry for errors, scripts that reconcile AI cost.

## Four decisions that shaped it

### 1. Tenant isolation in the database, not only in the app
Every business shares one database. Isolation is enforced with PostgreSQL row-level security on every tenant table, plus five-level role-based access control. A bug in an API route that runs with the user's token can't return another tenant's rows, because the database refuses them. Policies like these can be tested as real users with [rls-guard](https://github.com/grindctrl/rls-guard), my open-source library, which runs each check inside a transaction that always rolls back.

### 2. Route between LLM providers and record every cent
Replies go through a routing layer across OpenAI, Anthropic Claude and OpenRouter, so the product is not tied to one provider. Every call is written to a per-tenant cost ledger, which makes each customer's AI cost visible.

### 3. Hand off to a human on purpose
Each incoming message is classified for intent, sentiment and urgency, and those signals trigger an automatic handoff to a human in the shared inbox, who sees the conversation so far. AI actions that need approval go through an approval step and an audit trail.

### 4. Measure reply quality every week
A weekly LLM-as-judge job scores a sample of real conversations, so quality changes after a prompt or model change show up as numbers, not anecdotes.

## Handling bursts safely

Campaigns create spikes: one dealer pushed 2,000+ conversations a day. Meta delivers webhooks at least once, sometimes twice. The gateway verifies each webhook's HMAC-SHA256 signature, deduplicates and processes idempotently. A Redis buffer with drain locks absorbs the spike, and the 191-node n8n workflow ships with staged rollout and rollback.

## What I would change next

- Move the orchestration that lives in n8n into typed code with the same tests as the rest of the backend.
- Publish a small public benchmark for Arabic and mixed Arabic-English retrieval. I started this in [arabic-rag-eval](https://github.com/mhhmod/arabic-rag-eval).
- Add per-tenant evaluation sets so each business sees its own quality score, not only the platform average.

## Stack

TypeScript, Python, Supabase, PostgreSQL (row-level security), pgvector, Deno edge functions, Next.js, Redis, n8n, WhatsApp Business Platform, Meta Graph API, Shopify, Stripe, Whisper, OpenAI, Anthropic Claude, OpenRouter, GitHub Actions, Vitest, Sentry.

Contact: [LinkedIn](https://www.linkedin.com/in/mahmoud-sabry-a9b0a031a)
