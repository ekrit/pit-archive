# Signal Evaluation — what actually works

_Generated: 2026-12-02T08:25:46.289780+00:00 · mode: from-store · horizon: 63d_

> 19607 feature snapshots across 99 dates → 10381 labeled examples at 63d horizon (pos rate 0.3137, 1315 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| pt_upside | -0.3265 | — | -3.931 | 0.54 | -0.4301 | 34 | 11.7% | 0.1300 | 0.6100 |
| annualized_vol | -0.2907 | — | -0.86 | 0.92 | -0.2620 | 58 | -3.2% | 0.1610 | 0.4050 |
| analyst_count | 0.2484 | — | 3.003 | 0.54 | 0.2421 | 34 | -2.6% | 0.3530 | 0.4400 |
| STD_20 | -0.2376 | — | -1.036 | 0.92 | -0.2487 | 58 | -6.3% | 0.2380 | 0.4150 |
| STD_10 | -0.2223 | — | -1.032 | 0.92 | -0.2171 | 58 | 6.2% | 0.2590 | 0.4490 |
| st_msg_count | -0.2175 | — | -2.0 | 0.71 | -0.1926 | 45 | -9.0% | 0.2190 | 0.3650 |
| STD_60 | -0.2103 | — | -0.758 | 0.92 | -0.2219 | 58 | -7.5% | 0.2230 | 0.3670 |
| MIN_20 | 0.1911 | — | 0.956 | 0.92 | 0.1983 | 58 | 6.2% | 0.3980 | 0.3360 |
| KLEN | -0.1820 | — | -0.815 | 0.92 | -0.1463 | 58 | 15.3% | 0.2750 | 0.7360 |
| STD_5 | -0.1819 | — | -0.893 | 0.92 | -0.1737 | 58 | 7.0% | 0.2780 | 0.5390 |
| MIN_10 | 0.1762 | — | 0.956 | 0.92 | 0.1470 | 58 | 0.2% | 0.3730 | 0.3940 |
| pct_off_52w_high | 0.1719 | — | 0.72 | 0.92 | 0.2499 | 58 | -13.8% | 0.3040 | 0.4380 |
| MIN_60 | 0.1664 | — | 1.053 | 0.92 | 0.1670 | 58 | 3.6% | 0.4080 | 0.2660 |
| MIN_5 | 0.1362 | — | 0.661 | 0.92 | 0.0981 | 58 | -4.8% | 0.3560 | 0.4880 |
| CORR_60 | -0.1361 | — | -1.684 | 0.92 | -0.1163 | 58 | -9.3% | 0.2460 | 0.4150 |
| KUP | -0.1135 | — | -0.712 | 0.92 | -0.0832 | 58 | 4.1% | 0.2780 | 0.7450 |
| MAX_60 | -0.1123 | — | -0.47 | 0.92 | -0.2336 | 58 | 0.0% | 0.2320 | 0.3600 |
| rsi_14 | -0.1112 | — | -0.785 | 0.71 | -0.0621 | 45 | -2.5% | 0.2330 | 0.5510 |
| SUMP_10 | -0.1084 | — | -0.827 | 0.92 | -0.0756 | 58 | -3.4% | 0.2440 | 0.5150 |
| CORR_20 | -0.1075 | — | -0.993 | 0.92 | -0.0874 | 58 | -6.3% | 0.2630 | 0.4730 |
| ret_63d | 0.1066 | — | 0.534 | 0.92 | 0.1779 | 58 | 7.1% | 0.3210 | 0.4630 |
| SUMP_20 | -0.1012 | — | -0.787 | 0.92 | -0.0653 | 58 | -4.3% | 0.2620 | 0.4720 |
| ROC_10 | 0.1004 | — | 0.699 | 0.92 | 0.0192 | 58 | 9.9% | 0.3010 | 0.4230 |
| eps_rev_vs_price | -0.1002 | — | -1.139 | 0.54 | -0.1164 | 34 | -7.4% | 0.1080 | 0.5470 |
| CNTP_60 | 0.0911 | — | 0.405 | 0.92 | 0.1173 | 58 | -1.0% | 0.3600 | 0.3870 |
| CNTP_10 | -0.0909 | — | -0.904 | 0.92 | -0.0616 | 58 | -5.7% | 0.2360 | 0.4770 |
| ROC_60 | -0.0862 | — | -0.447 | 0.92 | -0.1789 | 58 | -6.0% | 0.2090 | 0.3570 |
| MA_20 | 0.0823 | — | 0.527 | 0.92 | -0.0115 | 58 | -2.6% | 0.2900 | 0.3810 |
| RSV_20 | -0.0816 | — | -0.571 | 0.92 | -0.0458 | 58 | -1.4% | 0.2570 | 0.6090 |
| MA_10 | 0.0813 | — | 0.498 | 0.92 | 0.0115 | 58 | -1.9% | 0.3030 | 0.4120 |
| ret_5d | -0.0766 | — | -0.403 | 0.92 | -0.0163 | 58 | 0.5% | 0.2400 | 0.6250 |
| ROC_5 | 0.0766 | — | 0.403 | 0.92 | 0.0112 | 58 | -0.5% | 0.3110 | 0.4670 |
| KLOW | -0.0760 | — | -0.501 | 0.92 | -0.0684 | 58 | 12.0% | 0.2870 | 0.7800 |
| SUMP_5 | -0.0735 | — | -0.459 | 0.92 | -0.0428 | 58 | 11.9% | 0.2740 | 0.5980 |
| ret_21d | -0.0725 | — | -0.553 | 0.92 | — | 58 | 0.7% | 0.2320 | 0.4460 |
| ROC_20 | 0.0710 | — | 0.554 | 0.92 | -0.0596 | 58 | 3.1% | 0.2790 | 0.4030 |
| RSV_10 | -0.0708 | — | -0.519 | 0.92 | -0.0322 | 58 | 1.4% | 0.2630 | 0.6950 |
| CNTP_5 | -0.0693 | — | -0.534 | 0.92 | -0.0419 | 58 | -6.1% | 0.2600 | 0.5700 |
| CORR_10 | -0.0677 | — | -0.68 | 0.92 | -0.0546 | 58 | -1.4% | 0.3040 | 0.5310 |
| CORR_5 | -0.0671 | — | -0.542 | 0.92 | -0.0579 | 58 | 1.2% | 0.2850 | 0.6510 |
| CNTP_20 | -0.0640 | — | -0.514 | 0.92 | -0.0294 | 58 | -8.5% | 0.2660 | 0.4310 |
| pct_above_52w_low | -0.0632 | — | -0.322 | 0.92 | -0.0179 | 58 | -4.9% | 0.3190 | 0.4100 |
| MAX_5 | -0.0619 | — | -0.313 | 0.92 | -0.1152 | 58 | -0.8% | 0.2780 | 0.4850 |
| news_sentiment | 0.0618 | — | 0.987 | 0.68 | 0.0622 | 43 | -2.9% | 0.3280 | 0.6180 |
| MA_5 | 0.0618 | — | 0.292 | 0.92 | 0.0142 | 58 | -10.7% | 0.2940 | 0.5050 |
| news_count | -0.0595 | — | -0.751 | 0.68 | -0.0490 | 43 | 2.9% | 0.2810 | 0.5150 |
| MAX_10 | -0.0555 | — | -0.32 | 0.92 | -0.1429 | 58 | -1.6% | 0.2790 | 0.4210 |
| MAX_20 | -0.0542 | — | -0.33 | 0.92 | -0.2098 | 58 | 3.8% | 0.2460 | 0.3980 |
| SUMP_60 | 0.0541 | — | 0.298 | 0.92 | 0.1094 | 58 | -0.7% | 0.3180 | 0.4240 |
| volume_spike_ratio | 0.0495 | — | 0.497 | 0.92 | 0.0631 | 58 | 1.2% | 0.3220 | 0.4900 |
| RSV_5 | -0.0452 | — | -0.264 | 0.92 | -0.0148 | 58 | 1.9% | 0.2710 | 0.7530 |
| st_sentiment | -0.0425 | — | -0.448 | 0.71 | -0.0372 | 45 | 4.2% | 0.3180 | 0.6490 |
| KMID | -0.0396 | — | -0.239 | 0.92 | -0.0136 | 58 | 14.7% | 0.2730 | 0.8590 |
| st_trending | -0.0361 | — | -0.45 | 0.71 | 0.0012 | 45 | -6.7% | 0.2910 | 0.5440 |
| KMID2 | -0.0340 | — | -0.219 | 0.92 | -0.0189 | 58 | 0.4% | 0.2950 | 0.8690 |
| RSV_60 | -0.0326 | — | -0.194 | 0.92 | 0.0198 | 58 | -4.3% | 0.2940 | 0.5050 |
| VMA_5 | 0.0282 | — | 0.243 | 0.92 | 0.0278 | 58 | -9.4% | 0.3170 | 0.6480 |
| composite_score | 0.0273 | — | 0.272 | 0.71 | — | 45 | -8.8% | 0.2680 | 0.5520 |
| MA_60 | 0.0261 | — | 0.152 | 0.92 | -0.1090 | 58 | -2.1% | 0.2760 | 0.3650 |
| KSFT | -0.0217 | — | -0.131 | 0.92 | -0.0018 | 58 | 22.1% | 0.2770 | 0.8640 |
| short_vol_ratio | -0.0135 | — | -0.185 | 0.92 | -0.0091 | 58 | 2.1% | 0.3390 | 0.6250 |
| VMA_10 | 0.0132 | — | 0.106 | 0.92 | 0.0071 | 58 | -14.1% | 0.3120 | 0.6070 |
| eps_rev_90d | -0.0112 | — | -0.084 | 0.54 | 0.0157 | 34 | -22.2% | 0.1410 | 0.5850 |
| eps_rev_breadth | 0.0092 | — | 0.065 | 0.54 | 0.0298 | 34 | 6.5% | 0.2110 | 0.6560 |
| VMA_60 | -0.0074 | — | -0.063 | 0.92 | -0.0187 | 58 | -2.1% | 0.3130 | 0.5670 |
| eps_rev_30d | 0.0034 | — | 0.033 | 0.54 | 0.0022 | 34 | -32.5% | 0.2010 | 0.5730 |
| wiki_views_7d | -0.0032 | — | -0.041 | 0.92 | 0.0207 | 58 | -12.3% | 0.3190 | 0.3350 |
| wiki_spike_ratio | 0.0023 | — | 0.034 | 0.92 | 0.0008 | 58 | -0.9% | 0.3000 | 0.6220 |
| VMA_20 | -0.0009 | — | -0.008 | 0.92 | -0.0086 | 58 | -6.8% | 0.3180 | 0.5870 |
| reddit_mentions | — | — | — | — | — | 0 | -7.3% | 0.2830 | 0.4180 |
| reddit_sentiment | — | — | — | — | — | 0 | -7.3% | 0.2830 | 0.4180 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| ret_21d | -0.0270 | -0.0725 | 0.4229 |
| ROC_20 | 0.0324 | 0.0710 | -0.4016 |
| SUMP_20 | -0.0383 | -0.1012 | 0.3807 |
| pt_upside | -0.1292 | -0.3265 | — |
| MAX_20 | -0.0370 | -0.0542 | -0.2945 |
| annualized_vol | -0.1719 | -0.2907 | -0.2192 |
| MAX_60 | -0.0347 | -0.1123 | -0.2831 |
| MA_20 | 0.0276 | 0.0823 | -0.2748 |
| MA_60 | 0.0381 | 0.0261 | -0.2677 |
| rsi_14 | -0.0151 | -0.1112 | 0.2634 |
| CNTP_20 | -0.0055 | -0.0640 | 0.2588 |
| RSV_20 | -0.0211 | -0.0816 | 0.2587 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 34543
embargo_days: 2
n_oos: 1920
oos_auc: 0.3855
oos_ic: -0.2841
oos_top_quintile_hit_rate: 0.18
oos_decile_spread: -0.0976
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
