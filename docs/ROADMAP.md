# Roadmap

Practice Panel is built in slices. Each slice ends with something that runs and a "done
when" that can be checked. Phase 1 (S0–S7) runs on Microsoft Foundry; phase 2 (P1–P3) runs
the same agents on an open-source stack.

This file holds the **plan**. Progress is tracked in GitHub issues and milestones (one
milestone per slice), and the README's Status section shows what works today.

## Slices

| Slice | Delivers | Done when |
|---|---|---|
| **S0** | Repo skeleton, Terraform skeleton, CI, Supervisor with intake and a human-approval step | `terraform apply` + a "hello" run traced in Foundry |
| **S1** | CV → JSON → PII redaction (preserving employers/dates) → vector index + candidate graph (Cosmos DB Gremlin) indexed into AI Search + local `docker compose` stack | Synthetic CVs produce queryable graphs offline and on Azure |
| **S2** | Job analyst + ontology match + gap plan | 3 real job ads produce a fit report with evidence and reason codes per requirement |
| **S3** | Agentic retriever + question writer (with deadline budget & `PARTIAL` settlement) | Every question cites the CV text it rests on; over-budget test settles deterministically as `PARTIAL` |
| **S4** | Text interview + Judge over A2A (Supervisor sends answers in batches) + Foundry evaluations + OTel tracing | **MVP:** a full mock interview with a scored debrief; eval scores committed; OTel spans carry `COMPLETE \| PARTIAL \| FAILED` status (no survivorship bias); the interview never waits on scoring |
| S5 | MCP on Functions/APIM, Key Vault, red-team run, dev/test/prod + canary | Red-team report committed; canary release shown |
| S6 | Voice interview + delivery feedback | A spoken interview gets a delivery score |
| S7 | Public MCP server + A2A Agent Card behind APIM, OAuth 2.1, per-user isolation, `delete_my_data` | A full session runs from ChatGPT and from an A2A client, each with its own sign-in |
| P1 | Phase 2 adapters | Same tests pass with `PROVIDER=oss` |
| P2 | Kubernetes + Helm + Flux CD + KEDA + Langfuse / New Relic (OTLP) | `flux reconcile` deploys split API/worker chart; KEDA scales workers; traces show in Langfuse / New Relic |
| P3 | Azure vs open-source evaluation | Comparison JSON committed (quality, latency, cost per stack) |

## S0 · Foundations: breakdown

To be filed as issues under the **S0** milestone. Once filed, replace this section with a
link to the milestone.

**Order:** 1–4 are independent; 5 before 6 (`plan` needs the Terraform); 7 before 8; 9
needs 5 and 8 and closes the slice.

| # | Issue | Labels | Acceptance criteria |
|---|---|---|---|
| 1 | **Repo skeleton and contributor guide** | `docs` | AGENTS.md committed · Python project managed with `uv` (`pyproject.toml`, `src/` layout) · `.gitignore` covers `.env`, `*.tfvars`, Terraform state · branch protection on `main` (PRs, CI must pass, no force push) |
| 2 | **README with Status section** | `docs` | Tagline and what it does · ✅/🚧/📋 status per slice · planned architecture (agents + MCP/A2A) · link to ankursoni.agency · licence |
| 3 | **Secret scanning** | `ci` | gitleaks as a pre-commit hook and in CI · GitHub secret scanning and push protection enabled |
| 4 | **Check Azure features against current docs** | `infra`, `docs` | Each feature recorded with a doc link and status (GA / preview / renamed): Foundry Agent Service hosted agents (incl. scaling and concurrency controls), Foundry IQ, per-agent identity, APIM A2A import, the Gremlin indexer for AI Search, which ChatGPT plans can add custom MCP apps · notes on anything that changes the plan |
| 5 | **Terraform skeleton** | `infra` | Remote state backend · resource group, Foundry project, one model deployment, Log Analytics workspace + Application Insights · budget alert · `terraform apply` and `terraform destroy` both work from a clean start · no secret variables committed |
| 6 | **CI pipeline** | `ci` | GitHub Actions on every PR: lint (ruff), tests (pytest), gitleaks, `terraform fmt -check` + `validate` + `plan` · Azure sign-in through OIDC federated credentials, no stored secret |
| 7 | **Provider interfaces (stubs)** | `agent` | `BaseChatModel`/`Embeddings` factory, `Retriever` and `GraphStore` protocols · chosen by `PROVIDER=azure\|oss` · the `oss` side raises "not implemented yet" · unit tests for the selection logic |
| 8 | **Supervisor with intake and human approval** | `agent` | LangGraph `StateGraph` with typed Pydantic state, reason-code enum, and workflow budget wrapper: intake (CV text + job URL or text) → `interrupt()` for approval → finish · checkpointer so the run resumes after approval · unit test covering pause, resume and non-null `session_id` on error envelopes |
| 9 | **"Hello" run traced in Foundry** | `agent`, `infra` | One Supervisor run against the deployed model · trace visible in Foundry or Application Insights (OpenTelemetry) · trace link or screenshot in the PR |

**Labels:** `agent` · `infra` · `ci` · `safety` · `eval` · `mcp` · `a2a` · `docs`.
