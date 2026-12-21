# Signal Evaluation — what actually works

_Generated: 2026-12-21T16:14:17.583803+00:00 · mode: from-store · horizon: 63d_

> 22916 feature snapshots across 113 dates → 13293 labeled examples at 63d horizon (pos rate 0.3029, 1518 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3065 | — | -0.978 | 1.14 | -0.2803 | 72 | -5.2% | 0.1610 | 0.4150 |
| pt_upside | -0.2802 | — | -2.528 | 0.76 | -0.3652 | 48 | 5.5% | 0.1570 | 0.5740 |
| STD_20 | -0.2586 | — | -1.196 | 1.14 | -0.2612 | 72 | -7.0% | 0.2270 | 0.4220 |
| STD_10 | -0.2401 | — | -1.165 | 1.14 | -0.2284 | 72 | 3.2% | 0.2500 | 0.4510 |
| STD_60 | -0.2273 | — | -0.896 | 1.14 | -0.2307 | 72 | -6.8% | 0.2220 | 0.3910 |
| st_msg_count | -0.2246 | — | -1.873 | 0.94 | -0.2007 | 59 | -14.0% | 0.2030 | 0.3650 |
| analyst_count | 0.2149 | — | 2.477 | 0.76 | 0.2046 | 48 | 1.5% | 0.3260 | 0.3970 |
| STD_5 | -0.2012 | — | -1.009 | 1.14 | -0.1860 | 72 | 2.9% | 0.2610 | 0.5530 |
| KLEN | -0.1824 | — | -0.882 | 1.14 | -0.1459 | 72 | 12.9% | 0.2840 | 0.7530 |
| pct_off_52w_high | 0.1780 | — | 0.818 | 1.14 | 0.2472 | 72 | -9.8% | 0.2980 | 0.4420 |
| MIN_20 | 0.1696 | — | 0.876 | 1.14 | 0.1960 | 72 | 5.9% | 0.3610 | 0.3590 |
| MIN_60 | 0.1661 | — | 1.12 | 1.14 | 0.1856 | 72 | 3.6% | 0.3860 | 0.2820 |
| MIN_10 | 0.1434 | — | 0.766 | 1.14 | 0.1233 | 72 | -0.4% | 0.3380 | 0.4210 |
| CORR_60 | -0.1289 | — | -1.549 | 1.14 | -0.1183 | 72 | -10.6% | 0.2440 | 0.4440 |
| KUP | -0.1257 | — | -0.812 | 1.14 | -0.0963 | 72 | 0.5% | 0.2700 | 0.7590 |
| MAX_60 | -0.1238 | — | -0.567 | 1.14 | -0.2328 | 72 | 0.8% | 0.2300 | 0.3770 |
| MAX_5 | -0.1101 | — | -0.499 | 1.14 | -0.1494 | 72 | -7.6% | 0.2500 | 0.4810 |
| MIN_5 | 0.1056 | — | 0.509 | 1.14 | 0.0737 | 72 | -4.6% | 0.3280 | 0.5100 |
| CORR_20 | -0.1036 | — | -0.943 | 1.14 | -0.0944 | 72 | -1.1% | 0.2560 | 0.4890 |
| MAX_10 | -0.1033 | — | -0.523 | 1.14 | -0.1734 | 72 | -9.4% | 0.2530 | 0.4190 |
| eps_rev_vs_price | -0.0908 | — | -1.031 | 0.76 | -0.0993 | 48 | -5.6% | 0.1350 | 0.5220 |
| MAX_20 | -0.0899 | — | -0.517 | 1.14 | -0.2252 | 72 | 2.1% | 0.2370 | 0.4080 |
| ret_63d | 0.0897 | — | 0.486 | 1.14 | 0.1389 | 72 | 3.8% | 0.3070 | 0.4730 |
| KLOW | -0.0882 | — | -0.588 | 1.14 | -0.0796 | 72 | 8.0% | 0.2880 | 0.7840 |
| CNTP_60 | 0.0797 | — | 0.386 | 1.14 | 0.1009 | 72 | -2.3% | 0.3330 | 0.3900 |
| SUMP_20 | -0.0766 | — | -0.534 | 1.14 | -0.0543 | 72 | -5.3% | 0.2590 | 0.4750 |
| CORR_10 | -0.0760 | — | -0.566 | 1.14 | -0.0707 | 72 | -2.5% | 0.2900 | 0.5470 |
| CORR_5 | -0.0755 | — | -0.52 | 1.14 | -0.0710 | 72 | 0.4% | 0.2880 | 0.6650 |
| news_count | -0.0738 | — | -0.758 | 0.9 | -0.0652 | 57 | -1.1% | 0.2530 | 0.5010 |
| pct_above_52w_low | -0.0679 | — | -0.375 | 1.14 | -0.0447 | 72 | -5.4% | 0.3190 | 0.4290 |
| ROC_60 | -0.0638 | — | -0.345 | 1.14 | -0.1369 | 72 | -2.7% | 0.2270 | 0.3670 |
| rsi_14 | -0.0589 | — | -0.335 | 0.94 | -0.0217 | 59 | -2.9% | 0.2440 | 0.5310 |
| SUMP_10 | -0.0552 | — | -0.327 | 1.14 | -0.0288 | 72 | -2.5% | 0.2530 | 0.5150 |
| ROC_10 | 0.0515 | — | 0.3 | 1.14 | -0.0196 | 72 | 4.1% | 0.2740 | 0.4150 |
| ret_21d | -0.0509 | — | -0.362 | 1.14 | — | 72 | -1.9% | 0.2380 | 0.4560 |
| ROC_20 | 0.0508 | — | 0.362 | 1.14 | -0.0680 | 72 | 4.9% | 0.2620 | 0.4140 |
| eps_rev_90d | -0.0504 | — | -0.358 | 0.76 | -0.0117 | 48 | -17.9% | 0.1360 | 0.5460 |
| news_sentiment | 0.0475 | — | 0.67 | 0.9 | 0.0471 | 57 | -2.9% | 0.3140 | 0.6170 |
| st_trending | -0.0471 | — | -0.551 | 0.94 | 0.0076 | 59 | -5.2% | 0.2600 | 0.5360 |
| CNTP_10 | -0.0445 | — | -0.317 | 1.14 | -0.0221 | 72 | -6.3% | 0.2590 | 0.4780 |
| st_sentiment | -0.0439 | — | -0.474 | 0.94 | -0.0423 | 59 | 1.8% | 0.3040 | 0.6450 |
| MA_20 | 0.0414 | — | 0.234 | 1.14 | -0.0472 | 72 | -1.7% | 0.2560 | 0.3870 |
| RSV_20 | -0.0399 | — | -0.24 | 1.14 | -0.0127 | 72 | -0.6% | 0.2610 | 0.6160 |
| CNTP_20 | -0.0384 | — | -0.27 | 1.14 | -0.0092 | 72 | -9.6% | 0.2620 | 0.4330 |
| volume_spike_ratio | 0.0349 | — | 0.348 | 1.14 | 0.0556 | 72 | 0.6% | 0.3070 | 0.4920 |
| VMA_5 | 0.0342 | — | 0.262 | 1.14 | 0.0334 | 72 | -8.8% | 0.2640 | 0.6460 |
| SUMP_60 | 0.0311 | — | 0.179 | 1.14 | 0.0669 | 72 | -4.4% | 0.3030 | 0.4430 |
| VMA_10 | 0.0286 | — | 0.2 | 1.14 | 0.0221 | 72 | -13.8% | 0.2650 | 0.6060 |
| MA_10 | 0.0260 | — | 0.132 | 1.14 | -0.0322 | 72 | -1.6% | 0.2620 | 0.4080 |
| ret_5d | -0.0227 | — | -0.105 | 1.14 | 0.0260 | 72 | 4.5% | 0.2540 | 0.6470 |
| ROC_5 | 0.0227 | — | 0.105 | 1.14 | -0.0311 | 72 | -4.5% | 0.2720 | 0.4590 |
| CNTP_5 | -0.0225 | — | -0.133 | 1.14 | -0.0037 | 72 | 4.6% | 0.2690 | 0.5830 |
| RSV_60 | -0.0215 | — | -0.136 | 1.14 | 0.0119 | 72 | -4.9% | 0.2820 | 0.5080 |
| SUMP_5 | -0.0207 | — | -0.106 | 1.14 | 0.0012 | 72 | 12.3% | 0.2880 | 0.6090 |
| KMID | -0.0204 | — | -0.115 | 1.14 | 0.0030 | 72 | 12.6% | 0.2880 | 0.8710 |
| VMA_20 | 0.0200 | — | 0.144 | 1.14 | 0.0110 | 72 | -12.8% | 0.2720 | 0.5900 |
| eps_rev_30d | -0.0197 | — | -0.192 | 0.76 | -0.0126 | 48 | -25.3% | 0.1970 | 0.5470 |
| RSV_10 | -0.0157 | — | -0.087 | 1.14 | 0.0121 | 72 | 3.9% | 0.2780 | 0.7050 |
| wiki_views_7d | -0.0151 | — | -0.188 | 1.14 | 0.0193 | 72 | -8.8% | 0.3110 | 0.3470 |
| MA_60 | 0.0146 | — | 0.088 | 1.14 | -0.0993 | 72 | 0.3% | 0.2640 | 0.3750 |
| eps_rev_breadth | -0.0115 | — | -0.087 | 0.76 | 0.0050 | 48 | 2.4% | 0.2060 | 0.6380 |
| short_vol_ratio | -0.0110 | — | -0.143 | 1.14 | -0.0079 | 72 | 3.2% | 0.3350 | 0.6420 |
| KMID2 | -0.0108 | — | -0.063 | 1.14 | 0.0005 | 72 | 2.3% | 0.3030 | 0.8790 |
| VMA_60 | 0.0096 | — | 0.073 | 1.14 | -0.0022 | 72 | -7.9% | 0.2640 | 0.5770 |
| wiki_spike_ratio | -0.0093 | — | -0.136 | 1.14 | -0.0092 | 72 | -1.3% | 0.2830 | 0.6290 |
| MA_5 | 0.0085 | — | 0.036 | 1.14 | -0.0297 | 72 | -11.4% | 0.2580 | 0.4960 |
| RSV_5 | 0.0066 | — | 0.032 | 1.14 | 0.0282 | 72 | 4.2% | 0.2850 | 0.7690 |
| composite_score | -0.0021 | — | -0.018 | 0.94 | — | 59 | -10.9% | 0.2600 | 0.5380 |
| KSFT | -0.0018 | — | -0.01 | 1.14 | 0.0159 | 72 | 19.5% | 0.2910 | 0.8780 |
| reddit_mentions | — | — | — | — | — | 0 | 1.6% | 0.2840 | 0.4170 |
| reddit_sentiment | — | — | — | — | — | 0 | 1.6% | 0.2840 | 0.4170 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| annualized_vol | -0.1371 | -0.3065 | -0.3288 |
| pt_upside | -0.0919 | -0.2802 | -0.3179 |
| MAX_60 | -0.0264 | -0.1238 | -0.3143 |
| STD_60 | -0.0879 | -0.2273 | -0.2990 |
| STD_20 | -0.1147 | -0.2586 | -0.2884 |
| STD_10 | -0.1034 | -0.2401 | -0.2764 |
| analyst_count | 0.1059 | 0.2149 | 0.2690 |
| st_msg_count | -0.0951 | -0.2246 | -0.2517 |
| STD_5 | -0.0760 | -0.2012 | -0.2415 |
| KLEN | -0.0954 | -0.1824 | -0.2376 |
| MA_60 | 0.0360 | 0.0146 | -0.2348 |
| RSV_60 | -0.0408 | -0.0215 | 0.2282 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 36428
embargo_days: 2
n_oos: 4832
oos_auc: 0.4495
oos_ic: -0.1819
oos_top_quintile_hit_rate: 0.207
oos_decile_spread: -0.0466
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
