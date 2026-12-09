# AGENTS.md

Working instructions for any agent (or person) working in this repository.

## 1. Goal

**Practice Panel: mock interviews, scored against the job.** A candidate-side multi-agent
assistant. It takes a CV and a job ad, helps the candidate apply, then interviews them for
that role and scores their answers.

1. The candidate uploads a CV and pastes the URL (or text) of a job ad.
2. The CV is parsed, personal data is redacted, and the CV is embedded and turned into a
   **candidate graph** against a skills ontology. The job ad is read into the same ontology.
3. **Apply:** a fit report (strengths, gaps, evidence for each requirement) and tailored
   application text, which may only reword evidence already in the graph.
4. **Interview:** questions planned from the gaps and strengths, with follow-ups. Text
   first, voice later.
5. **Debrief:** each answer is scored against a rubric, with a model answer and feedback.

The same flow is offered to other AI assistants as a remote **MCP server** and as an **A2A
agent** with a published Agent Card.

It is showcased on **ankursoni.agency** as an agent. The product name is **Practice Panel**
everywhere (MCP server, Agent Card, UI). Only the repo name carries `-agent`, the portal's
naming convention.

**Two phases, one codebase:**

- **Phase 1:** Microsoft Foundry and Azure. The cloud engineering showcase.
- **Phase 2:** the same agents on an all-open-source stack, then a head-to-head evaluation
  of the two stacks.

## 2. Non-negotiables

- **Never invent experience.** The application writer may only reword evidence in the
  candidate graph. A groundedness check rejects any claim the graph doesn't support. This
  is the product's core promise. Don't weaken it to make output read better.
- **Candidate side only.** It's a practice tool a candidate runs on their own data. Don't
  add employer-side screening, ranking or selection of applicants: that is high-risk use
  under the EU AI Act (Annex III, employment).
- **Personal data.** CVs are personal information.
  - Redact PII before anything is stored or embedded.
  - Ask for consent, set a retention limit, and support `delete_my_data`.
  - **Never commit a real CV**, including the author's own. Fixtures and tests use
    synthetic CVs only. Real CVs are for local testing, kept out of git.
- **Untrusted input.** Job ads, fetched pages and every caller over MCP or A2A are
  untrusted. Run prompt-injection checks (Prompt Shields, or LLM Guard in phase 2) on them.
  Always offer a paste-the-text fallback, because some job sites block or forbid automated
  fetching. Respect that.
- **Honest status.** The README marks every feature ✅ built, 🚧 in progress or 📋
  planned. Never describe a planned feature as working.
- **Original code only.** Don't copy code from other codebases. Third-party code must be
  licence-compatible with Apache-2.0 and attributed.

## 3. Architecture

The design (agents, flows, protocols, data and privacy, provider abstraction, deployment
and the stack for both phases) lives in [docs/DESIGN.md](docs/DESIGN.md), with diagrams.
Update it in the same change as any code that alters the design. Rules to follow while
building:

- **MCP for capabilities, A2A for responsibility.** MCP for tools, where the caller stays in
  charge. A2A only where work is handed to an opaque agent across a real boundary: today
  that is Supervisor → Judge (answers scored in batches, so the Interviewer never waits)
  and the public Agent Card, nothing else. LangGraph agents call each other directly.
- **External callers reach the Supervisor only**, never an internal agent.
- **Per-user isolation.** Every stored item carries the user's id; every query filters on
  it.
- **Provider abstraction.** Every cloud service sits behind an interface (LangChain
  `BaseChatModel` and `Embeddings`, `Retriever`, `GraphStore`), chosen by
  `PROVIDER=azure|oss`. Graph queries go through `GraphStore`, never inline.
- **Time-bounded execution with `PARTIAL` settlement.** Enforce an end-to-end wall-clock
  budget anchored to acceptance, with per-step timers; settle over-budget runs
  deterministically as `PARTIAL` returning completed work (DESIGN §8).
- **Typed contracts and reason codes.** Agent outputs use strict Pydantic schemas paired
  with machine-readable reason-code enums; keep routing, model-tier selection and
  eligibility rules in typed config rather than prompt text (DESIGN §8).
