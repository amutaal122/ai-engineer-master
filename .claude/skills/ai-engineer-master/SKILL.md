---
name: ai-engineer-master
description: "Complete AI/ML/Data Science engineering system — 86 skills, 26 agents, 11 commands, 5 workflows. Routes any engineering task from ticket to production and back: research, design, build, verify, review, ship, operate, learn. Use as the entry point for any non-trivial engineering work."
triggers: [ai engineer, ml engineer, data scientist, llm product, ai project, machine learning project, ai system, full stack ai, production ai, ai pipeline, master pipeline, developer workflow, ship a feature, complete workflow, which skill, what should i use]
version: "3.0"
source: personal
---

# AI Engineer Master

One entry point for the whole pack. Read this file first, pick the workflow that fits the change, then load only the skills it names.

**Counts:** 86 skills · 26 agents · 11 commands · 5 workflows

---

## Start here

| If you are... | Run |
|---|---|
| Building any feature or change | `developer-complete` workflow |
| Starting a new product | `master-pipeline` (7 phases, AI products) |
| Starting a new repo | `greenfield-project` |
| Iterating on prompts | `prompt-dev` |
| Before any feature, library, or model choice | `research-first` |
| Fixing a bug | `debugging` skill, then `/test` (failing test first) |
| Something is broken in production | `incident-response` skill + `incident-commander` agent |

For smaller changes, compress the full workflow. The table at the end of `developer-complete` says which stages to keep. Say which stages you skipped and why.

---

## Non-negotiable rules

These hold across every skill and agent in the pack.

1. **Research before building.** Check the codebase for an existing pattern first; the answer is often already there.
2. **Write the failing test first.** It proves the diagnosis and prevents regression.
3. **Every stage has an exit gate.** Proceed because the gate is satisfied, not because time passed.
4. **Mitigate before you diagnose** in production. Preserve evidence before restarting anything.
5. **Build once, promote the artifact.** Config from the environment; secrets never in code, images, or logs.
6. **Every migration has a rollback**, including data migrations. Code rolls back; data does not, so use expand, backfill, migrate, contract.
7. **Every release flag has an owner and a removal date.** Default off. Fail closed.
8. **Measure before optimising.** Name the bottleneck with a number.
9. **Alert on symptoms, page on burn rate.** Every alert links a runbook.
10. **Postmortems are blameless.** Name the chain of failures, never a person.
11. **Say what you did not verify.** "Not tested" is a valid answer; implying it works is not.

---

## Workflows

| Workflow | Agents | Use for |
|---|---|---|
| `developer-complete` | 14 agents · 9 stages | **Any feature, ticket to production and back** |
| `master-pipeline` | 20 agents · 7 phases | Any serious AI product |
| `greenfield-project` | 9 agents · 10 phases | New project from zero |
| `prompt-dev` | 4 agents · 5 phases | LLM prompt iteration |
| `research-first` | 4 agents · 4 phases | Before every feature |

### developer-complete: the nine stages

| # | Stage | Lead agent(s) | Exit gate (summary) |
|---|---|---|---|
| 0 | Understand the ticket | you | Problem restated; criteria testable; out-of-scope written |
| 1 | Research | researcher | Trade-offs documented; confidence stated |
| 2 | Design | architect, schema-designer | ADR with rejected options; migration reversible |
| 3 | Plan slices | you | Each slice one sentence, independently verifiable |
| 4 | Build | developer, feature-flag-engineer | Tests green; no debug leftovers; flags owned |
| 5 | Verify | test-engineer, qa-engineer, contract-tester, ml-evaluator | Every criterion exercised; breaking changes have a migration path |
| 6 | Review | code-reviewer, security-reviewer, compliance-reviewer | No open blockers; no secrets in diff or logs |
| 7 | Ship | tech-writer, devops-engineer | Rollback tested; smoke tests pass; runbook exists |
| 8 | Operate | sre-engineer, observability-engineer | Dashboard answers "is it working" in a minute |
| 9 | Learn | data-analyst, incident-commander | Outcome measured; flags removed; postmortem actions owned |

