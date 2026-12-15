# Signal Evaluation — what actually works

_Generated: 2026-12-15T12:29:35.590967+00:00 · mode: from-store · horizon: 63d_

> 21757 feature snapshots across 108 dates → 12105 labeled examples at 63d horizon (pos rate 0.299, 1452 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3204 | — | -0.984 | 1.06 | -0.2931 | 67 | -7.3% | 0.1500 | 0.4120 |
| pt_upside | -0.3035 | — | -3.2 | 0.68 | -0.4105 | 43 | 6.5% | 0.1250 | 0.5920 |
| STD_20 | -0.2662 | — | -1.178 | 1.06 | -0.2730 | 67 | -9.8% | 0.2200 | 0.4240 |
| STD_10 | -0.2526 | — | -1.169 | 1.06 | -0.2437 | 67 | 0.9% | 0.2340 | 0.4590 |
| st_msg_count | -0.2379 | — | -2.012 | 0.86 | -0.2140 | 54 | -13.1% | 0.1920 | 0.3690 |
| STD_60 | -0.2321 | — | -0.877 | 1.06 | -0.2430 | 67 | -9.3% | 0.2180 | 0.3890 |
| analyst_count | 0.2180 | — | 2.325 | 0.68 | 0.2113 | 43 | -0.5% | 0.3240 | 0.4280 |
| STD_5 | -0.2147 | — | -1.03 | 1.06 | -0.2007 | 67 | 2.6% | 0.2520 | 0.5470 |
| KLEN | -0.1925 | — | -0.9 | 1.06 | -0.1551 | 67 | 13.2% | 0.2680 | 0.7450 |
| pct_off_52w_high | 0.1872 | — | 0.826 | 1.06 | 0.2701 | 67 | -8.8% | 0.2940 | 0.4490 |
| MIN_20 | 0.1791 | — | 0.909 | 1.06 | 0.1972 | 67 | 5.9% | 0.3690 | 0.3560 |
| MIN_60 | 0.1737 | — | 1.136 | 1.06 | 0.1839 | 67 | 3.6% | 0.3900 | 0.2800 |
| MIN_10 | 0.1459 | — | 0.75 | 1.06 | 0.1191 | 67 | 0.3% | 0.3390 | 0.4110 |
| CORR_60 | -0.1397 | — | -1.772 | 1.06 | -0.1256 | 67 | -9.3% | 0.2380 | 0.4360 |
| KUP | -0.1255 | — | -0.781 | 1.06 | -0.0931 | 67 | 3.4% | 0.2710 | 0.7570 |
| MAX_60 | -0.1252 | — | -0.549 | 1.06 | -0.2522 | 67 | -1.7% | 0.2180 | 0.3760 |
| MAX_5 | -0.1181 | — | -0.5 | 1.06 | -0.1650 | 67 | -11.3% | 0.2410 | 0.4850 |
| MAX_10 | -0.1089 | — | -0.509 | 1.06 | -0.1893 | 67 | -12.4% | 0.2450 | 0.4280 |
| CORR_20 | -0.1065 | — | -0.935 | 1.06 | -0.0921 | 67 | -1.3% | 0.2520 | 0.4850 |
| MIN_5 | 0.1057 | — | 0.488 | 1.06 | 0.0685 | 67 | -4.8% | 0.3270 | 0.5080 |
| eps_rev_vs_price | -0.0998 | — | -1.144 | 0.68 | -0.1101 | 43 | -6.9% | 0.1060 | 0.5400 |
| ret_63d | 0.0974 | — | 0.515 | 1.06 | 0.1618 | 67 | 6.6% | 0.3060 | 0.4690 |
| KLOW | -0.0937 | — | -0.618 | 1.06 | -0.0871 | 67 | 9.1% | 0.2720 | 0.7850 |
| SUMP_20 | -0.0935 | — | -0.691 | 1.06 | -0.0595 | 67 | -4.5% | 0.2520 | 0.4750 |
| MAX_20 | -0.0907 | — | -0.488 | 1.06 | -0.2412 | 67 | -0.3% | 0.2260 | 0.4120 |
| news_count | -0.0817 | — | -0.828 | 0.83 | -0.0723 | 52 | -0.9% | 0.2420 | 0.5120 |
| CNTP_60 | 0.0813 | — | 0.379 | 1.06 | 0.1092 | 67 | 0.2% | 0.3360 | 0.3960 |
| CORR_10 | -0.0788 | — | -0.559 | 1.06 | -0.0694 | 67 | -1.7% | 0.2930 | 0.5420 |
| rsi_14 | -0.0745 | — | -0.423 | 0.86 | -0.0191 | 54 | -0.8% | 0.2380 | 0.5400 |
| CORR_5 | -0.0740 | — | -0.474 | 1.06 | -0.0683 | 67 | 1.5% | 0.2860 | 0.6580 |
| ROC_60 | -0.0717 | — | -0.377 | 1.06 | -0.1599 | 67 | -5.1% | 0.2080 | 0.3680 |
| pct_above_52w_low | -0.0703 | — | -0.375 | 1.06 | -0.0358 | 67 | -4.4% | 0.3070 | 0.4230 |
| ret_21d | -0.0650 | — | -0.478 | 1.06 | — | 67 | 1.1% | 0.2320 | 0.4510 |
| ROC_20 | 0.0647 | — | 0.475 | 1.06 | -0.0677 | 67 | 2.4% | 0.2570 | 0.4220 |
| SUMP_10 | -0.0636 | — | -0.366 | 1.06 | -0.0250 | 67 | -0.5% | 0.2480 | 0.5170 |
| ROC_10 | 0.0609 | — | 0.346 | 1.06 | -0.0237 | 67 | 6.7% | 0.2730 | 0.4240 |
| CNTP_20 | -0.0597 | — | -0.465 | 1.06 | -0.0243 | 67 | -8.6% | 0.2450 | 0.4340 |
| CNTP_10 | -0.0520 | — | -0.36 | 1.06 | -0.0212 | 67 | -3.4% | 0.2590 | 0.4810 |
| news_sentiment | 0.0495 | — | 0.691 | 0.83 | 0.0510 | 52 | -1.4% | 0.3090 | 0.6170 |
| MA_20 | 0.0493 | — | 0.268 | 1.06 | -0.0549 | 67 | -4.8% | 0.2610 | 0.3930 |
| RSV_20 | -0.0473 | — | -0.272 | 1.06 | -0.0052 | 67 | 0.5% | 0.2600 | 0.6160 |
| eps_rev_90d | -0.0471 | — | -0.325 | 0.68 | -0.0078 | 43 | -19.4% | 0.1220 | 0.5650 |
| st_trending | -0.0456 | — | -0.54 | 0.86 | -0.0005 | 54 | 0.1% | 0.2700 | 0.5490 |
| VMA_5 | 0.0412 | — | 0.326 | 1.06 | 0.0397 | 67 | -10.3% | 0.2620 | 0.6460 |
| st_sentiment | -0.0392 | — | -0.432 | 0.86 | -0.0350 | 54 | 4.1% | 0.3050 | 0.6440 |
| SUMP_60 | 0.0389 | — | 0.218 | 1.06 | 0.0868 | 67 | -1.4% | 0.3000 | 0.4410 |
| VMA_10 | 0.0357 | — | 0.257 | 1.06 | 0.0278 | 67 | -14.7% | 0.2600 | 0.6020 |
| volume_spike_ratio | 0.0338 | — | 0.321 | 1.06 | 0.0548 | 67 | 0.7% | 0.3090 | 0.4920 |
| MA_10 | 0.0270 | — | 0.128 | 1.06 | -0.0435 | 67 | -5.6% | 0.2570 | 0.4150 |
| RSV_60 | -0.0257 | — | -0.156 | 1.06 | 0.0232 | 67 | -2.9% | 0.2820 | 0.5110 |
| VMA_20 | 0.0254 | — | 0.184 | 1.06 | 0.0163 | 67 | -12.9% | 0.2640 | 0.5860 |
| eps_rev_30d | -0.0216 | — | -0.204 | 0.68 | -0.0027 | 43 | -27.3% | 0.1980 | 0.5630 |
| MA_60 | 0.0216 | — | 0.126 | 1.06 | -0.1111 | 67 | -2.1% | 0.2590 | 0.3780 |
| ret_5d | -0.0209 | — | -0.089 | 1.06 | 0.0393 | 67 | 5.3% | 0.2500 | 0.6350 |
| ROC_5 | 0.0209 | — | 0.089 | 1.06 | -0.0439 | 67 | -5.3% | 0.2660 | 0.4670 |
| eps_rev_breadth | -0.0205 | — | -0.146 | 0.68 | 0.0018 | 43 | 3.4% | 0.1970 | 0.6520 |
| KMID | -0.0200 | — | -0.108 | 1.06 | 0.0076 | 67 | 13.8% | 0.2780 | 0.8670 |
| CNTP_5 | -0.0174 | — | -0.095 | 1.06 | 0.0080 | 67 | 3.0% | 0.2730 | 0.5750 |
| SUMP_5 | -0.0164 | — | -0.077 | 1.06 | 0.0139 | 67 | 14.2% | 0.2860 | 0.6020 |
| wiki_views_7d | -0.0162 | — | -0.195 | 1.06 | 0.0129 | 67 | -12.4% | 0.3040 | 0.3500 |
| RSV_10 | -0.0160 | — | -0.082 | 1.06 | 0.0230 | 67 | 4.4% | 0.2770 | 0.7000 |
| VMA_60 | 0.0154 | — | 0.118 | 1.06 | 0.0026 | 67 | -8.2% | 0.2590 | 0.5740 |
| RSV_5 | 0.0106 | — | 0.049 | 1.06 | 0.0402 | 67 | 4.7% | 0.2820 | 0.7640 |
| KMID2 | -0.0098 | — | -0.055 | 1.06 | 0.0044 | 67 | 2.6% | 0.2960 | 0.8740 |
| MA_5 | 0.0045 | — | 0.018 | 1.06 | -0.0436 | 67 | -13.8% | 0.2490 | 0.5000 |
| composite_score | -0.0039 | — | -0.032 | 0.86 | — | 54 | -9.7% | 0.2480 | 0.5450 |
| wiki_spike_ratio | -0.0039 | — | -0.058 | 1.06 | -0.0042 | 67 | -1.2% | 0.2840 | 0.6240 |
| KSFT | -0.0032 | — | -0.017 | 1.06 | 0.0169 | 67 | 19.5% | 0.2770 | 0.8750 |
| short_vol_ratio | 0.0011 | — | 0.013 | 1.06 | 0.0052 | 67 | 2.5% | 0.3320 | 0.6380 |
| reddit_mentions | — | — | — | — | — | 0 | -9.2% | 0.2150 | 0.4270 |
| reddit_sentiment | — | — | — | — | — | 0 | -9.2% | 0.2150 | 0.4270 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| MAX_60 | -0.0396 | -0.1252 | -0.3404 |
| ret_21d | -0.0184 | -0.0650 | 0.3272 |
| annualized_vol | -0.1622 | -0.3204 | -0.2917 |
| SUMP_20 | -0.0313 | -0.0935 | 0.3106 |
| ROC_20 | 0.0243 | 0.0647 | -0.3052 |
| pt_upside | -0.1148 | -0.3035 | — |
| MA_60 | 0.0283 | 0.0216 | -0.3007 |
| STD_60 | -0.1058 | -0.2321 | -0.2916 |
| RSV_60 | -0.0350 | -0.0257 | 0.2793 |
| STD_20 | -0.1321 | -0.2662 | -0.2729 |
| STD_10 | -0.1227 | -0.2526 | -0.2694 |
| st_msg_count | -0.1147 | -0.2379 | -0.2654 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 35595
embargo_days: 2
n_oos: 3644
oos_auc: 0.3994
oos_ic: -0.2997
oos_top_quintile_hit_rate: 0.154
oos_decile_spread: -0.1416
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
