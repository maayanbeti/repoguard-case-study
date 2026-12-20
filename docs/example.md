# Synthetic example: reviewing one pull request

Everything below is invented: the repository, the dashboard, the queries and the numbers. Thresholds are illustrative.

## The pull request

**Title:** Add "Weekly Retention" dashboard
**Repository:** `analytics-dashboards`
**Author:** an analyst, working with an AI coding assistant
**Changed files:**

```
dashboards/game_a_weekly_retention/manifest.json
dashboards/game_a_weekly_retention/spec.json
dashboards/game_a_weekly_retention/README.md
dashboards/game_a_weekly_retention/sql/q_cohort_base.sql
dashboards/game_a_weekly_retention/sql/q_retention_curve.sql
dashboards/game_a_weekly_retention/sql/q_revenue_by_cohort.sql
```

## Step 1: classification

All paths are inside one dashboard folder, so the category is *dashboard* and the pull request is eligible for automatic approval if every gate is clean. No pipeline, governance or golden-query file is touched.

## Step 2: policy rules

| Check | Result |
|---|---|
| One dashboard per pull request, correct target branch | Pass |
| Package structure, manifest valid, charts reference existing queries | Pass |
| Table-usage rules (current install table, not the retired one) | Pass |
| Queries are read-only single statements | Pass |

## Step 3: measured SQL workload

Each query was planned and timed once on a read-only warehouse identity.

| Query | Time | Rows returned | Data scanned | Tier |
|---|---|---|---|---|
| `q_cohort_base.sql` | 21 s | 410,000 | 9.2 GB | Under limit |
| `q_retention_curve.sql` | 6 s | 26 | 1.1 GB | Under limit |
| `q_revenue_by_cohort.sql` | 12 s | 380 | 2.4 GB | Under limit |

Every query is under the example limit of 60 seconds. On this evidence alone the measured lane is clean.

## Step 4: LLM review

The general review finds nothing blocking. The SQL logic pass compares `q_revenue_by_cohort.sql` with sibling reference queries in the repository and reports:

> **Finding (blocking, SQL logic).** `q_revenue_by_cohort.sql`, line 31. The query joins purchases to a per-user, per-day activity table without reducing activity to one row per user first. A user active on three days in a week has their purchase counted three times. The reference query `revenue_by_week.sql` deduplicates activity before the join.
> **Evidence.** Total revenue in this query is 2.6 times the total in the reference query for the same week.
> **Fix.** Aggregate activity to one row per user and week before joining, or join on the purchase date only.
> **Acceptance check.** The weekly total equals the reference query's total.

## Step 5: verdict (in use)

**Verdict: Changes requested.**

| Lane | Outcome |
|---|---|
| Policy rules | Clean |
| Measured SQL | Clean (all under limit) |
| LLM review | One blocking finding: revenue double count |

The pull request is not merged. An inline comment is posted on line 31 with the finding above, plus one consolidated report and a chat message to the author. The author's AI assistant can act on the comment directly, because it carries the location, the evidence, the fix and the acceptance check.

After a corrected push, the review runs again on the new commit. If the weekly total now matches, and nothing else is flagged, the service account approves and merges.

## Step 6: what the shadow gate adds (in development, not enforcing)

The shadow gatekeeper also looks at the dashboard as a whole, from `spec.json`.

| Dashboard-level measure | Value |
|---|---|
| Charts on the default tab | 12 |
| Charts that read `q_cohort_base.sql` | 9 |
| Executions of that query per page load, if each chart runs it | 9 |
| Estimated warehouse time per page load | about 190 s (9 x 21 s) |
| Scan per page load | about 83 GB (9 x 9.2 GB) |

**Shadow outcome (recorded, not applied): would require a fix.** Each query is fast alone, but the page repeats the heaviest query nine times. The suggested fix is to share one materialized result, or to read `q_cohort_base.sql` once and let the charts aggregate from it.

Because shadow mode changes no decision, the pull request above was judged on its double count alone. The shadow record goes into the replay comparison, where the question is whether this kind of finding matches what later happens in production.

## What this example shows

- Three independent kinds of evidence feed one verdict, and the strictest one wins.
- The measured lane can be clean while the dashboard is still expensive. That gap is why the whole-dashboard gate exists.
- A finding is only useful if the author, or the author's assistant, can act on it without asking what it means.
