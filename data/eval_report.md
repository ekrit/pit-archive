# Signal Evaluation — what actually works

_Generated: 2026-12-08T00:29:41.639036+00:00 · mode: from-store · horizon: 63d_

> 20467 feature snapshots across 103 dates → 11184 labeled examples at 63d horizon (pos rate 0.307, 1383 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| pt_upside | -0.3141 | — | -3.545 | 0.6 | -0.4280 | 38 | 8.5% | 0.1260 | 0.5990 |
| annualized_vol | -0.3109 | — | -0.924 | 0.98 | -0.2821 | 62 | -5.8% | 0.1560 | 0.4060 |
| STD_20 | -0.2524 | — | -1.101 | 0.98 | -0.2615 | 62 | -8.4% | 0.2290 | 0.4200 |
| STD_10 | -0.2363 | — | -1.095 | 0.98 | -0.2289 | 62 | 3.7% | 0.2490 | 0.4560 |
| st_msg_count | -0.2349 | — | -1.951 | 0.78 | -0.2096 | 49 | -12.8% | 0.2030 | 0.3660 |
| analyst_count | 0.2340 | — | 2.738 | 0.6 | 0.2284 | 38 | -1.9% | 0.3470 | 0.4220 |
| STD_60 | -0.2201 | — | -0.81 | 0.98 | -0.2319 | 62 | -8.4% | 0.2240 | 0.3740 |
| STD_5 | -0.2016 | — | -0.953 | 0.98 | -0.1890 | 62 | 4.3% | 0.2660 | 0.5460 |
| MIN_20 | 0.1926 | — | 0.978 | 0.98 | 0.2077 | 62 | 6.7% | 0.3840 | 0.3430 |
| KLEN | -0.1895 | — | -0.859 | 0.98 | -0.1510 | 62 | 15.6% | 0.2770 | 0.7430 |
| pct_off_52w_high | 0.1787 | — | 0.77 | 0.98 | 0.2617 | 62 | -11.3% | 0.3050 | 0.4420 |
| MIN_60 | 0.1731 | — | 1.103 | 0.98 | 0.1764 | 62 | 4.0% | 0.3980 | 0.2710 |
| MIN_10 | 0.1624 | — | 0.858 | 0.98 | 0.1329 | 62 | 0.0% | 0.3570 | 0.4000 |
| CORR_60 | -0.1349 | — | -1.698 | 0.98 | -0.1158 | 62 | -9.3% | 0.2420 | 0.4290 |
| KUP | -0.1214 | — | -0.75 | 0.98 | -0.0906 | 62 | 3.5% | 0.2740 | 0.7520 |
| MIN_5 | 0.1196 | — | 0.559 | 0.98 | 0.0817 | 62 | -4.9% | 0.3380 | 0.4970 |
| MAX_60 | -0.1147 | — | -0.495 | 0.98 | -0.2418 | 62 | -0.5% | 0.2260 | 0.3640 |
| CORR_20 | -0.1130 | — | -1.034 | 0.98 | -0.0958 | 62 | -1.2% | 0.2570 | 0.4780 |
| eps_rev_vs_price | -0.1083 | — | -1.248 | 0.6 | -0.1233 | 38 | -7.4% | 0.1080 | 0.5370 |
| SUMP_20 | -0.1061 | — | -0.836 | 0.98 | -0.0721 | 62 | -4.8% | 0.2550 | 0.4750 |
| rsi_14 | -0.1059 | — | -0.715 | 0.78 | -0.0527 | 49 | -3.0% | 0.2290 | 0.5400 |
| ret_63d | 0.1029 | — | 0.528 | 0.98 | 0.1747 | 62 | 6.5% | 0.3140 | 0.4680 |
| SUMP_10 | -0.0928 | — | -0.65 | 0.98 | -0.0545 | 62 | -2.8% | 0.2460 | 0.5150 |
| MAX_5 | -0.0925 | — | -0.41 | 0.98 | -0.1420 | 62 | -3.8% | 0.2600 | 0.4880 |
| ROC_10 | 0.0883 | — | 0.595 | 0.98 | 0.0043 | 62 | 8.7% | 0.2890 | 0.4220 |
| CORR_10 | -0.0874 | — | -0.686 | 0.98 | -0.0758 | 62 | -2.5% | 0.2950 | 0.5330 |
| CORR_5 | -0.0865 | — | -0.604 | 0.98 | -0.0791 | 62 | 0.3% | 0.2800 | 0.6510 |
| KLOW | -0.0832 | — | -0.55 | 0.98 | -0.0771 | 62 | 10.9% | 0.2850 | 0.7860 |
| CNTP_60 | 0.0828 | — | 0.376 | 0.98 | 0.1117 | 62 | -0.3% | 0.3490 | 0.3920 |
| MAX_10 | -0.0812 | — | -0.412 | 0.98 | -0.1654 | 62 | -3.4% | 0.2630 | 0.4280 |
| news_count | -0.0794 | — | -0.817 | 0.75 | -0.0685 | 47 | 0.7% | 0.2550 | 0.5090 |
| CNTP_10 | -0.0786 | — | -0.701 | 0.98 | -0.0466 | 62 | -6.0% | 0.2510 | 0.4790 |
| MA_20 | 0.0765 | — | 0.484 | 0.98 | -0.0234 | 62 | -2.5% | 0.2780 | 0.3870 |
| ROC_20 | 0.0765 | — | 0.606 | 0.98 | -0.0520 | 62 | 3.3% | 0.2660 | 0.4090 |
| ROC_60 | -0.0759 | — | -0.394 | 0.98 | -0.1675 | 62 | -4.7% | 0.2080 | 0.3560 |
| ret_21d | -0.0746 | — | -0.574 | 0.98 | — | 62 | 0.4% | 0.2320 | 0.4500 |
| RSV_20 | -0.0725 | — | -0.485 | 0.98 | -0.0296 | 62 | -0.8% | 0.2580 | 0.6100 |
| pct_above_52w_low | -0.0699 | — | -0.362 | 0.98 | -0.0249 | 62 | -4.9% | 0.3170 | 0.4140 |
| CNTP_20 | -0.0695 | — | -0.561 | 0.98 | -0.0334 | 62 | -8.2% | 0.2620 | 0.4320 |
| MAX_20 | -0.0669 | — | -0.394 | 0.98 | -0.2228 | 62 | 2.3% | 0.2380 | 0.4050 |
| MA_10 | 0.0595 | — | 0.328 | 0.98 | -0.0108 | 62 | -2.6% | 0.2860 | 0.4170 |
| ret_5d | -0.0553 | — | -0.269 | 0.98 | 0.0049 | 62 | 1.6% | 0.2380 | 0.6240 |
| ROC_5 | 0.0553 | — | 0.269 | 0.98 | -0.0100 | 62 | -1.6% | 0.2930 | 0.4720 |
| news_sentiment | 0.0539 | — | 0.805 | 0.75 | 0.0557 | 47 | -2.4% | 0.3210 | 0.6130 |
| SUMP_5 | -0.0484 | — | -0.261 | 0.98 | -0.0161 | 62 | 9.6% | 0.2790 | 0.5970 |
| volume_spike_ratio | 0.0475 | — | 0.483 | 0.98 | 0.0629 | 62 | 1.1% | 0.3120 | 0.4900 |
| CNTP_5 | -0.0469 | — | -0.304 | 0.98 | -0.0189 | 62 | -1.3% | 0.2640 | 0.5720 |
| SUMP_60 | 0.0453 | — | 0.251 | 0.98 | 0.0994 | 62 | -1.5% | 0.3100 | 0.4330 |
| RSV_10 | -0.0442 | — | -0.26 | 0.98 | -0.0035 | 62 | 2.9% | 0.2740 | 0.6940 |
| st_trending | -0.0413 | — | -0.503 | 0.78 | -0.0034 | 49 | 3.3% | 0.2760 | 0.5470 |
| VMA_5 | 0.0413 | — | 0.316 | 0.98 | 0.0402 | 62 | -10.4% | 0.2770 | 0.6410 |
| st_sentiment | -0.0407 | — | -0.444 | 0.78 | -0.0357 | 49 | 5.0% | 0.3170 | 0.6440 |
| eps_rev_90d | -0.0399 | — | -0.263 | 0.6 | -0.0013 | 38 | -22.2% | 0.1300 | 0.5660 |
| RSV_60 | -0.0338 | — | -0.205 | 0.98 | 0.0204 | 62 | -3.9% | 0.2880 | 0.5090 |
| MA_5 | 0.0333 | — | 0.143 | 0.98 | -0.0145 | 62 | -11.7% | 0.2740 | 0.5060 |
| MA_60 | 0.0320 | — | 0.188 | 0.98 | -0.1034 | 62 | -1.7% | 0.2670 | 0.3670 |
| VMA_10 | 0.0305 | — | 0.214 | 0.98 | 0.0235 | 62 | -15.4% | 0.2780 | 0.6030 |
| KMID | -0.0188 | — | -0.103 | 0.98 | 0.0092 | 62 | 14.9% | 0.2780 | 0.8610 |
| VMA_20 | 0.0159 | — | 0.115 | 0.98 | 0.0075 | 62 | -13.7% | 0.2850 | 0.5840 |
| RSV_5 | -0.0156 | — | -0.077 | 0.98 | 0.0156 | 62 | 3.3% | 0.2760 | 0.7550 |
| wiki_views_7d | -0.0136 | — | -0.159 | 0.98 | 0.0085 | 62 | -4.0% | 0.3060 | 0.3370 |
| eps_rev_30d | -0.0123 | — | -0.115 | 0.6 | 0.0028 | 38 | -30.0% | 0.1960 | 0.5690 |
| KMID2 | -0.0122 | — | -0.069 | 0.98 | 0.0026 | 62 | 1.8% | 0.2970 | 0.8690 |
| short_vol_ratio | -0.0103 | — | -0.144 | 0.98 | -0.0064 | 62 | 1.8% | 0.3360 | 0.6280 |
| composite_score | 0.0083 | — | 0.07 | 0.78 | — | 49 | -9.2% | 0.2540 | 0.5480 |
| VMA_60 | 0.0072 | — | 0.055 | 0.98 | -0.0052 | 62 | -8.7% | 0.2740 | 0.5660 |
| eps_rev_breadth | -0.0057 | — | -0.04 | 0.6 | 0.0203 | 38 | 0.0% | 0.1880 | 0.6480 |
| KSFT | -0.0016 | — | -0.009 | 0.98 | 0.0192 | 62 | 20.9% | 0.2820 | 0.8690 |
| wiki_spike_ratio | -0.0013 | — | -0.019 | 0.98 | -0.0027 | 62 | -1.0% | 0.2900 | 0.6200 |
| reddit_mentions | — | — | — | — | — | 0 | -11.2% | 0.2600 | 0.4190 |
| reddit_sentiment | — | — | — | — | — | 0 | -11.2% | 0.2600 | 0.4190 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| ret_21d | -0.0223 | -0.0746 | 0.3942 |
| ROC_20 | 0.0279 | 0.0765 | -0.3760 |
| SUMP_20 | -0.0359 | -0.1061 | 0.3691 |
| pt_upside | -0.1295 | -0.3141 | — |
| MAX_60 | -0.0384 | -0.1147 | -0.3130 |
| annualized_vol | -0.1711 | -0.3109 | -0.2424 |
| MA_60 | 0.0314 | 0.0320 | -0.2916 |
| RSV_60 | -0.0391 | -0.0338 | 0.2682 |
| CNTP_20 | -0.0002 | -0.0695 | 0.2635 |
| MAX_20 | -0.0385 | -0.0669 | -0.2544 |
| STD_20 | -0.1359 | -0.2524 | -0.2112 |
| STD_10 | -0.1242 | -0.2363 | -0.2412 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 35153
embargo_days: 2
n_oos: 2720
oos_auc: 0.3709
oos_ic: -0.3124
oos_top_quintile_hit_rate: 0.154
oos_decile_spread: -0.1266
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
