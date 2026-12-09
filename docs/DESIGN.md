# Design

> **Status: 📋 designed, not built.** This describes the planned system. What works today is
> in the README's Status section; the build order is in [ROADMAP.md](ROADMAP.md).

Practice Panel is a candidate-side multi-agent assistant: it reads a CV and a job ad, helps
the candidate apply, then interviews them for that role and scores their answers. Phase 1
runs on Microsoft Foundry and Azure; phase 2 runs the same agents on an open-source stack.

## 1. System context

Two kinds of caller reach the system: the candidate through the web app, and other AI
assistants through MCP or A2A. Both pass through one gateway and reach the Supervisor;
nobody outside calls an internal agent directly.

```mermaid
flowchart LR
  C["Candidate<br/>web app"]:::root
  H["AI assistants<br/>ChatGPT, Claude"]:::root
  A["A2A clients<br/>other agents"]:::root
  subgraph FD["Gateway"]
    G["API Management<br/>OAuth 2.1, rate limits, logging"]:::s4
  end
  subgraph PP["Practice Panel"]
    S["Supervisor<br/>LangGraph"]:::s1
    AG["Internal agents"]:::s3
    J["Judge<br/>Agent Framework"]:::s8
  end
  subgraph DATA["Data services"]
    D["AI Search · Cosmos DB Gremlin<br/>Blob · Key Vault"]:::s2
  end
  IDP["Entra External ID<br/>sign-in"]:::s7
  C --> G
  H -- MCP --> G
  A -- A2A --> G
  G --> S
  G -. token validation .-> IDP
  S --> AG
  S -- A2A batches --> J
  AG --> D
  classDef root fill:#52525b,stroke:#a1a1aa,color:#ffffff
  classDef s1 fill:#c64601,stroke:#960f00,color:#ffffff
  classDef s2 fill:#02845a,stroke:#005b34,color:#ffffff
  classDef s3 fill:#1f6fcc,stroke:#00449e,color:#ffffff
  classDef s4 fill:#9e6a00,stroke:#734200,color:#ffffff
  classDef s7 fill:#6a60d0,stroke:#4635a1,color:#ffffff
  classDef s8 fill:#cf3437,stroke:#9d0008,color:#ffffff
```

## 2. Agents

| Agent | Job |
|---|---|
| **Supervisor** | Plans, routes work between agents, and stops for human approval: confirming the parsed CV, confirming the role, and before an interview (LangGraph `interrupt()`) |
| **CV parser** | Turns a PDF or DOCX CV into strict JSON and redacts PII |
| **Graph builder** | Extracts Role, Employer, Project, Skill, Tool, Certification, Achievement, Metric and the links between them, and normalises skills to a public taxonomy (ESCO or O*NET) |
| **Job analyst** | Fetches the job ad through a tool and extracts must-have and nice-to-have requirements. Treats the page as untrusted |
| **Retriever** | Agentic retrieval: plans sub-queries, then combines hybrid vector + keyword search over CV chunks with graph traversal |
| **Planner** | Matches requirements to the graph to find strengths, gaps and evidence, and turns them into an interview plan |
| **Question writer** | Writes questions with a model answer and a rubric, each citing the CV text it rests on. Behavioural (STAR), technical, system design and gap probes, generated in parallel (`Send`) |
| **Interviewer** | Runs the session with follow-ups. Short-term memory within a session; long-term memory of weak areas across sessions |
| **Judge** | Scores answers against rubrics (LLM-as-a-judge), in batches the Supervisor sends. Built on **Microsoft Agent Framework** and called over **A2A** |
| **Application writer** | Fit summary, tailored CV bullets and cover-letter text. Its output must pass the groundedness check |

### Agent flow

Colours mark the stage: intake, understanding, knowledge, planning, output.

