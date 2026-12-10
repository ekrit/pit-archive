# Signal Evaluation — what actually works

_Generated: 2026-12-10T23:38:50.564003+00:00 · mode: from-store · horizon: 63d_

> 21109 feature snapshots across 105 dates → 11827 labeled examples at 63d horizon (pos rate 0.3014, 1429 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3196 | — | -0.965 | 1.03 | -0.2915 | 65 | -6.9% | 0.1520 | 0.4050 |
| pt_upside | -0.3118 | — | -3.473 | 0.65 | -0.4273 | 41 | 6.8% | 0.1250 | 0.5830 |
| STD_20 | -0.2623 | — | -1.148 | 1.03 | -0.2698 | 65 | -9.3% | 0.2240 | 0.4170 |
| STD_10 | -0.2465 | — | -1.139 | 1.03 | -0.2376 | 65 | 1.7% | 0.2410 | 0.4550 |
| st_msg_count | -0.2400 | — | -2.023 | 0.83 | -0.2163 | 52 | -12.9% | 0.1950 | 0.3610 |
| STD_60 | -0.2282 | — | -0.851 | 1.03 | -0.2407 | 65 | -9.0% | 0.2210 | 0.3760 |
| analyst_count | 0.2258 | — | 2.561 | 0.65 | 0.2201 | 41 | -0.5% | 0.3290 | 0.4150 |
| STD_5 | -0.2094 | — | -0.999 | 1.03 | -0.1955 | 65 | 3.3% | 0.2580 | 0.5440 |
| KLEN | -0.1937 | — | -0.892 | 1.03 | -0.1558 | 65 | 14.4% | 0.2700 | 0.7430 |
| pct_off_52w_high | 0.1847 | — | 0.806 | 1.03 | 0.2697 | 65 | -9.6% | 0.2930 | 0.4420 |
| MIN_20 | 0.1815 | — | 0.903 | 1.03 | 0.1953 | 65 | 5.8% | 0.3700 | 0.3440 |
| MIN_60 | 0.1717 | — | 1.109 | 1.03 | 0.1772 | 65 | 3.5% | 0.3930 | 0.2700 |
| MIN_10 | 0.1463 | — | 0.728 | 1.03 | 0.1183 | 65 | 0.1% | 0.3400 | 0.4010 |
| CORR_60 | -0.1372 | — | -1.753 | 1.03 | -0.1197 | 65 | -9.4% | 0.2390 | 0.4300 |
| KUP | -0.1276 | — | -0.779 | 1.03 | -0.0953 | 65 | 3.2% | 0.2710 | 0.7520 |
| MAX_60 | -0.1216 | — | -0.529 | 1.03 | -0.2519 | 65 | -1.5% | 0.2200 | 0.3630 |
| CORR_20 | -0.1140 | — | -1.036 | 1.03 | -0.0981 | 65 | -1.6% | 0.2520 | 0.4790 |
| MAX_5 | -0.1120 | — | -0.47 | 1.03 | -0.1606 | 65 | -5.8% | 0.2490 | 0.4810 |
| eps_rev_vs_price | -0.1090 | — | -1.297 | 0.65 | -0.1207 | 41 | -7.0% | 0.1060 | 0.5310 |
| MIN_5 | 0.1037 | — | 0.464 | 1.03 | 0.0655 | 65 | -5.2% | 0.3250 | 0.4990 |
| SUMP_20 | -0.1017 | — | -0.791 | 1.03 | -0.0666 | 65 | -5.1% | 0.2490 | 0.4700 |
| ret_63d | 0.1005 | — | 0.527 | 1.03 | 0.1708 | 65 | 6.3% | 0.3070 | 0.4670 |
| MAX_10 | -0.1001 | — | -0.473 | 1.03 | -0.1827 | 65 | -6.5% | 0.2550 | 0.4230 |
| CORR_10 | -0.0905 | — | -0.671 | 1.03 | -0.0798 | 65 | -2.5% | 0.2890 | 0.5340 |
| KLOW | -0.0896 | — | -0.592 | 1.03 | -0.0836 | 65 | 9.5% | 0.2790 | 0.7820 |
| rsi_14 | -0.0858 | — | -0.512 | 0.83 | -0.0270 | 52 | -1.7% | 0.2330 | 0.5370 |
| news_count | -0.0846 | — | -0.878 | 0.79 | -0.0741 | 50 | -0.4% | 0.2460 | 0.5060 |
| CORR_5 | -0.0845 | — | -0.56 | 1.03 | -0.0780 | 65 | 0.6% | 0.2810 | 0.6530 |
| CNTP_60 | 0.0839 | — | 0.389 | 1.03 | 0.1135 | 65 | -4.8% | 0.3380 | 0.3910 |
| MAX_20 | -0.0829 | — | -0.454 | 1.03 | -0.2367 | 65 | 0.9% | 0.2330 | 0.4050 |
| ROC_20 | 0.0748 | — | 0.591 | 1.03 | -0.0580 | 65 | 3.4% | 0.2650 | 0.4110 |
| SUMP_10 | -0.0745 | — | -0.455 | 1.03 | -0.0337 | 65 | -1.7% | 0.2480 | 0.5120 |
| ret_21d | -0.0735 | — | -0.568 | 1.03 | — | 65 | 0.3% | 0.2270 | 0.4450 |
| ROC_60 | -0.0735 | — | -0.387 | 1.03 | -0.1655 | 65 | -4.3% | 0.2100 | 0.3560 |
| ROC_10 | 0.0727 | — | 0.445 | 1.03 | -0.0142 | 65 | 7.6% | 0.2810 | 0.4170 |
| pct_above_52w_low | -0.0694 | — | -0.367 | 1.03 | -0.0281 | 65 | -4.4% | 0.3100 | 0.4160 |
| CNTP_20 | -0.0643 | — | -0.513 | 1.03 | -0.0269 | 65 | -8.6% | 0.2510 | 0.4270 |
| CNTP_10 | -0.0612 | — | -0.449 | 1.03 | -0.0281 | 65 | -4.2% | 0.2540 | 0.4770 |
| MA_20 | 0.0609 | — | 0.353 | 1.03 | -0.0452 | 65 | -3.8% | 0.2680 | 0.3840 |
| RSV_20 | -0.0545 | — | -0.321 | 1.03 | -0.0086 | 65 | 0.4% | 0.2590 | 0.6100 |
| news_sentiment | 0.0502 | — | 0.694 | 0.79 | 0.0518 | 50 | -1.7% | 0.3150 | 0.6100 |
| eps_rev_90d | -0.0466 | — | -0.314 | 0.65 | -0.0025 | 41 | -20.7% | 0.1250 | 0.5600 |
| st_trending | -0.0465 | — | -0.542 | 0.83 | -0.0068 | 52 | -0.7% | 0.2750 | 0.5450 |
| SUMP_60 | 0.0427 | — | 0.24 | 1.03 | 0.0955 | 65 | -1.7% | 0.2990 | 0.4360 |
| VMA_5 | 0.0425 | — | 0.33 | 1.03 | 0.0411 | 65 | -10.3% | 0.2660 | 0.6410 |
| st_sentiment | -0.0407 | — | -0.452 | 0.83 | -0.0352 | 52 | 4.5% | 0.3060 | 0.6390 |
| volume_spike_ratio | 0.0405 | — | 0.406 | 1.03 | 0.0620 | 65 | 0.9% | 0.3110 | 0.4870 |
| MA_10 | 0.0387 | — | 0.191 | 1.03 | -0.0341 | 65 | -4.4% | 0.2680 | 0.4120 |
| VMA_10 | 0.0352 | — | 0.249 | 1.03 | 0.0278 | 65 | -15.2% | 0.2630 | 0.5990 |
| ret_5d | -0.0320 | — | -0.141 | 1.03 | 0.0299 | 65 | 4.0% | 0.2450 | 0.6280 |
| ROC_5 | 0.0320 | — | 0.141 | 1.03 | -0.0348 | 65 | -4.0% | 0.2740 | 0.4640 |
| RSV_60 | -0.0269 | — | -0.163 | 1.03 | 0.0269 | 65 | -3.2% | 0.2820 | 0.5060 |
| MA_60 | 0.0259 | — | 0.152 | 1.03 | -0.1129 | 65 | -1.4% | 0.2610 | 0.3650 |
| CNTP_5 | -0.0251 | — | -0.139 | 1.03 | 0.0030 | 65 | 2.4% | 0.2710 | 0.5720 |
| SUMP_5 | -0.0248 | — | -0.117 | 1.03 | 0.0075 | 65 | 11.8% | 0.2840 | 0.5960 |
| RSV_10 | -0.0230 | — | -0.119 | 1.03 | 0.0178 | 65 | 4.5% | 0.2760 | 0.6940 |
| VMA_20 | 0.0230 | — | 0.165 | 1.03 | 0.0144 | 65 | -13.5% | 0.2680 | 0.5810 |
| eps_rev_30d | -0.0185 | — | -0.175 | 0.65 | 0.0048 | 41 | -28.1% | 0.2010 | 0.5600 |
| KMID | -0.0153 | — | -0.082 | 1.03 | 0.0126 | 65 | 14.6% | 0.2780 | 0.8620 |
| wiki_views_7d | -0.0151 | — | -0.181 | 1.03 | 0.0096 | 65 | -11.7% | 0.3030 | 0.3400 |
| eps_rev_breadth | -0.0150 | — | -0.106 | 0.65 | 0.0105 | 41 | 2.9% | 0.1870 | 0.6440 |
| VMA_60 | 0.0133 | — | 0.1 | 1.03 | 0.0002 | 65 | -8.4% | 0.2640 | 0.5670 |
| MA_5 | 0.0116 | — | 0.046 | 1.03 | -0.0373 | 65 | -13.3% | 0.2580 | 0.4960 |
| KMID2 | -0.0071 | — | -0.04 | 1.03 | 0.0071 | 65 | 2.7% | 0.2960 | 0.8700 |
| RSV_5 | 0.0063 | — | 0.028 | 1.03 | 0.0368 | 65 | 4.9% | 0.2810 | 0.7580 |
| short_vol_ratio | -0.0058 | — | -0.081 | 1.03 | -0.0018 | 65 | 2.4% | 0.3310 | 0.6330 |
| wiki_spike_ratio | -0.0029 | — | -0.043 | 1.03 | -0.0035 | 65 | -1.1% | 0.2850 | 0.6170 |
| composite_score | -0.0022 | — | -0.018 | 0.83 | — | 52 | -9.7% | 0.2480 | 0.5400 |
| KSFT | 0.0022 | — | 0.012 | 1.03 | 0.0226 | 65 | 20.0% | 0.2830 | 0.8710 |
| reddit_mentions | — | — | — | — | — | 0 | -9.9% | 0.2270 | 0.4190 |
| reddit_sentiment | — | — | — | — | — | 0 | -9.9% | 0.2270 | 0.4190 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| ret_21d | -0.0248 | -0.0735 | 0.3462 |
| SUMP_20 | -0.0382 | -0.1017 | 0.3320 |
| MAX_60 | -0.0342 | -0.1216 | -0.3312 |
| ROC_20 | 0.0307 | 0.0748 | -0.3266 |
| annualized_vol | -0.1624 | -0.3196 | -0.2998 |
| pt_upside | -0.1154 | -0.3118 | — |
| st_msg_count | -0.1177 | -0.2400 | -0.3015 |
| MA_60 | 0.0342 | 0.0259 | -0.2862 |
| STD_10 | -0.1191 | -0.2465 | -0.2801 |
| STD_60 | -0.1017 | -0.2282 | -0.2783 |
| RSV_60 | -0.0417 | -0.0269 | 0.2723 |
| CNTP_20 | -0.0021 | -0.0643 | 0.2643 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 35175
embargo_days: 2
n_oos: 3364
oos_auc: 0.3798
oos_ic: -0.3105
oos_top_quintile_hit_rate: 0.143
oos_decile_spread: -0.144
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
