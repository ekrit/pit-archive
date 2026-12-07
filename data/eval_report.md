# Signal Evaluation — what actually works

_Generated: 2026-12-07T20:18:30.070079+00:00 · mode: from-store · horizon: 63d_

> 20252 feature snapshots across 102 dates → 11184 labeled examples at 63d horizon (pos rate 0.3071, 1383 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| pt_upside | -0.3138 | — | -3.523 | 0.6 | -0.4282 | 38 | 8.5% | 0.1270 | 0.5990 |
| annualized_vol | -0.3112 | — | -0.924 | 0.98 | -0.2823 | 62 | -5.8% | 0.1560 | 0.4060 |
| STD_20 | -0.2523 | — | -1.101 | 0.98 | -0.2614 | 62 | -8.4% | 0.2300 | 0.4200 |
| STD_10 | -0.2363 | — | -1.095 | 0.98 | -0.2291 | 62 | 3.7% | 0.2490 | 0.4560 |
| st_msg_count | -0.2351 | — | -1.948 | 0.78 | -0.2098 | 49 | -12.8% | 0.2030 | 0.3660 |
| analyst_count | 0.2340 | — | 2.731 | 0.6 | 0.2285 | 38 | -1.9% | 0.3470 | 0.4220 |
| STD_60 | -0.2203 | — | -0.811 | 0.98 | -0.2322 | 62 | -8.4% | 0.2240 | 0.3740 |
| STD_5 | -0.2017 | — | -0.953 | 0.98 | -0.1891 | 62 | 4.3% | 0.2660 | 0.5460 |
| MIN_20 | 0.1930 | — | 0.979 | 0.98 | 0.2078 | 62 | 6.7% | 0.3840 | 0.3430 |
| KLEN | -0.1896 | — | -0.86 | 0.98 | -0.1509 | 62 | 15.6% | 0.2770 | 0.7430 |
| pct_off_52w_high | 0.1784 | — | 0.768 | 0.98 | 0.2616 | 62 | -11.3% | 0.3050 | 0.4420 |
| MIN_60 | 0.1736 | — | 1.102 | 0.98 | 0.1767 | 62 | 4.0% | 0.3980 | 0.2710 |
| MIN_10 | 0.1627 | — | 0.86 | 0.98 | 0.1330 | 62 | 0.0% | 0.3570 | 0.4000 |
| CORR_60 | -0.1353 | — | -1.705 | 0.98 | -0.1161 | 62 | -9.3% | 0.2430 | 0.4290 |
| KUP | -0.1214 | — | -0.75 | 0.98 | -0.0904 | 62 | 3.5% | 0.2750 | 0.7520 |
| MIN_5 | 0.1198 | — | 0.561 | 0.98 | 0.0818 | 62 | -4.8% | 0.3380 | 0.4970 |
| MAX_60 | -0.1144 | — | -0.494 | 0.98 | -0.2420 | 62 | -0.4% | 0.2270 | 0.3640 |
| CORR_20 | -0.1127 | — | -1.031 | 0.98 | -0.0955 | 62 | -1.2% | 0.2570 | 0.4780 |
| eps_rev_vs_price | -0.1083 | — | -1.248 | 0.6 | -0.1233 | 38 | -7.4% | 0.1080 | 0.5370 |
| rsi_14 | -0.1066 | — | -0.719 | 0.78 | -0.0532 | 49 | -3.1% | 0.2300 | 0.5400 |
| SUMP_20 | -0.1066 | — | -0.838 | 0.98 | -0.0724 | 62 | -4.8% | 0.2560 | 0.4750 |
| ret_63d | 0.1025 | — | 0.526 | 0.98 | 0.1746 | 62 | 6.4% | 0.3140 | 0.4680 |
| SUMP_10 | -0.0932 | — | -0.655 | 0.98 | -0.0547 | 62 | -2.8% | 0.2460 | 0.5150 |
| MAX_5 | -0.0924 | — | -0.409 | 0.98 | -0.1421 | 62 | -3.8% | 0.2600 | 0.4880 |
| ROC_10 | 0.0887 | — | 0.6 | 0.98 | 0.0042 | 62 | 8.7% | 0.2890 | 0.4220 |
| CORR_10 | -0.0872 | — | -0.685 | 0.98 | -0.0756 | 62 | -2.5% | 0.2950 | 0.5330 |
| CORR_5 | -0.0862 | — | -0.604 | 0.98 | -0.0789 | 62 | 0.4% | 0.2800 | 0.6510 |
| KLOW | -0.0834 | — | -0.551 | 0.98 | -0.0771 | 62 | 10.9% | 0.2850 | 0.7860 |
| CNTP_60 | 0.0823 | — | 0.374 | 0.98 | 0.1114 | 62 | -0.4% | 0.3490 | 0.3920 |
| MAX_10 | -0.0809 | — | -0.411 | 0.98 | -0.1656 | 62 | -3.4% | 0.2630 | 0.4280 |
| news_count | -0.0793 | — | -0.817 | 0.75 | -0.0683 | 47 | 0.7% | 0.2560 | 0.5090 |
| CNTP_10 | -0.0789 | — | -0.707 | 0.98 | -0.0468 | 62 | -6.1% | 0.2520 | 0.4790 |
| ROC_20 | 0.0771 | — | 0.609 | 0.98 | -0.0520 | 62 | 3.4% | 0.2660 | 0.4090 |
| MA_20 | 0.0769 | — | 0.488 | 0.98 | -0.0235 | 62 | -2.5% | 0.2780 | 0.3870 |
| ROC_60 | -0.0755 | — | -0.391 | 0.98 | -0.1674 | 62 | -4.7% | 0.2090 | 0.3560 |
| ret_21d | -0.0751 | — | -0.577 | 0.98 | — | 62 | 0.4% | 0.2320 | 0.4500 |
| RSV_20 | -0.0730 | — | -0.489 | 0.98 | -0.0300 | 62 | -0.9% | 0.2590 | 0.6100 |
| pct_above_52w_low | -0.0704 | — | -0.364 | 0.98 | -0.0249 | 62 | -4.9% | 0.3170 | 0.4140 |
| CNTP_20 | -0.0699 | — | -0.563 | 0.98 | -0.0337 | 62 | -8.3% | 0.2630 | 0.4320 |
| MAX_20 | -0.0664 | — | -0.392 | 0.98 | -0.2228 | 62 | 2.4% | 0.2380 | 0.4050 |
| MA_10 | 0.0598 | — | 0.33 | 0.98 | -0.0109 | 62 | -2.6% | 0.2850 | 0.4170 |
| ret_5d | -0.0555 | — | -0.27 | 0.98 | 0.0050 | 62 | 1.6% | 0.2390 | 0.6240 |
| ROC_5 | 0.0555 | — | 0.27 | 0.98 | -0.0102 | 62 | -1.6% | 0.2930 | 0.4720 |
| news_sentiment | 0.0537 | — | 0.796 | 0.75 | 0.0555 | 47 | -2.4% | 0.3210 | 0.6130 |
| SUMP_5 | -0.0485 | — | -0.262 | 0.98 | -0.0161 | 62 | 9.6% | 0.2800 | 0.5970 |
| volume_spike_ratio | 0.0475 | — | 0.483 | 0.98 | 0.0629 | 62 | 1.1% | 0.3120 | 0.4900 |
| CNTP_5 | -0.0469 | — | -0.305 | 0.98 | -0.0188 | 62 | -1.3% | 0.2650 | 0.5720 |
| SUMP_60 | 0.0449 | — | 0.248 | 0.98 | 0.0992 | 62 | -1.6% | 0.3100 | 0.4330 |
| RSV_10 | -0.0445 | — | -0.263 | 0.98 | -0.0037 | 62 | 2.8% | 0.2740 | 0.6940 |
| VMA_5 | 0.0414 | — | 0.316 | 0.98 | 0.0403 | 62 | -10.5% | 0.2780 | 0.6410 |
| st_trending | -0.0412 | — | -0.501 | 0.78 | -0.0037 | 49 | 3.3% | 0.2760 | 0.5470 |
| st_sentiment | -0.0408 | — | -0.445 | 0.78 | -0.0357 | 49 | 5.1% | 0.3170 | 0.6440 |
| eps_rev_90d | -0.0404 | — | -0.266 | 0.6 | -0.0013 | 38 | -22.2% | 0.1300 | 0.5660 |
| RSV_60 | -0.0342 | — | -0.208 | 0.98 | 0.0202 | 62 | -4.0% | 0.2880 | 0.5090 |
| MA_5 | 0.0335 | — | 0.144 | 0.98 | -0.0146 | 62 | -11.7% | 0.2740 | 0.5060 |
| MA_60 | 0.0325 | — | 0.191 | 0.98 | -0.1033 | 62 | -1.6% | 0.2670 | 0.3670 |
| VMA_10 | 0.0306 | — | 0.214 | 0.98 | 0.0236 | 62 | -15.4% | 0.2780 | 0.6030 |
| KMID | -0.0188 | — | -0.104 | 0.98 | 0.0093 | 62 | 14.9% | 0.2790 | 0.8610 |
| VMA_20 | 0.0160 | — | 0.116 | 0.98 | 0.0075 | 62 | -13.8% | 0.2860 | 0.5840 |
| RSV_5 | -0.0158 | — | -0.078 | 0.98 | 0.0155 | 62 | 3.3% | 0.2770 | 0.7550 |
| wiki_views_7d | -0.0136 | — | -0.159 | 0.98 | 0.0083 | 62 | -4.0% | 0.3060 | 0.3370 |
| eps_rev_30d | -0.0128 | — | -0.12 | 0.6 | 0.0029 | 38 | -30.0% | 0.1960 | 0.5690 |
| KMID2 | -0.0123 | — | -0.07 | 0.98 | 0.0025 | 62 | 1.8% | 0.2970 | 0.8690 |
| short_vol_ratio | -0.0104 | — | -0.145 | 0.98 | -0.0064 | 62 | 1.8% | 0.3360 | 0.6280 |
| composite_score | 0.0078 | — | 0.066 | 0.78 | — | 49 | -9.2% | 0.2540 | 0.5480 |
| VMA_60 | 0.0072 | — | 0.055 | 0.98 | -0.0052 | 62 | -8.8% | 0.2750 | 0.5660 |
| eps_rev_breadth | -0.0060 | — | -0.042 | 0.6 | 0.0203 | 38 | -0.0% | 0.1890 | 0.6480 |
| KSFT | -0.0017 | — | -0.01 | 0.98 | 0.0191 | 62 | 20.9% | 0.2830 | 0.8690 |
| wiki_spike_ratio | -0.0014 | — | -0.02 | 0.98 | -0.0027 | 62 | -1.0% | 0.2890 | 0.6200 |
| reddit_mentions | — | — | — | — | — | 0 | -11.3% | 0.2610 | 0.4190 |
| reddit_sentiment | — | — | — | — | — | 0 | -11.3% | 0.2610 | 0.4190 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| ret_21d | -0.0217 | -0.0751 | 0.3935 |
| ROC_20 | 0.0274 | 0.0771 | -0.3754 |
| SUMP_20 | -0.0357 | -0.1066 | 0.3690 |
| MAX_60 | -0.0390 | -0.1144 | -0.3139 |
| pt_upside | -0.1304 | -0.3138 | — |
| annualized_vol | -0.1719 | -0.3112 | -0.2453 |
| MA_60 | 0.0306 | 0.0325 | -0.2909 |
| RSV_60 | -0.0387 | -0.0342 | 0.2678 |
| CNTP_20 | -0.0004 | -0.0699 | 0.2637 |
| MAX_20 | -0.0389 | -0.0664 | -0.2534 |
| STD_20 | -0.1362 | -0.2523 | -0.2125 |
| STD_10 | -0.1247 | -0.2363 | -0.2426 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 35153
embargo_days: 2
n_oos: 2720
oos_auc: 0.3707
oos_ic: -0.3136
oos_top_quintile_hit_rate: 0.154
oos_decile_spread: -0.1275
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
