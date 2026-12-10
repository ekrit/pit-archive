# Signal Evaluation — what actually works

_Generated: 2026-12-10T01:28:50.540094+00:00 · mode: from-store · horizon: 63d_

> 21040 feature snapshots across 105 dates → 11614 labeled examples at 63d horizon (pos rate 0.3058, 1409 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3133 | — | -0.947 | 1.02 | -0.2849 | 64 | -6.4% | 0.1560 | 0.4050 |
| pt_upside | -0.3082 | — | -3.362 | 0.63 | -0.4257 | 40 | 7.4% | 0.1280 | 0.5870 |
| STD_20 | -0.2580 | — | -1.132 | 1.02 | -0.2664 | 64 | -9.0% | 0.2280 | 0.4170 |
| STD_10 | -0.2427 | — | -1.125 | 1.02 | -0.2340 | 64 | 2.3% | 0.2450 | 0.4540 |
| st_msg_count | -0.2381 | — | -2.004 | 0.81 | -0.2146 | 51 | -13.0% | 0.1970 | 0.3620 |
| analyst_count | 0.2267 | — | 2.547 | 0.63 | 0.2217 | 40 | -0.5% | 0.3370 | 0.4160 |
| STD_60 | -0.2232 | — | -0.833 | 1.02 | -0.2361 | 64 | -8.9% | 0.2230 | 0.3740 |
| STD_5 | -0.2051 | — | -0.983 | 1.02 | -0.1913 | 64 | 3.7% | 0.2630 | 0.5440 |
| KLEN | -0.1900 | — | -0.875 | 1.02 | -0.1519 | 64 | 14.4% | 0.2770 | 0.7420 |
| MIN_20 | 0.1877 | — | 0.959 | 1.02 | 0.2001 | 64 | 6.2% | 0.3780 | 0.3420 |
| pct_off_52w_high | 0.1801 | — | 0.787 | 1.02 | 0.2652 | 64 | -10.1% | 0.3000 | 0.4400 |
| MIN_60 | 0.1733 | — | 1.123 | 1.02 | 0.1759 | 64 | 3.8% | 0.3940 | 0.2690 |
| MIN_10 | 0.1549 | — | 0.809 | 1.02 | 0.1255 | 64 | 0.4% | 0.3480 | 0.3990 |
| CORR_60 | -0.1365 | — | -1.732 | 1.02 | -0.1172 | 64 | -9.3% | 0.2420 | 0.4300 |
| KUP | -0.1233 | — | -0.764 | 1.02 | -0.0920 | 64 | 2.9% | 0.2740 | 0.7510 |
| MAX_60 | -0.1159 | — | -0.508 | 1.02 | -0.2471 | 64 | -1.1% | 0.2240 | 0.3630 |
| CORR_20 | -0.1145 | — | -1.043 | 1.02 | -0.0974 | 64 | -1.6% | 0.2570 | 0.4800 |
| MIN_5 | 0.1124 | — | 0.524 | 1.02 | 0.0730 | 64 | -4.7% | 0.3350 | 0.4960 |
| eps_rev_vs_price | -0.1091 | — | -1.288 | 0.63 | -0.1207 | 40 | -7.2% | 0.1070 | 0.5320 |
| SUMP_20 | -0.1055 | — | -0.845 | 1.02 | -0.0685 | 64 | -5.0% | 0.2520 | 0.4700 |
| MAX_5 | -0.1030 | — | -0.448 | 1.02 | -0.1529 | 64 | -5.2% | 0.2540 | 0.4830 |
| ret_63d | 0.1002 | — | 0.522 | 1.02 | 0.1732 | 64 | 6.6% | 0.3140 | 0.4660 |
| rsi_14 | -0.0952 | — | -0.615 | 0.81 | -0.0361 | 51 | -2.3% | 0.2370 | 0.5360 |
| CORR_10 | -0.0934 | — | -0.712 | 1.02 | -0.0815 | 64 | -2.9% | 0.2900 | 0.5330 |
| MAX_10 | -0.0911 | — | -0.451 | 1.02 | -0.1757 | 64 | -4.9% | 0.2590 | 0.4250 |
| CORR_5 | -0.0885 | — | -0.616 | 1.02 | -0.0816 | 64 | 0.2% | 0.2780 | 0.6510 |
| KLOW | -0.0883 | — | -0.581 | 1.02 | -0.0824 | 64 | 9.3% | 0.2820 | 0.7820 |
| news_count | -0.0849 | — | -0.859 | 0.78 | -0.0741 | 49 | 0.1% | 0.2510 | 0.5060 |
| SUMP_10 | -0.0831 | — | -0.55 | 1.02 | -0.0423 | 64 | -2.1% | 0.2510 | 0.5110 |
| CNTP_60 | 0.0814 | — | 0.376 | 1.02 | 0.1123 | 64 | -0.1% | 0.3460 | 0.3910 |
| ROC_10 | 0.0807 | — | 0.528 | 1.02 | -0.0064 | 64 | 8.1% | 0.2840 | 0.4180 |
| ROC_20 | 0.0781 | — | 0.628 | 1.02 | -0.0548 | 64 | 3.6% | 0.2660 | 0.4090 |
| ret_21d | -0.0766 | — | -0.599 | 1.02 | — | 64 | -0.1% | 0.2300 | 0.4460 |
| MAX_20 | -0.0746 | — | -0.431 | 1.02 | -0.2307 | 64 | 1.6% | 0.2350 | 0.4050 |
| ROC_60 | -0.0717 | — | -0.376 | 1.02 | -0.1650 | 64 | -4.6% | 0.2100 | 0.3550 |
| pct_above_52w_low | -0.0710 | — | -0.373 | 1.02 | -0.0265 | 64 | -5.0% | 0.3140 | 0.4140 |
| CNTP_10 | -0.0694 | — | -0.57 | 1.02 | -0.0357 | 64 | -4.4% | 0.2690 | 0.4780 |
| MA_20 | 0.0685 | — | 0.421 | 1.02 | -0.0368 | 64 | -3.0% | 0.2740 | 0.3850 |
| CNTP_20 | -0.0679 | — | -0.558 | 1.02 | -0.0291 | 64 | -8.9% | 0.2540 | 0.4270 |
| RSV_20 | -0.0637 | — | -0.41 | 1.02 | -0.0174 | 64 | -0.5% | 0.2620 | 0.6070 |
| news_sentiment | 0.0491 | — | 0.7 | 0.78 | 0.0510 | 49 | -2.0% | 0.3180 | 0.6100 |
| MA_10 | 0.0486 | — | 0.257 | 1.02 | -0.0246 | 64 | -3.6% | 0.2780 | 0.4140 |
| eps_rev_90d | -0.0466 | — | -0.31 | 0.63 | -0.0006 | 40 | -21.1% | 0.1290 | 0.5610 |
| volume_spike_ratio | 0.0426 | — | 0.43 | 1.02 | 0.0612 | 64 | 0.8% | 0.3130 | 0.4870 |
| st_trending | -0.0425 | — | -0.529 | 0.81 | -0.0066 | 51 | 2.2% | 0.2770 | 0.5480 |
| VMA_5 | 0.0425 | — | 0.327 | 1.02 | 0.0412 | 64 | -9.5% | 0.2740 | 0.6410 |
| ret_5d | -0.0422 | — | -0.195 | 1.02 | 0.0205 | 64 | 3.0% | 0.2450 | 0.6250 |
| ROC_5 | 0.0422 | — | 0.195 | 1.02 | -0.0253 | 64 | -3.0% | 0.2830 | 0.4680 |
| st_sentiment | -0.0421 | — | -0.467 | 0.81 | -0.0358 | 51 | 4.3% | 0.3160 | 0.6420 |
| SUMP_60 | 0.0416 | — | 0.232 | 1.02 | 0.0967 | 64 | -1.5% | 0.3080 | 0.4330 |
| SUMP_5 | -0.0349 | — | -0.177 | 1.02 | -0.0020 | 64 | 10.9% | 0.2890 | 0.5940 |
| CNTP_5 | -0.0343 | — | -0.205 | 1.02 | -0.0056 | 64 | -2.5% | 0.2760 | 0.5730 |
| VMA_10 | 0.0342 | — | 0.24 | 1.02 | 0.0270 | 64 | -14.4% | 0.2730 | 0.6010 |
| RSV_10 | -0.0334 | — | -0.188 | 1.02 | 0.0085 | 64 | 3.6% | 0.2790 | 0.6920 |
| RSV_60 | -0.0317 | — | -0.195 | 1.02 | 0.0239 | 64 | -3.5% | 0.2840 | 0.5050 |
| MA_60 | 0.0308 | — | 0.184 | 1.02 | -0.1087 | 64 | -1.3% | 0.2640 | 0.3650 |
| KMID | -0.0220 | — | -0.122 | 1.02 | 0.0062 | 64 | 14.1% | 0.2800 | 0.8610 |
| MA_5 | 0.0212 | — | 0.088 | 1.02 | -0.0284 | 64 | -12.3% | 0.2660 | 0.4990 |
| VMA_20 | 0.0209 | — | 0.15 | 1.02 | 0.0123 | 64 | -12.6% | 0.2780 | 0.5830 |
| eps_rev_30d | -0.0192 | — | -0.177 | 0.63 | 0.0065 | 40 | -28.8% | 0.2020 | 0.5610 |
| wiki_views_7d | -0.0151 | — | -0.179 | 1.02 | 0.0071 | 64 | -9.8% | 0.3060 | 0.3380 |
| KMID2 | -0.0133 | — | -0.077 | 1.02 | 0.0017 | 64 | 2.3% | 0.2970 | 0.8680 |
| eps_rev_breadth | -0.0124 | — | -0.088 | 0.63 | 0.0144 | 40 | -1.2% | 0.2010 | 0.6450 |
| VMA_60 | 0.0116 | — | 0.087 | 1.02 | -0.0014 | 64 | -7.7% | 0.2720 | 0.5670 |
| short_vol_ratio | -0.0067 | — | -0.093 | 1.02 | -0.0027 | 64 | 2.4% | 0.3360 | 0.6290 |
| KSFT | -0.0049 | — | -0.028 | 1.02 | 0.0158 | 64 | 19.7% | 0.2840 | 0.8690 |
| RSV_5 | -0.0040 | — | -0.019 | 1.02 | 0.0278 | 64 | 4.1% | 0.2820 | 0.7560 |
| wiki_spike_ratio | -0.0017 | — | -0.026 | 1.02 | -0.0020 | 64 | -0.9% | 0.2910 | 0.6180 |
| composite_score | -0.0014 | — | -0.011 | 0.81 | — | 51 | -9.6% | 0.2520 | 0.5410 |
| reddit_mentions | — | — | — | — | — | 0 | -7.4% | 0.2540 | 0.4220 |
| reddit_sentiment | — | — | — | — | — | 0 | -7.4% | 0.2540 | 0.4220 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| ret_21d | -0.0293 | -0.0766 | 0.3645 |
| SUMP_20 | -0.0404 | -0.1055 | 0.3470 |
| ROC_20 | 0.0349 | 0.0781 | -0.3465 |
| MAX_60 | -0.0286 | -0.1159 | -0.3225 |
| annualized_vol | -0.1581 | -0.3133 | -0.2701 |
| pt_upside | -0.1120 | -0.3082 | — |
| MA_60 | 0.0400 | 0.0308 | -0.2896 |
| RSV_60 | -0.0462 | -0.0317 | 0.2731 |
| st_msg_count | -0.1177 | -0.2381 | -0.2686 |
| STD_10 | -0.1149 | -0.2427 | -0.2671 |
| CNTP_20 | -0.0035 | -0.0679 | 0.2619 |
| STD_20 | -0.1250 | -0.2580 | -0.2414 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 35211
embargo_days: 2
n_oos: 3152
oos_auc: 0.3909
oos_ic: -0.2948
oos_top_quintile_hit_rate: 0.14
oos_decile_spread: -0.1241
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
