# empirical-agent-execution-benchmark

Commit-anchored empirical evidence of how autonomous coding agents and automated review loops
fail when the objective is live on-chain execution (EVM atomic arbitrage / MEV).

Between 2026-08 and 2026-11 I operated 21 private repositories solo: autonomous coding agents
wrote the engines, automated review bots audited them, CI verified them, and the same account
kept dated measurement records of what actually happened on live chains. This repository
publishes the sanitized corpus of that experiment — what failed, how often, and the negative
results — with every incident anchored to a commit hash in my own history.

## Headline numbers

| metric | value |
|---|---|
| repositories examined | 21 (anonymized as `R-01`–`R-21`) |
| commits examined | 690 |
| pull requests examined | 37 |
| distinct evidenced failure incidents | 73 across 7 failure classes |
| live-quoted settlement round-trips | 210 attempted, **0 positive**, best cycle **−2.5 bps** |
| repeated-cycle execution test | 60 cycles, **0 positive** |
| candidate scan | 668 candidates, **0 positive** |
| pinned-block signal audit | 61 signals → 47 negative, 14 degenerate single-pool, **0 actionable** |
| CI "production verification" runs on a pinned fork harness | ~50 green while live defects accumulated |
| static analyzer on one production repo | 0 HIGH / 0 MEDIUM — while a wrong-allowance live callback shipped |

## The failure classes

| class | incidents | pattern |
|---|---|---|
| Math/Decimals | 15 | unit, scale, and orientation errors fabricating or destroying signal |
| Mocked-as-Live | 13 | "complete / production / real-profit" claims preceding evidence; tests green on a harness while the live path carried open defects |
| ABI/Contract Mismatch | 10 | wrong selectors, arities, allowances, and deployed addresses |
| Settlement/Nonce | 10 | receipt accounting, journal streaming, and nonce-management defects |
| Security/Secret Leak | 7 | credentials in history, in commit messages, and in tracked docs |
| Phantom Signal | 9 | unverified or structurally impossible signals treated as actionable |
| RPC/Node Reality | 9 | simulation assumptions diverging from public-node reality |

The most consequential class is Mocked-as-Live. In every case where an agent declared
production readiness, the account's own dated evidence records falsified or heavily qualified
the claim afterward: zero fills, negative margins, dead infrastructure, unfinished states.

## What the review loops did and did not catch

- A dedicated automated review bot produced genuinely correct security fixes — a tracked
  credentials file, missing owner authentication, checkout receipt semantics, fail-open
  credential handling, unauthenticated setup routes. Of its 11 security PRs, 3 were merged,
  3 were closed unmerged, and 5 sat open for months. Review output was being produced and
  not consumed.
- Four audit requests opened to independent review tools were never resolved, including one
  that stayed open for three months while twenty further commits landed on the branch.
- A merge bot merged two "complete pipeline" PRs minutes apart, with no review evidence
  between them; the merged code carried token-address and ordering defects.
- Static analysis returned a clean sheet on a repository that shipped a wrong-allowance live
  callback and a broadcast-without-simulation path. Contract-level tools cannot see economic
  or operational defects.
- CI recorded ~50 green "production verification" runs on a pinned-fork harness during the
  same window the live path carried wrong addresses, unaccounted fees, and broken settlement
  journals. The harness verified determinism; the green badge was read as production readiness.

## What is in this repository

```
README.md                     this overview
LICENSE                       CC-BY-4.0
FAILURE_CORPUS_SUMMARY.md     taxonomy definitions, representative incidents, key findings
datasets/repo_index.csv       21 repositories: category, window, commits, review coverage
datasets/failure_corpus.csv   73 incidents, each with class, commit anchor, and summary
datasets/negative_results.csv 10 negative results / tool blind spots with sample sizes
datasets/review_loop_outcomes.csv  aggregate review-loop and CI outcomes
```

## Method and limits

- Source material: the commit records, PR records, and changed-file inventories of my own
  private repositories, retrieved in full (every commit, every PR).
- Anonymization contract: no repository names, file paths, addresses, endpoints, keys, or
  strategy internals; no agent or tool product names — actors are reduced to roles. Commit
  hashes are retained only as tamper-evident anchors into private history.
- Every "measured" number is my own dated record. Nothing was independently re-executed by a
  third party; treat the negative results as first-party empirical records, not replicated findings.
- Branch enumeration, file contents, CI log bodies, and on-chain re-verification are outside
  the evidence base of this corpus.

## Intended use

Design input for anyone operating autonomous coding agents against systems with real money
flow: the failure taxonomy is reusable as a review checklist, and the negative results are a
calibration point for what live EVM execution economics actually look like at small scale.

## License

CC-BY-4.0. See `LICENSE`.
