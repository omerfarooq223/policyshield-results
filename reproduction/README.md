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
| [07 — Matched-spending reanalysis](https://github.com/omerfarooq223/policyshield-results/releases/download/v1.1.0/07-matched-spending-reanalysis.zip) | Post hoc comparison of seven arms at matched expected charge on the released reference groups. Requires bundle 04. |
| [08 — Matched-spending confirmation](https://github.com/omerfarooq223/policyshield-results/releases/download/v1.1.0/08-matched-spending-confirmation.zip) | Frozen protocol, fresh-group catalog, exact results, paired contrasts, traces, and independent audit. Self-contained. |
| [09 — Varied-Note Text Extraction](https://github.com/omerfarooq223/policyshield-results/releases/download/v1.2.0/09-varied-note-text-extraction.zip) | V2 development results, saved replies, pinned inputs, offline replay and independent certificate audit. |

To verify all nine ZIPs together, download them into this directory and run `shasum -a 256 -c SHA256SUMS`. Each GitHub release also provides a checksum file for its own ZIPs. Extract each bundle into its own fresh directory and follow its embedded README. The fourth bundle independently recomputes the published results with `PYTHONPATH=src python3 -B reproduce.py` from its extraction directory. The sixth bundle replays the live return with `bash reproduction/run.sh --verify-return results` from its extraction directory.


## Replay 07

Extract bundles 04 and 07 into separate directories. From the extracted bundle 04 directory, set `resource7` to the absolute path of the extracted bundle 07 directory. Run the following with Python 3.11 or later.

```sh
PYTHONPATH=.:src python3 -B "$resource7/matched_spending.py" . ./matched-replay
cmp "$resource7/expected/summary.json" matched-replay/summary.json
PYTHONPATH=.:src python3 -B "$resource7/check_matched.py" . ./matched-replay
```

Use a new output directory on subsequent runs. If gzip metadata varies, compare the decompressed trace contents. Bundle 07 records the released-panel analysis at its original date. Bundle 08 contains the subsequent confirmation.

## Replay 08

Extract bundle 08 to a fresh directory. From its root, use Python 3.11.15 and run the following commands. The full replay takes a few minutes.

```sh
shasum -a 256 -c SHA256SUMS
PYTHONPATH=.:src python3 -B scripts/freeze_matched_spending.py regenerated.json
cmp configs/matched_spending_confirmation.json regenerated.json

PYTHONPATH=.:src python3 -B scripts/run_matched_spending_confirmation.py --profile disposable
PYTHONPATH=.:src python3 -B scripts/run_matched_spending_confirmation.py --gate receipts/gate.json reproduction
PYTHONPATH=.:src python3 -B scripts/audit_matched_spending_confirmation.py expected reproduction reproduced-audit.json
cmp expected/audit.json reproduced-audit.json
```

The audit checks the exact summaries, decompressed trace hashes, and paired outcomes. The archive contains all inputs required for offline replay.

## Replay 09

Extract bundle 09 into a fresh directory. From the archive root, use Python 3.11 or later.

```sh
shasum -a 256 -c SHA256SUMS
bash reproduction/run.sh --verify-return results
python3 -B audit/audit_return.py . > reproduced-audit.json
cmp audit/independent-audit.json reproduced-audit.json
```

Replay uses the saved replies and reproduces the parser output, exact summary and decompressed policy traces. The independent audit reaggregates the group metrics and checks every authorized mock release.
