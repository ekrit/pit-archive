# Signal Evaluation — what actually works

_Generated: 2026-12-08T19:15:36.389042+00:00 · mode: from-store · horizon: 63d_

> 20535 feature snapshots across 103 dates → 11397 labeled examples at 63d horizon (pos rate 0.306, 1393 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| pt_upside | -0.3156 | — | -3.652 | 0.62 | -0.4299 | 39 | 7.5% | 0.1260 | 0.5940 |
| annualized_vol | -0.3138 | — | -0.938 | 1.0 | -0.2852 | 63 | -6.2% | 0.1550 | 0.4060 |
| STD_20 | -0.2565 | — | -1.116 | 1.0 | -0.2651 | 63 | -8.5% | 0.2280 | 0.4200 |
| STD_10 | -0.2407 | — | -1.109 | 1.0 | -0.2327 | 63 | 2.9% | 0.2460 | 0.4570 |
| st_msg_count | -0.2374 | — | -1.965 | 0.79 | -0.2130 | 50 | -11.0% | 0.2000 | 0.3630 |
| analyst_count | 0.2314 | — | 2.691 | 0.62 | 0.2259 | 39 | -1.3% | 0.3420 | 0.4170 |
| STD_60 | -0.2227 | — | -0.824 | 1.0 | -0.2346 | 63 | -8.6% | 0.2240 | 0.3740 |
| STD_5 | -0.2043 | — | -0.97 | 1.0 | -0.1911 | 63 | 4.2% | 0.2630 | 0.5460 |
| KLEN | -0.1902 | — | -0.868 | 1.0 | -0.1520 | 63 | 15.2% | 0.2780 | 0.7440 |
| MIN_20 | 0.1883 | — | 0.954 | 1.0 | 0.2026 | 63 | 6.4% | 0.3780 | 0.3420 |
| pct_off_52w_high | 0.1816 | — | 0.785 | 1.0 | 0.2651 | 63 | -10.6% | 0.3020 | 0.4420 |
| MIN_60 | 0.1720 | — | 1.108 | 1.0 | 0.1752 | 63 | 3.8% | 0.3940 | 0.2700 |
| MIN_10 | 0.1561 | — | 0.805 | 1.0 | 0.1274 | 63 | 0.0% | 0.3490 | 0.4000 |
| CORR_60 | -0.1360 | — | -1.72 | 1.0 | -0.1169 | 63 | -9.3% | 0.2410 | 0.4310 |
| KUP | -0.1251 | — | -0.762 | 1.0 | -0.0945 | 63 | 3.2% | 0.2740 | 0.7540 |
| MAX_60 | -0.1170 | — | -0.508 | 1.0 | -0.2458 | 63 | -0.9% | 0.2270 | 0.3640 |
| CORR_20 | -0.1165 | — | -1.047 | 1.0 | -0.0995 | 63 | -1.4% | 0.2560 | 0.4770 |
| MIN_5 | 0.1135 | — | 0.521 | 1.0 | 0.0754 | 63 | -5.2% | 0.3330 | 0.4980 |
| eps_rev_vs_price | -0.1118 | — | -1.273 | 0.62 | -0.1254 | 39 | -7.6% | 0.1080 | 0.5350 |
| SUMP_20 | -0.1054 | — | -0.839 | 1.0 | -0.0705 | 63 | -5.0% | 0.2530 | 0.4730 |
| ret_63d | 0.1026 | — | 0.532 | 1.0 | 0.1749 | 63 | 6.5% | 0.3130 | 0.4660 |
| MAX_5 | -0.1010 | — | -0.433 | 1.0 | -0.1501 | 63 | -5.1% | 0.2550 | 0.4850 |
| rsi_14 | -0.0990 | — | -0.641 | 0.79 | -0.0429 | 50 | -2.4% | 0.2310 | 0.5380 |
| CORR_10 | -0.0940 | — | -0.691 | 1.0 | -0.0826 | 63 | -2.7% | 0.2900 | 0.5310 |
| CORR_5 | -0.0923 | — | -0.621 | 1.0 | -0.0854 | 63 | 0.1% | 0.2760 | 0.6490 |
| MAX_10 | -0.0889 | — | -0.434 | 1.0 | -0.1728 | 63 | -4.6% | 0.2600 | 0.4260 |
| KLOW | -0.0877 | — | -0.57 | 1.0 | -0.0815 | 63 | 9.8% | 0.2830 | 0.7860 |
| SUMP_10 | -0.0861 | — | -0.57 | 1.0 | -0.0464 | 63 | -2.3% | 0.2490 | 0.5130 |
| news_count | -0.0831 | — | -0.833 | 0.76 | -0.0724 | 48 | 0.4% | 0.2530 | 0.5080 |
| ROC_10 | 0.0826 | — | 0.536 | 1.0 | -0.0029 | 63 | 8.2% | 0.2850 | 0.4200 |
| CNTP_60 | 0.0821 | — | 0.376 | 1.0 | 0.1115 | 63 | -0.9% | 0.3440 | 0.3920 |
| ROC_20 | 0.0770 | — | 0.616 | 1.0 | -0.0526 | 63 | 3.6% | 0.2650 | 0.4100 |
| ret_21d | -0.0750 | — | -0.583 | 1.0 | — | 63 | 0.1% | 0.2310 | 0.4490 |
| ROC_60 | -0.0747 | — | -0.391 | 1.0 | -0.1667 | 63 | -4.4% | 0.2090 | 0.3560 |
| CNTP_10 | -0.0733 | — | -0.616 | 1.0 | -0.0406 | 63 | -4.9% | 0.2450 | 0.4790 |
| MAX_20 | -0.0729 | — | -0.417 | 1.0 | -0.2283 | 63 | 1.8% | 0.2360 | 0.4050 |
| MA_20 | 0.0706 | — | 0.432 | 1.0 | -0.0320 | 63 | -3.1% | 0.2740 | 0.3860 |
| pct_above_52w_low | -0.0696 | — | -0.364 | 1.0 | -0.0251 | 63 | -4.7% | 0.3150 | 0.4140 |
| CNTP_20 | -0.0696 | — | -0.568 | 1.0 | -0.0330 | 63 | -8.2% | 0.2580 | 0.4320 |
| RSV_20 | -0.0660 | — | -0.423 | 1.0 | -0.0216 | 63 | -0.3% | 0.2590 | 0.6090 |
| MA_10 | 0.0515 | — | 0.271 | 1.0 | -0.0203 | 63 | -3.7% | 0.2820 | 0.4150 |
| news_sentiment | 0.0513 | — | 0.745 | 0.76 | 0.0530 | 48 | -2.2% | 0.3190 | 0.6110 |
| ret_5d | -0.0462 | — | -0.214 | 1.0 | 0.0152 | 63 | 2.8% | 0.2430 | 0.6260 |
| ROC_5 | 0.0462 | — | 0.214 | 1.0 | -0.0202 | 63 | -2.8% | 0.2860 | 0.4710 |
| eps_rev_90d | -0.0446 | — | -0.293 | 0.62 | -0.0031 | 39 | -22.4% | 0.1280 | 0.5640 |
| SUMP_60 | 0.0445 | — | 0.249 | 1.0 | 0.0987 | 63 | -1.6% | 0.3090 | 0.4340 |
| volume_spike_ratio | 0.0443 | — | 0.445 | 1.0 | 0.0618 | 63 | 0.7% | 0.3110 | 0.4890 |
| VMA_5 | 0.0442 | — | 0.333 | 1.0 | 0.0429 | 63 | -10.1% | 0.2720 | 0.6410 |
| st_trending | -0.0420 | — | -0.514 | 0.79 | -0.0014 | 50 | 2.7% | 0.2790 | 0.5460 |
| st_sentiment | -0.0414 | — | -0.456 | 0.79 | -0.0358 | 50 | 4.6% | 0.3150 | 0.6440 |
| SUMP_5 | -0.0394 | — | -0.2 | 1.0 | -0.0069 | 63 | 11.0% | 0.2840 | 0.5960 |
| CNTP_5 | -0.0387 | — | -0.234 | 1.0 | -0.0105 | 63 | -1.7% | 0.2690 | 0.5720 |
| RSV_10 | -0.0362 | — | -0.201 | 1.0 | 0.0050 | 63 | 3.6% | 0.2770 | 0.6940 |
| VMA_10 | 0.0340 | — | 0.235 | 1.0 | 0.0270 | 63 | -14.8% | 0.2740 | 0.6030 |
| RSV_60 | -0.0313 | — | -0.192 | 1.0 | 0.0235 | 63 | -3.5% | 0.2860 | 0.5080 |
| MA_60 | 0.0302 | — | 0.179 | 1.0 | -0.1071 | 63 | -1.4% | 0.2640 | 0.3670 |
| MA_5 | 0.0245 | — | 0.101 | 1.0 | -0.0241 | 63 | -12.6% | 0.2690 | 0.5010 |
| VMA_20 | 0.0201 | — | 0.142 | 1.0 | 0.0116 | 63 | -13.1% | 0.2760 | 0.5840 |
| KMID | -0.0189 | — | -0.104 | 1.0 | 0.0089 | 63 | 14.6% | 0.2800 | 0.8620 |
| eps_rev_30d | -0.0159 | — | -0.148 | 0.62 | 0.0044 | 39 | -29.5% | 0.2000 | 0.5650 |
| wiki_views_7d | -0.0144 | — | -0.169 | 1.0 | 0.0080 | 63 | -12.1% | 0.3060 | 0.3390 |
| KMID2 | -0.0114 | — | -0.065 | 1.0 | 0.0033 | 63 | 2.5% | 0.2990 | 0.8700 |
| VMA_60 | 0.0113 | — | 0.084 | 1.0 | -0.0013 | 63 | -8.1% | 0.2730 | 0.5660 |
| eps_rev_breadth | -0.0105 | — | -0.073 | 0.62 | 0.0154 | 39 | 0.0% | 0.2100 | 0.6470 |
| short_vol_ratio | -0.0075 | — | -0.103 | 1.0 | -0.0034 | 63 | 2.4% | 0.3360 | 0.6290 |
| RSV_5 | -0.0070 | — | -0.033 | 1.0 | 0.0242 | 63 | 4.1% | 0.2800 | 0.7560 |
| composite_score | 0.0037 | — | 0.031 | 0.79 | — | 50 | -9.5% | 0.2530 | 0.5450 |
| KSFT | -0.0021 | — | -0.012 | 1.0 | 0.0184 | 63 | 20.5% | 0.2840 | 0.8710 |
| wiki_spike_ratio | -0.0012 | — | -0.018 | 1.0 | -0.0022 | 63 | -0.9% | 0.2910 | 0.6210 |
| reddit_mentions | — | — | — | — | — | 0 | -10.1% | 0.2540 | 0.4180 |
| reddit_sentiment | — | — | — | — | — | 0 | -10.1% | 0.2540 | 0.4180 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| ret_21d | -0.0231 | -0.0750 | 0.3854 |
| ROC_20 | 0.0289 | 0.0770 | -0.3644 |
| SUMP_20 | -0.0371 | -0.1054 | 0.3603 |
| MAX_60 | -0.0373 | -0.1170 | -0.3229 |
| pt_upside | -0.1274 | -0.3156 | — |
| annualized_vol | -0.1674 | -0.3138 | -0.2531 |
| MA_60 | 0.0319 | 0.0302 | -0.2968 |
| RSV_60 | -0.0398 | -0.0313 | 0.2765 |
| CNTP_20 | -0.0013 | -0.0696 | 0.2689 |
| STD_20 | -0.1329 | -0.2565 | -0.2245 |
| MAX_20 | -0.0364 | -0.0729 | -0.2555 |
| STD_10 | -0.1224 | -0.2407 | -0.2528 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 35359
embargo_days: 2
n_oos: 2936
oos_auc: 0.3856
oos_ic: -0.3017
oos_top_quintile_hit_rate: 0.143
oos_decile_spread: -0.1341
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
