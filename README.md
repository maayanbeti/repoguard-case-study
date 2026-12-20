# RepoGuard: AI-assisted pull-request review across data repositories

**Maayan Batit** · Head of Data & AI, Beach Bum (a Voodoo mobile games studio) · 2026

This repository is a case study only: documentation and a diagram, with no company code, policies, URLs or data. All examples are synthetic.

- [Architecture and design reasoning](docs/architecture.md)
- [Synthetic worked example: one pull request, one verdict](docs/example.md)

![RepoGuard architecture](docs/architecture.svg)

**Status legend.** *In use* means running on real pull requests. *In development* means built or being validated but not enforcing anything. *Planned* means designed only.

## The problem

Analysts and AI coding assistants were producing data and dashboard pull requests faster than one person could review them. Reading the code was not enough:

- **Cost is invisible in a diff.** A dashboard can be correct, pass every style check and still be slow enough to fail in production.
- **Approvals can look stronger than they are.** An early incident showed that an approval rule built on a reviewer list could be defeated, so a change reached the main branch without the intended approval.
- **Different changes carry different risk.** A new chart and a change to a data pipeline should not go through the same gate.

## What RepoGuard is

RepoGuard is one AI-assisted reviewer that serves **six repositories** across the company's data and department teams, and the rules it applies are not the same in each. For each pull request it:

1. classifies the change by the paths it touches;
2. runs deterministic policy checks;
3. measures the SQL it contains on the warehouse;
4. runs an LLM review;
5. combines everything into one verdict, posts inline comments with evidence, and approves and merges with a service account only when every gate is clean.

It never approves or merges what only a person may decide.

## One reviewer, six repositories, different rules

RepoGuard is not tied to one codebase. Each repository is registered with its own target branch, its own rule set, its own chat channel and its own write switches (approve and merge), which are off by default and turned on per environment. What a pull request has to pass depends on where it is opened:

| Repository | What lives there | What RepoGuard checks |
|---|---|---|
| **Analytics monorepo** (the most rule-heavy) | Dashboards for the BI platform, the knowledge base, golden queries, data pipelines (dbt models and orchestration) | **Dashboard changes:** one dashboard per PR, package structure and platform registration, measured query performance and refresh cost, golden-query registry, table-usage rules. **dbt and pipeline changes:** static review, and never approved or merged by RepoGuard. A person decides. |
| **Four department repositories** (product, monetization and planning teams) | Commands, playbooks, department knowledge | Their own protected paths and rules. The dashboard and golden-query checks exist in the code but have nothing to match there. |
| **Business-AI repository** (support, economy and VIP teams) | Team workflows, knowledge, a support assistant | Its own list of protected paths, with no shared rule source. |

The difference matters most inside the analytics repository. A change to a **dashboard** that feeds the BI platform is measured on the warehouse and can be approved and merged automatically when every gate is clean. A change to a **dbt model or a pipeline** is never auto-approved, because a wrong change corrupts data that many teams read. The same agent, the same pull-request flow, two different gates, decided by the paths a change touches. Governance and access files are human-only in every repository.

Adding a repository is a registration, not new code: a branch, a rule source, protected paths, a channel and the write switches.

## What I owned

As Head of Data & AI I was the designer and decision-maker, and I built it by directing AI coding assistants, then reviewing, testing and releasing their work.

- **Designed:** the category model, which decisions require a human, the verdict rules, the review format, and the rollout and release approvals.
- **Built:** the review engine, the policy checks, the SQL measurement, the LLM review passes, the replay evaluation and the shadow gate.
- **Audited:** I wrote the post-mortems on its misses and used them to decide what to change.

## Main design decisions

1. **Policy lives outside the pull request.** Rules are read from the platform, never from the branch under review, and the pull request content is treated as untrusted input.
2. **Some changes always go to a person.** Pipeline code, governance files, golden-query SQL and mixed-scope changes are never approved by the agent.
3. **Measure what actually runs.** SQL is timed on the warehouse, not judged by reading it. See the story below.
4. **Fail closed.** If a check cannot run, the review says so and does not approve. A validator outage is never reported as a performance problem or as a pass.
5. **An AI finding cannot override a security rule.** The LLM can add findings, and it can challenge another AI finding, but it cannot dismiss a deterministic security hit.
6. **Evaluate before enforcing.** A stricter gate is first replayed against history and then run in shadow mode.

## The technical story: why one query's cost can hide a dashboard's cost

The first version timed each query and compared it with a threshold. That missed two things, and I found both in my own audit of changes that passed review and then failed in production:

- **The timing method understated the cost.** Timing a wrapped `COUNT(*)` of a query lets the warehouse skip sorting, window computation and result transfer. A query that returned millions of rows could be timed in a fraction of a second.
- **Fan-out is invisible to a per-query check.** A dashboard with many charts can run the same heavy query once per chart on every page load. Each query passes alone, while the page does the work many times over.

The response was a stricter gate that measures the whole dashboard. To avoid trusting it blindly, I evaluated it in two steps:

- **Historical replay.** Past pull requests were replayed through the deterministic layers under two versions of the rules. That showed which false positives the new rules fixed and which false negatives they still missed.
- **Shadow mode.** The stricter verdict is computed next to the real one on live pull requests. Tests prove that shadow mode changes no decision and writes nothing.

The result was useful and humbling: the stricter gate would have flagged most replayed pull requests, which is more than I can justify without checking each one against real outcomes. So its accuracy is treated as unvalidated, and enforcement stays off. Evidence, not enthusiasm, decides when it turns on.

## Outcome

- Eligible dashboard pull requests are reviewed within minutes and, when clean, merged without waiting for a person. Everything else is held with the reason stated.
- Review comments are written so the author's own AI assistant can act on them: exact location, evidence, a required fix and an acceptance check.
- The audits turned each miss into a specific change in the rules or in the evaluation.

## Current status

| Capability | Status |
|---|---|
| Classification, policy rules, human-only categories | In use |
| Measured SQL per query, LLM review with logic pass, one verdict, auto approve and merge for eligible changes | In use |
| Review runs inside the BI platform's API process | In use (a standalone service is planned) |
| Whole-dashboard cost gate | In development: shadow mode only, not enforcing |
| Historical replay evaluation | In use as an evaluation tool |
| Three-level actionable review format | In development |
| Per-finding overrides for approvers | Planned |
| Standalone service with shadow cutover | Planned |

## What I would change

I would measure whole-dashboard cost from the first version, and I would build the replay set before the first rule, not after the first miss.
