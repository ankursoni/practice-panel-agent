# Practice Panel

**Mock interviews, scored against the job.**

> **Status: 🚧 S0 foundations in progress (designed, no application code yet).** This README
> marks every feature ✅ built, 🚧 in progress or 📋 planned, and is updated as each slice lands.

Practice Panel is a candidate-side multi-agent assistant. Give it your CV and a job ad. It
shows how well you fit the role, helps you write your application, then interviews you
for that job and scores your answers.

## What it does

1. **Reads your CV and the job ad.** Your CV becomes a graph of your roles, projects,
   skills and achievements, mapped to a public skills taxonomy. The job ad is mapped the
   same way. Personal data is redacted before anything is stored.
2. **Fit report.** Your strengths and gaps for this role, with the evidence from your CV
   for each requirement.
3. **Application help.** Tailored CV bullets and cover-letter text. It only rewords what is
   already in your CV: a groundedness check rejects any claim your CV doesn't support.
4. **Mock interview.** Behavioural, technical, system-design and gap-probing questions
   planned from your fit report, with follow-ups. Text first, voice later.
5. **Debrief.** Every answer scored against a rubric by an independent judge agent, with a
   model answer and feedback.

You can use it from its web app, or from another AI assistant: it is planned as a remote
**MCP server** (for ChatGPT, Claude and other MCP hosts) and as an **A2A agent** with a
published Agent Card.

## How it works

```mermaid
flowchart LR
  subgraph ACTORS["Actors"]
    C["Candidate<br/>Web App"]:::root
    H["MCP hosts<br/>e.g. ChatGPT, Claude"]:::root
    A["External Agents<br/>A2A Clients"]:::root
  end

  FD["Gateway<br/>APIM · OAuth 2.1 · MCP & A2A"]:::s4
  SUP["Supervisor<br/>LangGraph · HITL Checkpoints"]:::s1

  subgraph CORE["Multi-Agent Core"]
    ING["Intake & Graph<br/>CV Parser · PII Redaction · Job Analyst · Graph Builder"]:::s2
    RET["Retrieval & Planning<br/>Agentic Retriever · Gap Planner · Question Writer"]:::s3
    OUT["Interview & Apply<br/>Interviewer · Grounded Application Writer"]:::s6
  end

  JDG["Independent Judge<br/>Microsoft Agent Framework · A2A"]:::s8
  DATA["Knowledge & Telemetry<br/>AI Search · Cosmos Gremlin · OTel"]:::s5

  C --> FD
  H -- MCP --> FD
  A -- A2A --> FD
  FD --> SUP
  SUP -- orchestrates --> CORE
  ING --> RET --> OUT
  SUP -- A2A batches --> JDG
  ING --> DATA
  RET --> DATA
  JDG --> DATA

  classDef root fill:#52525b,stroke:#a1a1aa,color:#ffffff
  classDef s1 fill:#c64601,stroke:#960f00,color:#ffffff
  classDef s2 fill:#02845a,stroke:#005b34,color:#ffffff
  classDef s3 fill:#1f6fcc,stroke:#00449e,color:#ffffff
  classDef s4 fill:#9e6a00,stroke:#734200,color:#ffffff
  classDef s5 fill:#b34c76,stroke:#85204e,color:#ffffff
  classDef s6 fill:#018301,stroke:#005900,color:#ffffff
  classDef s8 fill:#cf3437,stroke:#9d0008,color:#ffffff
```

A team of agents coordinated by a LangGraph **Supervisor**, which pauses for your approval
at key points (confirming the parsed CV, the role, and before an interview):

- **CV parser**, **Job analyst** and **Graph builder** turn the CV and job ad into a
  candidate graph and a search index.
- **Retriever** and **Planner** find strengths, gaps and evidence.
- **Question writer**, **Interviewer** and **Application writer** produce the interview
  and the application text.
- **Judge**, built on Microsoft Agent Framework and called by the Supervisor over A2A,
  scores answers in batches, independently of the interviewer, so the interview never waits
  on scoring.

It is built in two phases on one codebase: **phase 1** on Microsoft Foundry and Azure,
**phase 2** on an all-open-source stack, followed by a published head-to-head evaluation
of the two.

Full design, with diagrams: [docs/DESIGN.md](docs/DESIGN.md).

## Status

| Slice | Delivers | Status |
|---|---|:--:|
| S0 | Repo, Terraform skeleton, CI, Supervisor with a human-approval step | 🚧 |
| S1 | CV parsing, PII redaction, candidate graph and search index, local stack | 📋 |
| S2 | Job analysis and fit report | 📋 |
| S3 | Agentic retrieval and question writing | 📋 |
| S4 | Text interview with batch scoring by an independent Judge, evaluations and tracing (**MVP**) | 📋 |
| S5 | MCP tools behind API Management, red-team run, dev/test/prod with canary releases | 📋 |
| S6 | Voice interview with delivery feedback | 📋 |
| S7 | Public MCP server and A2A Agent Card with OAuth 2.1 sign-in | 📋 |
| P1–P3 | Open-source stack, Kubernetes deployment, Azure vs open-source comparison | 📋 |

What each slice must show before it counts as done: [docs/ROADMAP.md](docs/ROADMAP.md).

## Principles

- **Candidate side only.** A practice tool you run on your own data. It does not screen,
  rank or select applicants for employers.
- **Grounded.** It never invents experience. Application text can only reword evidence
  from your CV.
- **Your data stays yours.** PII is redacted before storage, every record is isolated to
  your account, and you can delete everything at any time.
- **Untrusted input is treated as untrusted.** Job ads and calls from other agents pass
  prompt-injection checks. If a job site blocks fetching, paste the ad's text instead.
- **Built for production operations.** Time-bounded workflows with deterministic `PARTIAL`
  settlement, strict Pydantic contracts with machine-readable reason codes, vendor-neutral
  OpenTelemetry observability (no survivorship bias in latency SLOs), and scaling bounded
  by LLM TPM/RPM quotas.

## Tech

LangGraph · LangChain · Microsoft Agent Framework · MCP · A2A · FastAPI · Pydantic ·
`asyncio` · OpenTelemetry · Microsoft Foundry (Agent Service, Foundry IQ, evaluations,
tracing) · Azure OpenAI · Azure AI Search · Azure Cosmos DB for Apache Gremlin · Content
Understanding · Azure AI Language · Content Safety · API Management · Azure Functions ·
Entra External ID · Key Vault · Container Apps (KEDA) · Application Insights + Log Analytics · Terraform ·
GitHub Actions. Phase 2 swaps in vLLM, pgvector, Apache AGE, Docling, Presidio, LLM Guard,
Keycloak, OpenBao, Langfuse and/or New Relic (OTLP), Kubernetes, KEDA, Helm and Flux CD.

## Documentation

| Document | For |
|---|---|
| [docs/DESIGN.md](docs/DESIGN.md) | Architecture, flows, protocols, privacy, deployment, production reliability |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Build slices and what "done" means for each |
| [AGENTS.md](AGENTS.md) | Working rules for contributors and coding agents |

## About

Built by Ankur Soni and showcased at [ankursoni.agency](https://ankursoni.agency).

## Licence

[Apache License 2.0](LICENSE). Copyright 2026 Ankur Soni; see [NOTICE](NOTICE).