- **Clean shutdown and honest failure envelopes.** Handle `SIGTERM` cleanly so in-flight
  runs checkpoint and settle; contract-test non-null `session_id` on every error envelope
  and size MCP/A2A poll budgets above the workflow deadline (DESIGN §8).
- **Non-survivorship-biased observability and local parity.** Include `COMPLETE`, `PARTIAL`
  and `FAILED` runs in latency SLOs and alerts (never `COMPLETE` only); maintain a
  health-gated local compose stack and CI `terraform plan` security-posture checks
  (DESIGN §8).
- **Verify before use.** Azure names and features change fast. Check preview or new
  features against current Microsoft docs before building on them (DESIGN §9).

## 4. Diagrams

Mermaid, rendered by GitHub. Use `flowchart`, `sequenceDiagram` or `stateDiagram-v2`, and
quote node labels (`A["Label<br/>second line"]`). Colours come from this fixed palette,
white text on a filled node, readable in light and dark mode; use slots in order and never
invent new hexes:

```
classDef root fill:#52525b,stroke:#a1a1aa,color:#ffffff
classDef s1 fill:#c64601,stroke:#960f00,color:#ffffff
classDef s2 fill:#02845a,stroke:#005b34,color:#ffffff
classDef s3 fill:#1f6fcc,stroke:#00449e,color:#ffffff
classDef s4 fill:#9e6a00,stroke:#734200,color:#ffffff
classDef s5 fill:#b34c76,stroke:#85204e,color:#ffffff
classDef s6 fill:#018301,stroke:#005900,color:#ffffff
classDef s7 fill:#6a60d0,stroke:#4635a1,color:#ffffff
classDef s8 fill:#cf3437,stroke:#9d0008,color:#ffffff
```

## 5. Delivery slices

The plan (slices S0–S7 and P1–P3, each with its "done when") lives in
[docs/ROADMAP.md](docs/ROADMAP.md). Work one slice at a time; a slice is done only when its
"done when" holds. Measured results (eval scores, comparisons) are committed as files, not
just described.

## 6. Repository conventions

- **Licence:** Apache-2.0, copyright Ankur Soni (`LICENSE`, `NOTICE`). Keep both.
- **Secrets:**
  - Nothing secret in git: no `.env`, `*.tfvars`, Terraform state, keys or connection
    strings.
  - Terraform state lives in a remote backend.
  - gitleaks runs as a pre-commit hook and in CI.
- **Cost guard:** an Azure budget alert from day one. Tear environments down when idle
  (`terraform destroy`). Use free or basic tiers where the feature set allows.
- **History:** normal commits only. Never force-push `main` or rewrite published history.
  The repo uses SHA-1 object hashes.

## 7. GitHub topics

Keep topics honest: **identity and architecture topics** (what the repo is designed to be)
are set upfront for portal and discoverability; **implementation and stack topics** are
added only in the same change that ships the slice that uses them, never ahead of it.

Current identity and architecture topics (12 of GitHub's 20 maximum):

- `ankursoni-agency` (the ankursoni.agency portal lists repos by this topic; never remove it)
- `mcp`, `model-context-protocol`, `a2a`, `multi-agent`, `ai-agents`, `agentic-ai`
- `microsoft-foundry`, `azure-ai-foundry`, `terraform`
- `interview-preparation`, `mock-interview`

Add when built (implementation & stack topics):

| Topics | Add when this ships |
|---|---|
| `rag`, `graphrag`, `cosmos-db`, `azure-ai-search` | S1–S3: CV ingestion, the candidate graph indexed into AI Search, and the agentic retriever |
| `llm-evaluation`, `llmops`, `opentelemetry` | S4: Judge over A2A, Foundry evaluations and OTel tracing, with eval scores committed |
| `azure-speech` | S6: the voice interview |
| `kubernetes`, `keda`, `langfuse`, `vllm` | Phase 2 (P1–P2) |

Add a topic with `gh repo edit ankursoni/practice-panel-agent --add-topic <name>`, then
move it from the table into the current list above. GitHub caps topics at 20, so retire older
aliases (for example `azure-ai-foundry` or `model-context-protocol`) once you near the cap.
