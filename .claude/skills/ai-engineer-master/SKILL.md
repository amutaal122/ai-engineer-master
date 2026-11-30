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

## Skill usage

For each skill: what it is, the phrases that should load it, and its hard rules. The full procedure is in the skill's own `SKILL.md`.

### LLM & AI

#### `ai-engineer`

You are an AI engineer specializing in production-grade LLM applications, generative AI systems, and intelligent agent architectures.

**Use when:** `ai engineer`, `production llm`, `rag application`, `llm product`, `llm ops`, `llm pipeline`, `ai product`, `language model app`

#### `claude-api`

This skill helps you build LLM-powered applications with Claude. Choose the right surface based on your needs, detect the project language, then read the relevant language-specific documentation.

**Use when:** `claude api`, `anthropic api`, `claude messages`, `claude sdk`, `claude client`, `anthropic client`, `claude model`, `claude prompt`

#### `freellmapi`

After install: open the dashboard → **Keys** page → add provider API keys (OpenAI, Anthropic, Google, Groq, etc.) → copy the unified `freellmapi-...` bearer token.

**Use when:** `freellmapi`, `free llm`, `free api`, `llm router`, `free models`, `openai compatible free`, `local llm router`, `llm proxy`

**Rules:**
- Always set `base_url` to your FreeLLMAPI instance; never hard-code a provider URL.
- Prefer `model="auto"` for general tasks; use `auto:fast` for latency-sensitive paths and `auto:smart` for quality-critical ones.
- Read `X-Routed-Via` headers in production to log which provider actually served each request.
- Run one instance per developer; treat the unified key like a secret — never commit it.

#### `gpt-oss`

Python 3.12 required. macOS: `xcode-select --install` first.

**Use when:** `gpt-oss`, `gpt-oss-120b`, `gpt-oss-20b`, `openai open model`, `open weight reasoning`, `openai open source`, `harmony format`, `gpt oss`

**Rules:**
- Always use the `openai-harmony` package to render prompts and parse responses — without it, model outputs will be malformed.
- Use `temperature=1.0, top_p=1.0` for sampling (model is trained for these values).
- Download weights with the Hugging Face CLI, not `git clone` (repo contains no weights).
- On Windows, use Ollama or LM Studio — the reference implementations require CUDA/Linux.

#### `huggingface`

