# RepoGuard architecture

![RepoGuard architecture](architecture.svg)

Status as of December 2026. Names are generalized, and thresholds shown in examples are illustrative, not production values.

## 1. One reviewer, six repositories

Each repository is registered with its own target branch, rule source, protected paths, chat channel and write switches. Both write switches (approve and merge) are off by default and turned on per environment. The review engine is shared. The rules are not.

| Repository | Rule source | Notes |
|---|---|---|
| Analytics monorepo | The global rule categories | The only repository with dashboard standards, a golden-query registry and data pipelines, so the dashboard, performance and pipeline checks fire here |
| Four department repositories | Custom rules per repository | The dashboard and golden-query code paths exist but find nothing to match |
| Business-AI repository | Its own protected paths, no shared source | Separate branch conventions |

**Inside the analytics repository, the path decides the gate:**

- *Dashboard package:* full check (structure, registration, measured SQL, golden registry), eligible for automatic approval and merge when clean.
- *dbt models and pipeline code:* a static review that comments but never approves or merges. A person decides.
- *Governance and access files:* a person always decides, in every repository.

Adding a repository means registering it with those five settings.

## 2. End-to-end flow

1. **A pull request is opened** against a configured data or department repository, by an analyst or by an AI coding assistant on their behalf. Draft pull requests are ignored.
2. **Classify.** The changed paths decide the category:
   - *Dashboards:* eligible for automatic approval.
   - *Knowledge and semantic layer:* eligible, except golden-query SQL files, which need a person.
   - *Commands, skills and agents:* reviewed, with their own rules.
   - *Pipelines and data-model code:* never approved or merged by the agent.
   - *Sensitive paths:* governance files, pipeline configuration, access settings, secrets. A person always decides.
3. **Evidence lane 1, policy rules (deterministic).** Scope (one dashboard per pull request, correct target branch), package structure and registration, protected paths, golden-query rules, table-usage rules. The policy comes from the platform, not from the branch under review.
4. **Evidence lane 2, measured SQL workload.** For each query: the query plan and a timed run on a read-only warehouse identity, plus rows returned. Refresh time is estimated from the measured queries and compared with the declared schedule.
5. **Evidence lane 3, LLM review.** A general review of the diff, then a SQL logic pass that compares the new query with sibling reference queries in the same repository, which is how double counts are caught. A final pass looks for contradictions between AI findings.
6. **Verdict.** One verdict from all three lanes (see section 3).
7. **Output.** Inline comments at the exact file and line, one consolidated report, and a chat thread per pull request. When the verdict is clean and every gate passes, the service account approves and merges.

## 3. How the verdict is composed

| Evidence | Can it block? | Can it approve alone? |
|---|---|---|
| Policy rule violation | Yes | No |
| Measured SQL over a threshold | Yes, by tier | No |
| LLM finding | Raises findings; a finding that conflicts with a rule never softens the rule | No |
| Human-only category | Forces "human required" | Never |
| A check that could not run | Forces "human required" with the reason | Never |

The verdict takes the strictest of all inputs. A clean verdict needs every lane clean, a recorded green build, no required human approvals outstanding, the reviewed commit equal to the head commit, and no self-approval.

Measured queries use tiers. In the illustration used in this repository, a query under the first limit may auto-approve, between the first and second needs a person, between the second and third gets changes requested, and above the third is blocked. Refresh duration has its own, longer tiers.

## 4. Which decisions require a human, and why

- **Pipeline and data-model code.** A wrong change corrupts data that many teams read, and it can be hard to undo. The agent reviews and comments, but a person decides.
- **Governance and access files.** Changing the rules is not something the rule-enforcer may approve for itself. This also applies to RepoGuard's own policy.
- **Golden-query SQL.** These queries become reference answers for people and agents, so a person validates them.
- **Mixed-scope pull requests.** A change that touches more than one dashboard or mixes dashboards with governance cannot be reviewed against one set of rules.
- **Any time evidence is missing.** If a validator is unavailable or a measurement fails, the answer is "a person must look", with the reason.

## 5. Why measuring one query can miss the cost of a dashboard

Two separate effects, both found in post-mortems:

- **Measurement method.** A wrapped `COUNT(*)` lets the warehouse drop sorts, windows and transfer. The plan cost of the wrapped query can be orders of magnitude lower than the query as written. The fix is to measure what the platform will actually run, and to record the plan cost next to the timing.
- **Fan-out.** The platform may run the same heavy query for many charts on each page load. A single-query check sees one execution. A dashboard-level check counts how many charts read the same base query and multiplies.

Dashboard-level measurement therefore needs the page structure (which charts use which query), not just the SQL files.

## 6. Evaluating a stricter gate: replay, then shadow

**Replay.** A fixed set of historical pull requests, with known outcomes, is run through the deterministic layers under two rule versions. The report shows, per pull request, how the verdict changed. It answers two questions: which false positives did the new rules remove, and which known failures are still missed.

**Shadow.** On live pull requests the stricter verdict is computed and stored beside the real one. Three properties are tested:

- the real decision is identical with shadow on or off;
- shadow writes nothing to the repository or the chat;
- shadow output cannot be used as an approval.

**Decision rule.** Enforcement is switched on only when the shadow verdicts agree with outcomes well enough to justify blocking people, and with the owner's approval. Two independent switches (a policy flag and an environment flag) must both be on, and both are off today.

## 7. Reasoning behind the main choices

- **Why deterministic checks first?** They are explainable and testable. The LLM adds coverage where rules cannot reach, such as business logic, but it never replaces a rule.
- **Why a service account?** The agent's approvals must be distinguishable from a person's, and its permissions limited to what it needs, with no administrator bypass.
- **Why read policy from the platform?** A pull request that can edit the rules reviewing it can approve itself.
- **Why not use a reviewer list for approval rules?** A reviewer list can be empty or edited. The approval history is the evidence, so the check reads that.
- **Why replay and shadow before enforcing?** Wrongly blocking people costs trust. Wrongly approving costs production. Both need numbers before a gate is turned on.

## 8. Deployment

RepoGuard runs inside the BI platform's API process, with a polling loop and a webhook endpoint, and stores its state in the platform's metadata database. Splitting it into a standalone service, with a shadow cutover plan, is designed but not built.
