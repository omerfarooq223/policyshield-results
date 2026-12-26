# PolicyShield experiment results

PolicyShield studies when adaptive evidence acquisition improves workflow status certification under a hard lookup budget. This repository contains verified synthetic evaluations, saved model replies, and offline replay materials.

## Key results

| Study | Lookup cap | Adaptive completion | Fixed completion | Mean charge, adaptive / fixed |
|---|---:|---:|---:|---:|
| Frozen 12-group evaluation, primary comparison | 2 | 31.64% | 31.64% | 1.427 / 1.427 |
| Frozen 12-group evaluation, secondary comparison | 3 | 48.05% | 45.90% | 2.134 / 2.145 |
| Expanded text extraction v1, eight development groups | 2 | 26.81% | 24.61% | 1.547 / 1.375 |

In the frozen evaluation, both policies tied at the primary cap. Each completed some worlds the other missed, with a probability of 1/128 in each direction. The 2.15-percentage-point gain at cap three is secondary. In the earlier 24-case development panel, reoptimizing the fixed order with relevance pruning removed the original 3.125-point gap at cap three.

In the expanded text development run, Qwen2.5 32B correctly extracted 704/704 values and Qwen2.5 7B got 698/704 with six nulls. Both matched the structured control at reference cap two. The adaptive gain came from blocked-status releases and cost an extra 11/64 unit per case. The 704 requests contained 250 distinct prompt texts, and a template parser scored 704/704. The revised text benchmark is pending live execution.

## Review and reproduce

- [Methodology](docs/methodology.md) defines the controller comparison, the unit of analysis, and the evidence boundaries.
- [Exact matched comparisons](results/matched-comparisons.csv) gives completion, charge, and paired differences across profiles and caps. See [result files](results/) for group-level summaries and the rule census.
- [Replay bundles](reproduction/README.md) provides six versioned archives with the released fixtures, recorded outputs, and replay code.
- [Reviewer brief](docs/reviewer-brief.md) gives questions an instructor or research reviewer can use to evaluate the methodology and contribution.
