# Audit #3: Mapika decider-2b (v12 main and v11)

Korbant · published 2 December 2026 · pre-registration commit 8207f3e, amendment 1 (eager attention path) commit 287091e, both before any test data

Readable report: https://audit.korbant.co.uk/mapika.html

## Verdict

**v11 meets the pre-registered pass mark. v12 (main) does not, because it is underconfident.** Both pick the same answers about as often (80.6% and 80.5%). v12 states much lower confidence: answers it scores at about 0.50 are right 80% of the time; answers at about 0.87 are right 99% of the time.

## Results (BANKING77 test split, 3,080 items, all 77 labels offered)

| | v12 (main, 7614a6c) | v11 (tag, 998c591) |
|---|---|---|
| Accuracy | 80.5% (95% CI 79.0 to 81.8) | 80.6% (95% CI 79.1 to 81.9) |
| Average stated confidence | 0.58 | 0.79 |
| Expected calibration error (10 equal-mass bins) | 0.226 | 0.015 |
| Maximum calibration error | 0.306 | 0.036 |
| Brier score | 0.347 | 0.275 |
| Pass mark: ECE at most 0.05 | Not met | Met |
| Pass mark: no group's whole interval more than 5 points below its confidence | Met | Met |
| Pass mark: top group above bottom group | Met | Met |
| Answers at 0.90 or above | 55 (1.8%), 1 wrong | 1,471 (47.8%), 30 wrong (1 in 49) |

The shipped choice temperature in `decider_config.json` is 1.164 at v11 and 2.465 at v12. This may explain the change; it was not tested.

## Selective risk (reported, not scored)

| Threshold | v12 coverage | v12 wrong | v11 coverage | v11 wrong [95% CI] |
|---|---|---|---|---|
| 0.80 | 15.9% | 1.4% (7 of 489) | 61.9% | 3.9% [3.1, 4.9] |
| 0.90 | 1.8% | 1.8% (1 of 55) | 47.8% | 2.0% [1.4, 2.9] |
| 0.95 | 0.03% | 0 of 1 | 34.3% | 0.9% [0.4, 1.6] |
| 0.99 | 0% | none | 9.2% | 0.4% [0.1, 2.0] |

## Label review of confident mistakes

Every answer wrong at 0.90 or above was classed as a model error, a dataset label error, or ambiguous. 28 verdicts are reused from audits 1 and 2 (same item, same answer); 3 are new.

| | v12 (1) | v11 (30) |
|---|---|---|
| Dataset label error | 1 | 12 |
| Ambiguous | 0 | 13 |
| Clear model error | 0 | 5 |

b77-test-1004 was changed from ambiguous to label error on 21 November after a second check.

## Out of scope (reported, not scored)

On 1,000 out of scope CLINC150 questions, the model answered 0.2% (v12, 2 items) and 11.2% (v11, 112 items) at 0.90 or above.

## Limits

The BANKING77 training half and the CLINC150 train split are in Mapika's training data. Test items come from the test split and the out of scope test set. One task, one language, two pinned commits.

## Right of reply

Results were sent to Mapika on 18 November 2026 (Mapika/decider issue #23). No reply had been posted by publication.

## Files

- `mapika_v11_banking77_raw.jsonl.gz`, `mapika_v12_banking77_raw.jsonl.gz`: every response with the full probability over all 77 labels (gzipped JSONL)
- `mapika_v11_clinc_oos_raw.jsonl.gz`, `mapika_v12_clinc_oos_raw.jsonl.gz`: out of scope responses (gzipped JSONL)
- `mapika_v*_run_meta.json`: checkpoint revision, pre-registration commit, hardware
- `mapika_v*_report.json`: full scored output
- `mapika_v*_selective_risk.json`: coverage and error at each threshold
- `mapika_v*_reliability_chosen_prob.png`: reliability charts with 95% Wilson intervals
- `mapika_review.json`: verdict for every confident mistake, with where the verdict came from
- Scoring code: `jevcal/jevcal/score.py` in this repository. Re-scoring the raw files reproduces both reports exactly.
