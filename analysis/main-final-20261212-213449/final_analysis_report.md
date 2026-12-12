# Official Stage-T Final Statistical Analysis Report (DRAC Fir)

- **Stage-T driver:** `main-mgent-20261211-115922` (F6 tag `a08ccbfa91e7be2ceccd4d1525946080b18ceeeb`)
- **Stage-V driver:** `main-mgenv-20261210-010525`
- **Test cases:** `N = 962` (`G = 729` D-037 groups; normal = `626`, abnormal = `336`)
- **Resamples:** `n_boot = 10000`, `n_perm = 100000` (D-037 groups)
- **Positive-control gate (D-147):** `not yet run (Step 2 GPU job)` — TOST intervals and p-values below are exact; equivalence certification wording awaits Step 2 D-147.

## 1. Type (i) — A1 `real` vs A1 `no_image` (Pick `c240`, `stripped`)
| Metric | Mean Δ | 95% D-037 CI | `p_models` (Holm) | `p_proc` (Holm) | TOST CI (stud / perc) | Verdict |
|---|---:|---:|---:|---:|---:|---|
| `rougeL_f1` | `+0.01387` | `[+0.00684, +0.02106]` | `6e-05` (`0.00018`) | `0.00628` (`0.01256`) | `[+0.0070, +0.0213]` / `[+0.0068, +0.0211]` | ROUGE-L F1 differed with vs without the image, for these five models and for the procedure |
| `radgraph_partial` | `+0.01533` | `[+0.00753, +0.02351]` | `0.00018` (`0.00036`) | `0.001218` (`0.003654`) | `[+0.0086, +0.0223]` / `[+0.0087, +0.0222]` | RadGraph partial reward differed with vs without the image, for these five models and for the procedure |
| `green_sig_count` | `+0.02830` | `[+0.01176, +0.04537]` | `0.00072` (`0.00074`) | `0.02855` (`0.02855`) | `[+0.0109, +0.0468]` / `[+0.0106, +0.0468]` | GREEN clinically significant error count differed with vs without the image, for these five models and for the procedure |

## 2. Type (ii) — A1 `real` vs Bt `no_image` (Pick `c240`, `stripped`)
| Metric | Mean Δ | 95% D-037 CI | `p_models` (Holm) | `p_proc` (Holm) | TOST CI (stud / perc) | Verdict |
|---|---:|---:|---:|---:|---:|---|
| `rougeL_f1` | `-0.00431` | `[-0.01076, +0.00209]` | `0.5476` (`1`) | `0.5318` (`1`) | `[-0.0109, +0.0022]` / `[-0.0108, +0.0021]` | neither a difference nor a change smaller than δ = 0.01 could be shown (undetermined) |
| `radgraph_partial` | `-0.00465` | `[-0.01298, +0.00366]` | `0.5556` (`1`) | `0.589` (`1`) | `[-0.0117, +0.0024]` / `[-0.0116, +0.0023]` | neither a difference nor a change smaller than δ = 0.01 could be shown (undetermined) |
| `green_sig_count` | `+0.00458` | `[-0.01259, +0.02173]` | `0.7063` (`1`) | `0.7263` (`1`) | `[-0.0136, +0.0230]` / `[-0.0141, +0.0228]` | undetermined: insensitive at δ = 0.05 |

## 3. Medoid — A1 `real` vs A1 `medoid` (Pick `c240`, `stripped`)
| Metric | Mean Δ | 95% D-037 CI | `p_models` (Holm) | `p_proc` (Holm) | TOST CI (stud / perc) | Verdict |
|---|---:|---:|---:|---:|---:|---|
| `rougeL_f1` | `+0.00074` | `[-0.00202, +0.00347]` | `0.5943` (`0.7319`) | `0.5987` (`0.956`) | `[-0.0024, +0.0036]` / `[-0.0022, +0.0037]` | undetermined: insensitive at δ = 0.01 |
| `radgraph_partial` | `-0.00157` | `[-0.00499, +0.00169]` | `0.3659` (`0.7319`) | `0.478` (`0.956`) | `[-0.0053, +0.0016]` / `[-0.0050, +0.0017]` | undetermined: insensitive at δ = 0.01 |
| `green_sig_count` | `+0.00959` | `[-0.00022, +0.02022]` | `0.07122` (`0.3119`) | `0.09296` (`0.4716`) | `[+0.0012, +0.0183]` / `[+0.0012, +0.0184]` | undetermined: insensitive at δ = 0.05 |

