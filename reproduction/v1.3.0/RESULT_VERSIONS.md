# Result versions and offline replay

This index identifies the executable snapshots behind the paper. Run the command in the referenced README and match its expected results and checksums. The mutable workspace Git revision alone does not identify experiments that used additional source files. Resources 1–9 pin the exact archive bytes in [RESULT_SHA256SUMS](RESULT_SHA256SUMS). Resources 10–19 pin their local replay package members in the same manifest. Resources 10–14 also have a combined replay archive.

| Online Resource | Paper result | Report, version and replay entry |
| --- | --- | --- |
| 1 | Development workflows, cap sweeps and original certificate traces | ESM_1.zip · README.md, reproduce.py and audit_registry_traces.py |
| 2 | Reserved two-group evaluation and 528/174 proposal checks | ESM_2.zip · README.md, reproduce_m08.py, expected/receipt.json |
| 3 | Pruned baseline reanalysis and exhaustive four-/five-fact census | ESM_3.zip · README.md, check_panels.py, enumerate_rules.cpp and expected/ |
| 4 | Expanded held-out primary tie and cap/profile results | ESM_4.zip · README.md, reproduce.py and included freeze/evidence manifests |
| 5 | Six-group text pilot | ESM_5.zip · RESULTS.md, check_m4_transfer_return.py and the pinned handoff and return archives |
| 6 | Expanded 704-request study, original determinate-note pool | ESM_6.zip · README.md and the version-one development run receipts and archive replay |
| 7 | Released-panel matched expenditure | ESM_7.zip · README.md, matched_spending.py and exact summaries, with ESM_4.zip inputs |
| 8 | Prospective fresh-panel matched expenditure and one-decision lookahead | ESM_8.zip · README.md, receipts/, expected/summary.json, expected/audit.json and frozen source |
| 9 | Varied-note development study, revised 704-request pool | ESM_9.zip · reproduction/INPUTS.sha256, reproduction/SOURCE_BASE.txt, model manifests, results/receipt.json and reproduction/run.sh |
| 10 | Workflow-specific eligibility | [README](ESM_10/README.md) · comparison-check.json and protocol snapshot |
| 11 | Reoptimized and per-workflow deletion sensitivity | [README](ESM_11/README.md) · completed.json and folds.csv |
| 12 | Price and health grid and policy transfer | [README](ESM_12/README.md) · completed.json, cells.csv and transfer.csv |
| 13 | Offline/online computational profile | [README](ESM_13/README.md) · completed.json, timings.csv and measured repeats |
| 14 | Source allocation, precedence witness and census spending | [README](ESM_14/README.md) · completed.json, allocations.csv and spending-summary.json |
| 15 | Six- to eight-fact reconstruction and prior sensitivity | [README](ESM_15/README.md) · receipt.json, solve.cpp and sampled-rules.csv |
| 16 | 9–12 fact validation, bounded search and archived text ablation | [README](ESM_16/README.md) · receipt.json, rules.csv, scale.cpp, ablate.py and exact summaries |
| 17 | Fresh 24-workflow text panel and full-law structured check | [README](ESM_17/README.md) · receipt.json, replay.zip, independent-audit.json and full-law.json |
| 18 | Semi-synthetic public-rule validation, calibrated transfer and end-to-end mock timings | [README](ESM_18/README.md) · panel.json, summary.json, transfer-summary.json, timings.json and receipt.json |
| 19 | Value-level precedence verifier, larger-rule classifications and exact checks | [README](ESM_19/README.md) · verify.py, small.json, scale-results.csv, exhaustive-nine.csv and receipt.json |

Verify the extracted scientific files with `shasum -a 256 -c RESULT_SHA256SUMS`. This release contains the experiment artifacts for Online Resources 1–19.