Full gates and constraints live in `workflows/developer-complete.md`.

---

## Commands

| Command | Does |
|---|---|
| `/install` | Install, update, verify, or wire the pack for any AI tool |
| `/spec` | Write a structured specification before writing code |
| `/plan` | Break work into small verifiable tasks with acceptance criteria |
| `/build` | Implement tasks incrementally: build, test, verify, commit |
| `/test` | TDD loop: failing test, implement, verify |
| `/review` | Five-axis review: correctness, readability, architecture, security, performance |
| `/code-simplify` | Reduce complexity without changing behaviour |
| `/constraints` | Define and enforce the project's quality bar |
| `/common-ground` | Surface hidden assumptions for confirmation |
| `/webperf` | Web performance audit |
| `/ship` | Pre-launch checklist, then a go / no-go call |

---

## Agents

Grouped by lifecycle stage. Invoke by name; each agent file has its full procedure.

### Research and design
| Agent | Role |
|---|---|
| `researcher` | Research before anything: stack, models, competitive |
| `ux-researcher` | User interviews, JTBD mapping |
| `architect` | ADRs, component boundaries, failure modes, rejected options |
| `schema-designer` | Data models, indexes, expand/contract migrations |
| `ui-designer` | UI design, tokens, dark mode, chat and dashboard layouts |
| `prompt-engineer` | System prompts, few-shot, eval rubrics |

### Build
| Agent | Role |
|---|---|
| `developer` | Implements the design one verified slice at a time |
| `api-integrator` | OAuth, webhooks, retry logic |
| `feature-flag-engineer` | Flag taxonomy, gradual ramp, kill switches, cleanup |

### Quality
| Agent | Role |
|---|---|
| `test-engineer` | Test strategy and coverage |
| `qa-engineer` | Exploratory and regression testing, reproducible defects |
| `contract-tester` | API contracts, breaking-change verdicts |
| `ml-evaluator` | Golden sets, metrics vs baseline, ship / no-ship |
| `performance-engineer` | Profiling, latency budget |
| `web-performance-auditor` | Core Web Vitals, rendering |

### Security and compliance
| Agent | Role |
|---|---|
| `code-reviewer` | Correctness, security, architecture |
| `security-reviewer` | Pre-merge gate scoped to the diff |
| `security-auditor` | Vulnerability detection, threat modelling |
| `dependency-auditor` | CVE scan, licence compliance |
| `compliance-reviewer` | PII inventory, retention, consent, audit trail |

### Ship and operate
| Agent | Role |
|---|---|
| `tech-writer` | READMEs, runbooks, migration guides, changelogs |
| `devops-engineer` | CI/CD, IaC, release strategy, tested rollback |
| `sre-engineer` | SLOs, error budgets, burn-rate alerting, capacity |
| `observability-engineer` | Metrics, logs, traces, SLOs |
| `incident-commander` | Runs incidents, drives blameless postmortems |
| `data-analyst` | Metrics, SQL analysis, cohort, A/B |

---

## Skills

Load a skill when the task matches its trigger. Each skill's `SKILL.md` has the full rules.

### LLM & AI (9)

