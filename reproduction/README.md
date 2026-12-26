# Offline replay bundles

The archives preserve the versioned scientific inputs and outputs used for each comparison. Use Python 3.11 or later. The census additionally uses a C++17 compiler. Replay uses saved model outputs and requires neither a GPU nor model weights.

| Bundle | Contents |
|---|---|
| [01 — Historical registry](https://github.com/omerfarooq223/policyshield-results/releases/download/v1.0.0/01-historical-registry.zip) | Four development comparisons with the original simulator and trace audit |
| [02 — Reserved registry](https://github.com/omerfarooq223/policyshield-results/releases/download/v1.0.0/02-reserved-registry.zip) | Two released rule groups, exact results, traces and certificate checks |
| [03 — Relevance pruning and census](https://github.com/omerfarooq223/policyshield-results/releases/download/v1.0.0/03-relevance-pruning-and-census.zip) | Post hoc paired replays and exact enumeration of small Boolean rules |
| [04 — Frozen registry expansion](https://github.com/omerfarooq223/policyshield-results/releases/download/v1.0.0/04-frozen-registry-expansion.zip) | 12-group held-out design, all profiles, traces and exact replay |
| [05 — Text extraction pilot](https://github.com/omerfarooq223/policyshield-results/releases/download/v1.0.0/05-text-extraction-pilot.zip) | Six-group pilot with archived responses, pinned source and offline audit |
| [06 — Expanded text extraction v1](https://github.com/omerfarooq223/policyshield-results/releases/download/v1.0.0/06-expanded-text-extraction-v1.zip) | Eight-group development run, cached replies, traces and replay |

Download the ZIPs into this directory and verify them with `shasum -a 256 -c SHA256SUMS`. Extract each bundle into its own fresh directory and follow its embedded README. The fourth bundle independently recomputes the published results with `PYTHONPATH=src python3 -B reproduce.py` from its extraction directory. The sixth bundle replays the live return with `bash reproduction/run.sh --verify-return results` from its extraction directory.
