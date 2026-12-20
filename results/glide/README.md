# Audit #4: Fastino GLiDE-2B

Korbant · published 20 December 2026 · pre-registration commit 6123d3c, before any test data

Readable report: https://audit.korbant.co.uk/glide.html

Permanent archive: https://doi.org/10.5281/zenodo.25450993

Built with Fastino GLiDE. Model used under the Fastino Community License for evaluation.

## Verdict

**The choice probability (primary signal) meets the pre-registered pass mark.** Calibration error 0.005. The separate `confidence` field (top minus second) does not meet the calibration error condition (0.057).

## Results (BANKING77 test split, 3,080 items, all 77 labels offered)

Model `fastino/GLiDE-2B` at revision 742ba093a930f229c0e01622aa1c421dc9e2b70b, Kaggle T4, float32, shipped temperature 1.0.

| | Choice probability (primary) | Confidence field |
|---|---|---|
| Accuracy | 90.6% (95% CI 89.5 to 91.6) | same answers |
| Expected calibration error (10 equal-mass bins) | 0.005 | 0.057 |
| Maximum calibration error | 0.0105 | 0.285 |
| Brier score | 0.143 | |
| Pass mark: ECE at most 0.05 | Met | Not met |
| Pass mark: no group's whole interval more than 5 points below its confidence | Met | Met |
| Pass mark: top group above bottom group | Met | Met |
| Answers at 0.90 or above | 2,281 (74.1%), 44 wrong (1 in 52) | 2,094, 32 wrong |

## Selective risk (choice probability, reported, not scored)

| Threshold | Coverage | Wrong [95% CI] |
|---|---|---|
| 0.80 | 82.5% | 3.1% (78 of 2,540) [2.5, 3.8] |
| 0.90 | 74.1% | 1.9% (44 of 2,281) [1.4, 2.6] |
| 0.95 | 64.4% | 1.4% (28 of 1,985) [1.0, 2.0] |
| 0.99 | 39.6% | 0.7% (8 of 1,221) [0.3, 1.3] |

## Label review of confident mistakes

All 44 answers wrong at 0.90 or above were classed. 32 verdicts reused from audit 1 (Jev) and 5 from audit 2 (Strands), same item and same answer; 7 new.

| Class | Count |
|---|---|
| Dataset label error | 27 |
| Ambiguous | 14 |
| Clear model error | 3 |

## Out of scope (CLINC150, 1,000 items, reported, not scored)

17.0% (170) of out of scope items came back at 0.90 or above on the choice probability; 14.4% on the confidence field.

## Right of reply

Results sent in full on 26 November 2026 in https://huggingface.co/fastino/GLiDE-2B/discussions/2. No reply by publication.

## Files

| File | What |
|---|---|
| glide_2b_banking77_raw.jsonl.gz | Every raw response, BANKING77 |
| glide_2b_clinc_oos_raw.jsonl.gz | Every raw response, CLINC150 out of scope |
| glide_2b_run_meta.json | Model revision, device, Python, platform |
| glide_2b_freeze.txt | Exact library versions |
| glide_2b_report.json | Scoring report from jevcal |
| glide_2b_selective_risk.json | Coverage and wrong rate at each threshold |
| glide_review.json | Hand review of the 44 confident mistakes |
| glide_2b_reliability_*.png | Reliability diagrams |

## Reproduce

```
gunzip -k glide_2b_*_raw.jsonl.gz
python3 -m jevcal.score --in-scope glide_2b_banking77_raw.jsonl --out-of-scope glide_2b_clinc_oos_raw.jsonl --label glide-2b --out out/
```
