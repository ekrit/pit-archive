# Signal Evaluation — what actually works

_Generated: 2026-12-16T04:56:26.119205+00:00 · mode: from-store · horizon: 63d_

> 21974 feature snapshots across 109 dates → 12243 labeled examples at 63d horizon (pos rate 0.2976, 1455 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3232 | — | -0.99 | 1.06 | -0.2951 | 67 | -7.5% | 0.1490 | 0.4070 |
| pt_upside | -0.3090 | — | -3.456 | 0.68 | -0.4074 | 43 | 6.3% | 0.1260 | 0.5820 |
| STD_20 | -0.2684 | — | -1.178 | 1.06 | -0.2738 | 67 | -10.3% | 0.2170 | 0.4210 |
| STD_10 | -0.2545 | — | -1.167 | 1.06 | -0.2435 | 67 | 0.4% | 0.2320 | 0.4560 |
| st_msg_count | -0.2421 | — | -2.075 | 0.86 | -0.2155 | 54 | -13.8% | 0.1910 | 0.3630 |
| STD_60 | -0.2340 | — | -0.878 | 1.06 | -0.2428 | 67 | -9.4% | 0.2170 | 0.3840 |
| analyst_count | 0.2218 | — | 2.526 | 0.68 | 0.2131 | 43 | -0.5% | 0.3220 | 0.4110 |
| STD_5 | -0.2158 | — | -1.028 | 1.06 | -0.2011 | 67 | 2.1% | 0.2490 | 0.5440 |
| KLEN | -0.1964 | — | -0.916 | 1.06 | -0.1580 | 67 | 13.4% | 0.2680 | 0.7430 |
| pct_off_52w_high | 0.1888 | — | 0.829 | 1.06 | 0.2691 | 67 | -8.4% | 0.2940 | 0.4410 |
| MIN_20 | 0.1772 | — | 0.892 | 1.06 | 0.1962 | 67 | 5.4% | 0.3650 | 0.3510 |
| MIN_60 | 0.1723 | — | 1.131 | 1.06 | 0.1842 | 67 | 3.6% | 0.3840 | 0.2750 |
| MIN_10 | 0.1472 | — | 0.754 | 1.06 | 0.1207 | 67 | 0.2% | 0.3370 | 0.4090 |
| CORR_60 | -0.1399 | — | -1.763 | 1.06 | -0.1254 | 67 | -9.3% | 0.2380 | 0.4340 |
| MAX_60 | -0.1280 | — | -0.556 | 1.06 | -0.2513 | 67 | -2.1% | 0.2160 | 0.3700 |
| KUP | -0.1255 | — | -0.783 | 1.06 | -0.0930 | 67 | 3.3% | 0.2680 | 0.7570 |
| MAX_5 | -0.1202 | — | -0.504 | 1.06 | -0.1659 | 67 | -11.3% | 0.2350 | 0.4810 |
| MAX_10 | -0.1104 | — | -0.51 | 1.06 | -0.1894 | 67 | -12.6% | 0.2400 | 0.4240 |
| CORR_20 | -0.1095 | — | -0.973 | 1.06 | -0.0954 | 67 | -1.4% | 0.2500 | 0.4830 |
| MIN_5 | 0.1078 | — | 0.494 | 1.06 | 0.0698 | 67 | -4.6% | 0.3270 | 0.5030 |
| eps_rev_vs_price | -0.1036 | — | -1.264 | 0.68 | -0.1178 | 43 | -6.7% | 0.1050 | 0.5330 |
| ret_63d | 0.0984 | — | 0.521 | 1.06 | 0.1594 | 67 | 6.6% | 0.3040 | 0.4660 |
| KLOW | -0.0959 | — | -0.621 | 1.06 | -0.0884 | 67 | 9.0% | 0.2720 | 0.7820 |
| MAX_20 | -0.0940 | — | -0.492 | 1.06 | -0.2424 | 67 | -0.6% | 0.2220 | 0.4090 |
| SUMP_20 | -0.0891 | — | -0.62 | 1.06 | -0.0587 | 67 | -3.9% | 0.2510 | 0.4710 |
| news_count | -0.0851 | — | -0.891 | 0.83 | -0.0756 | 52 | -1.3% | 0.2410 | 0.5050 |
| CNTP_60 | 0.0826 | — | 0.388 | 1.06 | 0.1079 | 67 | -5.0% | 0.3320 | 0.3900 |
| CORR_10 | -0.0822 | — | -0.602 | 1.06 | -0.0723 | 67 | -1.6% | 0.2920 | 0.5390 |
| CORR_5 | -0.0754 | — | -0.482 | 1.06 | -0.0685 | 67 | 1.5% | 0.2870 | 0.6580 |
| ROC_60 | -0.0727 | — | -0.384 | 1.06 | -0.1564 | 67 | -5.0% | 0.2070 | 0.3610 |
| pct_above_52w_low | -0.0695 | — | -0.372 | 1.06 | -0.0379 | 67 | -4.2% | 0.3070 | 0.4190 |
| rsi_14 | -0.0693 | — | -0.372 | 0.86 | -0.0181 | 54 | -0.4% | 0.2390 | 0.5340 |
| ret_21d | -0.0617 | — | -0.432 | 1.06 | — | 67 | 1.1% | 0.2320 | 0.4460 |
| ROC_20 | 0.0614 | — | 0.428 | 1.06 | -0.0677 | 67 | 2.1% | 0.2530 | 0.4150 |
| SUMP_10 | -0.0609 | — | -0.337 | 1.06 | -0.0249 | 67 | -0.2% | 0.2480 | 0.5120 |
| ROC_10 | 0.0580 | — | 0.317 | 1.06 | -0.0241 | 67 | 5.9% | 0.2680 | 0.4200 |
| CNTP_20 | -0.0549 | — | -0.412 | 1.06 | -0.0225 | 67 | -8.0% | 0.2570 | 0.4290 |
| eps_rev_90d | -0.0511 | — | -0.349 | 0.68 | -0.0151 | 43 | -19.1% | 0.1210 | 0.5570 |
| news_sentiment | 0.0508 | — | 0.696 | 0.83 | 0.0514 | 52 | -1.2% | 0.3090 | 0.6120 |
| CNTP_10 | -0.0507 | — | -0.344 | 1.06 | -0.0217 | 67 | -3.1% | 0.2530 | 0.4740 |
| st_trending | -0.0491 | — | -0.571 | 0.86 | 0.0023 | 54 | -0.8% | 0.2680 | 0.5460 |
| VMA_5 | 0.0461 | — | 0.351 | 1.06 | 0.0439 | 67 | -9.9% | 0.2520 | 0.6430 |
| MA_20 | 0.0459 | — | 0.241 | 1.06 | -0.0552 | 67 | -5.5% | 0.2550 | 0.3890 |
| RSV_20 | -0.0424 | — | -0.234 | 1.06 | -0.0029 | 67 | 0.9% | 0.2590 | 0.6120 |
| st_sentiment | -0.0407 | — | -0.457 | 0.86 | -0.0370 | 54 | 4.2% | 0.3010 | 0.6420 |
| VMA_10 | 0.0403 | — | 0.279 | 1.06 | 0.0319 | 67 | -14.2% | 0.2540 | 0.6000 |
| SUMP_60 | 0.0395 | — | 0.222 | 1.06 | 0.0843 | 67 | -1.8% | 0.2970 | 0.4380 |
| volume_spike_ratio | 0.0335 | — | 0.314 | 1.06 | 0.0556 | 67 | 0.4% | 0.3060 | 0.4910 |
| VMA_20 | 0.0298 | — | 0.206 | 1.06 | 0.0192 | 67 | -13.4% | 0.2580 | 0.5840 |
| MA_10 | 0.0246 | — | 0.114 | 1.06 | -0.0436 | 67 | -6.0% | 0.2490 | 0.4120 |
| eps_rev_30d | -0.0225 | — | -0.211 | 0.68 | -0.0099 | 43 | -26.7% | 0.1960 | 0.5550 |
| RSV_60 | -0.0219 | — | -0.132 | 1.06 | 0.0237 | 67 | -2.7% | 0.2810 | 0.5060 |
| KMID | -0.0197 | — | -0.106 | 1.06 | 0.0076 | 67 | 13.6% | 0.2760 | 0.8660 |
| VMA_60 | 0.0195 | — | 0.141 | 1.06 | 0.0055 | 67 | -7.7% | 0.2550 | 0.5690 |
| eps_rev_breadth | -0.0194 | — | -0.139 | 0.68 | 0.0020 | 43 | 5.8% | 0.1930 | 0.6390 |
| ret_5d | -0.0188 | — | -0.08 | 1.06 | 0.0390 | 67 | 5.9% | 0.2490 | 0.6330 |
| ROC_5 | 0.0188 | — | 0.08 | 1.06 | -0.0439 | 67 | -5.9% | 0.2590 | 0.4630 |
| MA_60 | 0.0180 | — | 0.103 | 1.06 | -0.1101 | 67 | -2.4% | 0.2550 | 0.3710 |
| CNTP_5 | -0.0178 | — | -0.098 | 1.06 | 0.0062 | 67 | 8.2% | 0.2760 | 0.5710 |
| wiki_views_7d | -0.0164 | — | -0.197 | 1.06 | 0.0148 | 67 | -5.4% | 0.3050 | 0.3420 |
| SUMP_5 | -0.0152 | — | -0.071 | 1.06 | 0.0134 | 67 | 14.3% | 0.2850 | 0.5990 |
| RSV_10 | -0.0129 | — | -0.065 | 1.06 | 0.0231 | 67 | 4.4% | 0.2760 | 0.6990 |
| RSV_5 | 0.0122 | — | 0.055 | 1.06 | 0.0397 | 67 | 4.9% | 0.2810 | 0.7630 |
| KMID2 | -0.0104 | — | -0.059 | 1.06 | 0.0037 | 67 | 2.5% | 0.2920 | 0.8740 |
| wiki_spike_ratio | -0.0052 | — | -0.077 | 1.06 | -0.0055 | 67 | -0.9% | 0.2820 | 0.6210 |
| composite_score | -0.0048 | — | -0.039 | 0.86 | — | 54 | -9.7% | 0.2460 | 0.5410 |
| KSFT | -0.0045 | — | -0.024 | 1.06 | 0.0161 | 67 | 19.2% | 0.2740 | 0.8730 |
| MA_5 | 0.0028 | — | 0.011 | 1.06 | -0.0434 | 67 | -14.0% | 0.2450 | 0.4960 |
| short_vol_ratio | -0.0018 | — | -0.023 | 1.06 | 0.0019 | 67 | 2.7% | 0.3340 | 0.6330 |
| reddit_mentions | — | — | — | — | — | 0 | -9.7% | 0.2150 | 0.4210 |
| reddit_sentiment | — | — | — | — | — | 0 | -9.7% | 0.2150 | 0.4210 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| MAX_60 | -0.0414 | -0.1280 | -0.3427 |
| annualized_vol | -0.1644 | -0.3232 | -0.3153 |
| ret_21d | -0.0160 | -0.0617 | 0.3135 |
| pt_upside | -0.1162 | -0.3090 | — |
| SUMP_20 | -0.0295 | -0.0891 | 0.3039 |
| STD_60 | -0.1072 | -0.2340 | -0.2952 |
| ROC_20 | 0.0219 | 0.0614 | -0.2899 |
| MA_60 | 0.0261 | 0.0180 | -0.2894 |
| STD_10 | -0.1229 | -0.2545 | -0.2816 |
| STD_20 | -0.1329 | -0.2684 | -0.2804 |
| st_msg_count | -0.1171 | -0.2421 | -0.2781 |
| RSV_60 | -0.0334 | -0.0219 | 0.2767 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 35799
embargo_days: 2
n_oos: 3780
oos_auc: 0.3963
oos_ic: -0.2967
oos_top_quintile_hit_rate: 0.151
oos_decile_spread: -0.1392
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