| Skill | Covers |
|---|---|
| `ai-engineer` | Build production-ready LLM applications, advanced RAG systems, and intelligent agents. Implements vector … |
| `claude-api` | Reference for the Claude API / Anthropic SDK — model ids, pricing, params, streaming, tool use, MCP, agents, … |
| `freellmapi` | Self-hosted router that exposes one OpenAI-compatible endpoint backed by ~87 free-tier providers (~1,300 … |
| `gpt-oss` | OpenAI's open-weight MoE reasoning models (Apache-2.0). gpt-oss-120b fits one 80GB GPU; gpt-oss-20b fits … |
| `huggingface` | HuggingFace — transformers, datasets, PEFT fine-tuning, model hub, inference, embeddings, and production … |
| `langchain` | LangChain — chains, RAG pipelines, agents, memory, vector stores, document loaders, and LangSmith … |
| `llm-evaluation` | Master comprehensive evaluation strategies for LLM applications, from automated metrics to human evaluation … |
| `openai-sdk` | OpenAI API — chat completions, streaming, function calling, embeddings, assistants, vision, structured … |
| `prompt-engineering` | Expert guide on prompt engineering patterns, best practices, and optimization techniques. Use when user wants … |

### Data & ML (7)

| Skill | Covers |
|---|---|
| `ab-testing` | When the user wants to plan, design, or implement an A/B test or experiment, or build a growth … |
| `data-engineering` | Build reliable data pipelines — orchestration with Airflow/Dagster, dbt transformations, idempotent and … |
| `mongodb` | Administer MongoDB databases. Configure replica sets, sharding, and backups. |
| `pandas` | pandas & polars — data loading, cleaning, transformation, aggregation, merging, time series, and production … |
| `postgres` | PostgreSQL — queries, indexes, EXPLAIN ANALYZE, window functions, CTEs, JSONB, full-text search, migrations, … |
| `scikit-learn` | scikit-learn — ML pipelines, preprocessing, classification, regression, clustering, model selection, … |
| `scrapling` | Python web scraping framework built for AI agents — fast HTTP fetchers with TLS fingerprint impersonation, … |

### Agents (15)

| Skill | Covers |
|---|---|
| `ag-ui` | The Agent-User Interaction Protocol — an open event-based protocol that standardizes how AI agents stream to … |
| `agent-browser` | Browser automation CLI for AI agents. Takes an accessibility-tree snapshot of any page as @ref handles, then … |
| `agent-desktop` | Computer-use CLI that lets an AI agent see and operate desktop apps on macOS, Windows, and Linux through the … |
| `agent-memory-discipline` | Rules for when an agent should recall from long-term memory before acting and when it should save decisions, … |
| `agent-qa-authoring` | Create, edit, validate, and run Agent QA tests, suites, and hooks through MCP or CLI while preserving … |
| `ai-agent-evaluation-benchmarking` | Autonomous AI agent benchmark evaluation register: task completion rates, planning accuracy, tool invocation … |
| `ai-agent-security` | Secure AI agents against prompt injection, tool abuse, and data exfiltration |
| `ai-agent-tool-routing` | Use when designing or reviewing an AI agent tool registry or MCP router: document parameter schemas, caller … |
| `ai-agents-architect` | Expert in designing and building autonomous AI agents. Masters tool |
| `ai-coding-agent-guardrails` | Secure AI coding agents (Claude Code, Cursor, Codex, Copilot) with permission |
| `claude-code-templates` | CLI and registry for 1,980+ ready-made Claude Code components — skills, agents, commands, hooks, MCP servers, … |
| `mcp-builder` | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with … |
| `openbot` | Self-hostable workspace for AI coworkers (Bots). Each Bot gets a sandboxed Chromium container, shell access, … |
| `ruflo` | An agent meta-harness for Claude Code and Codex — 100+ agents, swarm coordination, self-learning memory, … |
| `skillspector` | NVIDIA's security scanner for agent skills (Claude Code, Codex, MCP servers). Combines static analysis, YARA … |

### Backend (9)

| Skill | Covers |
|---|---|
| `api-design` | Design HTTP APIs that survive their consumers — resource modeling, status codes, error shapes, pagination, … |
| `celery` | Celery — distributed task queues, beat scheduler, task routing, retries, chaining, monitoring with Flower, … |
| `fastapi` | FastAPI — async REST APIs, Pydantic validation, dependency injection, background tasks, middleware, OpenAPI … |
| `graphql` | GraphQL gives clients exactly the data they need - no more, no |
| `nextjs` | Next.js App Router — Server Components, Client Components, data fetching, caching, Server Actions, routing, … |
| `redis` | Redis — caching, sessions, rate limiting, pub/sub, streams, distributed locks, leaderboards, and AI response … |
| `sqlalchemy` | SQLAlchemy 2.x — async ORM, models, relationships, sessions, queries, migrations with Alembic, connection … |
| `system-design` | Design systems and record the decisions — ADRs, capacity math, consistency choices, failure modes, caching … |
| `typescript` | TypeScript — type patterns, generics, utility types, discriminated unions, type guards, declaration merging, … |

### Infra & DevOps (7)

| Skill | Covers |
|---|---|
| `docker` | Docker and Docker Compose — Dockerfile authoring, multi-stage builds, layer caching, compose services, … |
| `git-workflow` | Implement Git branching strategies, PR workflows, and release management |
| `github-actions` | GitHub Actions — CI/CD workflows, caching, matrix builds, secrets, Docker publishing, deploy pipelines, … |
| `incident-response` | Handle production incidents — severity, roles, mitigation order, comms cadence, evidence preservation, and … |
| `kubernetes` | Kubernetes — deployments, services, ingress, ConfigMaps, secrets, HPA, resource limits, health checks, … |
| `observability` | Instrument services with OpenTelemetry — traces, metrics, structured logs, correlation IDs, sampling, SLO … |
| `terraform` | Infrastructure as code with Terraform/OpenTofu — state management, modules, workspaces, plan review, drift, … |

### Quality & Security (7)

| Skill | Covers |
|---|---|
| `cloudflare-security-audit` | Cloudflare's multi-phase security audit skill — six isolated-agent phases (recon, coverage-led hunting, … |
| `codex-security` | OpenAI's Codex Security CLI and TypeScript SDK for finding, validating, and fixing security vulnerabilities … |
| `debugging` | Systematic debugging — reproduce, bisect, form falsifiable hypotheses, read the whole error, and prove the … |
| `pyrit` | Microsoft's open-source AI red teaming toolkit for finding security and safety weaknesses in generative AI … |
| `pytest` | pytest — fixtures, parametrize, marks, conftest, monkeypatch, tmp_path, async tests, coverage, and common … |
| `security-audit` | Comprehensive security auditing workflow covering web application testing, API security, penetration testing, … |
| `webapp-testing` | Toolkit for interacting with and testing local web applications using Playwright. Supports verifying frontend … |

### UI & Apps (5)

| Skill | Covers |
|---|---|
| `gpt-chat-ui` | Build a ChatGPT-style GPT chat application - streaming UI, message model, markdown and code rendering, tool … |
| `magic-mcp` | 21st.dev's MCP server for UI — search 10,000+ React/Tailwind components, generate new ones with AI, fetch … |
| `ui-design` | Professional UI design system for AI/ML products - tokens, typography, layout, dark mode, components, states, … |
| `ui-skills` | A registry of design-engineering skills from ibelick, reachable through an npx CLI or a hosted MCP endpoint, … |
| `ui-ux-pro-max` | Offline design-intelligence search over 80 UI styles, 194 product palettes, 74 font pairings, 25 chart types, … |

### Tools & Infra (1)

| Skill | Covers |
|---|---|
| `chrome-devtools-mcp` | MCP server and CLI that lets a coding agent control and inspect a live Chrome browser. Covers navigation, … |

### Meta (5)

| Skill | Covers |
|---|---|
| `agent-skills` | Author Agent Skills the way Anthropic's own repo does — SKILL.md folders with YAML frontmatter that Claude … |
| `ai-engineer-master` | Master skill system for AI/ML/Data Science engineers — 59 skills, 12 agents, 7-phase pipeline covering … |
| `easy-install` | Install, update, verify, and wire the AI Engineer Master skill pack into any AI coding tool — Claude Code, … |
| `karpathy-guidelines` | A CLAUDE.md ruleset derived from Andrej Karpathy's observations on LLM coding pitfalls — think before coding, … |
| `technical-writing` | Write documentation developers actually use — READMEs, API references, runbooks, ADRs, migration guides, … |

### Research (21 skills)

Deep reference, one per topic. Each router lists its sub-skills.

| Skill | Covers |
|---|---|
| `research-01-model-architecture` | Model architecture deep-dive — transformers, attention, LLM internals, and implementations (litgpt, nanogpt, … |
| `research-02-tokenization` | Tokenization strategies — BPE, sentencepiece, wordpiece, vocabulary building, and tokenizer training. |
| `research-03-fine-tuning` | Fine-tuning techniques — SFT, LoRA, PEFT, instruction tuning with axolotl, llama-factory, and unsloth. |
| `research-04-mechanistic-interpretability` | Mechanistic interpretability — SAE, circuits, activation patching, probing with nnsight, pyvene, saelens, … |
| `research-05-data-processing` | Training data processing — curation, cleaning, quality filters with nemo-curator and ray-data. |
| `research-06-post-training` | Post-training alignment — RLHF, DPO, GRPO, reward models with openrlhf, TRL, verl, simpo. |
| `research-07-safety-alignment` | Safety and alignment — constitutional AI, guardrails, llamaguard, red teaming, prompt-guard. |
| `research-08-distributed-training` | Distributed training — FSDP, DeepSpeed, Megatron, multi-GPU, model parallelism with accelerate and ray-train. |
| `research-09-infrastructure` | ML infrastructure — GPU clusters, cloud GPU rental with lambda-labs, modal, and skypilot. |
| `research-10-optimization` | Model optimization — quantization (AWQ, GGUF, GPTQ, BitsAndBytes, HQQ), pruning, compression. |
| `research-11-evaluation` | LLM evaluation — benchmarks, eval harness, bigcode-eval, nemo-evaluator, standardized assessment. |
| `research-12-inference-serving` | Inference serving — vLLM, sglang, tensorrt-llm, llama.cpp for high-throughput production deployment. |
| `research-13-mlops` | MLOps — experiment tracking with mlflow, tensorboard, weights-and-biases, model registry. |
| `research-14-agents` | Agent frameworks — crewai, langchain, llamaindex, autogpt for multi-agent orchestration. |
| `research-15-rag` | RAG pipelines — retrieval, vector databases (chroma, faiss, pinecone, qdrant), sentence-transformers. |
| `research-16-prompt-engineering` | Advanced prompt engineering — dspy, guidance, instructor, outlines for structured LLM output. |
| `research-17-observability` | LLM observability — tracing, monitoring with langsmith and phoenix. |
| `research-18-multimodal` | Multimodal models — vision-language, audio, image generation (audiocraft, blip-2, clip, llava, SAM, … |
| `research-19-emerging-techniques` | Emerging techniques — speculative decoding, knowledge distillation, model merging, MoE, long context. |
| `research-20-ml-paper-writing` | ML paper writing — structure, related work, ablation, academic conventions for arxiv/NeurIPS/ICML. |
| `research-21-extras` | Research workflow extras - autoresearch, idea generation, ML training recipes, paper writing and talks, … |
---

## Install into a project

```bash
curl -fsSL https://github.com/amutaal122/ai-engineer-master/raw/main/install.sh | bash
```
```powershell
irm https://github.com/amutaal122/ai-engineer-master/raw/main/install.ps1 | iex
```

Other tools: `--tool cursor | windsurf | copilot | cline | continue | zed | codex | all`. Verify with `bash .claude/doctor.sh`. See `easy-install` for selective install and troubleshooting.

---

## Caveats

- The `research-*` skills are routers: load the sub-skill for the topic, not just the router.
- `claude-api` is the largest skill and routes by language. It ships Python, TypeScript and cURL examples; other languages go through the live SDK sources it lists.
- This file is an index and rule set, not a concatenation of all 86 skills. Concatenating them would be about 2 MB and crowd out the task; load what the task needs.