```mermaid
flowchart LR
  S["Supervisor"]:::s1
  CV["CV parser<br/>+ PII redaction"]:::s2
  JA["Job analyst<br/>untrusted page"]:::s2
  GB["Graph builder<br/>skills ontology"]:::s3
  VX["Vector index<br/>CV chunks"]:::s3
  R["Retriever<br/>graph + hybrid search"]:::s3
  P["Planner<br/>strengths and gaps"]:::s5
  Q["Question writer<br/>Q + model answer + rubric"]:::s5
  AW["Application writer<br/>grounded only"]:::s7
  I["Interviewer<br/>text, then voice"]:::s6
  J["Judge<br/>via A2A"]:::s8
  S --> CV
  S --> JA
  CV --> GB
  CV --> VX
  JA --> GB
  GB --> R
  VX --> R
  R --> P
  P --> Q
  P --> AW
  Q --> I
  I -- answers --> S
  S -- A2A batches --> J
  classDef s1 fill:#c64601,stroke:#960f00,color:#ffffff
  classDef s2 fill:#02845a,stroke:#005b34,color:#ffffff
  classDef s3 fill:#1f6fcc,stroke:#00449e,color:#ffffff
  classDef s5 fill:#b34c76,stroke:#85204e,color:#ffffff
  classDef s6 fill:#018301,stroke:#005900,color:#ffffff
  classDef s7 fill:#6a60d0,stroke:#4635a1,color:#ffffff
  classDef s8 fill:#cf3437,stroke:#9d0008,color:#ffffff
```

## 3. Key flows

### Preparation: submit, approve, poll

Preparation takes minutes, so `start_prep` returns a session id at once and the caller
polls (the submit-then-poll pattern). The Supervisor pauses twice for the candidate to
approve: `get_status` then reports `awaiting_approval` with what to confirm, and `approve`
resumes the run (with any corrections). The checkpointer lets it resume exactly where it
stopped. Over A2A the same pauses are the task's `input-required` state.

```mermaid
sequenceDiagram
  autonumber
  actor U as Candidate or assistant
  participant G as Gateway
  participant S as Supervisor
  participant CV as CV parser
  participant JA as Job analyst
  participant K as Graph + index
  U->>G: start_prep(cv, job)
  G->>S: new session (user id from token)
  S-->>U: session_id, status preparing
  S->>CV: parse + redact PII
  CV-->>S: CV as JSON
  U->>G: get_status(session_id)
  G-->>U: awaiting_approval: parsed CV
  U->>G: approve(session_id, corrections)
  G->>S: resume
  S->>JA: fetch + analyse job ad
  JA-->>S: requirements (must / nice to have)
  U->>G: get_status(session_id)
  G-->>U: awaiting_approval: the role
  U->>G: approve(session_id)
  G->>S: resume
  S->>K: build candidate graph, index chunks
  U->>G: get_status(session_id)
  G-->>U: ready
  U->>G: get_fit_report(session_id)
  G-->>U: strengths, gaps, evidence per requirement
```

### Interview turns, with batch scoring by an independent Judge

The Judge runs as a separate agent over A2A, with its own model and identity, so the
interviewer's reasoning can't leak into the score. The Interviewer only records answers and
keeps talking to the candidate; the **Supervisor** collects answers and sends them to the
Judge in **batches** (every few turns, and once at the end). The Judge gets time to score a
batch thoroughly, and the interview never waits on it. Scores feed back into the weak areas
the Interviewer reads, a batch behind, and all of them are in before the debrief. The
candidate's calls pass through the Gateway and Supervisor as in the flow above; the diagram
leaves them out.

```mermaid
sequenceDiagram
  autonumber
  actor U as Candidate
  participant I as Interviewer
  participant M as Session memory
  participant S as Supervisor
  participant J as Judge (A2A)
  U->>I: next_question
  I->>M: read plan + weak areas
  I-->>U: question
  U->>I: submit_answer(answer)
  I->>M: store answer
  I-->>U: follow-up or next question
  S->>M: collect unscored answers
  S->>J: A2A task: batch of answers + rubrics + model answers
  J-->>S: task accepted
  J-->>S: artifact: scores + feedback
  S->>M: store scores, update weak areas
  U->>I: get_debrief
  I->>S: flush the last batch
  S-->>I: all answers scored
  I-->>U: scores, model answers, feedback
```

### Mock interview as an A2A task

For an outside agent, the whole interview is one A2A task. It waits in `input-required`
between questions, which MCP can only imitate with a session id.

```mermaid
stateDiagram-v2
  [*] --> submitted
  submitted --> working: preparation starts
  working --> IR: question asked
  IR --> working: answer received
  working --> completed: debrief artifact returned
  working --> failed: error
  IR --> canceled: caller cancels
  completed --> [*]
  failed --> [*]
  canceled --> [*]
  state "input-required" as IR
```

Because A2A's standard state machine has no `partial` state, an over-budget run finishes in
A2A state `completed` with `status: "PARTIAL"` and reason code `STEP_BUDGET_EXCEEDED` in the
returned artifact (§8).

