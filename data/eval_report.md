# Signal Evaluation — what actually works

_Generated: 2026-12-11T07:57:37.630445+00:00 · mode: from-store · horizon: 63d_

> 21322 feature snapshots across 106 dates → 11829 labeled examples at 63d horizon (pos rate 0.3015, 1430 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3193 | — | -0.965 | 1.03 | -0.2913 | 65 | -6.8% | 0.1530 | 0.4060 |
| pt_upside | -0.3114 | — | -3.479 | 0.65 | -0.4268 | 41 | 6.9% | 0.1250 | 0.5830 |
| STD_20 | -0.2621 | — | -1.148 | 1.03 | -0.2696 | 65 | -9.3% | 0.2240 | 0.4170 |
| STD_10 | -0.2463 | — | -1.139 | 1.03 | -0.2374 | 65 | 1.7% | 0.2410 | 0.4550 |
| st_msg_count | -0.2401 | — | -2.022 | 0.83 | -0.2164 | 52 | -11.8% | 0.1940 | 0.3610 |
| STD_60 | -0.2279 | — | -0.851 | 1.03 | -0.2404 | 65 | -9.0% | 0.2210 | 0.3760 |
| analyst_count | 0.2254 | — | 2.55 | 0.65 | 0.2197 | 41 | -1.1% | 0.3300 | 0.4160 |
| STD_5 | -0.2091 | — | -0.999 | 1.03 | -0.1953 | 65 | 3.3% | 0.2590 | 0.5440 |
| KLEN | -0.1933 | — | -0.892 | 1.03 | -0.1555 | 65 | 14.5% | 0.2700 | 0.7430 |
| pct_off_52w_high | 0.1847 | — | 0.806 | 1.03 | 0.2696 | 65 | -9.6% | 0.2930 | 0.4420 |
| MIN_20 | 0.1814 | — | 0.902 | 1.03 | 0.1951 | 65 | 5.7% | 0.3690 | 0.3440 |
| MIN_60 | 0.1714 | — | 1.106 | 1.03 | 0.1770 | 65 | 3.4% | 0.3930 | 0.2690 |
| MIN_10 | 0.1462 | — | 0.727 | 1.03 | 0.1182 | 65 | 0.1% | 0.3400 | 0.4010 |
| CORR_60 | -0.1372 | — | -1.753 | 1.03 | -0.1197 | 65 | -9.4% | 0.2390 | 0.4300 |
| KUP | -0.1275 | — | -0.779 | 1.03 | -0.0951 | 65 | 3.2% | 0.2710 | 0.7520 |
| MAX_60 | -0.1215 | — | -0.529 | 1.03 | -0.2517 | 65 | -1.4% | 0.2200 | 0.3640 |
| CORR_20 | -0.1139 | — | -1.035 | 1.03 | -0.0980 | 65 | -1.6% | 0.2520 | 0.4790 |
| MAX_5 | -0.1117 | — | -0.47 | 1.03 | -0.1603 | 65 | -5.8% | 0.2490 | 0.4820 |
| eps_rev_vs_price | -0.1087 | — | -1.295 | 0.65 | -0.1205 | 41 | -7.0% | 0.1060 | 0.5310 |
| MIN_5 | 0.1037 | — | 0.464 | 1.03 | 0.0655 | 65 | -5.3% | 0.3250 | 0.4990 |
| SUMP_20 | -0.1017 | — | -0.79 | 1.03 | -0.0665 | 65 | -5.0% | 0.2490 | 0.4700 |
| ret_63d | 0.1007 | — | 0.527 | 1.03 | 0.1710 | 65 | 6.4% | 0.3070 | 0.4670 |
| MAX_10 | -0.0998 | — | -0.473 | 1.03 | -0.1824 | 65 | -6.4% | 0.2550 | 0.4230 |
| CORR_10 | -0.0903 | — | -0.669 | 1.03 | -0.0796 | 65 | -2.5% | 0.2890 | 0.5340 |
| KLOW | -0.0897 | — | -0.593 | 1.03 | -0.0837 | 65 | 9.4% | 0.2800 | 0.7820 |
| rsi_14 | -0.0859 | — | -0.512 | 0.83 | -0.0270 | 52 | -1.7% | 0.2330 | 0.5360 |
| news_count | -0.0847 | — | -0.878 | 0.79 | -0.0742 | 50 | -0.4% | 0.2460 | 0.5060 |
| CORR_5 | -0.0844 | — | -0.559 | 1.03 | -0.0779 | 65 | 0.6% | 0.2810 | 0.6530 |
| CNTP_60 | 0.0840 | — | 0.389 | 1.03 | 0.1136 | 65 | -0.1% | 0.3380 | 0.3910 |
| MAX_20 | -0.0827 | — | -0.454 | 1.03 | -0.2364 | 65 | 0.9% | 0.2330 | 0.4050 |
| ROC_20 | 0.0747 | — | 0.589 | 1.03 | -0.0581 | 65 | 3.4% | 0.2650 | 0.4100 |
| SUMP_10 | -0.0745 | — | -0.456 | 1.03 | -0.0338 | 65 | -1.7% | 0.2480 | 0.5110 |
| ROC_60 | -0.0736 | — | -0.387 | 1.03 | -0.1656 | 65 | -4.3% | 0.2100 | 0.3560 |
| ret_21d | -0.0734 | — | -0.567 | 1.03 | — | 65 | 0.3% | 0.2270 | 0.4450 |
| ROC_10 | 0.0728 | — | 0.446 | 1.03 | -0.0140 | 65 | 7.6% | 0.2810 | 0.4170 |
| pct_above_52w_low | -0.0693 | — | -0.366 | 1.03 | -0.0279 | 65 | -4.4% | 0.3100 | 0.4160 |
| CNTP_20 | -0.0644 | — | -0.515 | 1.03 | -0.0271 | 65 | -9.2% | 0.2480 | 0.4280 |
| CNTP_10 | -0.0614 | — | -0.451 | 1.03 | -0.0283 | 65 | -4.1% | 0.2470 | 0.4770 |
| MA_20 | 0.0609 | — | 0.354 | 1.03 | -0.0451 | 65 | -3.8% | 0.2690 | 0.3850 |
| RSV_20 | -0.0546 | — | -0.322 | 1.03 | -0.0088 | 65 | 0.4% | 0.2590 | 0.6100 |
| news_sentiment | 0.0502 | — | 0.695 | 0.79 | 0.0518 | 50 | -1.7% | 0.3150 | 0.6100 |
| st_trending | -0.0465 | — | -0.542 | 0.83 | -0.0068 | 52 | -1.2% | 0.2750 | 0.5450 |
| eps_rev_90d | -0.0462 | — | -0.312 | 0.65 | -0.0022 | 41 | -20.5% | 0.1260 | 0.5600 |
| SUMP_60 | 0.0428 | — | 0.241 | 1.03 | 0.0956 | 65 | -1.7% | 0.2990 | 0.4360 |
| VMA_5 | 0.0427 | — | 0.331 | 1.03 | 0.0412 | 65 | -10.3% | 0.2660 | 0.6410 |
| st_sentiment | -0.0409 | — | -0.454 | 0.83 | -0.0354 | 52 | 4.4% | 0.3060 | 0.6390 |
| volume_spike_ratio | 0.0408 | — | 0.411 | 1.03 | 0.0621 | 65 | 0.9% | 0.3110 | 0.4870 |
| MA_10 | 0.0387 | — | 0.191 | 1.03 | -0.0341 | 65 | -4.4% | 0.2680 | 0.4120 |
| VMA_10 | 0.0354 | — | 0.25 | 1.03 | 0.0279 | 65 | -15.3% | 0.2630 | 0.5990 |
| ret_5d | -0.0319 | — | -0.14 | 1.03 | 0.0300 | 65 | 4.0% | 0.2450 | 0.6280 |
| ROC_5 | 0.0319 | — | 0.14 | 1.03 | -0.0348 | 65 | -4.0% | 0.2740 | 0.4640 |
| RSV_60 | -0.0269 | — | -0.163 | 1.03 | 0.0269 | 65 | -3.2% | 0.2820 | 0.5060 |
| MA_60 | 0.0258 | — | 0.152 | 1.03 | -0.1129 | 65 | -1.4% | 0.2610 | 0.3650 |
| CNTP_5 | -0.0250 | — | -0.138 | 1.03 | 0.0030 | 65 | 2.1% | 0.2700 | 0.5710 |
| SUMP_5 | -0.0248 | — | -0.117 | 1.03 | 0.0075 | 65 | 11.8% | 0.2840 | 0.5960 |
| VMA_20 | 0.0232 | — | 0.165 | 1.03 | 0.0145 | 65 | -13.5% | 0.2680 | 0.5810 |
| RSV_10 | -0.0231 | — | -0.12 | 1.03 | 0.0177 | 65 | 4.5% | 0.2760 | 0.6940 |
| eps_rev_30d | -0.0186 | — | -0.176 | 0.65 | 0.0047 | 41 | -28.1% | 0.2010 | 0.5600 |
| KMID | -0.0152 | — | -0.081 | 1.03 | 0.0127 | 65 | 14.7% | 0.2780 | 0.8620 |
| eps_rev_breadth | -0.0150 | — | -0.106 | 0.65 | 0.0105 | 41 | 3.2% | 0.1870 | 0.6440 |
| wiki_views_7d | -0.0148 | — | -0.178 | 1.03 | 0.0098 | 65 | -12.8% | 0.3030 | 0.3400 |
| VMA_60 | 0.0133 | — | 0.1 | 1.03 | 0.0002 | 65 | -8.4% | 0.2640 | 0.5670 |
| MA_5 | 0.0117 | — | 0.047 | 1.03 | -0.0372 | 65 | -13.3% | 0.2580 | 0.4960 |
| KMID2 | -0.0070 | — | -0.039 | 1.03 | 0.0072 | 65 | 2.7% | 0.2960 | 0.8700 |
| RSV_5 | 0.0062 | — | 0.028 | 1.03 | 0.0367 | 65 | 4.9% | 0.2810 | 0.7580 |
| short_vol_ratio | -0.0058 | — | -0.081 | 1.03 | -0.0018 | 65 | 2.4% | 0.3310 | 0.6330 |
| wiki_spike_ratio | -0.0030 | — | -0.045 | 1.03 | -0.0036 | 65 | -1.1% | 0.2850 | 0.6170 |
| KSFT | 0.0023 | — | 0.013 | 1.03 | 0.0227 | 65 | 20.0% | 0.2840 | 0.8710 |
| composite_score | -0.0020 | — | -0.016 | 0.83 | — | 52 | -9.7% | 0.2490 | 0.5400 |
| reddit_mentions | — | — | — | — | — | 0 | -9.8% | 0.2270 | 0.4190 |
| reddit_sentiment | — | — | — | — | — | 0 | -9.8% | 0.2270 | 0.4190 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| ret_21d | -0.0250 | -0.0734 | 0.3462 |
| SUMP_20 | -0.0383 | -0.1017 | 0.3320 |
| MAX_60 | -0.0340 | -0.1215 | -0.3312 |
| ROC_20 | 0.0309 | 0.0747 | -0.3266 |
| annualized_vol | -0.1625 | -0.3193 | -0.2998 |
| pt_upside | -0.1153 | -0.3114 | — |
| st_msg_count | -0.1178 | -0.2401 | -0.3015 |
| MA_60 | 0.0344 | 0.0258 | -0.2862 |
| STD_10 | -0.1191 | -0.2463 | -0.2801 |
| STD_60 | -0.1017 | -0.2279 | -0.2783 |
| RSV_60 | -0.0419 | -0.0269 | 0.2723 |
| CNTP_20 | -0.0021 | -0.0644 | 0.2643 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 35181
embargo_days: 2
n_oos: 3368
oos_auc: 0.3804
oos_ic: -0.3101
oos_top_quintile_hit_rate: 0.142
oos_decile_spread: -0.1429
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
