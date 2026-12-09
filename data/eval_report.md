# Signal Evaluation — what actually works

_Generated: 2026-12-09T01:57:05.502548+00:00 · mode: from-store · horizon: 63d_

> 20752 feature snapshots across 104 dates → 11397 labeled examples at 63d horizon (pos rate 0.306, 1393 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| pt_upside | -0.3158 | — | -3.658 | 0.62 | -0.4298 | 39 | 7.5% | 0.1260 | 0.5940 |
| annualized_vol | -0.3138 | — | -0.938 | 1.0 | -0.2853 | 63 | -6.2% | 0.1550 | 0.4060 |
| STD_20 | -0.2568 | — | -1.116 | 1.0 | -0.2652 | 63 | -8.5% | 0.2280 | 0.4200 |
| STD_10 | -0.2408 | — | -1.109 | 1.0 | -0.2327 | 63 | 2.9% | 0.2460 | 0.4570 |
| st_msg_count | -0.2375 | — | -1.966 | 0.79 | -0.2130 | 50 | -16.3% | 0.2000 | 0.3630 |
| analyst_count | 0.2315 | — | 2.698 | 0.62 | 0.2261 | 39 | -1.3% | 0.3420 | 0.4170 |
| STD_60 | -0.2229 | — | -0.824 | 1.0 | -0.2347 | 63 | -8.6% | 0.2240 | 0.3740 |
| STD_5 | -0.2043 | — | -0.97 | 1.0 | -0.1911 | 63 | 4.2% | 0.2640 | 0.5460 |
| KLEN | -0.1903 | — | -0.869 | 1.0 | -0.1523 | 63 | 15.1% | 0.2780 | 0.7440 |
| MIN_20 | 0.1882 | — | 0.953 | 1.0 | 0.2027 | 63 | 6.4% | 0.3780 | 0.3420 |
| pct_off_52w_high | 0.1818 | — | 0.786 | 1.0 | 0.2651 | 63 | -10.6% | 0.3030 | 0.4420 |
| MIN_60 | 0.1720 | — | 1.108 | 1.0 | 0.1753 | 63 | 3.8% | 0.3950 | 0.2700 |
| MIN_10 | 0.1559 | — | 0.804 | 1.0 | 0.1273 | 63 | 0.0% | 0.3490 | 0.4000 |
| CORR_60 | -0.1361 | — | -1.721 | 1.0 | -0.1171 | 63 | -9.3% | 0.2410 | 0.4310 |
| KUP | -0.1251 | — | -0.762 | 1.0 | -0.0945 | 63 | 3.2% | 0.2740 | 0.7540 |
| MAX_60 | -0.1173 | — | -0.509 | 1.0 | -0.2458 | 63 | -0.9% | 0.2270 | 0.3640 |
| CORR_20 | -0.1168 | — | -1.047 | 1.0 | -0.0998 | 63 | -1.4% | 0.2550 | 0.4770 |
| MIN_5 | 0.1133 | — | 0.521 | 1.0 | 0.0754 | 63 | -5.2% | 0.3330 | 0.4980 |
| eps_rev_vs_price | -0.1119 | — | -1.272 | 0.62 | -0.1255 | 39 | -7.6% | 0.1080 | 0.5350 |
| SUMP_20 | -0.1050 | — | -0.837 | 1.0 | -0.0701 | 63 | -4.9% | 0.2530 | 0.4730 |
| ret_63d | 0.1027 | — | 0.532 | 1.0 | 0.1749 | 63 | 6.5% | 0.3130 | 0.4660 |
| MAX_5 | -0.1010 | — | -0.433 | 1.0 | -0.1500 | 63 | -5.1% | 0.2550 | 0.4850 |
| rsi_14 | -0.0986 | — | -0.638 | 0.79 | -0.0426 | 50 | -2.4% | 0.2320 | 0.5380 |
| CORR_10 | -0.0941 | — | -0.69 | 1.0 | -0.0827 | 63 | -2.7% | 0.2900 | 0.5310 |
| CORR_5 | -0.0923 | — | -0.621 | 1.0 | -0.0853 | 63 | 0.1% | 0.2760 | 0.6490 |
| MAX_10 | -0.0890 | — | -0.435 | 1.0 | -0.1728 | 63 | -4.6% | 0.2600 | 0.4260 |
| KLOW | -0.0877 | — | -0.57 | 1.0 | -0.0816 | 63 | 9.8% | 0.2830 | 0.7860 |
| SUMP_10 | -0.0858 | — | -0.567 | 1.0 | -0.0463 | 63 | -2.2% | 0.2490 | 0.5130 |
| news_count | -0.0832 | — | -0.833 | 0.76 | -0.0725 | 48 | 0.4% | 0.2530 | 0.5080 |
| CNTP_60 | 0.0823 | — | 0.377 | 1.0 | 0.1116 | 63 | -0.8% | 0.3460 | 0.3920 |
| ROC_10 | 0.0823 | — | 0.534 | 1.0 | -0.0029 | 63 | 8.2% | 0.2850 | 0.4200 |
| ROC_20 | 0.0767 | — | 0.615 | 1.0 | -0.0526 | 63 | 3.5% | 0.2650 | 0.4100 |
| ret_21d | -0.0747 | — | -0.581 | 1.0 | — | 63 | 0.1% | 0.2310 | 0.4490 |
| ROC_60 | -0.0747 | — | -0.392 | 1.0 | -0.1666 | 63 | -4.4% | 0.2090 | 0.3560 |
| MAX_20 | -0.0732 | — | -0.418 | 1.0 | -0.2283 | 63 | 1.8% | 0.2360 | 0.4050 |
| CNTP_10 | -0.0730 | — | -0.612 | 1.0 | -0.0404 | 63 | -4.1% | 0.2470 | 0.4800 |
| MA_20 | 0.0703 | — | 0.43 | 1.0 | -0.0320 | 63 | -3.1% | 0.2750 | 0.3860 |
| pct_above_52w_low | -0.0696 | — | -0.364 | 1.0 | -0.0254 | 63 | -4.7% | 0.3150 | 0.4140 |
| CNTP_20 | -0.0693 | — | -0.565 | 1.0 | -0.0327 | 63 | -7.9% | 0.2600 | 0.4300 |
| RSV_20 | -0.0657 | — | -0.42 | 1.0 | -0.0213 | 63 | -0.3% | 0.2590 | 0.6090 |
| news_sentiment | 0.0513 | — | 0.746 | 0.76 | 0.0530 | 48 | -2.2% | 0.3200 | 0.6110 |
| MA_10 | 0.0513 | — | 0.27 | 1.0 | -0.0202 | 63 | -3.7% | 0.2820 | 0.4150 |
| ret_5d | -0.0459 | — | -0.213 | 1.0 | 0.0152 | 63 | 2.8% | 0.2430 | 0.6260 |
| ROC_5 | 0.0459 | — | 0.213 | 1.0 | -0.0202 | 63 | -2.8% | 0.2860 | 0.4710 |
| SUMP_60 | 0.0447 | — | 0.25 | 1.0 | 0.0988 | 63 | -1.5% | 0.3090 | 0.4340 |
| eps_rev_90d | -0.0445 | — | -0.293 | 0.62 | -0.0032 | 39 | -22.4% | 0.1280 | 0.5640 |
| volume_spike_ratio | 0.0443 | — | 0.445 | 1.0 | 0.0618 | 63 | 0.7% | 0.3110 | 0.4890 |
| VMA_5 | 0.0440 | — | 0.333 | 1.0 | 0.0427 | 63 | -10.1% | 0.2720 | 0.6410 |
| st_trending | -0.0421 | — | -0.515 | 0.79 | -0.0013 | 50 | 4.3% | 0.2820 | 0.5460 |
| st_sentiment | -0.0415 | — | -0.457 | 0.79 | -0.0360 | 50 | 4.6% | 0.3140 | 0.6440 |
| SUMP_5 | -0.0391 | — | -0.198 | 1.0 | -0.0068 | 63 | 11.0% | 0.2840 | 0.5960 |
| CNTP_5 | -0.0385 | — | -0.232 | 1.0 | -0.0104 | 63 | 7.4% | 0.2710 | 0.5730 |
| RSV_10 | -0.0360 | — | -0.2 | 1.0 | 0.0051 | 63 | 3.6% | 0.2770 | 0.6940 |
| VMA_10 | 0.0339 | — | 0.234 | 1.0 | 0.0269 | 63 | -14.8% | 0.2740 | 0.6030 |
| RSV_60 | -0.0311 | — | -0.19 | 1.0 | 0.0236 | 63 | -3.5% | 0.2860 | 0.5080 |
| MA_60 | 0.0300 | — | 0.178 | 1.0 | -0.1070 | 63 | -1.4% | 0.2640 | 0.3670 |
| MA_5 | 0.0244 | — | 0.101 | 1.0 | -0.0241 | 63 | -12.6% | 0.2690 | 0.5010 |
| VMA_20 | 0.0200 | — | 0.141 | 1.0 | 0.0116 | 63 | -13.0% | 0.2760 | 0.5840 |
| KMID | -0.0189 | — | -0.104 | 1.0 | 0.0089 | 63 | 14.6% | 0.2800 | 0.8620 |
| eps_rev_30d | -0.0157 | — | -0.147 | 0.62 | 0.0043 | 39 | -29.5% | 0.1990 | 0.5650 |
| wiki_views_7d | -0.0142 | — | -0.167 | 1.0 | 0.0084 | 63 | -14.1% | 0.3050 | 0.3390 |
| KMID2 | -0.0114 | — | -0.065 | 1.0 | 0.0033 | 63 | 2.5% | 0.3000 | 0.8700 |
| VMA_60 | 0.0112 | — | 0.083 | 1.0 | -0.0013 | 63 | -8.1% | 0.2730 | 0.5660 |
| eps_rev_breadth | -0.0104 | — | -0.073 | 0.62 | 0.0154 | 39 | -1.7% | 0.2050 | 0.6470 |
| short_vol_ratio | -0.0074 | — | -0.102 | 1.0 | -0.0034 | 63 | 2.5% | 0.3360 | 0.6290 |
| RSV_5 | -0.0069 | — | -0.033 | 1.0 | 0.0242 | 63 | 4.1% | 0.2800 | 0.7560 |
| composite_score | 0.0039 | — | 0.032 | 0.79 | — | 50 | -9.5% | 0.2530 | 0.5450 |
| KSFT | -0.0020 | — | -0.011 | 1.0 | 0.0184 | 63 | 20.5% | 0.2840 | 0.8710 |
| wiki_spike_ratio | -0.0011 | — | -0.017 | 1.0 | -0.0021 | 63 | -0.9% | 0.2910 | 0.6210 |
| reddit_mentions | — | — | — | — | — | 0 | -10.0% | 0.2540 | 0.4180 |
| reddit_sentiment | — | — | — | — | — | 0 | -10.0% | 0.2540 | 0.4180 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| ret_21d | -0.0231 | -0.0747 | 0.3842 |
| ROC_20 | 0.0290 | 0.0767 | -0.3632 |
| SUMP_20 | -0.0371 | -0.1050 | 0.3590 |
| MAX_60 | -0.0372 | -0.1173 | -0.3221 |
| pt_upside | -0.1272 | -0.3158 | — |
| annualized_vol | -0.1673 | -0.3138 | -0.2533 |
| MA_60 | 0.0320 | 0.0300 | -0.2954 |
| RSV_60 | -0.0397 | -0.0311 | 0.2751 |
| CNTP_20 | -0.0014 | -0.0693 | 0.2675 |
| STD_20 | -0.1329 | -0.2568 | -0.2254 |
| MAX_20 | -0.0363 | -0.0732 | -0.2553 |
| STD_10 | -0.1223 | -0.2408 | -0.2535 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 35359
embargo_days: 2
n_oos: 2936
oos_auc: 0.3851
oos_ic: -0.302
oos_top_quintile_hit_rate: 0.143
oos_decile_spread: -0.1339
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