## 4. Protocols: MCP for capabilities, A2A for responsibility

- **MCP** is for **tools**: the caller stays in charge.
- **A2A** is for **handing a task to an opaque agent** with its own model, state and
  identity. Use it only where there is a real boundary: a different framework, owner or
  trust level.

| Link | Protocol | Why |
|---|---|---|
| Supervisor → Judge | **A2A** | Scoring must stay independent of the interviewer, and batching lets the Judge take its time without blocking the interview; the Judge has its own release cycle |
| Outside agents → Practice Panel | **A2A** (Agent Card) | The interview is a long, stateful task that waits for a person |
| ChatGPT, Claude → Practice Panel | **MCP** | The protocol those hosts speak |
| Agents → job-ad fetch, graph query, skills lookup | **MCP** (Functions behind APIM) | Tools: no goals, no conversation |
| Between the LangGraph agents | Direct calls | Same framework and trust level; keeps shared state and checkpointing |
| Agents → AI Search, Cosmos DB, Foundry IQ | SDK calls | Data services, not agents |

**Why the Judge is the separate agent.** An LLM judge that shares a graph, model or context
with the interviewer tends to favour it; a separate agent runs its own model under its own
identity, and A2A makes that separation enforceable rather than a convention. Rubrics and
judge models also change more often than the interview flow: calibrating the judge, adding
a LoRA-tuned judge in phase 2 or running two judges side by side are all deployments of this
one agent. A rubric-scoring agent is reusable outside this project, and it shows Agent
Framework and LangGraph working together.

**Why the public surface offers A2A as well as MCP.** The interview is a task, not a
function call: it runs over many turns and waits for a person, which A2A's lifecycle models
directly (§3). Preparation streams progress instead of being polled, and the fit report and
debrief come back as artifacts. A2A clients delegate and wait; MCP hosts mix tools into
their own reasoning. Offering both covers both kinds of caller.

### Public surface

- **MCP server** (remote, Streamable HTTP):
  - `start_prep` (returns a session id), `get_status` and `approve` (resumes a run
    waiting for the candidate, with optional corrections)
  - `get_fit_report` and `draft_application`
  - `next_question` and `submit_answer`
  - `get_debrief` and `delete_my_data`
  - The fit report and debrief are also **resources**, plus one **prompt** ("mock interview
    for this role"). A ChatGPT UI widget for the fit report is optional and can come later.
- **A2A agent:** Agent Card at `/.well-known/agent-card.json` (JSON-RPC binding), with
  skills `fit-analysis`, `application-drafting` and `mock-interview`.
- **Gateway and identity:** API Management validates tokens, rate-limits per user and logs
  every call; it passes the MCP server through and imports the A2A agent from its Agent
  Card. Sign-in is **OAuth 2.1** per the MCP authorization spec, with **Entra External ID**
  as the authorization server (candidates are consumers, not staff). The server publishes
  protected-resource metadata; ChatGPT also needs OAuth discovery metadata, passes a
  `resource` parameter, and its callback needs RFC 9207 issuer identification.
- **Phase 2:** the MCP and A2A servers are already framework code (the MCP and A2A Python
  SDKs), so they don't change; Keycloak and Kong or Envoy replace Entra External ID and APIM.

**What a host assistant changes.** The candidate's answers pass through someone else's
model, so the debrief records which channel they came through. Tool descriptions ask the
host to pass answers through verbatim, but the server can't enforce that: a host that
"improves" an answer inflates its score. Tools return summaries and
cited snippets, never the raw CV, and the consent screen says data leaves the boundary.

## 5. Data and privacy

PII is redacted before anything is stored or embedded, using an explicit category list so
employer history isn't stripped: redact personal identifiers (`Person`, `Email`,
`PhoneNumber`, `Address`, `URL`, `DateOfBirth`), while **preserving** `Organization`,
employment dates, role titles, skills and metrics (Azure AI Language PII redacts
`Organization` and `DateTime` by default if unfiltered). Every stored item carries the
user's id, and every query filters on it, so one user's assistant can never reach another
user's CV. `delete_my_data` removes everything for the signed-in user.

