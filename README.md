# Shakeb

I build AI agents that do real things, like phone calls and emails, and the infrastructure that keeps them from doing the wrong ones.

Full-stack engineer in Toronto. I usually work solo and own the whole thing: interface, backend, agents, and the logs when it breaks.

**The short version**

- Took an AI agent that makes phone calls from idea to the **App Store in 30 days**, alone.
- Cut p99 time to first useful token by **64%** (1,216ms → 436ms) by running two models at once.
- Built a sync tool over a weekend. **50–60 people** used it, and the CEO of the company it plugged into asked about making it native.

---

## Selected work

### Full-Duplex Orchestration Engine
*Research, in progress. Repo is private for now.*

Fast models answer quickly. Strong models answer well. I didn't want to choose, so this runs both.

```mermaid
flowchart LR
    U[User turn] --> F[Fast model]
    U --> S[Stronger model]
    F -->|streams right away| M{Already said it?}
    S -->|reasons in parallel| M
    M -->|no| A[Swap it silently]
    M -->|yes| B[Correct it out loud]
```

The hard part is the merge. Text the user hasn't received yet can be replaced without them noticing. Text they have received can't be unsaid, so it gets a soft correction, the way a person would do it.

| | |
|---|---|
| p99 time to first useful token | 1,216ms → **436ms** |
| Persistent memory cost | under **30ms** at p50 |
| Harness overhead | under **1ms** at p95 |

### [Index92](https://github.com/shakeb03/index-core)
*An agent that makes calls and sends emails on your behalf. Python, FastAPI, Swift, Twilio, Vapi, Supabase.*

A chatbot that gets it wrong gives you a bad answer. An agent that gets it wrong has already called someone. So most of the backend is about control:

- **Human approval** built into the task lifecycle, not bolted onto the UI
- **Idempotent task runs**, so a retry doesn't turn into a second phone call
- **A dead-letter queue with replay** for the tasks that fail anyway
- **Task-scoped context**, so an agent on a call sees that task and not your whole account
- **158 tests** across the workflows, webhooks, and approval paths

Favourite bug: calls kept failing for no obvious reason. I traced it through app logs and call transcripts to a Twilio payload limit, then had the agent pull its context at call time instead. Failed runs in my test calls dropped by half.

### [Mem Bridge](https://github.com/shakeb03/mem-bridge)
*Moves your Readwise highlights into Mem.ai.*

The integration didn't exist, so I built it. It spread through the Mem community and moved **2,000+ highlights**.

### Also built

- **Echoes OS**: multi-tenant RAG platform with Gmail and Chrome capture, and isolation across auth, embeddings, and retrieval
- **[Toronto Trendspotter](https://github.com/shakeb03/TrendSpotterV1)**: hybrid recommendation engine for the city, with [a write-up](https://www.shakeb.tech/blog/toronto-trendspotter) on how it works

---

## How I work

- **Latency is a product feature.** I measure p99, because that's the one users complain about.
- **Agents get the least access that works.** Anything irreversible waits for a human.
- **Read the logs before blaming the model.** It's often the plumbing.

## Tools I reach for

**Languages** TypeScript, Python, Swift, SQL<br>
**Product** React, Next.js, Node.js, FastAPI<br>
**AI** agent orchestration, RAG, Pinecone, pgvector, Twilio, Vapi<br>
**Infrastructure** PostgreSQL, Supabase, Redis, AWS, Docker, GitHub Actions

## Before this

Software Engineer at Innovacx Tech Labs, where I fixed 100+ production issues and cut page load time by 30%. M.S. in Information Systems from Northeastern.

---

[shakeb.tech](https://shakeb.tech) · [LinkedIn](https://www.linkedin.com/in/shakeb) 
