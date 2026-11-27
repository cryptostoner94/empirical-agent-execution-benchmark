# datasets

Sanitized, anonymized data extracted from 21 private repositories (690 commits, 37 pull requests)
developed between 2026-08 and 2026-11. All repository identities are mapped to opaque IDs (`R-01`..`R-21`);
see `repo_index.csv` for category, activity window, commit count, and review coverage per ID.

| file | contents |
|---|---|
| `repo_index.csv` | 21 repositories: category, activity window, commits observed, review coverage |
| `failure_corpus.csv` | 73 distinct evidenced failure incidents, each anchored to a commit hash, classified into 7 failure classes |
| `negative_results.csv` | 10 recorded negative results / tool blind spots with sample sizes |
| `review_loop_outcomes.csv` | aggregate outcomes of automated review and CI verification loops |

Anonymization contract:

- No repository names, file paths, wallet addresses, contract addresses, RPC endpoints, API keys,
  or resolver/strategy internals appear anywhere in this dataset.
- No agent or tool product names appear anywhere in this dataset; actors are reduced to roles
  (coding agent, review bot, merge bot, CI bot, static analyzer, human operator).
- Commit hashes are retained solely as tamper-evident anchors for the author's own records;
  the referenced repositories are private, so the hashes resolve to nothing for a third party.
- Every "measured" number is the author's own dated record; none were independently re-executed.