model_id = "meta-llama/Llama-3.2-3B-Instruct" tokenizer = AutoTokenizer.from_pretrained(model_id) model = AutoModelForCausalLM.from_pretrained( model_id, torch_dtype=torch.bfloat16, device_map="auto", # auto GPU/CPU placement )

**Use when:** `huggingface`, `transformers`, `model hub`, `fine-tuning`, `peft`, `lora`, `datasets`, `pipeline`

**Rules:**
- Always set `device_map="auto"` for multi-GPU or large models
- Use `bfloat16` over `float16` (more stable training)
- LoRA: start with `r=8`, increase if underfitting
- Cache downloads: `HF_HOME=/data/hf_cache` env var

#### `langchain`

llm = ChatOpenAI(model="gpt-4o-mini") # or: llm = ChatAnthropic(model="claude-sonnet-4-5")

**Use when:** `langchain`, `langchain rag`, `langchain agent`, `langchain chain`, `langchain memory`, `langchain vectorstore`, `lcel`, `langsmith`

**Rules:**
- Use LCEL (`|` operator) not legacy `LLMChain` — composable, streamable, traceable
- `RecursiveCharacterTextSplitter` with `chunk_overlap=200` for most RAG use cases
- Always add LangSmith tracing in dev — invaluable for debugging retrieval
- Use `PydanticOutputParser` over JSON mode — catches malformed outputs at parse time

#### `llm-evaluation`

Master comprehensive evaluation strategies for LLM applications, from automated metrics to human evaluation and A/B testing.

**Use when:** `llm eval`, `model evaluation`, `golden set`, `eval metrics`, `llm benchmark`, `ragas`, `deepeval`, `judge model`

#### `openai-sdk`

response = await client.chat.completions.create( model="gpt-4o", messages=[ {"role": "system", "content": "You are a helpful AI engineer."}, {"role": "user", "content": "Explain RAG in 3 bullet points."}, ], max_tokens=512, temperature=0.7, ) print(response.ch

**Use when:** `openai`, `gpt`, `openai api`, `openai sdk`, `chatgpt api`, `gpt-4`, `gpt-4o`, `openai embeddings`

**Rules:**
- Use `gpt-4o-mini` as default — 10× cheaper than `gpt-4o`, near-same quality for most tasks
- Always set `max_tokens` to prevent runaway costs
- Use `response_format={"type": "json_object"}` only when you don't have Pydantic schema
- Prefer structured output (`beta.chat.completions.parse`) over JSON mode — no parsing errors

#### `prompt-engineering`

Advanced prompt engineering techniques to maximize LLM performance, reliability, and controllability.

**Use when:** `prompt engineering`, `system prompt`, `few-shot`, `chain of thought`, `prompt optimization`, `prompt design`, `instruction tuning`, `prompt template`

### Data & ML

#### `ab-testing`

Use to plan, design or implement a controlled experiment or experimentation program.

**Use when:** `ab testing`, `a/b test`, `experiment`, `statistical significance`, `hypothesis test`, `conversion rate`, `control group`, `treatment group`

#### `data-engineering`

Raw is your insurance. When a transform turns out to be wrong six months later, you reprocess from raw rather than re-extracting from a source that has since changed.

**Use when:** `data pipeline`, `etl`, `elt`, `airflow`, `dagster`, `dbt`, `data warehouse`, `backfill`

**Rules:**
- Every job must be idempotent. Re-running the same partition must produce the same result, not duplicates.
- Partition by the logical date the data belongs to, never by "now". Otherwise backfills are impossible.
- Test the data, not just the code. A green pipeline that loaded zero rows is a failure nobody noticed.
- Load raw first, transform second. Transforming on ingest means a bug in the transform loses the source data.

#### `mongodb`

Administer, optimize, and secure MongoDB NoSQL databases in development and production environments.

**Use when:** `mongodb`, `mongo`, `nosql`, `document store`, `bson`, `aggregation pipeline`, `mongodb atlas`, `pymongo`

#### `pandas`

pandas & polars — data loading, cleaning, transformation, aggregation, merging, time series, and production data pipelines for data science and ML.

**Use when:** `pandas`, `polars`, `dataframe`, `csv`, `data cleaning`, `data wrangling`, `groupby`, `merge`

**Rules:**
- Use `parquet` over CSV for ML pipelines (10x faster, typed)
- Avoid `iterrows()` — use vectorized ops or `.apply()` only as last resort
- `query()` is faster than boolean indexing for complex filters
- Always `reset_index()` after groupby to avoid index confusion

#### `postgres`

CREATE POLICY tenant_isolation ON orders USING (tenant_id = current_setting('app.tenant_id')::UUID);

**Use when:** `postgres`, `postgresql`, `psql`, `sql query`, `pg`, `explain analyze`, `cte`, `window function`

**Rules:**
- `EXPLAIN ANALYZE` before adding any index — measure first
- `CREATE INDEX CONCURRENTLY` in production — never without it
- `TIMESTAMPTZ` not `TIMESTAMP` — always store UTC
- `UUID` PKs for public-facing IDs

#### `scikit-learn`

numeric_features = ["age", "income", "score"] cat_features = ["category", "region"]

**Use when:** `scikit-learn`, `sklearn`, `machine learning`, `classifier`, `regressor`, `pipeline`, `cross_val`, `GridSearchCV`

**Rules:**
- Always use `Pipeline` — never fit preprocessor on full dataset (data leakage)
- Use `StratifiedKFold` for classification (preserves class balance)
- `RandomizedSearchCV` over `GridSearchCV` for >3 hyperparameters
- Save with `joblib` not `pickle` (handles numpy arrays better)

#### `scrapling`

Other extras:

**Use when:** `scrapling`, `web scraping`, `scrape a website`, `crawler`, `spider`, `beautifulsoup alternative`, `scrapy alternative`, `cloudflare bypass`

**Rules:**
- Respect `robots.txt` and the site's terms of service. The project itself states it is for educational and research purposes.
- Reach for `Fetcher` (plain HTTP) first. Only escalate to `StealthyFetcher` when the page needs JS rendering or is behind anti-bot — browsers are orders of magnitude slower.
- `pip install scrapling` gives you the parser only. Importing `scrapling.fetchers` or `scrapling.spiders` without the extra raises `ModuleNotFoundError`.
- Run `scrapling install` after installing the fetchers extra, or no browser is on disk.

### Agents

#### `ag-ui`

Agents stream tokens, call tools mid-response, update shared state, pause for a human, and spawn subagents. Every framework does this differently, so every frontend ends up with bespoke wiring per agent. AG-UI replaces that with one bi-directional event stream

**Use when:** `ag-ui`, `agui`, `agent user interaction protocol`, `agent ui protocol`, `streaming agent events`, `copilotkit`, `agent frontend`, `run agent input`

**Rules:**
- Only the run lifecycle events are required. Treat every other event family as optional and render defensively — an agent may never emit `REASONING_*` or `ACTIVITY_*`.
- Handle `TEXT_MESSAGE_CHUNK` and `TOOL_CALL_CHUNK` as well as the explicit start/content/end triples; agents choose which form to send.
- `STATE_DELTA` carries a JSON Patch, not a whole object. Apply it to the last `STATE_SNAPSHOT`, and re-sync from a snapshot if a patch fails to apply.
- Never assume event ordering across families beyond `RUN_STARTED` first and `RUN_FINISHED`/`RUN_ERROR` last.

#### `agent-browser`

Then register `agent-browser mcp` as a tool server in your agent's MCP config: ```json { "mcpServers": { "agent-browser": { "command": "agent-browser", "args": ["mcp"] } } } ```

**Use when:** `agent browser`, `agent-browser`, `vercel agent browser`, `browser automation cli`, `accessibility tree browser`, `browser agent cli`, `snapshot browser`, `@ref browser`

**Rules:**
- Always call `snapshot` before any interaction — refs change after navigation or DOM updates.
- Use `agent-browser mcp` mode when connecting to an MCP-compatible agent framework.
- Prefer `agent-browser skills get core` to load the official interaction skill set.
- Do not share a browser daemon between untrusted contexts.

#### `agent-desktop`

Screenshot-based computer use asks a model to find a button in an image. Agent Desktop reads the application's **accessibility tree** as JSON, where every actionable element already has a ref and a list of allowed actions. The agent acts on a ref, re-reads the

**Use when:** `agent-desktop`, `computer use`, `desktop automation`, `control desktop app`, `accessibility tree`, `ax api`, `ui automation`, `at-spi`

**Rules:**
- Refs belong to the snapshot that produced them. A bare `@e8` is rejected — always pass the full `@snapshot:element` form.
- On `STALE_REF` or `AMBIGUOUS_TARGET`, take a new snapshot. Never retry the old ref.
- Retry a failed command only when `error.disposition.retry` is `safe`. Anything else means re-observe first.
- Snapshots, screenshots, and clipboard reads can contain private desktop content — keep them out of logs, uploads, and transcripts.

#### `agent-memory-discipline`

Connecting a memory tool does not make an agent use it: tools register, the session runs, and nothing gets recalled or saved. This skill supplies the missing part, standing rules for when to read memory and when to write it.

**Use when:** `agent memory`, `long-term memory`, `recall`, `memory store`, `episodic memory`, `memory retrieval`, `vector memory`, `agent state`

#### `agent-qa-authoring`

Author Agent QA tests, suites, and hooks without inventing schema fields or identifiers. Prefer Agent QA's MCP tools, use the bundled contract reference for exact fields, and validate every definition before saving or running it.

**Use when:** `agent qa`, `agent testing`, `qa authoring`, `agent test suite`, `agent evaluation tests`, `qa hooks`

#### `ai-agent-evaluation-benchmarking`

**What it is:** Standardizes multi-metric capability benchmarking, token cost efficiency, and regression monitoring across autonomous coding agents.

**Use when:** `agent eval`, `agent benchmark`, `task completion rate`, `agent metrics`, `agent performance`, `eval harness agent`

#### `ai-agent-security`

Protect agentic AI systems from adversarial input, unsafe tool execution, data leakage, and privilege abuse with layered security controls.

**Use when:** `agent security`, `prompt injection`, `tool abuse`, `data exfiltration`, `jailbreak`, `agent guardrails`, `llm security`

#### `ai-agent-tool-routing`

This skill produces a register and a verification plan. A register does not implement a router or establish that a tool is safe. Read the actual server/tool schema and the application's identity and permission model. Record observed configuration separately fr

**Use when:** `tool routing`, `tool registry`, `mcp router`, `function calling`, `tool selection`, `agent tools`, `parameter schema`

#### `ai-agents-architect`

Modified in AAS on 2026-09-05: bounded actions, privacy and explicit permission checks.

**Use when:** `agent architecture`, `multi-agent design`, `agent planning`, `memory design`, `tool use patterns`, `agent system design`

#### `ai-coding-agent-guardrails`

Secure the use of AI coding agents across engineering teams. This skill covers permission boundaries, secret protection, sandbox isolation, code review gates, and audit trails for Claude Code, Cursor, Copilot, and Codex.

**Use when:** `claude code security`, `coding agent safety`, `copilot security`, `cursor security`, `ai coding guardrails`, `agent permissions`

#### `claude-code-templates`

This opens an interactive picker to browse and install any component type.

**Use when:** `claude code templates`, `claude-code-templates`, `cct`, `component registry`, `skill registry`, `agent registry`, `install skill`, `install agent`

**Rules:**
- Run the interactive picker (`npx claude-code-templates@latest`) to browse before installing blind.
- Always use `--yes` only after verifying the component in `--search` or the interactive picker.
- Prefer `--analytics` to check a component's adoption before adding it to production projects.
- All published components pass SkillSpector security scanning — but still review trigger words and permissions.

#### `mcp-builder`

Create MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. The quality of an MCP server is measured by how well it enables LLMs to accomplish real-world tasks.

**Use when:** `mcp server`, `mcp tool`, `model context protocol`, `mcp builder`, `mcp integration`, `mcp resource`, `build mcp`, `mcp transport`

#### `openbot`

bash scripts/start.sh # http://localhost:3010 bash scripts/stop.sh # shut down ```

**Use when:** `openbot`, `copilotkit openbot`, `ai coworker`, `ai workspace`, `ag-ui`, `browser automation agent`, `self-hosted ai agent`, `agentic workspace`

**Rules:**
- OpenBot is an application, not an npm library — clone and self-host it; nothing is imported.
- Always run inside WSL 2 on Windows (OpenBot's Chromium container layer requires Linux).
- Policy rules (CEL) default to deny-before-allow and fail closed — write allow rules explicitly.
- Never commit `KEY_ENCRYPTION_KEY`, model keys, or `BETTER_AUTH_SECRET` to the repo.

#### `ruflo`

Global:

**Use when:** `ruflo`, `claude-flow`, `agent swarm`, `multi agent orchestration`, `agent harness`, `agent federation`, `swarm coordination`, `agent memory`

**Rules:**
- Review mods before installing. They run with your account's permissions — a mod is code, not config.
- Network, spending, and destructive actions require confirmation even under `auto` approval. Do not configure that away.
- Start at the lowest console permission that works: `read` → `write` → `manage` → `full`.
- Federation opens a machine to remote coordination. Only join endpoints you control or trust.

#### `skillspector`

Requires Python 3.12 or 3.13. Python 3.14+ may need YARA built from source.

**Use when:** `skillspector`, `skill security`, `agent skill scanner`, `skill audit`, `mcp security scanner`, `prompt injection scan`, `skill inspector`, `agent security audit`

**Rules:**
- Always run `skillspector scan` before installing any third-party skill or MCP server.
- Use `--no-llm` in CI — it's faster and deterministic.
- Use `--format sarif` to integrate scan results with GitHub Code Scanning.
- Review baseline files regularly; a stale baseline masks new risks.

### Backend

#### `api-design`

For genuine verbs that do not map to CRUD, a sub-resource is clearer than contorting the model:

**Use when:** `api design`, `rest api`, `endpoint design`, `http status code`, `api versioning`, `breaking change`, `pagination`, `idempotency`

**Rules:**
- Design the error responses with the same care as the success ones. Consumers spend most of their debugging there.
- Every mutating endpoint that a client might retry needs an idempotency story.
- Adding a required request field or removing any response field is breaking. Version it or don't do it.
- Paginate every list endpoint from day one. Retrofitting pagination is a breaking change.

#### `celery`

celery = Celery( "myapp", broker="redis://localhost:6379/0", backend="redis://localhost:6379/1", include=["tasks.ai_tasks", "tasks.email_tasks"], )

**Use when:** `celery`, `celery task`, `celery beat`, `celery worker`, `task queue`, `background task python`, `celery redis`, `celery flower`

**Rules:**
- `task_acks_late=True` — prevents task loss if worker crashes mid-task
- `worker_prefetch_multiplier=1` for long tasks — prevents worker holding tasks it can't finish
- Use queues to separate fast/slow tasks — don't let LLM jobs block email sends
- Always set `time_limit` on long-running tasks — prevents zombie workers

#### `fastapi`

@asynccontextmanager async def lifespan(app: FastAPI): # startup await db.connect() yield # shutdown await db.disconnect()

**Use when:** `fastapi`, `fast api`, `rest api`, `api endpoint`, `pydantic`, `uvicorn`, `starlette`, `async api`

**Rules:**
- All endpoints async — never use sync blocking I/O in async routes
- Validate at API boundary with Pydantic — never trust raw input
- Use `Depends()` for all shared resources (db, auth, settings)
- Never return internal errors to clients — log them, return generic message

#### `graphql`

GraphQL gives clients exactly the data they need - no more, no less. One endpoint, typed schema, introspection. But the flexibility that makes it powerful also makes it dangerous. Without proper controls, clients can craft queries that bring down your server.

**Use when:** `graphql`, `gql`, `schema definition`, `resolver`, `subscription`, `graphql query`, `apollo`, `strawberry graphql`

#### `nextjs`

export default async function Page() { const data = await db.query('SELECT ...'); // direct DB, no fetch needed return <div>{data.map(...)}</div>; }

**Use when:** `nextjs`, `next.js`, `app router`, `server component`, `client component`, `server action`, `use client`, `use server`

**Rules:**
- Default to Server Components — only add `'use client'` when you need interactivity
- Colocate data fetching with the component that needs it (no prop drilling)
- Use `loading.tsx` + `Suspense` for streaming — avoids blocking entire page
- Server Actions over API routes for mutations from forms

#### `redis`

pool = redis.ConnectionPool.from_url( "redis://localhost:6379", max_connections=20, decode_responses=True, ) r = redis.Redis(connection_pool=pool)

**Use when:** `redis`, `redis cache`, `redis stream`, `pub sub redis`, `redis rate limit`, `redis lock`, `redis session`, `cache layer`

**Rules:**
- Always set TTL — unbounded keys = memory leak
- Use pipelining for multiple operations in one round trip
- Use Lua scripts for atomic read-modify-write (avoid WATCH/MULTI race)
- Connection pool — never create a new connection per request

#### `sqlalchemy`

DATABASE_URL = "postgresql+asyncpg://user:pass@localhost/db"

**Use when:** `sqlalchemy`, `sqlalchemy orm`, `alembic`, `async sqlalchemy`, `sqlalchemy model`, `sqlalchemy query`, `sqlalchemy session`, `sqlalchemy relationship`

**Rules:**
- `expire_on_commit=False` — required for async sessions (avoids greenlet errors)
- `pool_pre_ping=True` — reconnects after DB restart without errors
- `lazy="selectin"` for async relationships — `lazy="subquery"` causes errors in async
- Always use `select()` not `session.query()` — 2.x style only

#### `system-design`

Before any diagram:

**Use when:** `system design`, `architecture`, `adr`, `architecture decision record`, `scalability`, `how should i structure`, `design review`, `capacity planning`

**Rules:**
- Do the capacity arithmetic before choosing components. Most systems are far smaller than their design assumes.
- Every significant decision gets an ADR, and the ADR records the rejected options with reasons.
- Start with a monolith unless you can name the specific scaling or team boundary that forces a split.
- Name the failure mode of every network call before writing it.

#### `typescript`

// Generic with default type ApiResponse<T = unknown> = { data: T; status: number; };

**Use when:** `typescript`, `ts`, `generic type`, `utility type`, `discriminated union`, `type guard`, `satisfies`, `keyof`

### Infra & DevOps

#### `docker`

FROM python:3.12-slim WORKDIR /app COPY --from=builder /install /usr/local COPY . . RUN useradd -m app && chown -R app /app USER app EXPOSE 8000 CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"] ```

**Use when:** `docker`, `dockerfile`, `docker compose`, `docker build`, `docker run`, `container`, `multi-stage`, `docker image`

**Rules:**
- Never `COPY . .` before installing deps — kills cache
- Non-root user always: `useradd` + `USER app`
- Use `slim` or `alpine` base images; never `latest` tag in prod
- One process per container; use compose for multi-service

#### `git-workflow`

Implement effective branching strategies and pull request workflows for team collaboration.

**Use when:** `git workflow`, `branching strategy`, `git flow`, `feature branch`, `pull request workflow`, `release branch`, `git strategy`

#### `github-actions`

jobs: test: runs-on: ubuntu-latest strategy: matrix: python-version: ["3.11", "3.12"] steps: - uses: actions/checkout@v4

**Use when:** `github actions`, `gh actions`, `ci cd`, `github workflow`, `yml workflow`, `github pipeline`, `actions cache`, `docker push github`

**Rules:**
- Pin action versions to SHA for security: `actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683`
- Use `GITHUB_TOKEN` for ghcr.io — no separate secret needed
- Set `cancel-in-progress: true` — saves CI minutes on fast pushes
- Never put secrets in `run:` steps — use `env:` instead

#### `incident-response`

Set it on **impact**, not on how interesting the bug is. Re-evaluate as you learn — upgrading late is the common failure.

**Use when:** `incident`, `outage`, `production down`, `sev1`, `postmortem`, `on-call`, `oncall`, `pager`

**Rules:**
- Mitigate before you diagnose. Understanding can wait; users cannot.
- One change at a time, announced before it happens, with its effect observed before the next.
- Preserve evidence before restarting anything — a restart that fixes it also destroys the reason.
- Declare early. Standing down after ten minutes costs nothing; declaring late costs the response.

#### `kubernetes`

Kubernetes — deployments, services, ingress, ConfigMaps, secrets, HPA, resource limits, health checks, namespaces, and production patterns for deploying AI/ML services.

**Use when:** `kubernetes`, `k8s`, `kubectl`, `deployment yaml`, `kubernetes pod`, `k8s ingress`, `hpa autoscaling`, `kubernetes secret`

**Rules:**
- Never use `latest` tag — pin to exact image digest or semver
- Always set resource `requests` AND `limits` — prevents noisy neighbor
- `maxUnavailable: 0` for zero-downtime rolling deploys
- Liveness ≠ Readiness: liveness restarts the pod; readiness removes it from load balancer

#### `observability`

Start from a metric, narrow with a trace, confirm with a log. If you cannot follow that path, the instrumentation is incomplete.

**Use when:** `observability`, `opentelemetry`, `otel`, `tracing`, `distributed tracing`, `structured logging`, `metrics`, `prometheus`

**Rules:**
- Logs are structured JSON with a trace ID on every line. Unstructured logs are not searchable at the moment you need them.
- Alert on user-visible symptoms; put causes on dashboards. An alert nobody can act on trains people to ignore alerts.
- Never log secrets, tokens, full request bodies, or PII. Redact at the logger, not at the reviewer.
- Instrument the boundaries first — inbound requests, outbound calls, queue operations, DB queries. Internals later.

#### `terraform`

Environments are separate state files, not workspaces, once they differ meaningfully. Workspaces share a configuration — good for identical copies, bad once prod needs something dev does not.

**Use when:** `terraform`, `opentofu`, `infrastructure as code`, `iac`, `terraform state`, `terraform plan`, `terraform module`, `provision infrastructure`

**Rules:**
- Remote state with locking, always. Local state means two engineers can corrupt infrastructure simultaneously.
- Read the whole plan before applying. `terraform apply -auto-approve` outside CI is how production gets deleted.
- Pin provider and module versions. An unpinned provider changes your infrastructure on someone else's release schedule.
- Never put secrets in `.tf` files or variables with defaults — state stores them in plaintext.

### Quality & Security

#### `cloudflare-security-audit`

Add `--global` for a user-level install. Requires Node.js.

**Use when:** `cloudflare security audit`, `security audit this codebase`, `find security vulnerabilities`, `pen test`, `penetration test`, `vulnerability hunting`, `security review`, `findings.json`

**Rules:**
- Only confirm established boundary failures. A lead that cannot be proven across a trust boundary stays `needs_validation` — never promote it to confirmed to make the report look better.
- Without an OS-enforced sandbox, target code is not executed and leads stay `needs_validation`. Do not fake the validation phase.
- Default output goes to `~/security-audit-skill/<repo-name>/run-<N>` — outside the repo. Only write inside the target repo if the user picks a directory version control ignores.
- Audit only what you are authorized to audit.

#### `codex-security`

Requirements: Node.js 22.13.0+ within 22.x, or 24.x or 26.x, plus Python 3.10+. Python 3.10 also needs `tomli`.

**Use when:** `codex security`, `codex-security`, `cs scan`, `security scan`, `vulnerability scan`, `find vulnerabilities`, `sast`, `threat model`

**Rules:**
- Scan the diff on pull requests (`--diff origin/main`) and the full repo on a schedule. Full scans on every PR waste money and bury signal.
- Findings are candidates until validated. Triage before filing — a raw scan is not a vulnerability report.
- Never commit an API key. In CI use the `CODEX_SECURITY_API_KEY` secret; locally use `cs login`.
- Cost is real and the cap is advisory: the sample Action estimates $5 per scan and the README warns requests already in flight can exceed the limit. Set `--max-time` and scope with `--path`.

#### `debugging`

Most lost time comes from skipping step 1 or guessing at step 3.

**Use when:** `debug`, `debugging`, `not working`, `why is this failing`, `cannot reproduce`, `intermittent bug`, `heisenbug`, `works locally`

**Rules:**
- Reproduce it reliably before changing anything. A fix for a bug you cannot reproduce is a guess you cannot verify.
- Read the entire error — the message, the stack, the cause chain, and the first failure, not the last.
- One change at a time. Two simultaneous changes and you learn nothing from the result.
- Write the failing test before the fix. It proves the diagnosis and prevents the regression.

#### `pyrit`

Python 3.11, 3.12, 3.13, or 3.14. The docs recommend 3.13 for local installs.

**Use when:** `pyrit`, `ai red teaming`, `red team llm`, `jailbreak testing`, `prompt injection testing`, `adversarial testing`, `genai security`, `llm safety testing`

**Rules:**
- Red team only systems you are authorized to test. PyRIT generates real attack traffic against real endpoints.
- Use `microsoft/PyRIT`. The old `Azure/PyRIT` repo is archived and read-only since March 2026.
- Keep attack results in memory you control — transcripts contain the harmful outputs you just elicited.
- Scan results are evidence, not a verdict. A clean automated scan does not mean the system is safe; pair it with human-led testing.

#### `pytest`

@pytest.fixture def user(): return User(id=1, name="Alice", email="alice@example.com")

**Use when:** `pytest`, `fixture`, `parametrize`, `conftest`, `monkeypatch`, `pytest mark`, `pytest async`, `test coverage`

**Rules:**
- Real DB in integration tests — mocked DB tests miss migration bugs
- `scope="session"` for DB setup; `autouse` fixture for cleanup between tests
- Use `tmp_path` for all file I/O in tests — never hardcode paths
- `monkeypatch` over `unittest.mock.patch` — auto-reverts, no context manager needed

#### `security-audit`

> **⚠️ AUTHORIZED USE ONLY** > This skill is for educational purposes or authorized security assessments only. > You must have explicit, written permission from the system owner before using this tool. > Misuse of this tool is illegal and strictly prohibited.

**Use when:** `security audit`, `penetration testing`, `vulnerability`, `owasp`, `xss`, `sql injection`, `csrf`, `auth bypass`

#### `webapp-testing`

To test local web applications, write native Python Playwright scripts.

**Use when:** `webapp testing`, `e2e testing`, `browser automation`, `playwright`, `selenium`, `cypress`, `end to end`, `integration test`

### UI & Apps

#### `gpt-chat-ui`

class ChatRequest(BaseModel): conversation_id: str | None = None messages: list[Message] model: str = "gpt-4o-mini" temperature: float = Field(0.7, ge=0, le=2) ```

**Use when:** `gpt`, `chatgpt`, `chat ui`, `chat interface`, `chatbot`, `chat app`, `gpt clone`, `streaming chat`

**Rules:**
- API key server-side only; validate every request with Pydantic.
- Sanitize rendered markdown; treat model output as untrusted.
- Every thread has stop, retry and error states.
- Stream by default; never block the UI on a full response.

#### `magic-mcp`

`@21st-dev/magic` is now a **stdio compatibility proxy** (since v0.2.0) that forwards to the 21st MCP server. It exists to keep old configs working. New setups should point at the HTTP endpoint directly.

**Use when:** `magic mcp`, `21st dev`, `21st mcp`, `generate ui component`, `react tailwind components`, `component search`, `logo search`, `v0 alternative`

**Rules:**
- `generate` and `iterate_generation` only appear when AI access is enabled. Check `get_usage.aiGenerationEnabled` before calling them.
- On `ai_subscription_required`, stop — do not retry until AI access is actually enabled. Retrying burns calls and never succeeds.
- With AI off, the workflow is `search` → `get_component` → adapt the code yourself. That path always works.
- Old Magic API keys were reset. A pre-v0.2.0 key will fail; issue a new one.

#### `ui-design`

Two families max. Scale: 12, 14, 16, 20, 24, 32, 48.

**Use when:** `ui design`, `ux design`, `design system`, `frontend design`, `dashboard design`, `landing page`, `tailwind`, `css`

**Rules:**
- Respect an existing design system first; this skill only fills gaps.
- Hierarchy through size, weight and space before color.
- Remove an element before adding a decoration.

#### `ui-skills`

No install step — everything runs through `npx`:

**Use when:** `ui-skills`, `design engineer`, `baseline ui`, `motion skill`, `ui playbook`, `ui craft`, `design engineering`, `npx ui-skills`

**Rules:**
- Browse before you fetch — `categories` then `list` costs nothing and avoids pulling the wrong skill.
- Fetch one skill at a time. The point of this registry is a small focused drop-in, not a bulk install.
- The registry is remote and changes; re-run `list` rather than trusting a cached skill name.
- Read a skill before applying it. These are opinions about craft, not neutral config.

#### `ui-ux-pro-max`

Alternatives:

**Use when:** `ui ux pro max`, `uipro`, `design system`, `color palette`, `font pairing`, `ui style`, `design intelligence`, `what colors should i use`

**Rules:**
- No emojis as icons. Use a real icon set — Heroicons, Lucide.
- `cursor-pointer` on every clickable element.
- Light-mode text contrast ≥ 4.5:1.
- Visible focus states for keyboard navigation.

### Tools & Infra

#### `chrome-devtools-mcp`

When the MCP server is running, the agent calls tools like: ``` navigate_page(tabId=1, url="https://github.com/trending") take_screenshot(tabId=1, filePath="./gh-trending.png") get_console(tabId=1) evaluate(tabId=1, expression="window.location.href") ```

**Use when:** `chrome devtools mcp`, `chrome mcp`, `browser devtools`, `puppeteer mcp`, `chrome automation`, `devtools mcp`, `browser inspector agent`, `chrome control agent`

**Rules:**
- Always use `--isolated` in CI or automated runs to avoid cross-tab interference.
- Prefer `--slim` when you only need snapshot/screenshot — omits the full DevTools panel and uses less memory.
- Read `X-Routed-Via` headers when combining with a proxy like freellmapi.
- Never commit Chrome profile data or trace files to the repo.

### Meta

#### `agent-skills`

> Skills are folders of instructions, scripts, and resources that Claude loads dynamically to improve performance on specialized tasks.

**Use when:** `agent skills`, `write a skill`, `author a skill`, `skill.md`, `anthropic skills`, `skill frontmatter`, `skill format`, `create custom skill`

**Rules:**
- A skill is a folder, not a file: `SKILL.md` plus whatever scripts and resources it needs beside it.
- Frontmatter needs exactly two fields — `name` and `description`. Everything else is your own convention, so do not assume a tool reads it.
- Write `description` for the *router*, not the reader: it is what decides whether the skill gets loaded at all, so it must say what the skill does and when to use it.
- Keep the body instructional. A skill that just links out teaches the model nothing once loaded.

#### `ai-engineer-master`

One entry point for the whole pack. Read this file first, pick the workflow that fits the change, then load only the skills it names.

**Use when:** `ai engineer`, `ml engineer`, `data scientist`, `llm product`, `ai project`, `machine learning project`, `ai system`, `full stack ai`

#### `easy-install`

Both drop a `.claude/` folder into the current directory and print what landed.

**Use when:** `install skills`, `easy install`, `how do i install`, `setup skills`, `add skills to cursor`, `add skills to windsurf`, `add skills to copilot`, `install ai engineer master`

**Rules:**
- Install into the project root, not the home directory — skills are per-project so each repo gets only what it needs.
- Prefer `--only` for a focused install; a 70-skill pack in a small repo is noise for the model.
- After installing for a non-Claude tool, you must wire a rules file (`--tool <name>` does this) or the tool will never read the skills.
- Run `doctor` after any install or update before assuming skills are live.

#### `karpathy-guidelines`

**Plugin (recommended):**

**Use when:** `karpathy`, `karpathy guidelines`, `claude.md rules`, `agent over-engineering`, `llm coding pitfalls`, `simplicity first`, `surgical changes`, `stop over engineering`

**Rules:**
- State assumptions out loud before writing code. If genuinely confused, ask rather than guess.
- Write the minimum code that solves the stated problem. Nothing speculative, no "we might need this later".
- Touch only what the task requires. Mention unrelated dead code; do not delete it as a bonus.
- Define success criteria first, write the test, then loop until it actually passes.

#### `technical-writing`

A tutorial that stops to explain architecture loses the beginner. A reference with narrative asides is unskimmable. Pick one per page.

**Use when:** `documentation`, `write docs`, `readme`, `runbook`, `migration guide`, `changelog`, `adr`, `release notes`

**Rules:**
- Decide which of the four document types you are writing before the first line. Most bad docs are two types fighting.
- Lead with what the reader came for. Background goes below the install command, not above it.
- Every example must be complete and runnable. Test them — docs rot faster than code because nothing fails when they break.
- Never write "simply", "just", or "obviously". If it were obvious they would not be reading.

### Research

#### `research-01-model-architecture`

Sub-skills: litgpt, mamba, nanogpt, rwkv, torchtitan

**Use when:** `model architecture`, `transformer architecture`, `attention mechanism`, `llm internals`, `neural network architecture`, `litgpt`, `nanogpt`, `mamba`

#### `research-02-tokenization`

Sub-skills: huggingface-tokenizers, sentencepiece

**Use when:** `tokenization`, `bpe`, `byte pair encoding`, `tokenizer`, `sentencepiece`, `wordpiece`, `vocabulary`, `subword`

#### `research-03-fine-tuning`

Sub-skills: axolotl, llama-factory, peft, unsloth

**Use when:** `fine-tuning`, `sft`, `supervised fine-tuning`, `lora fine-tune`, `peft training`, `axolotl`, `llama-factory`, `unsloth`

#### `research-04-mechanistic-interpretability`

Sub-skills: nnsight, pyvene, saelens, transformer-lens

**Use when:** `mechanistic interpretability`, `circuits`, `sae`, `sparse autoencoder`, `activation patching`, `probing`, `feature visualization`, `nnsight`

#### `research-05-data-processing`

Sub-skills: nemo-curator, ray-data

**Use when:** `data processing`, `data curation`, `data pipeline`, `nemo curator`, `ray data`, `dataset cleaning`, `training data`, `data quality`

#### `research-06-post-training`

Sub-skills: grpo-rl-training, miles, openrlhf, simpo, slime, torchforge, trl-fine-tuning, verl

**Use when:** `post training`, `rlhf`, `dpo`, `reward model`, `grpo`, `ppo`, `reinforcement learning llm`, `openrlhf`

#### `research-07-safety-alignment`

Sub-skills: constitutional-ai, llamaguard, nemo-guardrails, prompt-guard

**Use when:** `safety alignment`, `constitutional ai`, `guardrails`, `llamaguard`, `red teaming`, `harmlessness`, `ai safety`, `prompt guard`

#### `research-08-distributed-training`

Sub-skills: accelerate, deepspeed, megatron-core, pytorch-fsdp2, pytorch-lightning, ray-train

**Use when:** `distributed training`, `fsdp`, `deepspeed`, `megatron`, `pytorch lightning`, `multi-gpu`, `model parallelism`, `data parallelism`

#### `research-09-infrastructure`

Sub-skills: lambda-labs, modal, skypilot

**Use when:** `gpu cluster`, `cloud gpu`, `lambda labs`, `modal`, `skypilot`, `training infrastructure`, `gpu rental`, `multi-cloud training`

#### `research-10-optimization`

Sub-skills: awq, bitsandbytes, flash-attention, gguf, gptq, hqq

**Use when:** `quantization`, `model compression`, `awq`, `bitsandbytes`, `gguf`, `gptq`, `hqq`, `int4`

#### `research-11-evaluation`

Sub-skills: bigcode-evaluation-harness, lm-evaluation-harness, nemo-evaluator

**Use when:** `llm evaluation`, `eval harness`, `benchmark`, `lm-eval`, `bigcode eval`, `nemo evaluator`, `model assessment`, `evals`

#### `research-12-inference-serving`

Sub-skills: llama-cpp, sglang, tensorrt-llm, vllm

**Use when:** `inference serving`, `vllm`, `sglang`, `tensorrt-llm`, `llama.cpp`, `model serving`, `llm deployment`, `inference optimization`

#### `research-13-mlops`

Sub-skills: mlflow, tensorboard, weights-and-biases

**Use when:** `mlops`, `experiment tracking`, `mlflow`, `tensorboard`, `weights and biases`, `wandb`, `model registry`, `ml pipeline`

#### `research-14-agents`

Sub-skills: autogpt, crewai, langchain, llamaindex

**Use when:** `agent frameworks`, `crewai`, `langchain`, `llamaindex`, `autogpt`, `agentic workflows`, `multi-agent framework`

#### `research-15-rag`

Sub-skills: chroma, faiss, pinecone, qdrant, sentence-transformers

**Use when:** `rag`, `retrieval augmented generation`, `vector database`, `chroma`, `faiss`, `pinecone`, `qdrant`, `sentence transformers`

#### `research-16-prompt-engineering`

Sub-skills: dspy, guidance, instructor, outlines

**Use when:** `advanced prompting`, `dspy`, `guidance`, `instructor`, `outlines`, `structured output`, `prompt optimization`, `prompt programming`

#### `research-17-observability`

Sub-skills: langsmith, phoenix

**Use when:** `llm observability`, `langsmith`, `phoenix`, `tracing llm`, `llm monitoring`, `prompt tracing`, `llm metrics`

#### `research-18-multimodal`

Sub-skills: audiocraft, blip-2, clip, llava, segment-anything, stable-diffusion, whisper

**Use when:** `multimodal`, `vision language`, `audiocraft`, `blip2`, `clip`, `llava`, `segment anything`, `stable diffusion`

#### `research-19-emerging-techniques`

Sub-skills: knowledge-distillation, long-context, model-merging, model-pruning, moe-training, speculative-decoding

**Use when:** `speculative decoding`, `knowledge distillation`, `model merging`, `pruning`, `moe`, `mixture of experts`, `long context`, `emerging techniques`

#### `research-20-ml-paper-writing`

Sub-skills: references, templates

**Use when:** `ml paper`, `research paper`, `paper writing`, `arxiv`, `paper structure`, `related work`, `ablation study`, `academic writing`

#### `research-21-extras`

Sub-skills: 0-autoresearch-skill, a-evolve, academic-plotting, agent-framework-azure-ai-py, brainstorming-research-ideas, cosmos-policy, creative-thinking-for-research, find-skills, ml-paper-writing, ml-training-recipes, openpi, openvla-oft, presenting-confere

**Use when:** `autoresearch`, `research ideas`, `brainstorming research`, `training recipes`, `paper writing`, `conference talk`, `academic plotting`, `experiment tracking`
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