## 4. Mismatched §7.4 — A1 `real` vs A1 `opposite_label` (Pick `c240`, `stripped`)
| Metric | Mean Δ | 95% D-037 CI | `p_models` (Holm) | `p_proc` (Holm) | TOST CI (stud / perc) | Verdict |
|---|---:|---:|---:|---:|---:|---|
| `rougeL_f1` | `+0.00101` | `[-0.00192, +0.00391]` | `0.5061` (`1`) | `0.5192` (`1`) | `[-0.0020, +0.0042]` / `[-0.0021, +0.0042]` | undetermined: insensitive at δ = 0.01 |
| `radgraph_partial` | `-0.00023` | `[-0.00389, +0.00346]` | `0.9011` (`1`) | `0.9035` (`1`) | `[-0.0032, +0.0031]` / `[-0.0033, +0.0029]` | undetermined: insensitive at δ = 0.01 |
| `green_sig_count` | `+0.00396` | `[-0.00750, +0.01562]` | `0.5222` (`1`) | `0.4998` (`1`) | `[-0.0077, +0.0153]` / `[-0.0075, +0.0156]` | undetermined: insensitive at δ = 0.05 |

## 5. Type (i) Epoch 5 (`c600`, D-238 §14a, `stripped`)
| Metric | Mean Δ | 95% D-037 CI | `p_models` (Holm) | `p_proc` (Holm) | TOST CI (stud / perc) | Verdict |
|---|---:|---:|---:|---:|---:|---|
| `rougeL_f1` | `+0.01244` | `[+0.00585, +0.01933]` | `0.00014` (`0.00028`) | `0.0003135` (`0.000627`) | `[+0.0058, +0.0191]` / `[+0.0059, +0.0193]` | ROUGE-L F1 differed with vs without the image, for these five models and for the procedure |
| `radgraph_partial` | `+0.01663` | `[+0.00929, +0.02416]` | `2e-05` (`6e-05`) | `1.854e-05` (`6e-05`) | `[+0.0105, +0.0230]` / `[+0.0104, +0.0229]` | RadGraph partial reward differed with vs without the image, for these five models and for the procedure |
| `green_sig_count` | `+0.02031` | `[+0.00020, +0.04068]` | `0.05034` (`0.06362`) | `0.1796` (`0.2143`) | `[-0.0014, +0.0424]` / `[-0.0015, +0.0428]` | undetermined: insensitive at δ = 0.05 |

## 6. Type (ii) Epoch 5 (`c600`, D-238 §14a, `stripped`)
| Metric | Mean Δ | 95% D-037 CI | `p_models` (Holm) | `p_proc` (Holm) | TOST CI (stud / perc) | Verdict |
|---|---:|---:|---:|---:|---:|---|
| `rougeL_f1` | `-0.00147` | `[-0.00831, +0.00542]` | `0.4762` (`0.746`) | `0.6799` (`1`) | `[-0.0084, +0.0052]` / `[-0.0083, +0.0054]` | undetermined: insensitive at δ = 0.01 |
| `radgraph_partial` | `+0.00240` | `[-0.00525, +0.01003]` | `0.373` (`0.746`) | `0.5427` (`1`) | `[-0.0041, +0.0088]` / `[-0.0040, +0.0088]` | undetermined: insensitive at δ = 0.01 |
| `green_sig_count` | `+0.01527` | `[-0.00494, +0.03565]` | `0.03968` (`0.1429`) | `0.145` (`0.4351`) | `[-0.0060, +0.0373]` / `[-0.0063, +0.0376]` | undetermined: insensitive at δ = 0.05 |

## 7. D-255 Image-Reliance Readouts (Exact D-039 Normal Recipients `n = 626`)
- **P1 ROUGE-L DSP (stdlib LCS):** `mean = -0.00090`, 95% D-037 CI `[-0.00207, +0.00016]`, `p = 0.1046` (changed pairs=`294`, cases=`216`)
- **P2 Swap-Specificity (`c_opp - c_same`):** `mean = +0.543 pp`, 95% D-037 CI `[-0.538, +1.625] pp`, `p = 0.3459` (`c_opp=9.39%`, `c_same=8.85%`, `c_medoid=8.59%`)
- **P3 Teacher-Forced dlogP (`ell_same - ell_opp`):** `mean = -0.000231` (`e^x = 0.99977`), 95% D-037 CI `[-0.001807, +0.001328]`, `p = 0.7739` (`drop_opp = +0.002649`, `drop_same = +0.002880`)

