# DRAC Fir Step 2 Official Report — D-147 Certified Gates & D-255 RadGraph-XL P1 DSP

- **Analysis ID:** `main-step2-20261213-013320`
- **Stage-T driver:** `main-mgent-20261211-115922` | **Step-1 stats:** `main-final-20261212-213449`
- **D-147 prep:** `main-step2prep-20261213-005030` | **D-147 score run:** `main-score-pairs-s0-pairs-d147-20261213-005730-23a1f6`
- **D-200 40-edit validity read (`main-pc-A1-s1000-d147-20261213-005030-f0e12a`):** `n = 22`, `yes = 22` (`100.0%`), `no = 0`, `unclear = 0` | per-type `{"fp1": {"yes": 2, "no": 0, "unclear": 0}, "fp2": {"yes": 10, "no": 0, "unclear": 0}, "fn": {"yes": 4, "no": 0, "unclear": 0}, "lat": {"yes": 6, "no": 0, "unclear": 0}}`

## 1. Type (i) `pick` (`A1 real` vs `A1 no_image`, `stripped`) — D-147 Gated
| Metric | Mean Δ | TOST (`models` / `proc`) | Gate (`models` lower vs δ; `k`, `x%` gen) | Certified Verdict (`§7.2a`) |
|---|---:|---|---|---|
| `rougeL_f1` | `+0.01387` | `not_shown_equivalent (s2) / not_tested_holm_stopped (s2)` | PASS (`mean=0.0140`, `lo=0.0111` vs `δ=0.01`; `k=10.1`, `gen=84%`, spec_carried=True) | ROUGE-L F1 differed with vs without the image, for these five models and for the procedure |
| `radgraph_partial` | `+0.01533` | `not_tested_holm_stopped (s3) / not_tested_holm_stopped (s3)` | PASS (`mean=0.0374`, `lo=0.0307` vs `δ=0.01`; `k=10.1`, `gen=84%`, spec_carried=True) | RadGraph partial reward differed with vs without the image, for these five models and for the procedure |
| `green_sig_count` | `+0.02830` | `equivalent (s1) / equivalent_these_models_undetermined_procedure (s1)` | PASS (`mean=0.0870`, `lo=0.0684` vs `δ=0.05`; `k=10.1`, `gen=84%`, spec_carried=True) | GREEN clinically significant error count differed with vs without the image, by less than δ = 0.05 (positive control: 10.1 injected errors per 100 cases, 84% of them generic normal-statement flips), for these five models; undetermined for the procedure |

## 2. Type (ii) `pick` (`A1 real` vs `Bt no_image`, `stripped`) — D-147 Gated
| Metric | Mean Δ | TOST (`models` / `proc`) | Gate (`models` lower vs δ; `k`, `x%` gen) | Certified Verdict (`§7.2a`) |
|---|---:|---|---|---|
| `rougeL_f1` | `-0.00431` | `not_shown_equivalent (s2) / not_shown_equivalent (s2)` | PASS (`mean=0.0140`, `lo=0.0111` vs `δ=0.01`; `k=10.1`, `gen=84%`, spec_carried=True) | neither a difference nor a change smaller than δ = 0.01 could be shown (undetermined) |
| `radgraph_partial` | `-0.00465` | `not_tested_holm_stopped (s3) / not_tested_holm_stopped (s3)` | PASS (`mean=0.0377`, `lo=0.0308` vs `δ=0.01`; `k=10.1`, `gen=84%`, spec_carried=True) | neither a difference nor a change smaller than δ = 0.01 could be shown (undetermined) |
| `green_sig_count` | `+0.00458` | `equivalent (s1) / equivalent (s1)` | PASS (`mean=0.0872`, `lo=0.0681` vs `δ=0.05`; `k=10.1`, `gen=84%`, spec_carried=True) | mean GREEN clinically significant error count changes by < δ = 0.05 (positive control: 10.1 injected errors per 100 cases, 84% of them generic normal-statement flips), for these five models and for the procedure (strict tier δ = 0.05 = 0.02: not within) |

## 3. Mismatched §7.4 `pick` (`A1 real` vs `A1 opposite_label`, `stripped`) — D-147 Gated
| Metric | Mean Δ | TOST (`models` / `proc`) | Gate (`models` lower vs δ; `k`, `x%` gen) | Certified Verdict (`§7.2a`) |
|---|---:|---|---|---|
| `rougeL_f1` | `+0.00101` | `equivalent (s1) / equivalent (s1)` | pooled: PASS (`lo=0.0108`); normal<-abnormal: PASS (`lo=0.0140`); abnormal<-normal: FAIL (`lo=0.0031`) | `k=10.1`, `gen=84%` | undetermined (dose not reached: min 21 of 34; mean k 6.9 per 100) (gate failed: abnormal<-normal) |
| `radgraph_partial` | `-0.00023` | `equivalent (s3) / equivalent (s3)` | pooled: PASS (`lo=0.0301`); normal<-abnormal: PASS (`lo=0.0403`); abnormal<-normal: FAIL (`lo=0.0080`) | `k=10.1`, `gen=84%` | undetermined (dose not reached: min 21 of 34; mean k 6.9 per 100) (gate failed: abnormal<-normal) |
| `green_sig_count` | `+0.00396` | `equivalent (s2) / equivalent (s2)` | pooled: PASS (`lo=0.0746`); normal<-abnormal: PASS (`lo=0.0919`); abnormal<-normal: FAIL (`lo=0.0312`) | `k=10.1`, `gen=84%` | undetermined (dose not reached: min 21 of 34; mean k 6.9 per 100) (gate failed: abnormal<-normal) |

