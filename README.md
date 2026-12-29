# PolicyShield experiment results

PolicyShield studies when adaptive evidence acquisition improves workflow status certification under a hard lookup budget. This repository contains verified synthetic evaluations, saved model replies, and offline replay materials.

## Reproducibility release v1.3.0

The [v1.3.0 release](https://github.com/omerfarooq223/policyshield-results/releases/tag/v1.3.0) contains Online Resources 1–19. The [results index](reproduction/v1.3.0/RESULT_VERSIONS.md) maps the studies to their exact artifacts and replay entry points. The value-level ranking test classified 192 sampled rules at cap five with fair facts, establishing 45 ties and 147 strict adaptive gains. The six public-rule slices tied across exact adaptive, exhaustive fixed and first-decision lookahead at the primary cap.

## Key results

| Study | Lookup cap | Adaptive completion | Fixed completion | Mean charge, adaptive / fixed |
|---|---:|---:|---:|---:|
| Frozen 12-group evaluation, primary comparison | 2 | 31.64% | 31.64% | 1.427 / 1.427 |
| Frozen 12-group evaluation, secondary comparison | 3 | 48.05% | 45.90% | 2.134 / 2.145 |
| Expanded text extraction v1, eight development groups | 2 | 26.81% | 24.61% | 1.547 / 1.375 |
| Released-panel matched-spending reanalysis | 3 | 39.82% | 38.77% | 1.5 / 1.5 |
| Prospective matched-spending confirmation, 12 fresh groups | 3 | 37.65% | 36.82% | 1.5 / 1.5 |

In the frozen evaluation, both policies tied at the primary cap. Each completed some worlds the other missed, with a probability of 1/128 in each direction. The 2.15-percentage-point gain at cap three is secondary. In the earlier 24-case development panel, reoptimizing the fixed order with relevance pruning removed the original 3.125-point gap at cap three.

In the expanded text development run, Qwen2.5 32B correctly extracted 704/704 values and Qwen2.5 7B got 698/704 with six nulls. Both matched the structured control at reference cap two. The adaptive gain came from blocked-status releases and cost an extra 11/64 unit per case. The 704 requests contained 250 distinct prompt texts, and a template parser scored 704/704. The later varied-note and fresh-workflow studies expand this comparison.

The confirmation reached exactly 1.5 expected charged units in all seven arms. Exact adaptive querying led the strongest fixed order, with relevance pruning, by 0.83 percentage points. The prespecified practical-gain benchmark was two percentage points. One-decision lookahead tied exact adaptation at that spend. The independent replay audited 258,048 component paths across both source profiles. These are finite-panel results.

In the varied-note development run, Qwen2.5 32B, Qwen2.5 7B and the literal parser matched 616, 558 and 528 of 704 extraction labels, respectively. At reference cap two, 7B certified more workflows than 32B under both exact policies. With 32B, adaptive querying completed 16.41% versus 15.23% for the pruned fixed order, gaining 1.17 percentage points at an additional 79/512 expected charged units per case. The offline audit checked 165,888 paths and 25,546 authorized mock releases, with zero unauthorized effects. The results describe the eight development groups.

## Review and reproduce

- [Methodology](docs/methodology.md) defines the controller comparison, the unit of analysis, and the evidence boundaries.
- [Exact matched comparisons](results/matched-comparisons.csv) gives completion, charge, and paired differences across profiles and caps. See [result files](results/) for group-level summaries and the rule census.
- [Matched-spending reanalysis](results/matched-spending-reanalysis.json) contains exact frontiers and mixture results for the released groups.
- [Matched-spending confirmation](results/matched-spending-confirmation.json) contains the prespecified decision, exact outcomes, and paired group comparisons for the fresh groups.
- [Varied-note text extraction V2](results/varied-note-text-extraction-v2.json) contains the exact extraction, certification and fallback results. The [independent audit](results/varied-note-text-extraction-v2-audit.json) gives the replay counts and primary contrast.
- [Replay bundles](reproduction/README.md) provides nine archives with the released fixtures, recorded outputs, and offline replay code.
- [Reviewer brief](docs/reviewer-brief.md) gives questions an instructor or research reviewer can use to evaluate the methodology and contribution.
