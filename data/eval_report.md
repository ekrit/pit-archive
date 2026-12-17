# Signal Evaluation — what actually works

_Generated: 2026-12-17T20:20:47.064618+00:00 · mode: from-store · horizon: 63d_

> 22262 feature snapshots across 110 dates → 12678 labeled examples at 63d horizon (pos rate 0.2942, 1480 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3173 | — | -0.994 | 1.1 | -0.2901 | 69 | -5.7% | 0.1510 | 0.4100 |
| pt_upside | -0.2981 | — | -3.136 | 0.71 | -0.3872 | 45 | 7.9% | 0.1360 | 0.5800 |
| STD_20 | -0.2670 | — | -1.204 | 1.1 | -0.2700 | 69 | -8.0% | 0.2170 | 0.4230 |
| STD_10 | -0.2516 | — | -1.196 | 1.1 | -0.2406 | 69 | 1.9% | 0.2340 | 0.4550 |
| st_msg_count | -0.2405 | — | -2.119 | 0.89 | -0.2151 | 56 | -14.0% | 0.1880 | 0.3650 |
| STD_60 | -0.2321 | — | -0.89 | 1.1 | -0.2337 | 69 | -7.2% | 0.2170 | 0.3860 |
| analyst_count | 0.2199 | — | 2.559 | 0.71 | 0.2097 | 45 | 0.5% | 0.3110 | 0.4050 |
| STD_5 | -0.2114 | — | -1.041 | 1.1 | -0.1970 | 69 | 2.6% | 0.2480 | 0.5450 |
| KLEN | -0.1905 | — | -0.905 | 1.1 | -0.1527 | 69 | 13.3% | 0.2720 | 0.7450 |
| pct_off_52w_high | 0.1861 | — | 0.836 | 1.1 | 0.2614 | 69 | -9.6% | 0.2890 | 0.4400 |
| MIN_20 | 0.1710 | — | 0.859 | 1.1 | 0.1945 | 69 | 5.5% | 0.3590 | 0.3540 |
| MIN_60 | 0.1678 | — | 1.11 | 1.1 | 0.1843 | 69 | 3.5% | 0.3770 | 0.2750 |
| MIN_10 | 0.1429 | — | 0.738 | 1.1 | 0.1197 | 69 | -0.7% | 0.3330 | 0.4130 |
| CORR_60 | -0.1369 | — | -1.751 | 1.1 | -0.1258 | 69 | -10.6% | 0.2380 | 0.4380 |
| MAX_60 | -0.1277 | — | -0.567 | 1.1 | -0.2412 | 69 | -0.2% | 0.2180 | 0.3730 |
| KUP | -0.1259 | — | -0.793 | 1.1 | -0.0951 | 69 | 1.1% | 0.2690 | 0.7590 |
| MAX_5 | -0.1185 | — | -0.518 | 1.1 | -0.1625 | 69 | -9.0% | 0.2360 | 0.4800 |
| MAX_10 | -0.1116 | — | -0.536 | 1.1 | -0.1875 | 69 | -11.7% | 0.2350 | 0.4240 |
| MIN_5 | 0.1056 | — | 0.494 | 1.1 | 0.0702 | 69 | -5.1% | 0.3260 | 0.5040 |
| CORR_20 | -0.1046 | — | -0.927 | 1.1 | -0.0931 | 69 | -0.5% | 0.2480 | 0.4860 |
| eps_rev_vs_price | -0.1013 | — | -1.246 | 0.71 | -0.1127 | 45 | -6.4% | 0.1120 | 0.5300 |
| KLOW | -0.0956 | — | -0.639 | 1.1 | -0.0876 | 69 | 7.6% | 0.2700 | 0.7820 |
| MAX_20 | -0.0955 | — | -0.519 | 1.1 | -0.2373 | 69 | 0.5% | 0.2240 | 0.4110 |
| ret_63d | 0.0954 | — | 0.51 | 1.1 | 0.1486 | 69 | 4.8% | 0.3020 | 0.4660 |
| news_count | -0.0828 | — | -0.872 | 0.86 | -0.0742 | 54 | -2.2% | 0.2330 | 0.5020 |
| CNTP_60 | 0.0818 | — | 0.387 | 1.1 | 0.1045 | 69 | -1.1% | 0.3260 | 0.3870 |
| SUMP_20 | -0.0804 | — | -0.542 | 1.1 | -0.0518 | 69 | -4.5% | 0.2490 | 0.4690 |
| CORR_10 | -0.0755 | — | -0.545 | 1.1 | -0.0677 | 69 | -1.7% | 0.2880 | 0.5430 |
| CORR_5 | -0.0737 | — | -0.49 | 1.1 | -0.0679 | 69 | 1.1% | 0.2810 | 0.6600 |
| ROC_60 | -0.0691 | — | -0.368 | 1.1 | -0.1452 | 69 | -3.1% | 0.2090 | 0.3620 |
| pct_above_52w_low | -0.0665 | — | -0.359 | 1.1 | -0.0413 | 69 | -4.8% | 0.3090 | 0.4210 |
| rsi_14 | -0.0604 | — | -0.323 | 0.89 | -0.0144 | 56 | -1.9% | 0.2330 | 0.5280 |
| ret_21d | -0.0541 | — | -0.373 | 1.1 | — | 69 | -0.5% | 0.2320 | 0.4460 |
| ROC_20 | 0.0537 | — | 0.369 | 1.1 | -0.0695 | 69 | 3.4% | 0.2490 | 0.4160 |
| SUMP_10 | -0.0534 | — | -0.295 | 1.1 | -0.0208 | 69 | -1.3% | 0.2440 | 0.5100 |
| st_trending | -0.0527 | — | -0.603 | 0.89 | 0.0058 | 56 | -5.7% | 0.2560 | 0.5470 |
| eps_rev_90d | -0.0526 | — | -0.363 | 0.71 | -0.0189 | 45 | -19.3% | 0.1190 | 0.5510 |
| news_sentiment | 0.0519 | — | 0.725 | 0.86 | 0.0513 | 54 | -2.1% | 0.3080 | 0.6160 |
| ROC_10 | 0.0499 | — | 0.27 | 1.1 | -0.0281 | 69 | 6.7% | 0.2580 | 0.4210 |
| st_sentiment | -0.0459 | — | -0.509 | 0.89 | -0.0431 | 56 | 2.7% | 0.2950 | 0.6440 |
| CNTP_20 | -0.0450 | — | -0.318 | 1.1 | -0.0145 | 69 | -8.5% | 0.2490 | 0.4260 |
| CNTP_10 | -0.0442 | — | -0.296 | 1.1 | -0.0181 | 69 | -4.1% | 0.2490 | 0.4730 |
| MA_20 | 0.0396 | — | 0.21 | 1.1 | -0.0571 | 69 | -4.0% | 0.2460 | 0.3900 |
| VMA_5 | 0.0380 | — | 0.284 | 1.1 | 0.0366 | 69 | -9.0% | 0.2550 | 0.6440 |
| RSV_20 | -0.0379 | — | -0.213 | 1.1 | -0.0037 | 69 | -0.1% | 0.2550 | 0.6090 |
| SUMP_60 | 0.0352 | — | 0.199 | 1.1 | 0.0742 | 69 | -3.9% | 0.2950 | 0.4380 |
| VMA_10 | 0.0337 | — | 0.233 | 1.1 | 0.0261 | 69 | -14.0% | 0.2510 | 0.6040 |
| volume_spike_ratio | 0.0317 | — | 0.301 | 1.1 | 0.0528 | 69 | 0.4% | 0.3010 | 0.4890 |
| VMA_20 | 0.0258 | — | 0.182 | 1.1 | 0.0157 | 69 | -13.1% | 0.2580 | 0.5880 |
| eps_rev_30d | -0.0231 | — | -0.219 | 0.71 | -0.0173 | 45 | -26.7% | 0.1920 | 0.5500 |
| MA_10 | 0.0199 | — | 0.095 | 1.1 | -0.0446 | 69 | -4.3% | 0.2450 | 0.4110 |
| RSV_60 | -0.0197 | — | -0.12 | 1.1 | 0.0192 | 69 | -4.1% | 0.2780 | 0.5040 |
| KMID | -0.0175 | — | -0.096 | 1.1 | 0.0089 | 69 | 12.9% | 0.2800 | 0.8680 |
| eps_rev_breadth | -0.0169 | — | -0.125 | 0.71 | 0.0010 | 45 | 0.4% | 0.1920 | 0.6380 |
| wiki_views_7d | -0.0157 | — | -0.191 | 1.1 | 0.0184 | 69 | -11.2% | 0.3010 | 0.3440 |
| CNTP_5 | -0.0157 | — | -0.088 | 1.1 | 0.0056 | 69 | 9.7% | 0.2710 | 0.5740 |
| ret_5d | -0.0154 | — | -0.067 | 1.1 | 0.0395 | 69 | 6.8% | 0.2500 | 0.6340 |
| ROC_5 | 0.0154 | — | 0.067 | 1.1 | -0.0445 | 69 | -6.8% | 0.2520 | 0.4600 |
| VMA_60 | 0.0154 | — | 0.114 | 1.1 | 0.0023 | 69 | -8.0% | 0.2510 | 0.5740 |
| MA_60 | 0.0150 | — | 0.087 | 1.1 | -0.1040 | 69 | -0.9% | 0.2510 | 0.3740 |
| SUMP_5 | -0.0131 | — | -0.063 | 1.1 | 0.0131 | 69 | 13.9% | 0.2830 | 0.6000 |
| RSV_5 | 0.0123 | — | 0.058 | 1.1 | 0.0375 | 69 | 4.5% | 0.2760 | 0.7610 |
| RSV_10 | -0.0099 | — | -0.052 | 1.1 | 0.0227 | 69 | 4.3% | 0.2700 | 0.6970 |
| wiki_spike_ratio | -0.0085 | — | -0.122 | 1.1 | -0.0086 | 69 | -1.2% | 0.2760 | 0.6240 |
| KMID2 | -0.0078 | — | -0.045 | 1.1 | 0.0050 | 69 | 2.5% | 0.2940 | 0.8740 |
| composite_score | -0.0059 | — | -0.049 | 0.89 | — | 56 | -11.1% | 0.2420 | 0.5380 |
| short_vol_ratio | -0.0058 | — | -0.078 | 1.1 | -0.0023 | 69 | 3.8% | 0.3290 | 0.6380 |
| KSFT | -0.0007 | — | -0.004 | 1.1 | 0.0194 | 69 | 19.7% | 0.2790 | 0.8750 |
| MA_5 | 0.0003 | — | 0.001 | 1.1 | -0.0426 | 69 | -13.3% | 0.2410 | 0.4930 |
| reddit_mentions | — | — | — | — | — | 0 | -5.4% | 0.2100 | 0.4250 |
| reddit_sentiment | — | — | — | — | — | 0 | -5.4% | 0.2100 | 0.4250 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| MAX_60 | -0.0399 | -0.1277 | -0.3348 |
| annualized_vol | -0.1571 | -0.3173 | -0.3207 |
| pt_upside | -0.1134 | -0.2981 | — |
| STD_60 | -0.1038 | -0.2321 | -0.2971 |
| STD_20 | -0.1318 | -0.2670 | -0.2844 |
| ret_21d | -0.0167 | -0.0541 | 0.2742 |
| STD_10 | -0.1205 | -0.2516 | -0.2731 |
| SUMP_20 | -0.0279 | -0.0804 | 0.2718 |
| st_msg_count | -0.1129 | -0.2405 | -0.2708 |
| MA_60 | 0.0268 | 0.0150 | -0.2698 |
| RSV_60 | -0.0330 | -0.0197 | 0.2622 |
| ROC_20 | 0.0222 | 0.0537 | -0.2546 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 36211
embargo_days: 2
n_oos: 4216
oos_auc: 0.4228
oos_ic: -0.2494
oos_top_quintile_hit_rate: 0.149
oos_decile_spread: -0.0655
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
