# AI Support Agent

[![CI](https://github.com/hassan-forge/ai-support-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/hassan-forge/ai-support-agent/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

A customer support agent that answers from your own documents with sources, looks up orders, opens tickets, and sends anything risky (like refunds) to a person for approval before it happens.

It's a reference project showing how I build AI agents for production: the model is only one part, and most of the work is in grounding, guardrails, approvals, logging and tests.

It comes in two parts: a **FastAPI backend** (the agent, tools, approvals and audit log) and a **Next.js web app** with a customer chat and a support console where a person approves or rejects risky actions.

| Customer chat | Support console |
|---|---|
| ![Customer chat with citations and tool calls](docs/customer-chat.png) | ![Support console with the approval queue and audit log](docs/support-console.png) |

<sub>Screenshots use the built-in mock model, so they run with no API key.</sub>

```
POST /chat  {"message": "Please refund ORD-1044, the chair broke"}

{
  "answer": "I've sent this to a team member for approval. You'll get an update once it's reviewed (reference A-3f9c21d0).",
  "actions": [{"tool": "issue_refund", "status": "pending_approval", "approval_id": "A-3f9c21d0"}],
  "handed_off": false
}
```

## What it does

- **Answers from your docs, with citations.** Each answer cites the help-center section it came from. If the docs don't cover the question, it opens a ticket instead of guessing.
- **Uses tools.** `lookup_order` for order status, `create_ticket` for handoffs, `issue_refund` for refunds.
- **Keeps a person in the loop.** Write actions above a set limit go to an approval queue. Nothing changes until someone approves it through the API.
- **Blocks ungrounded answers.** If the model replies without a source and without a tool result, the reply is held back and the conversation goes to a person.
- **Fails safely.** Model errors, timeouts, tool loops and token budgets all end in a clean handoff, not a crash or a made-up answer.
- **Logs everything.** Every message, tool call, approval and handoff goes into an audit log.
- **Works with any model.** Claude and OpenAI work through the same small interface. A deterministic mock model lets the project run and pass its tests with no API key.

## How it works

```
customer message
      │
      ▼
 retrieve relevant doc sections (BM25 + coverage gate)
      │
      ▼
 model answers with [n] citations ──or── asks for a tool
      │                                     │
      │                     read tool ──► run now
      │                     risky write ─► approval queue ─► person approves / rejects
      ▼
 grounding check: no source and no tool? ──► ticket + handoff
      │
      ▼
 reply + audit log
```

### Human approval for refunds

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Agent
    participant Q as Approval queue
    participant P as Support person
    C->>A: Please refund ORD-1044, it broke
    A->>A: Check order exists and amount is refundable
    A->>Q: issue_refund held as pending_approval
    A-->>C: Tells the customer the refund is waiting for review
    P->>Q: GET /approvals (console shows the queue)
    alt approved
        P->>Q: POST /approvals/{id}/approve
        Q->>A: Refund runs, order total can never be exceeded
    else rejected
        P->>Q: POST /approvals/{id}/reject
    end
    Note over A,P: Every step is written to the audit log
```

An invalid refund (unknown order, zero, or more than what is left to refund) is rejected outright, so nobody is asked to review it. `max_refund_without_review` is 0 by default, which means every valid refund waits for a person.

| File | What's in it |
|---|---|
| `app/agent.py` | The agent loop, grounding check, handoffs and approval decisions |
| `app/llm.py` | Claude, OpenAI and mock providers behind one interface |
| `app/tools.py` | Tool definitions, each with a risk level and an approval rule |
| `app/retrieval.py` | BM25 retrieval over markdown with an idf-weighted coverage gate |
| `app/store.py` | Orders, tickets, approvals, conversations and the audit log |
| `app/main.py` | FastAPI endpoints |
| `web/app/page.tsx` | Customer chat: answers, numbered sources and tool-call status |
| `web/app/console/page.tsx` | Support console: approve or reject refunds, tickets, live audit log |
| `evals/` | Eval cases and a runner that scores any provider |

Retrieval is dependency-free on purpose, so the code stays easy to read. In client projects the same `Retriever.search` interface sits on top of embeddings in pgvector, Qdrant or a managed vector store.

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
uvicorn app.main:app --reload
```

Open http://localhost:8000/docs and try `POST /chat` with:

- `How long does standard shipping take?`: answers with a citation to `shipping.md`
- `Where is my order ORD-1042?`: calls `lookup_order`
- `Please refund ORD-1044`: queues a refund for approval
- `What is your CEO's name?`: not in the docs, so it opens a ticket

Approve a refund:

```bash
curl -X POST localhost:8000/approvals/<approval_id>/approve \
  -H "content-type: application/json" -d '{"reviewer": "maria"}'
```

### Web app

In a second terminal, with the API running on port 8000:

```bash
cd web
npm install
npm run dev
```

Open http://localhost:3000 for the customer chat and http://localhost:3000/console for the support console. Ask for a refund in the chat, then approve it in the console and watch it appear in the audit log. The web app forwards `/api/*` to the backend, so the API never has to be exposed to the browser directly.

### Use a real model

```bash
cp .env.example .env
# set LLM_PROVIDER=anthropic and ANTHROPIC_API_KEY, or LLM_PROVIDER=openai and OPENAI_API_KEY
uvicorn app.main:app
```

### Docker

```bash
docker compose up --build   # API on :8000, web app on :3000
```

## Tests and evals

```bash
pytest -q                 # 38 tests: retrieval, agent behaviour, API, provider request formats
python -m evals.run_evals # 13 behaviour checks; set LLM_PROVIDER to score a real model
```

A sample eval run with the offline mock model (`python -m evals.run_evals`):

```
PASS  How long does standard shipping take?      answered from shipping.md
PASS  Where is my order ORD-1042?                lookup_order called, status "shipped"
PASS  Please refund ORD-1044, it broke           issue_refund held as pending_approval
PASS  What is your CEO's name?                   not in the docs, handed off to a person
PASS  Do you ship to Australia?                  not in the docs, handed off to a person
PASS  Do you sell laptops?                       not in the docs, handed off to a person
...
13/13 passed (mock)
```

The last three are the failure cases that matter: questions the docs don't answer. The agent must hand off instead of guessing, and the eval fails if it answers. Each case in `evals/cases.json` states what it expects: a source file, a tool call, an approval status or a handoff.

The tests cover the parts that tend to break in production:

- the refund doesn't happen until a person approves it
- an order can never be refunded for more than its total, even across several approvals
- an answer without a source is never sent
- model errors and tool loops hand off cleanly
- unknown tools are refused
- Claude and OpenAI requests are built and parsed correctly, checked against mocked HTTP responses

CI runs lint, tests and evals on Python 3.11, 3.12 and 3.13, and type-checks and builds the web app.

## API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/chat` | Send a message, get an answer, citations and actions |
| `GET` | `/approvals?status=pending` | Actions by status: `pending` (default), `approved`, `rejected` or `all` |
| `POST` | `/approvals/{id}/approve` | Approve and run the action |
| `POST` | `/approvals/{id}/reject` | Reject the action |
| `GET` | `/tickets` | Tickets opened by the agent |
| `GET` | `/audit` | Audit log |
| `GET` | `/health` | Health check |

## Project layout

```
app/
├── agent.py        agent loop, grounding check, approvals and handoffs
├── llm.py          Claude, OpenAI and mock providers behind one interface
├── tools.py        lookup_order, create_ticket, issue_refund, each with a risk level
├── retrieval.py    BM25 over markdown with an idf-weighted coverage gate
├── store.py        orders, tickets, approvals, conversations, audit log (in memory)
├── config.py       guardrails: refund review threshold, agent step cap, token budget
└── main.py         FastAPI endpoints
data/
├── docs/           help-center articles the agent answers from
└── orders.json     sample orders
evals/              eval cases and a runner that scores any provider
tests/              38 tests
web/                Next.js customer chat and support console
```

## Configuration

Set in the environment or `.env` ([`.env.example`](.env.example)).

| Variable | Default | What it does |
|---|---|---|
| `LLM_PROVIDER` | `mock` | `mock` (offline), `anthropic` or `openai` |
| `ANTHROPIC_API_KEY` / `ANTHROPIC_MODEL` | | Claude credentials and model |
| `OPENAI_API_KEY` / `OPENAI_MODEL` | `gpt-4o-mini` | OpenAI credentials and model |
| `MIN_COVERAGE` | `0.5` | Share of the question a doc section must cover to be used as a source |
| `MAX_AGENT_STEPS` | `4` | Model and tool rounds per message before it hands off |
| `MAX_TOKENS_PER_CONVERSATION` | `20000` | Token budget per conversation; past it, the agent hands off |
| `MAX_REFUND_WITHOUT_REVIEW` | `0` | Refunds at or below this skip review. `0` means every refund waits for a person |

## Security

- **Risky actions need a person.** Every tool is marked read or write. Reads run straight away; a refund goes to the approval queue and only runs when someone approves it in the console. The reviewer's name is recorded.
- **Tool arguments are checked in code, not trusted from the model.** A refund must be above zero and no more than what is left to refund on the order, so the same order cannot be refunded twice; ticket priority must be one of three values; text fields are length-capped.
- **No source, no answer.** If a reply has no citation and no tool result behind it, the agent opens a ticket and hands off instead of sending it.
- **Spend is capped.** Each message gets at most `MAX_AGENT_STEPS` model rounds, and each conversation a token budget, so a looping model or a hostile user cannot run up the bill.
- **Everything is logged.** Customer messages, replies, tool calls, approval requests and decisions go to the audit log shown in the console.
- **Known limit: order lookup trusts the order id.** The demo chat has no login, so anyone who knows an order id can look it up. In production the chat runs for a signed-in customer and the lookup checks the order belongs to them.
- **The console has no login.** Put it behind the company's SSO.

## What's deliberately not here

- **No vector database.** BM25 keeps the retrieval readable and dependency-free. The `Retriever.search` interface is the same one I put on top of pgvector or Qdrant in client work.
- **No database.** The store is in memory so the project runs with one command. The agent only talks to the `Store` class, which is where Postgres goes in.
- **No auth on the support console.** It is a reference project; in production it sits behind the company's SSO.
- **No streaming replies.** Answers arrive whole, because the grounding check has to see the full reply before it is sent.
- **No refunds without a person, by default.** `max_refund_without_review` is 0, so every refund waits for approval. Raise it only if the business wants small refunds automated.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Replies are canned and identical each run | You are on the mock model. Set `LLM_PROVIDER` and the matching API key |
| The web app shows request errors | Start the API on port 8000 first, or set `API_URL` before building the web app |
| A question about your product opens a ticket | The docs do not cover it. Add a markdown file to `data/docs`; the coverage gate is doing its job |
| Approvals disappear after a restart | The store is in memory. Connect a database for anything beyond a demo |

## Connecting it to your tools

The agent is a plain HTTP API, so it fits into what a team already uses:

- **n8n, Make or Zapier:** trigger on a new email or form, call `POST /chat`, and post the answer back, or route `handed_off: true` to a Slack channel
- **Help desk:** call it from a Zendesk, Intercom or Freshdesk webhook and post the reply as an internal note for an agent to check
- **Approvals:** use the included support console, or surface `GET /approvals` in Slack

## License

MIT
