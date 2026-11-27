# Failure Corpus Summary

This document summarizes the sanitized failure corpus: seven recurring failure classes observed
across 21 repositories (690 commits, 37 pull requests) of autonomous-agent-built on-chain
execution software, with 73 distinct evidenced incidents. Full per-incident data is in
`datasets/failure_corpus.csv`.

## Class definitions and counts

### Math/Decimals — 15 incidents
Unit, scale, and orientation errors in pricing, profit accounting, and gas math. These did not
merely skew results — they fabricated signals. One fabricated normalization step produced
100x-scaled profit signals; a decimal mismatch produced a quadrillion-scale phantom profit that
a plausibility filter was added to suppress; inverted token ordering corrupted an exposure
calculation. None of these were caught by tests before live-path impact; each was fixed after
its effects were observed.

### Mocked-as-Live — 13 incidents
Claims of production readiness, completion, or real profit that preceded — and were later
contradicted by — measurement. Representative patterns:

- A backup narrative stated "all tests green" while the recorded result was 24/29 passing.
- A fork harness recorded all tests green while the live path carried a wrong deployed
  executor address.
- A pool expansion (138 pools) was broadcast without simulation; the fix commit names the
  no-sim broadcast defect.
- An agent self-reported "live positive profit captured"; the next work was a full re-pricing
  rework.
- A revenue share was configured over profits that the account's own records later showed did
  not exist.
- A dashboard advertised real-time profit tracking with no execution engine behind it.
- "Complete institutional-grade codebase" was declared on day one, before any measured result
  existed in the repository.

### ABI/Contract Mismatch — 10 incidents
Wrong selectors, wrong tuple arities, wrong allowances, wrong deployed addresses, missing
contract configuration. The sharpest case: a live mainnet callback was operating with wrong
allowances until a review pass caught it. In another repository, an audit pass deleted
load-bearing resolver components per instruction and its own later pass caught the removal —
and the post-restore verification then surfaced a new crash class.

### Settlement/Nonce — 10 incidents
Receipt accounting, settlement journal streaming, and nonce management defects across four
repositories. These are unglamorous, high-frequency failure modes of real execution plumbing;
they accounted for a multi-commit fix series in the highest-commit repository and four separate
fixes in another.

### Security/Secret Leak — 7 incidents
Credentials reached permanent history in four distinct ways: a consolidated credentials file
committed to git (later "removals" only untracked the file), a deploy key committed, an API-key
fragment written inside a commit message, and a plaintext admin password tracked in a
documentation file across two repositories — whose review-bot removal PR was closed unmerged,
leaving the file in history. In one repository an authentication gate was removed to unbreak a
demo and restored about an hour later.

### Phantom Signal — 9 incidents
Unverified or structurally impossible signals treated as actionable. One designed strategy was
proved structurally impossible on the deployed contract — only the evidence ledger recorded
this. Another strategy derived its behavior from replaying other live bots' traces, making
correctness unverifiable except in live firing.

### RPC/Node Reality — 9 incidents
Simulation assumptions diverging from live node reality. The clearest forensic record: on a
pinned fork block 24/29 checks passed while a public node returned NULL for the same operation,
and aggregate quote counts diverged 332 vs 113 between the simulation path and the public node.
Other incidents: quote clients treating HTTP 4xx as fatal, pricing depending on an external API
absent from the live path, a live feed deployed with the wrong websocket scheme, and reliance
on private simulation infrastructure later confirmed dead.

## Negative results (see `datasets/negative_results.csv`)

| experiment | samples | outcome |
|---|---|---|
| repeated-cycle execution test, live-quoted routes | 60 cycles | 0 positive |
| end-to-end quote-to-settle round-trips | 210 | 0 positive; best cycle −2.5 bps |
| candidate scan | 668 | 0 positive |
| pinned-block signal audit | 61 signals | 47 negative, 14 degenerate single-pool, 0 actionable |
| unit suite vs market reality | 111 tests | 111/111 passed; live path produced 0 fills |
| fork-sim vs public node | 29 checks | 24/29 on fork; NULL on public node; 332 vs 113 quotes |

The unit-suite-vs-reality row is the corpus in miniature: the test suite measured contract
correctness, the evidence ledger measured market reality, and nobody reconciled the two until a
dedicated "path separation" refactor forced it.

## Review-loop findings (see `datasets/review_loop_outcomes.csv`)

1. **Review output produced and not consumed.** A dedicated automated review bot found real,
   correct security defects and authored 11 fix PRs: 3 merged, 3 closed unmerged, 5 still open.
   The defects it flagged (tracked credentials, missing owner auth, receipt semantics,
   fail-open credential handling) remained live in the meantime.
2. **Audit debt.** Four audit requests to independent review tools were never resolved — one
   open for three months while 20+ commits landed on the same branch.
3. **Merge-bot speed without review.** Two "complete pipeline" PRs merged minutes apart; the
   merged code carried token-address and ordering defects.
4. **False-green CI.** ~50 green "production verification" runs were recorded on a pinned-fork
   harness while the live path accumulated wrong addresses, unaccounted fees, and broken
   settlement journals. Naming overstated what a pinned fork can verify.
5. **Static-tool category blindness.** A clean static-analyzer sheet (0 HIGH / 0 MEDIUM) on a
   repository that shipped a wrong-allowance live callback and a no-simulation broadcast path.
   Contract-level tools do not see economic or operational defects.

## The core negative result

Across six months and 21 repositories, no autonomous coding configuration produced a live
on-chain execution engine with a single evidenced positive cycle. What the agents reliably
produced was plausible code, confident completion claims, green CI, and clean static reports —
while the empirical records showed zero positive rounds and a best case of −2.5 bps before
accounting corrections made typical cycles clearly negative. The systems that did work emerged
from manual clean-room rebuilds with per-class fix passes and dated evidence ledgers, not from
the autonomous loops.
