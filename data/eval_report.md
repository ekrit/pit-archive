# Signal Evaluation — what actually works

_Generated: 2026-12-04T19:34:05.631766+00:00 · mode: from-store · horizon: 63d_

> 20038 feature snapshots across 101 dates → 10967 labeled examples at 63d horizon (pos rate 0.3091, 1367 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| pt_upside | -0.3129 | — | -3.392 | 0.59 | -0.4279 | 37 | 9.5% | 0.1270 | 0.6000 |
| annualized_vol | -0.3068 | — | -0.908 | 0.97 | -0.2772 | 61 | -5.3% | 0.1570 | 0.4040 |
| STD_20 | -0.2485 | — | -1.085 | 0.97 | -0.2581 | 61 | -7.9% | 0.2330 | 0.4170 |
| analyst_count | 0.2423 | — | 2.967 | 0.59 | 0.2376 | 37 | -1.8% | 0.3590 | 0.4230 |
| STD_10 | -0.2339 | — | -1.078 | 0.97 | -0.2268 | 61 | 4.2% | 0.2540 | 0.4530 |
| st_msg_count | -0.2311 | — | -1.948 | 0.76 | -0.2061 | 48 | -14.5% | 0.2090 | 0.3620 |
| STD_60 | -0.2185 | — | -0.799 | 0.97 | -0.2303 | 61 | -8.1% | 0.2240 | 0.3700 |
| STD_5 | -0.1980 | — | -0.936 | 0.97 | -0.1852 | 61 | 5.0% | 0.2700 | 0.5420 |
| MIN_20 | 0.1958 | — | 0.997 | 0.97 | 0.2070 | 61 | 6.9% | 0.3890 | 0.3390 |
| KLEN | -0.1902 | — | -0.856 | 0.97 | -0.1507 | 61 | 15.1% | 0.2760 | 0.7400 |
| pct_off_52w_high | 0.1755 | — | 0.752 | 0.97 | 0.2579 | 61 | -12.2% | 0.3050 | 0.4410 |
| MIN_60 | 0.1752 | — | 1.096 | 0.97 | 0.1760 | 61 | 4.3% | 0.4030 | 0.2690 |
| MIN_10 | 0.1700 | — | 0.931 | 0.97 | 0.1390 | 61 | 0.4% | 0.3620 | 0.3970 |
| CORR_60 | -0.1352 | — | -1.708 | 0.97 | -0.1155 | 61 | -9.4% | 0.2430 | 0.4230 |
| MIN_5 | 0.1289 | — | 0.629 | 0.97 | 0.0900 | 61 | -4.6% | 0.3430 | 0.4950 |
| KUP | -0.1224 | — | -0.748 | 0.97 | -0.0905 | 61 | 3.5% | 0.2750 | 0.7500 |
| rsi_14 | -0.1125 | — | -0.803 | 0.76 | -0.0586 | 48 | -3.5% | 0.2290 | 0.5410 |
| MAX_60 | -0.1115 | — | -0.479 | 0.97 | -0.2394 | 61 | 0.0% | 0.2300 | 0.3610 |
| CORR_20 | -0.1111 | — | -1.03 | 0.97 | -0.0938 | 61 | -1.1% | 0.2590 | 0.4750 |
| SUMP_20 | -0.1072 | — | -0.835 | 0.97 | -0.0683 | 61 | -4.8% | 0.2580 | 0.4750 |
| eps_rev_vs_price | -0.1048 | — | -1.23 | 0.59 | -0.1207 | 37 | -7.5% | 0.1090 | 0.5350 |
| ret_63d | 0.1011 | — | 0.512 | 0.97 | 0.1741 | 61 | 6.3% | 0.3130 | 0.4660 |
| SUMP_10 | -0.0993 | — | -0.734 | 0.97 | -0.0608 | 61 | -3.3% | 0.2440 | 0.5150 |
| ROC_10 | 0.0937 | — | 0.653 | 0.97 | 0.0078 | 61 | 9.3% | 0.2900 | 0.4200 |
| CNTP_10 | -0.0850 | — | -0.817 | 0.97 | -0.0524 | 61 | -7.0% | 0.2470 | 0.4780 |
| MAX_5 | -0.0836 | — | -0.386 | 0.97 | -0.1342 | 61 | -2.7% | 0.2650 | 0.4860 |
| CNTP_60 | 0.0825 | — | 0.371 | 0.97 | 0.1124 | 61 | -0.4% | 0.3520 | 0.3900 |
| MA_20 | 0.0824 | — | 0.54 | 0.97 | -0.0179 | 61 | -2.3% | 0.2810 | 0.3850 |
| KLOW | -0.0808 | — | -0.536 | 0.97 | -0.0740 | 61 | 11.1% | 0.2820 | 0.7850 |
| CORR_10 | -0.0804 | — | -0.693 | 0.97 | -0.0685 | 61 | -2.1% | 0.2960 | 0.5310 |
| CORR_5 | -0.0796 | — | -0.594 | 0.97 | -0.0721 | 61 | 0.5% | 0.2810 | 0.6500 |
| RSV_20 | -0.0793 | — | -0.562 | 0.97 | -0.0370 | 61 | -1.4% | 0.2560 | 0.6100 |
| ret_21d | -0.0777 | — | -0.598 | 0.97 | — | 61 | 0.3% | 0.2310 | 0.4490 |
| ROC_20 | 0.0772 | — | 0.604 | 0.97 | -0.0580 | 61 | 3.4% | 0.2690 | 0.4060 |
| ROC_60 | -0.0766 | — | -0.394 | 0.97 | -0.1704 | 61 | -5.0% | 0.2110 | 0.3540 |
| news_count | -0.0757 | — | -0.799 | 0.73 | -0.0644 | 46 | 1.1% | 0.2600 | 0.5070 |
| MAX_10 | -0.0728 | — | -0.389 | 0.97 | -0.1589 | 61 | -2.7% | 0.2670 | 0.4250 |
| pct_above_52w_low | -0.0722 | — | -0.368 | 0.97 | -0.0237 | 61 | -5.1% | 0.3160 | 0.4120 |
| CNTP_20 | -0.0710 | — | -0.564 | 0.97 | -0.0327 | 61 | -9.7% | 0.2530 | 0.4310 |
| MA_10 | 0.0685 | — | 0.403 | 0.97 | -0.0027 | 61 | -1.9% | 0.2900 | 0.4150 |
| ret_5d | -0.0642 | — | -0.327 | 0.97 | -0.0029 | 61 | 0.7% | 0.2410 | 0.6220 |
| ROC_5 | 0.0642 | — | 0.327 | 0.97 | -0.0022 | 61 | -0.7% | 0.2990 | 0.4700 |
| MAX_20 | -0.0604 | — | -0.37 | 0.97 | -0.2183 | 61 | 3.0% | 0.2410 | 0.4020 |
| SUMP_5 | -0.0575 | — | -0.332 | 0.97 | -0.0252 | 61 | 9.2% | 0.2810 | 0.5980 |
| CNTP_5 | -0.0550 | — | -0.384 | 0.97 | -0.0263 | 61 | -3.0% | 0.2610 | 0.5710 |
| news_sentiment | 0.0542 | — | 0.796 | 0.73 | 0.0561 | 46 | -2.5% | 0.3220 | 0.6110 |
| RSV_10 | -0.0540 | — | -0.351 | 0.97 | -0.0131 | 61 | 2.1% | 0.2710 | 0.6950 |
| volume_spike_ratio | 0.0480 | — | 0.484 | 0.97 | 0.0629 | 61 | 1.1% | 0.3140 | 0.4900 |
| SUMP_60 | 0.0452 | — | 0.247 | 0.97 | 0.1013 | 61 | -1.8% | 0.3100 | 0.4310 |
| MA_5 | 0.0438 | — | 0.197 | 0.97 | -0.0043 | 61 | -10.9% | 0.2780 | 0.5050 |
| st_sentiment | -0.0426 | — | -0.465 | 0.76 | -0.0373 | 48 | 4.7% | 0.3150 | 0.6410 |
| VMA_5 | 0.0406 | — | 0.308 | 0.97 | 0.0394 | 61 | -9.6% | 0.2860 | 0.6400 |
| st_trending | -0.0380 | — | -0.468 | 0.76 | -0.0030 | 48 | 4.9% | 0.2790 | 0.5420 |
| RSV_60 | -0.0372 | — | -0.225 | 0.97 | 0.0184 | 61 | -4.3% | 0.2900 | 0.5080 |
| eps_rev_90d | -0.0356 | — | -0.236 | 0.59 | 0.0021 | 37 | -22.4% | 0.1310 | 0.5670 |
| MA_60 | 0.0342 | — | 0.199 | 0.97 | -0.1026 | 61 | -1.5% | 0.2700 | 0.3640 |
| VMA_10 | 0.0288 | — | 0.201 | 0.97 | 0.0214 | 61 | -14.8% | 0.2860 | 0.6020 |
| KMID | -0.0281 | — | -0.166 | 0.97 | 0.0008 | 61 | 14.2% | 0.2780 | 0.8600 |
| RSV_5 | -0.0262 | — | -0.14 | 0.97 | 0.0052 | 61 | 2.7% | 0.2750 | 0.7550 |
| KMID2 | -0.0213 | — | -0.13 | 0.97 | -0.0062 | 61 | 1.3% | 0.2950 | 0.8680 |
| VMA_20 | 0.0137 | — | 0.099 | 0.97 | 0.0049 | 61 | -13.1% | 0.2930 | 0.5840 |
| short_vol_ratio | -0.0113 | — | -0.159 | 0.97 | -0.0072 | 61 | 1.8% | 0.3380 | 0.6280 |
| wiki_views_7d | -0.0108 | — | -0.129 | 0.97 | 0.0100 | 61 | -7.0% | 0.3080 | 0.3340 |
| eps_rev_30d | -0.0101 | — | -0.094 | 0.59 | 0.0031 | 37 | -30.8% | 0.1950 | 0.5700 |
| KSFT | -0.0097 | — | -0.057 | 0.97 | 0.0115 | 61 | 21.1% | 0.2800 | 0.8670 |
| composite_score | 0.0096 | — | 0.08 | 0.76 | — | 48 | -9.4% | 0.2580 | 0.5470 |
| VMA_60 | 0.0057 | — | 0.043 | 0.97 | -0.0071 | 61 | -8.3% | 0.2860 | 0.5660 |
| eps_rev_breadth | -0.0054 | — | -0.037 | 0.59 | 0.0220 | 37 | -0.7% | 0.2000 | 0.6500 |
| wiki_spike_ratio | 0.0003 | — | 0.004 | 0.97 | -0.0010 | 61 | -0.8% | 0.2930 | 0.6180 |
| reddit_mentions | — | — | — | — | — | 0 | -10.5% | 0.2690 | 0.4140 |
| reddit_sentiment | — | — | — | — | — | 0 | -10.5% | 0.2690 | 0.4140 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| ret_21d | -0.0233 | -0.0777 | 0.4098 |
| ROC_20 | 0.0290 | 0.0772 | -0.3937 |
| SUMP_20 | -0.0344 | -0.1072 | 0.3801 |
| pt_upside | -0.1276 | -0.3129 | — |
| MAX_60 | -0.0356 | -0.1115 | -0.3075 |
| annualized_vol | -0.1673 | -0.3068 | -0.2307 |
| MA_60 | 0.0350 | 0.0342 | -0.2915 |
| CNTP_20 | -0.0004 | -0.0710 | 0.2690 |
| MAX_20 | -0.0365 | -0.0604 | -0.2658 |
| RSV_60 | -0.0402 | -0.0372 | 0.2654 |
| rsi_14 | -0.0090 | -0.1125 | 0.2636 |
| CORR_60 | -0.0738 | -0.1352 | -0.2496 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 34947
embargo_days: 2
n_oos: 2504
oos_auc: 0.3746
oos_ic: -0.318
oos_top_quintile_hit_rate: 0.158
oos_decile_spread: -0.1205
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
