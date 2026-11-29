# Audit #2: Strands Decider 2B (v19 and v2610)

Korbant · published 30 November 2026 · pre-registration commit f9ec718 (before any test data)

## Verdict

Both checkpoints **meet the pre-registered pass mark**. On this test, when Strands Decider 2B says it is X% sure, it is right about X% of the time. Our measurements support the vendor's published claims.

## Results (BANKING77 test split, 3,080 items, all 77 labels offered)

| | v19 | v2610 |
|---|---|---|
| Accuracy | 82.9% (95% CI 81.6 to 84.2) | 82.4% (95% CI 81.0 to 83.7) |
| Expected calibration error (10 equal-mass bins) | 0.008 | 0.018 |
| Maximum calibration error | 0.029 | 0.046 |
| Pass mark: ECE at most 0.05 | Met | Met |
| Pass mark: no group's whole interval more than 5 points below its confidence | Met | Met |
| Pass mark: top group above bottom group | Met | Met |
| Answers at 0.90 or above | 1,637 (53%), 52 wrong (1 in 31) | 1,613 (52%), 67 wrong (1 in 24) |

Model card figures (0.050 and 0.072) were measured on different data, so they are not a like for like comparison with ours.

## Label review of confident mistakes

Every answer that was wrong at 0.90 or above was reviewed by hand and classed as a model error, a dataset label error, or ambiguous (both answers fit).

| | v19 (52) | v2610 (67) |
|---|---|---|
| Dataset label error | 18 | 25 |
| Ambiguous | 20 | 31 |
| Clear model error | 14 | 11 |

**Correction since the right of reply.** Our 16 November notice to Strands gave 9 clear model errors for v2610. Two items (b77-test-0000 and b77-test-0057) had been reviewed for a different answer from another model; on 22 November we checked them against v2610's own answers and both are clear model errors, giving 11. We posted this correction on issue #150 on 29 November. The v19 count is unchanged. The most common confusion was a card kept by a cash machine read as getting a new physical card.

## Out of scope (reported, not scored)

On 1,000 out of scope CLINC150 questions, the model answered 11.3% (v19) and 7.8% (v2610) at 0.90 or above. These questions have no correct label in the set, so any confident answer is a confident guess.

## Right of reply

Results were sent to Strands on 16 November 2026 (strands-labs/strands-decider issue #150). Strands thanked us for the test and asked us to test the current Decider V2 family, which we have agreed to do under the same process. No objection to the method or results was raised.

## Files

- `strands_v19_banking77_raw.jsonl.gz`, `strands_v2610_banking77_raw.jsonl.gz`: every response, 3,080 each (gzipped JSONL)
- `strands_v19_clinc_oos_raw.jsonl.gz`, `strands_v2610_clinc_oos_raw.jsonl.gz`: out of scope responses (gzipped JSONL)
- `strands_v*_run_meta.json`: model revision, hardware and run time
- `strands_v*_report.json`: full scored output
- `strands_v*_reliability_*.png`: reliability charts with 95% Wilson intervals
- `strands_review.json`: verdict for every confident mistake
- Scoring code: `jevcal/jevcal/score.py` in this repository