```mermaid
flowchart LR
  IN["CV upload<br/>PDF or DOCX"]:::root
  P["Parse to JSON"]:::s1
  R["PII redaction"]:::s8
  subgraph ST["Stores: every item tagged with user_id"]
    B["Redacted CV<br/>Blob"]:::s2
    GR["Candidate graph<br/>Cosmos DB Gremlin"]:::s2
    IX["Search index<br/>CV chunks + graph"]:::s2
    SS["Sessions + scores"]:::s2
  end
  Q["Every query<br/>filters on user_id"]:::s3
  DEL["delete_my_data"]:::s7
  IN --> P --> R
  R --> B
  R --> GR
  R --> IX
  GR --> IX
  B --> Q
  GR --> Q
  IX --> Q
  SS --> Q
  DEL -. removes .-> B
  DEL -. removes .-> GR
  DEL -. removes .-> IX
  DEL -. removes .-> SS
  classDef root fill:#52525b,stroke:#a1a1aa,color:#ffffff
  classDef s1 fill:#c64601,stroke:#960f00,color:#ffffff
  classDef s2 fill:#02845a,stroke:#005b34,color:#ffffff
  classDef s3 fill:#1f6fcc,stroke:#00449e,color:#ffffff
  classDef s7 fill:#6a60d0,stroke:#4635a1,color:#ffffff
  classDef s8 fill:#cf3437,stroke:#9d0008,color:#ffffff
```

**Groundedness.** The application writer may only reword evidence that is in the candidate
graph. A groundedness check rejects any claim the graph doesn't support.

**Untrusted input.** Job ads, fetched pages and every MCP or A2A caller go through
prompt-injection checks (Prompt Shields; LLM Guard in phase 2). A paste-the-text fallback
covers job sites that block or forbid automated fetching.

## 6. Provider abstraction

Every cloud service sits behind an interface, and config picks the implementation
(`PROVIDER=azure` or `PROVIDER=oss`). Phase 2 is then new adapters and a Helm chart, not a
rewrite. Graph queries go through `GraphStore`, never inline: phase 1 speaks Gremlin, phase
2 speaks Cypher.

```mermaid
flowchart LR
  AG["Agents"]:::root
  subgraph IF["Interfaces"]
    CM["BaseChatModel<br/>Embeddings"]:::s1
    RT["Retriever"]:::s3
    GS["GraphStore"]:::s5
  end
  subgraph AZ["PROVIDER=azure"]
    AZM["Azure OpenAI<br/>in Foundry"]:::s4
    AZR["AI Search<br/>+ Foundry IQ"]:::s4
    AZG["Cosmos DB<br/>Gremlin"]:::s4
  end
  subgraph OSS["PROVIDER=oss"]
    OM["vLLM or Ollama"]:::s6
    OR["pgvector + full-text<br/>+ reranker"]:::s6
    OG["Apache AGE<br/>Cypher"]:::s6
  end
  AG --> CM
  AG --> RT
  AG --> GS
  CM --> AZM
  CM --> OM
  RT --> AZR
  RT --> OR
  GS --> AZG
  GS --> OG
  classDef root fill:#52525b,stroke:#a1a1aa,color:#ffffff
  classDef s1 fill:#c64601,stroke:#960f00,color:#ffffff
  classDef s3 fill:#1f6fcc,stroke:#00449e,color:#ffffff
  classDef s4 fill:#9e6a00,stroke:#734200,color:#ffffff
  classDef s5 fill:#b34c76,stroke:#85204e,color:#ffffff
  classDef s6 fill:#018301,stroke:#005900,color:#ffffff
```

## 7. Deployment

### Phase 1: Azure

```mermaid
flowchart LR
  GH["GitHub Actions<br/>OIDC to Azure"]:::root
  TF["Terraform<br/>remote state"]:::root
  subgraph RG["Azure: one environment per dev / test / prod"]
    APIM["API Management"]:::s4
    WEB["Web front end<br/>Container Apps, canary"]:::s1
    FN["MCP tools<br/>Azure Functions"]:::s4
    FAS["Foundry Agent Service<br/>Supervisor + agents, Judge"]:::s1
    AOAI["Azure OpenAI<br/>model deployments"]:::s3
    SRCH["AI Search<br/>+ Foundry IQ"]:::s2
    COS["Cosmos DB<br/>Gremlin"]:::s2
    DOC["Content Understanding<br/>Language PII, Content Safety"]:::s5
    KV["Key Vault"]:::s7
    AI["Application Insights<br/>+ Log Analytics"]:::s6
  end
  GH --> TF --> RG
  WEB --> APIM
  APIM --> FAS
  FAS --> FN
  FAS --> AOAI
  FAS --> SRCH
  FAS --> COS
  FAS --> DOC
  SRCH --> COS
  FAS -. secrets .-> KV
  FAS -. traces .-> AI
  classDef root fill:#52525b,stroke:#a1a1aa,color:#ffffff
  classDef s1 fill:#c64601,stroke:#960f00,color:#ffffff
  classDef s2 fill:#02845a,stroke:#005b34,color:#ffffff
  classDef s3 fill:#1f6fcc,stroke:#00449e,color:#ffffff
  classDef s4 fill:#9e6a00,stroke:#734200,color:#ffffff
  classDef s5 fill:#b34c76,stroke:#85204e,color:#ffffff
  classDef s6 fill:#018301,stroke:#005900,color:#ffffff
  classDef s7 fill:#6a60d0,stroke:#4635a1,color:#ffffff
```