## 4. Type (ii) `e5` (`A1 real` vs `Bt no_image` `c600`, `stripped`) — D-147 Gated
| Metric | Mean Δ | TOST (`models` / `proc`) | Gate (`models` lower vs δ; `k`, `x%` gen) | Certified Verdict (`§7.2a`) |
|---|---:|---|---|---|
| `rougeL_f1` | `-0.00147` | `equivalent (s2) / equivalent (s2)` | PASS (`mean=0.0143`, `lo=0.0113` vs `δ=0.01`; `k=10.1`, `gen=91%`, spec_carried=True) | mean ROUGE-L F1 changes by < δ = 0.01 (positive control: 10.1 injected errors per 100 cases, 91% of them generic normal-statement flips), for these five models and for the procedure (strict tier δ = 0.01 = 0.0025: not within) (a lexical statement only) |
| `radgraph_partial` | `+0.00240` | `equivalent (s3) / equivalent (s3)` | PASS (`mean=0.0422`, `lo=0.0346` vs `δ=0.01`; `k=10.1`, `gen=91%`, spec_carried=True) | mean RadGraph partial reward changes by < δ = 0.01 (positive control: 10.1 injected errors per 100 cases, 91% of them generic normal-statement flips), for these five models and for the procedure (strict tier δ = 0.01 = 0.0025: not within) |
| `green_sig_count` | `+0.01527` | `equivalent (s1) / equivalent (s1)` | PASS (`mean=0.0915`, `lo=0.0719` vs `δ=0.05`; `k=10.1`, `gen=91%`, spec_carried=True) | mean GREEN clinically significant error count changes by < δ = 0.05 (positive control: 10.1 injected errors per 100 cases, 91% of them generic normal-statement flips), for these five models and for the procedure (strict tier δ = 0.05 = 0.02: not within) |

## 5. Official D-255 §7.8 `P1` RadGraph-XL DSP & §7.12 3-Member BH Reliance Family
- **Primary `P1` (`radgraph_partial` DSP, `n = 626`, `G = 419` D-037 groups, `294` changed seed-pairs across `216` cases):** `mean = -0.00032`, `95% D-037 CI = [-0.00187, +0.00115]`, `90% CI = [-0.00163, +0.00091]`, `SE = 0.00077`, `detectable (2.8xSE) = 0.00215`, `p_signflip = 0.6827` (`MC SE = 0.002999`)
- **D-039 donor-cluster bootstrap (`336` donor clusters):** `95% CI = [-0.00197, +0.00127]`
- **Exact within-case donor-vs-placebo swap test (`100000` swaps):** `p_swap = 0.6939` (`MC SE = 0.001457`)
- **Clean-pair supporting row (`n = 319`, `G = 135`):** `mean = -0.00002`, `95% CI = [-0.00202, +0.00196]`
- **Changed seed-pairs sign table (`n = 294`):** DSP `+68 / 0:142 / -84` (cond mean `-0.00336`); DP `+26 / 0:246 / -22` (cond mean `+0.00354`)

### 3-Member Reliance Family (`BH q = 0.10`)
| Cell | Mean | 95% D-037 CI | Raw `p` (`MC SE`) | BH step cut | `p_BH` | Rejected? |
|---|---:|---:|---:|---:|---:|:---:|
| `P1_radgraph_partial_dsp` | `-0.000316` | `[-0.001865, +0.001148]` | `0.6827` (`0.003`) | `0.0667` | `0.7739` | NO |
| `P2_swap_specificity` | `+0.005431` | `[-0.005378, +0.016251]` | `0.3459` (`0.00239`) | `0.0333` | `0.7739` | NO |
| `P3_teacher_forced_dlogp` | `-0.000231` | `[-0.001807, +0.001328]` | `0.7739` (`0.00308`) | `0.1000` | `0.7739` | NO |

- **Official §7.12 Joint Label (Rule 4):** In these 5 image+text models, on this test set, no content-specific response to a wrong X-ray was shown in normal cases (detectable 2.8xSE: P1 0.00215 RadGraph-XL partial points, P2 1.532 pp, P3 0.002232 nats/token).
- **Supporting probability shift sentence:** A wrong X-ray shifted the model's probabilities, but not shown to depend on whether it was abnormal.
- **Linear probe sentence (§7.11):** A linear probe on the tuned connector's output separates abnormal from normal X-rays with AUROC 0.7020 (95% CI 0.6598 to 0.7426), against 0.7022 for the untuned connector (within the seed spread).

