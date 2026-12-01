---
name: ai-engineer-master
description: "Complete AI/ML/Data Science engineering system — 86 skills, 26 agents, 11 commands, 5 workflows. Routes any engineering task from ticket to production and back: research, design, build, verify, review, ship, operate, learn. Use as the entry point for any non-trivial engineering work."
triggers: [ai engineer, ml engineer, data scientist, llm product, ai project, machine learning project, ai system, full stack ai, production ai, ai pipeline, master pipeline, developer workflow, ship a feature, complete workflow, which skill, what should i use]
version: "3.3"
source: personal
---

# AI Engineer Master

The whole pack in one file. Pick the workflow that fits the change, then jump to only the sections it names.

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

Full gates and constraints are under `developer-complete` in Full workflows.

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

Grouped by lifecycle stage. Invoke by name; each full procedure is under Full agents.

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