Managed identities everywhere, with one exception: the AI Search Gremlin indexer supports
key auth only, so that key lives in Key Vault. An Azure budget alert is set from day one,
and idle environments are torn down with `terraform destroy`.

### Stack by phase

| Layer | Phase 1 (Azure) | Phase 2 (open source) |
|---|---|---|
| Agent runtime | Foundry Agent Service: LangGraph supervisor as a hosted agent; Judge on Agent Framework | Self-hosted LangGraph on **FastAPI + Pydantic v2 + `asyncio`** with a Postgres checkpointer (split API acceptor and worker deployments) |
| Scaling | Agents: Foundry Agent Service's own scaling (limits to confirm, §9). Web front end: Container Apps built-in **KEDA** (scale-to-zero in dev/demo; warm floor in prod) | **KEDA `ScaledObject`** (pending in-flight work) + HPA on split API/worker deployments |
| Models | Azure OpenAI in Foundry: a small model for extraction, a larger one for interviewing and judging; prompt caching | vLLM or Ollama with open-weight models (e.g. Gemma, Qwen) |
| Retrieval | Azure AI Search (hybrid + semantic ranker) under a Foundry IQ knowledge base | pgvector + Postgres full-text search + cross-encoder reranker |
| Graph | Azure Cosmos DB for Apache Gremlin, indexed into AI Search | Apache AGE on the same Postgres |
| Documents / PII | Content Understanding or Document Intelligence; Azure AI Language PII | Docling; Presidio |
| Safety | Content Safety, Prompt Shields, groundedness detection, AI Red Teaming Agent | LLM Guard or NeMo Guardrails |
| Speech (S6) | Azure AI Speech | Open ASR (Whisper or Qwen3-ASR, Silero VAD) + Piper TTS |
| Observability | Foundry tracing (OpenTelemetry) → **Application Insights + Log Analytics**; continuous evaluations | **OpenTelemetry (OTLP)** → self-hosted **Langfuse** and/or **New Relic** (via exporter config); DeepEval + RAGAS in CI |
| Identity / secrets | Entra ID, managed identities, per-agent identity, Key Vault | Keycloak, OpenBao (Secrets Store CSI / External Secrets) |
| Gateway | API Management | Kong or Envoy |
| Delivery | **Terraform** + GitHub Actions; dev/test/prod; canary or blue-green on Container Apps | Kubernetes + Helm + Flux CD |

## 8. Production reliability & AgentOps

Practice Panel is designed to demonstrate production agent operations, not just a working
prototype. These patterns apply across both phases, except where a bullet names one:

- **Time-bounded execution and deterministic `PARTIAL` settlement.** Long-running workflows
  (`start_prep`, parallel question generation via `Send`, multi-hop retrieval) enforce an
  explicit wall-clock budget anchored to request acceptance, not worker pickup. Each LLM
  call and tool step races its own timer inside the remaining budget so one slow call cannot
  starve the run. Over-budget runs settle deterministically as `PARTIAL`, returning every
  completed requirement, question or score instead of discarding work.
- **Typed contracts and machine-readable reason codes.** Every agent output uses a strict
  Pydantic schema paired with an explicit reason-code enum (for example, `EVIDENCE_MATCHED`,
  `GAP_UNSUPPORTED_CLAIM`, `GROUNDEDNESS_REJECTED`, `STEP_BUDGET_EXCEEDED`). Fit gaps,
  rubric scores and groundedness rejections are auditable and unit-testable without parsing
  free-text prose.
