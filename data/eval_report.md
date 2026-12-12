# Signal Evaluation — what actually works

_Generated: 2026-12-12T08:03:38.203892+00:00 · mode: from-store · horizon: 63d_

> 21539 feature snapshots across 107 dates → 12047 labeled examples at 63d horizon (pos rate 0.2997, 1441 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3198 | — | -0.976 | 1.05 | -0.2922 | 66 | -7.1% | 0.1510 | 0.4050 |
| pt_upside | -0.3081 | — | -3.411 | 0.67 | -0.4175 | 42 | 6.5% | 0.1260 | 0.5820 |
| STD_20 | -0.2641 | — | -1.164 | 1.05 | -0.2711 | 66 | -9.8% | 0.2220 | 0.4170 |
| STD_10 | -0.2501 | — | -1.155 | 1.05 | -0.2405 | 66 | 1.1% | 0.2360 | 0.4540 |
| st_msg_count | -0.2404 | — | -2.052 | 0.84 | -0.2165 | 53 | -15.4% | 0.1930 | 0.3600 |
| STD_60 | -0.2293 | — | -0.863 | 1.05 | -0.2401 | 66 | -9.2% | 0.2200 | 0.3800 |
| analyst_count | 0.2224 | — | 2.482 | 0.67 | 0.2155 | 42 | -0.5% | 0.3260 | 0.4140 |
| STD_5 | -0.2111 | — | -1.015 | 1.05 | -0.1970 | 66 | 2.8% | 0.2540 | 0.5420 |
| KLEN | -0.1938 | — | -0.902 | 1.05 | -0.1560 | 66 | 13.4% | 0.2680 | 0.7430 |
| pct_off_52w_high | 0.1855 | — | 0.815 | 1.05 | 0.2684 | 66 | -9.0% | 0.2940 | 0.4420 |
| MIN_20 | 0.1803 | — | 0.908 | 1.05 | 0.1955 | 66 | 5.8% | 0.3690 | 0.3500 |
| MIN_60 | 0.1718 | — | 1.118 | 1.05 | 0.1800 | 66 | 3.6% | 0.3890 | 0.2730 |
| MIN_10 | 0.1481 | — | 0.759 | 1.05 | 0.1206 | 66 | 0.3% | 0.3400 | 0.4060 |
| CORR_60 | -0.1375 | — | -1.758 | 1.05 | -0.1223 | 66 | -9.3% | 0.2380 | 0.4300 |
| KUP | -0.1270 | — | -0.787 | 1.05 | -0.0938 | 66 | 3.0% | 0.2700 | 0.7550 |
| MAX_60 | -0.1234 | — | -0.539 | 1.05 | -0.2508 | 66 | -1.7% | 0.2190 | 0.3670 |
| MAX_5 | -0.1154 | — | -0.487 | 1.05 | -0.1632 | 66 | -6.3% | 0.2430 | 0.4800 |
| CORR_20 | -0.1084 | — | -0.96 | 1.05 | -0.0941 | 66 | -1.4% | 0.2520 | 0.4780 |
| MIN_5 | 0.1059 | — | 0.485 | 1.05 | 0.0678 | 66 | -4.9% | 0.3260 | 0.5030 |
| eps_rev_vs_price | -0.1047 | — | -1.262 | 0.67 | -0.1163 | 42 | -7.0% | 0.1080 | 0.5310 |
| MAX_10 | -0.1043 | — | -0.491 | 1.05 | -0.1854 | 66 | -7.1% | 0.2490 | 0.4220 |
| ret_63d | 0.0988 | — | 0.52 | 1.05 | 0.1644 | 66 | 6.5% | 0.3070 | 0.4660 |
| SUMP_20 | -0.0959 | — | -0.709 | 1.05 | -0.0619 | 66 | -4.6% | 0.2510 | 0.4700 |
| KLOW | -0.0919 | — | -0.605 | 1.05 | -0.0852 | 66 | 9.1% | 0.2720 | 0.7820 |
| MAX_20 | -0.0874 | — | -0.472 | 1.05 | -0.2390 | 66 | -0.1% | 0.2280 | 0.4060 |
| news_count | -0.0859 | — | -0.894 | 0.81 | -0.0762 | 51 | -0.8% | 0.2430 | 0.5040 |
| CNTP_60 | 0.0840 | — | 0.391 | 1.05 | 0.1118 | 66 | -4.8% | 0.3370 | 0.3910 |
| CORR_10 | -0.0839 | — | -0.619 | 1.05 | -0.0743 | 66 | -1.6% | 0.2920 | 0.5350 |
| rsi_14 | -0.0791 | — | -0.453 | 0.84 | -0.0234 | 53 | -1.0% | 0.2390 | 0.5340 |
| CORR_5 | -0.0762 | — | -0.486 | 1.05 | -0.0704 | 66 | 1.4% | 0.2860 | 0.6540 |
| ROC_60 | -0.0742 | — | -0.389 | 1.05 | -0.1623 | 66 | -4.9% | 0.2080 | 0.3580 |
| SUMP_10 | -0.0694 | — | -0.411 | 1.05 | -0.0303 | 66 | -1.5% | 0.2490 | 0.5110 |
| pct_above_52w_low | -0.0687 | — | -0.364 | 1.05 | -0.0321 | 66 | -4.3% | 0.3070 | 0.4180 |
| ROC_20 | 0.0687 | — | 0.514 | 1.05 | -0.0638 | 66 | 2.8% | 0.2590 | 0.4130 |
| ret_21d | -0.0684 | — | -0.509 | 1.05 | — | 66 | 0.8% | 0.2310 | 0.4450 |
| ROC_10 | 0.0673 | — | 0.397 | 1.05 | -0.0174 | 66 | 6.9% | 0.2770 | 0.4180 |
| CNTP_20 | -0.0597 | — | -0.462 | 1.05 | -0.0239 | 66 | -7.9% | 0.2560 | 0.4270 |
| CNTP_10 | -0.0575 | — | -0.414 | 1.05 | -0.0259 | 66 | -4.6% | 0.2640 | 0.4760 |
| MA_20 | 0.0544 | — | 0.302 | 1.05 | -0.0496 | 66 | -4.5% | 0.2620 | 0.3860 |
| RSV_20 | -0.0491 | — | -0.281 | 1.05 | -0.0058 | 66 | 0.5% | 0.2610 | 0.6110 |
| news_sentiment | 0.0483 | — | 0.671 | 0.81 | 0.0498 | 51 | -1.7% | 0.3110 | 0.6100 |
| eps_rev_90d | -0.0479 | — | -0.327 | 0.67 | -0.0074 | 42 | -20.0% | 0.1230 | 0.5570 |
| st_trending | -0.0467 | — | -0.549 | 0.84 | -0.0028 | 53 | 0.5% | 0.2700 | 0.5420 |
| SUMP_60 | 0.0419 | — | 0.235 | 1.05 | 0.0911 | 66 | -1.6% | 0.3000 | 0.4370 |
| st_sentiment | -0.0418 | — | -0.467 | 0.84 | -0.0369 | 53 | 4.2% | 0.3050 | 0.6370 |
| VMA_5 | 0.0412 | — | 0.323 | 1.05 | 0.0398 | 66 | -10.1% | 0.2640 | 0.6420 |
| volume_spike_ratio | 0.0375 | — | 0.37 | 1.05 | 0.0592 | 66 | 0.8% | 0.3100 | 0.4880 |
| VMA_10 | 0.0345 | — | 0.248 | 1.05 | 0.0270 | 66 | -14.7% | 0.2620 | 0.5970 |
| MA_10 | 0.0329 | — | 0.159 | 1.05 | -0.0384 | 66 | -5.1% | 0.2600 | 0.4100 |
| ret_5d | -0.0267 | — | -0.116 | 1.05 | 0.0343 | 66 | 5.1% | 0.2500 | 0.6310 |
| ROC_5 | 0.0267 | — | 0.116 | 1.05 | -0.0390 | 66 | -5.1% | 0.2700 | 0.4610 |
| RSV_60 | -0.0249 | — | -0.15 | 1.05 | 0.0251 | 66 | -3.0% | 0.2830 | 0.5060 |
| VMA_20 | 0.0237 | — | 0.171 | 1.05 | 0.0143 | 66 | -13.0% | 0.2670 | 0.5810 |
| MA_60 | 0.0224 | — | 0.13 | 1.05 | -0.1122 | 66 | -2.1% | 0.2590 | 0.3680 |
| CNTP_5 | -0.0218 | — | -0.121 | 1.05 | 0.0046 | 66 | 11.3% | 0.2740 | 0.5710 |
| eps_rev_30d | -0.0212 | — | -0.197 | 0.67 | -0.0028 | 42 | -27.3% | 0.2000 | 0.5570 |
| SUMP_5 | -0.0203 | — | -0.096 | 1.05 | 0.0106 | 66 | 11.9% | 0.2880 | 0.5970 |
| RSV_10 | -0.0190 | — | -0.098 | 1.05 | 0.0204 | 66 | 4.5% | 0.2770 | 0.6970 |
| KMID | -0.0178 | — | -0.096 | 1.05 | 0.0102 | 66 | 13.9% | 0.2790 | 0.8650 |
| eps_rev_breadth | -0.0161 | — | -0.116 | 0.67 | 0.0076 | 42 | 1.6% | 0.1930 | 0.6440 |
| wiki_views_7d | -0.0141 | — | -0.173 | 1.05 | 0.0130 | 66 | -12.8% | 0.3050 | 0.3400 |
| VMA_60 | 0.0141 | — | 0.107 | 1.05 | 0.0013 | 66 | -8.3% | 0.2600 | 0.5670 |
| RSV_5 | 0.0090 | — | 0.041 | 1.05 | 0.0387 | 66 | 4.8% | 0.2840 | 0.7610 |
| MA_5 | 0.0079 | — | 0.032 | 1.05 | -0.0404 | 66 | -13.6% | 0.2510 | 0.4950 |
| KMID2 | -0.0073 | — | -0.041 | 1.05 | 0.0071 | 66 | 2.7% | 0.2980 | 0.8720 |
| short_vol_ratio | -0.0055 | — | -0.077 | 1.05 | -0.0017 | 66 | 2.2% | 0.3320 | 0.6340 |
| composite_score | -0.0050 | — | -0.041 | 0.84 | — | 53 | -9.6% | 0.2480 | 0.5390 |
| wiki_spike_ratio | -0.0038 | — | -0.057 | 1.05 | -0.0043 | 66 | -1.2% | 0.2840 | 0.6190 |
| KSFT | -0.0014 | — | -0.007 | 1.05 | 0.0191 | 66 | 19.7% | 0.2780 | 0.8730 |
| reddit_mentions | — | — | — | — | — | 0 | -9.2% | 0.2190 | 0.4160 |
| reddit_sentiment | — | — | — | — | — | 0 | -9.2% | 0.2190 | 0.4160 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| MAX_60 | -0.0350 | -0.1234 | -0.3318 |
| ret_21d | -0.0207 | -0.0684 | 0.3296 |
| annualized_vol | -0.1607 | -0.3198 | -0.3042 |
| SUMP_20 | -0.0328 | -0.0959 | 0.3135 |
| pt_upside | -0.1116 | -0.3081 | — |
| ROC_20 | 0.0267 | 0.0687 | -0.3054 |
| MA_60 | 0.0328 | 0.0224 | -0.2842 |
| st_msg_count | -0.1163 | -0.2404 | -0.2824 |
| STD_60 | -0.1019 | -0.2293 | -0.2809 |
| STD_10 | -0.1180 | -0.2501 | -0.2756 |
| RSV_60 | -0.0392 | -0.0249 | 0.2717 |
| STD_20 | -0.1290 | -0.2641 | -0.2631 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 35505
embargo_days: 2
n_oos: 3584
oos_auc: 0.397
oos_ic: -0.2967
oos_top_quintile_hit_rate: 0.152
oos_decile_spread: -0.1335
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
