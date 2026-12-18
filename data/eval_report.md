# Signal Evaluation — what actually works

_Generated: 2026-12-18T13:28:48.395778+00:00 · mode: from-store · horizon: 63d_

> 22481 feature snapshots across 111 dates → 12891 labeled examples at 63d horizon (pos rate 0.2994, 1489 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3098 | — | -0.976 | 1.11 | -0.2827 | 70 | -5.3% | 0.1590 | 0.4130 |
| pt_upside | -0.2901 | — | -2.883 | 0.73 | -0.3786 | 46 | 8.8% | 0.1500 | 0.5790 |
| STD_20 | -0.2612 | — | -1.195 | 1.11 | -0.2637 | 70 | -7.3% | 0.2240 | 0.4230 |
| STD_10 | -0.2446 | — | -1.181 | 1.11 | -0.2337 | 70 | 2.9% | 0.2440 | 0.4540 |
| st_msg_count | -0.2356 | — | -2.1 | 0.9 | -0.2115 | 57 | -13.9% | 0.1960 | 0.3650 |
| STD_60 | -0.2283 | — | -0.887 | 1.11 | -0.2309 | 70 | -6.8% | 0.2220 | 0.3890 |
| analyst_count | 0.2169 | — | 2.495 | 0.73 | 0.2065 | 46 | 0.8% | 0.3180 | 0.4020 |
| STD_5 | -0.2052 | — | -1.022 | 1.11 | -0.1910 | 70 | 3.0% | 0.2570 | 0.5480 |
| KLEN | -0.1858 | — | -0.89 | 1.11 | -0.1487 | 70 | 13.4% | 0.2790 | 0.7470 |
| pct_off_52w_high | 0.1817 | — | 0.826 | 1.11 | 0.2547 | 70 | -10.1% | 0.2940 | 0.4390 |
| MIN_20 | 0.1717 | — | 0.875 | 1.11 | 0.1948 | 70 | 5.8% | 0.3600 | 0.3530 |
| MIN_60 | 0.1665 | — | 1.106 | 1.11 | 0.1825 | 70 | 3.7% | 0.3840 | 0.2750 |
| MIN_10 | 0.1436 | — | 0.753 | 1.11 | 0.1206 | 70 | -0.6% | 0.3350 | 0.4140 |
| CORR_60 | -0.1341 | — | -1.685 | 1.11 | -0.1232 | 70 | -10.8% | 0.2410 | 0.4400 |
| KUP | -0.1261 | — | -0.803 | 1.11 | -0.0957 | 70 | 0.9% | 0.2690 | 0.7590 |
| MAX_60 | -0.1247 | — | -0.563 | 1.11 | -0.2365 | 70 | 0.4% | 0.2270 | 0.3760 |
| MAX_5 | -0.1146 | — | -0.513 | 1.11 | -0.1575 | 70 | -8.1% | 0.2430 | 0.4820 |
| MAX_10 | -0.1067 | — | -0.533 | 1.11 | -0.1805 | 70 | -10.7% | 0.2460 | 0.4220 |
| MIN_5 | 0.1060 | — | 0.504 | 1.11 | 0.0712 | 70 | -5.1% | 0.3270 | 0.5030 |
| CORR_20 | -0.1031 | — | -0.919 | 1.11 | -0.0921 | 70 | -0.8% | 0.2540 | 0.4860 |
| KLOW | -0.0954 | — | -0.645 | 1.11 | -0.0870 | 70 | 7.5% | 0.2770 | 0.7820 |
| eps_rev_vs_price | -0.0950 | — | -1.124 | 0.73 | -0.1050 | 46 | -5.8% | 0.1240 | 0.5270 |
| ret_63d | 0.0921 | — | 0.494 | 1.11 | 0.1446 | 70 | 4.2% | 0.3050 | 0.4680 |
| MAX_20 | -0.0910 | — | -0.516 | 1.11 | -0.2296 | 70 | 1.7% | 0.2330 | 0.4110 |
| CNTP_60 | 0.0810 | — | 0.387 | 1.11 | 0.1031 | 70 | -1.9% | 0.3310 | 0.3870 |
| news_count | -0.0806 | — | -0.857 | 0.87 | -0.0721 | 55 | -1.6% | 0.2420 | 0.5010 |
| SUMP_20 | -0.0799 | — | -0.552 | 1.11 | -0.0532 | 70 | -5.3% | 0.2540 | 0.4680 |
| CORR_10 | -0.0749 | — | -0.549 | 1.11 | -0.0675 | 70 | -2.2% | 0.2910 | 0.5440 |
| CORR_5 | -0.0739 | — | -0.502 | 1.11 | -0.0681 | 70 | 0.8% | 0.2850 | 0.6600 |
| ROC_60 | -0.0663 | — | -0.355 | 1.11 | -0.1418 | 70 | -2.6% | 0.2180 | 0.3640 |
| pct_above_52w_low | -0.0657 | — | -0.357 | 1.11 | -0.0400 | 70 | -5.3% | 0.3170 | 0.4230 |
| rsi_14 | -0.0625 | — | -0.351 | 0.9 | -0.0202 | 57 | -2.6% | 0.2410 | 0.5270 |
| SUMP_10 | -0.0561 | — | -0.328 | 1.11 | -0.0252 | 70 | -2.2% | 0.2510 | 0.5110 |
| ret_21d | -0.0539 | — | -0.38 | 1.11 | — | 70 | -1.5% | 0.2380 | 0.4480 |
| ROC_20 | 0.0539 | — | 0.382 | 1.11 | -0.0666 | 70 | 4.3% | 0.2560 | 0.4160 |
| ROC_10 | 0.0526 | — | 0.302 | 1.11 | -0.0234 | 70 | 8.0% | 0.2680 | 0.4200 |
| news_sentiment | 0.0507 | — | 0.713 | 0.87 | 0.0503 | 55 | -2.4% | 0.3140 | 0.6160 |
| eps_rev_90d | -0.0501 | — | -0.35 | 0.73 | -0.0138 | 46 | -18.7% | 0.1290 | 0.5500 |
| st_trending | -0.0498 | — | -0.577 | 0.9 | 0.0060 | 57 | -6.1% | 0.2580 | 0.5440 |
| st_sentiment | -0.0478 | — | -0.531 | 0.9 | -0.0458 | 57 | 2.2% | 0.2990 | 0.6430 |
| CNTP_10 | -0.0457 | — | -0.323 | 1.11 | -0.0207 | 70 | -4.8% | 0.2550 | 0.4750 |
| CNTP_20 | -0.0426 | — | -0.3 | 1.11 | -0.0121 | 70 | -8.6% | 0.2600 | 0.4290 |
| MA_20 | 0.0425 | — | 0.237 | 1.11 | -0.0515 | 70 | -2.9% | 0.2550 | 0.3900 |
| RSV_20 | -0.0411 | — | -0.243 | 1.11 | -0.0090 | 70 | -0.3% | 0.2590 | 0.6090 |
| VMA_5 | 0.0367 | — | 0.281 | 1.11 | 0.0357 | 70 | -8.7% | 0.2630 | 0.6460 |
| SUMP_60 | 0.0332 | — | 0.188 | 1.11 | 0.0713 | 70 | -4.3% | 0.3020 | 0.4380 |
| volume_spike_ratio | 0.0331 | — | 0.325 | 1.11 | 0.0540 | 70 | 0.5% | 0.3040 | 0.4900 |
| VMA_10 | 0.0319 | — | 0.226 | 1.11 | 0.0250 | 70 | -13.8% | 0.2580 | 0.6050 |
| MA_10 | 0.0240 | — | 0.12 | 1.11 | -0.0391 | 70 | -2.9% | 0.2560 | 0.4090 |
| VMA_20 | 0.0236 | — | 0.171 | 1.11 | 0.0141 | 70 | -12.9% | 0.2640 | 0.5880 |
| RSV_60 | -0.0213 | — | -0.132 | 1.11 | 0.0167 | 70 | -4.5% | 0.2810 | 0.5040 |
| ret_5d | -0.0205 | — | -0.093 | 1.11 | 0.0334 | 70 | 5.5% | 0.2550 | 0.6380 |
| ROC_5 | 0.0205 | — | 0.093 | 1.11 | -0.0384 | 70 | -5.5% | 0.2640 | 0.4590 |
| CNTP_5 | -0.0196 | — | -0.114 | 1.11 | 0.0016 | 70 | 6.0% | 0.2710 | 0.5770 |
| eps_rev_30d | -0.0188 | — | -0.179 | 0.73 | -0.0143 | 46 | -26.1% | 0.1960 | 0.5490 |
| SUMP_5 | -0.0178 | — | -0.089 | 1.11 | 0.0074 | 70 | 13.0% | 0.2890 | 0.6030 |
| KMID | -0.0165 | — | -0.092 | 1.11 | 0.0090 | 70 | 13.0% | 0.2890 | 0.8680 |
| MA_60 | 0.0158 | — | 0.093 | 1.11 | -0.1014 | 70 | -0.2% | 0.2570 | 0.3750 |
| wiki_views_7d | -0.0157 | — | -0.193 | 1.11 | 0.0180 | 70 | -9.0% | 0.3050 | 0.3450 |
| RSV_10 | -0.0141 | — | -0.077 | 1.11 | 0.0175 | 70 | 4.1% | 0.2750 | 0.6990 |
| VMA_60 | 0.0132 | — | 0.1 | 1.11 | 0.0011 | 70 | -7.9% | 0.2590 | 0.5740 |
| eps_rev_breadth | -0.0105 | — | -0.078 | 0.73 | 0.0067 | 46 | 4.3% | 0.2160 | 0.6370 |
| wiki_spike_ratio | -0.0091 | — | -0.13 | 1.11 | -0.0096 | 70 | -1.4% | 0.2810 | 0.6270 |
| RSV_5 | 0.0088 | — | 0.043 | 1.11 | 0.0334 | 70 | 4.5% | 0.2820 | 0.7630 |
| short_vol_ratio | -0.0082 | — | -0.111 | 1.11 | -0.0046 | 70 | 3.4% | 0.3360 | 0.6400 |
| KMID2 | -0.0069 | — | -0.04 | 1.11 | 0.0052 | 70 | 2.6% | 0.3000 | 0.8750 |
| composite_score | -0.0061 | — | -0.051 | 0.9 | — | 57 | -11.2% | 0.2510 | 0.5370 |
| MA_5 | 0.0051 | — | 0.021 | 1.11 | -0.0372 | 70 | -12.6% | 0.2510 | 0.4950 |
| KSFT | 0.0004 | — | 0.002 | 1.11 | 0.0199 | 70 | 19.9% | 0.2890 | 0.8750 |
| reddit_mentions | — | — | — | — | — | 0 | -0.9% | 0.2460 | 0.4230 |
| reddit_sentiment | — | — | — | — | — | 0 | -0.9% | 0.2460 | 0.4230 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| pt_upside | -0.1034 | -0.2901 | -0.3389 |
| MAX_60 | -0.0324 | -0.1247 | -0.3234 |
| annualized_vol | -0.1469 | -0.3098 | -0.3150 |
| STD_60 | -0.0956 | -0.2283 | -0.2914 |
| STD_20 | -0.1243 | -0.2612 | -0.2802 |
| analyst_count | 0.1081 | 0.2169 | 0.2766 |
| STD_10 | -0.1133 | -0.2446 | -0.2697 |
| ret_21d | -0.0219 | -0.0539 | 0.2594 |
| MA_60 | 0.0326 | 0.0158 | -0.2576 |
| st_msg_count | -0.1074 | -0.2356 | -0.2575 |
| SUMP_20 | -0.0311 | -0.0799 | 0.2551 |
| RSV_60 | -0.0381 | -0.0213 | 0.2515 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 36411
embargo_days: 2
n_oos: 4428
oos_auc: 0.4378
oos_ic: -0.222
oos_top_quintile_hit_rate: 0.178
oos_decile_spread: -0.0512
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