- **Rule-driven routing and eligibility.** Model-tier selection (small vs large),
  question-type eligibility per requirement category, and retry/fallback policies live in
  typed configuration rather than buried inside system prompts, so routing behaviour is
  covered by fast contract tests.
- **Durable execution, clean shutdown and honest failure envelopes.** Fast acceptance
  (`start_prep` → immediate `session_id` + persisted state) is separated from background
  execution (LangGraph checkpointer + worker). Workers handle `SIGTERM` cleanly so in-flight
  steps checkpoint and settle instead of leaving orphaned `working` sessions. Contract tests
  require a non-null `session_id` on every error envelope so upstream failures are never
  masked, and MCP/A2A poll budgets are sized above the workflow deadline.
- **Local/production parity.** A health-gated `docker compose` stack emulates local state,
  queues, search and an OpenTelemetry collector so the full agent graph and contract tests
  run offline. In phase 2, the Helm chart is validated on local Kubernetes before cluster
  deploys.
- **Scaling principles (API vs worker, TPM/RPM bounds, and KEDA).** These apply to
  self-hosted agents: phase 2, or phase 1 if the Supervisor moves to Container Apps (§9).
  In phase 1 the TPM/RPM bound still applies; Foundry Agent Service does the scaling.
  - *Decouple acceptance from execution:* fast HTTP/MCP/A2A endpoints run on stateless API
    pods scaled on request concurrency, separate from long-running worker pods. Scale agent
    workers on **pending in-flight work** (KEDA), not CPU/memory: LLM workers are network
    I/O-bound and stay low-CPU even when saturated.
  - *Bound concurrency against LLM TPM/RPM quotas:* scaling replicas past Azure OpenAI or
    vLLM token/request limits causes 429 retry storms and lowers throughput. Cap per-pod
    concurrency (`asyncio.Semaphore` + bounded LangGraph `Send` fan-out), size `maxReplicas`
    from measured tokens/session ÷ TPM quota, and apply prompt caching and small/large model
    routing before scaling out.
  - *Scale-to-zero in dev/demo, measured floor in prod:* use KEDA `minReplicas: 0` in
    non-prod to reinforce the cost guard, and a measured warm floor in prod so cold starts do
    not consume the workflow deadline budget.
  - *Measure → simulate → scale:* benchmark real steps/min/pod at fixed concurrency under
    synthetic load before setting KEDA thresholds, and simulate proposed admission-control
    or throttling rules against recorded traces before coding them.
- **Non-survivorship-biased observability (vendor-neutral OTLP).** All agents emit standard
  OpenTelemetry spans and structured events carrying `session_id`, `agent`, `model`,
  `tokens` and terminal `status` (`COMPLETE | PARTIAL | FAILED`), routed to **Application
  Insights + Log Analytics** in phase 1, and to **self-hosted Langfuse** and/or **New
  Relic** via OTLP exporter config in phase 2. Latency SLOs and p95 alerts include `PARTIAL`
  and `FAILED` runs. Filtering to `COMPLETE` only creates survivorship bias where p95
  appears to drop as timeouts rise. Dashboard queries and alert notification predicates are
  verified against the target environment before go-live.
- **Pre-deploy IaC and posture checks.** CI reviews `terraform plan` output for unintended
  public network exposure on data stores (Cosmos DB, Postgres), missing RBAC or autoscaler
  metrics grants, and PII leakage into telemetry traces.

## 9. Known constraints

Azure names and features change fast. Check each of these against current Microsoft docs
before building on it (S0 issue 4):

- **Cosmos DB Gremlin indexer for AI Search:** preview; indexes vertices only by default
  (edges need a second indexer with `g.E()`, so relationships that matter for retrieval are
  also stored as vertex properties); key auth only. **Fallback:** the graph builder pushes
  documents into the index itself.
- **APIM A2A import:** preview, v2 tiers only, JSON-RPC agents only. Confirm one tier
  supports both MCP and A2A before S7.
- **Foundry IQ, hosted agents, per-agent identity:** new in 2025–26; confirm names and
  availability. For hosted agents, also confirm the scaling and concurrency controls: if the
  LangGraph Supervisor can't be bounded against TPM/RPM quotas there (§8), run it on
  Container Apps with KEDA instead.
- **ChatGPT custom MCP apps:** confirm which plans can add them before S7 (on 2026-12-08
  the docs listed Business and Enterprise/Edu workspaces on the web, with admin control).
