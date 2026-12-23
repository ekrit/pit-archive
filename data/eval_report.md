# Signal Evaluation — what actually works

_Generated: 2026-12-23T14:28:02.134255+00:00 · mode: from-store · horizon: 63d_

> 23354 feature snapshots across 115 dates → 13533 labeled examples at 63d horizon (pos rate 0.3005, 1537 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3123 | — | -1.006 | 1.16 | -0.2848 | 73 | -5.9% | 0.1590 | 0.4160 |
| pt_upside | -0.2857 | — | -2.895 | 0.78 | -0.3602 | 49 | 4.4% | 0.1520 | 0.5730 |
| STD_20 | -0.2647 | — | -1.232 | 1.16 | -0.2637 | 73 | -7.9% | 0.2190 | 0.4200 |
| STD_10 | -0.2461 | — | -1.207 | 1.16 | -0.2311 | 73 | 2.1% | 0.2420 | 0.4500 |
| STD_60 | -0.2328 | — | -0.921 | 1.16 | -0.2306 | 73 | -7.7% | 0.2180 | 0.3930 |
| st_msg_count | -0.2245 | — | -1.903 | 0.95 | -0.1988 | 60 | -15.3% | 0.2020 | 0.3650 |
| analyst_count | 0.2149 | — | 2.508 | 0.78 | 0.2033 | 49 | 1.8% | 0.3230 | 0.3930 |
| STD_5 | -0.2047 | — | -1.036 | 1.16 | -0.1878 | 73 | 2.4% | 0.2560 | 0.5520 |
| KLEN | -0.1858 | — | -0.906 | 1.16 | -0.1490 | 73 | 12.3% | 0.2770 | 0.7550 |
| pct_off_52w_high | 0.1838 | — | 0.853 | 1.16 | 0.2488 | 73 | -8.7% | 0.2980 | 0.4430 |
| MIN_20 | 0.1645 | — | 0.843 | 1.16 | 0.1963 | 73 | 6.0% | 0.3550 | 0.3600 |
| MIN_60 | 0.1620 | — | 1.087 | 1.16 | 0.1881 | 73 | 3.5% | 0.3770 | 0.2800 |
| MIN_10 | 0.1395 | — | 0.743 | 1.16 | 0.1227 | 73 | -0.2% | 0.3330 | 0.4210 |
| KUP | -0.1309 | — | -0.839 | 1.16 | -0.1001 | 73 | -0.0% | 0.2660 | 0.7580 |
| MAX_60 | -0.1308 | — | -0.599 | 1.16 | -0.2323 | 73 | -0.3% | 0.2200 | 0.3770 |
| CORR_60 | -0.1288 | — | -1.568 | 1.16 | -0.1205 | 73 | -10.2% | 0.2440 | 0.4450 |
| MAX_5 | -0.1165 | — | -0.529 | 1.16 | -0.1518 | 73 | -8.0% | 0.2430 | 0.4800 |
| MAX_10 | -0.1114 | — | -0.559 | 1.16 | -0.1769 | 73 | -10.1% | 0.2430 | 0.4170 |
| MIN_5 | 0.1037 | — | 0.502 | 1.16 | 0.0741 | 73 | -4.2% | 0.3250 | 0.5100 |
| CORR_20 | -0.0998 | — | -0.896 | 1.16 | -0.0942 | 73 | -0.6% | 0.2530 | 0.4890 |
| MAX_20 | -0.0984 | — | -0.555 | 1.16 | -0.2288 | 73 | 0.9% | 0.2250 | 0.4080 |
| eps_rev_vs_price | -0.0947 | — | -1.135 | 0.78 | -0.0997 | 49 | -5.9% | 0.1310 | 0.5200 |
| KLOW | -0.0922 | — | -0.61 | 1.16 | -0.0816 | 73 | 7.5% | 0.2800 | 0.7840 |
| ret_63d | 0.0919 | — | 0.505 | 1.16 | 0.1339 | 73 | 4.5% | 0.3050 | 0.4750 |
| CNTP_60 | 0.0787 | — | 0.383 | 1.16 | 0.0963 | 73 | -1.8% | 0.3300 | 0.3890 |
| CORR_10 | -0.0752 | — | -0.556 | 1.16 | -0.0717 | 73 | -2.1% | 0.2890 | 0.5490 |
| news_count | -0.0740 | — | -0.769 | 0.92 | -0.0652 | 58 | -1.3% | 0.2500 | 0.5010 |
| CORR_5 | -0.0740 | — | -0.514 | 1.16 | -0.0709 | 73 | 0.5% | 0.2860 | 0.6660 |
| SUMP_20 | -0.0682 | — | -0.446 | 1.16 | -0.0521 | 73 | -4.4% | 0.2600 | 0.4730 |
| ROC_60 | -0.0663 | — | -0.364 | 1.16 | -0.1319 | 73 | -3.2% | 0.2220 | 0.3670 |
| pct_above_52w_low | -0.0647 | — | -0.36 | 1.16 | -0.0495 | 73 | -4.8% | 0.3180 | 0.4300 |
| eps_rev_90d | -0.0528 | — | -0.375 | 0.78 | -0.0153 | 49 | -17.5% | 0.1300 | 0.5450 |
| news_sentiment | 0.0485 | — | 0.694 | 0.92 | 0.0469 | 58 | -2.6% | 0.3140 | 0.6170 |
| rsi_14 | -0.0478 | — | -0.258 | 0.95 | -0.0167 | 60 | -1.9% | 0.2470 | 0.5300 |
| st_trending | -0.0473 | — | -0.548 | 0.95 | 0.0156 | 60 | -4.0% | 0.2480 | 0.5350 |
| SUMP_10 | -0.0463 | — | -0.264 | 1.16 | -0.0245 | 73 | -1.4% | 0.2560 | 0.5160 |
| ret_21d | -0.0426 | — | -0.287 | 1.16 | — | 73 | -1.3% | 0.2380 | 0.4560 |
| ROC_20 | 0.0423 | — | 0.283 | 1.16 | -0.0700 | 73 | 3.8% | 0.2520 | 0.4130 |
| ROC_10 | 0.0418 | — | 0.232 | 1.16 | -0.0250 | 73 | 2.9% | 0.2590 | 0.4130 |
| st_sentiment | -0.0410 | — | -0.443 | 0.95 | -0.0401 | 60 | 2.0% | 0.3020 | 0.6460 |
| CNTP_10 | -0.0371 | — | -0.253 | 1.16 | -0.0184 | 73 | -5.3% | 0.2640 | 0.4810 |
| volume_spike_ratio | 0.0345 | — | 0.345 | 1.16 | 0.0555 | 73 | 0.4% | 0.3030 | 0.4930 |
| VMA_5 | 0.0326 | — | 0.248 | 1.16 | 0.0329 | 73 | -8.6% | 0.2650 | 0.6490 |
| SUMP_60 | 0.0323 | — | 0.188 | 1.16 | 0.0623 | 73 | -4.2% | 0.3030 | 0.4440 |
| MA_20 | 0.0321 | — | 0.175 | 1.16 | -0.0526 | 73 | -2.5% | 0.2450 | 0.3870 |
| CNTP_20 | -0.0317 | — | -0.213 | 1.16 | -0.0074 | 73 | -8.6% | 0.2620 | 0.4300 |
| RSV_20 | -0.0314 | — | -0.182 | 1.16 | -0.0093 | 73 | -0.2% | 0.2650 | 0.6150 |
| VMA_10 | 0.0261 | — | 0.182 | 1.16 | 0.0208 | 73 | -13.4% | 0.2630 | 0.6080 |
| eps_rev_30d | -0.0244 | — | -0.234 | 0.78 | -0.0243 | 49 | -24.6% | 0.1950 | 0.5470 |
| KMID | -0.0196 | — | -0.111 | 1.16 | 0.0026 | 73 | 12.3% | 0.2870 | 0.8720 |
| VMA_20 | 0.0192 | — | 0.139 | 1.16 | 0.0103 | 73 | -12.3% | 0.2710 | 0.5910 |
| MA_10 | 0.0184 | — | 0.092 | 1.16 | -0.0352 | 73 | -2.3% | 0.2510 | 0.4080 |
| CNTP_5 | -0.0175 | — | -0.103 | 1.16 | -0.0019 | 73 | -2.5% | 0.2740 | 0.5860 |
| eps_rev_breadth | -0.0173 | — | -0.13 | 0.78 | -0.0007 | 49 | -1.4% | 0.2170 | 0.6320 |
| ret_5d | -0.0164 | — | -0.075 | 1.16 | 0.0273 | 73 | 5.0% | 0.2570 | 0.6490 |
| ROC_5 | 0.0164 | — | 0.075 | 1.16 | -0.0324 | 73 | -5.0% | 0.2630 | 0.4590 |
| wiki_views_7d | -0.0153 | — | -0.191 | 1.16 | 0.0231 | 73 | -9.0% | 0.3110 | 0.3490 |
| RSV_60 | -0.0147 | — | -0.091 | 1.16 | 0.0119 | 73 | -4.1% | 0.2820 | 0.5070 |
| SUMP_5 | -0.0143 | — | -0.072 | 1.16 | 0.0038 | 73 | 12.4% | 0.2920 | 0.6110 |
| RSV_5 | 0.0119 | — | 0.058 | 1.16 | 0.0301 | 73 | 4.4% | 0.2890 | 0.7690 |
| wiki_spike_ratio | -0.0097 | — | -0.143 | 1.16 | -0.0127 | 73 | -1.4% | 0.2810 | 0.6340 |
| short_vol_ratio | -0.0086 | — | -0.116 | 1.16 | -0.0062 | 73 | 3.2% | 0.3340 | 0.6450 |
| VMA_60 | 0.0084 | — | 0.064 | 1.16 | -0.0031 | 73 | -7.7% | 0.2630 | 0.5780 |
| KMID2 | -0.0083 | — | -0.049 | 1.16 | 0.0014 | 73 | 2.2% | 0.3040 | 0.8790 |
| RSV_10 | -0.0081 | — | -0.044 | 1.16 | 0.0156 | 73 | 4.2% | 0.2800 | 0.7060 |
| MA_60 | 0.0076 | — | 0.045 | 1.16 | -0.0982 | 73 | -0.7% | 0.2580 | 0.3740 |
| MA_5 | 0.0043 | — | 0.018 | 1.16 | -0.0301 | 73 | -11.4% | 0.2500 | 0.4960 |
| composite_score | 0.0020 | — | 0.017 | 0.95 | — | 60 | -10.5% | 0.2600 | 0.5370 |
| KSFT | -0.0003 | — | -0.002 | 1.16 | 0.0164 | 73 | 19.3% | 0.2900 | 0.8780 |
| reddit_mentions | — | — | — | — | — | 0 | -1.2% | 0.2770 | 0.4160 |
| reddit_sentiment | — | — | — | — | — | 0 | -1.2% | 0.2770 | 0.4160 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| pt_upside | -0.0987 | -0.2857 | -0.3593 |
| annualized_vol | -0.1429 | -0.3123 | -0.3357 |
| MAX_60 | -0.0317 | -0.1308 | -0.3173 |
| STD_60 | -0.0926 | -0.2328 | -0.3045 |
| STD_20 | -0.1185 | -0.2647 | -0.2921 |
| STD_10 | -0.1063 | -0.2461 | -0.2779 |
| analyst_count | 0.1048 | 0.2149 | 0.2693 |
| st_msg_count | -0.0965 | -0.2245 | -0.2558 |
| STD_5 | -0.0793 | -0.2047 | -0.2471 |
| KLEN | -0.0982 | -0.1858 | -0.2410 |
| MA_60 | 0.0306 | 0.0076 | -0.2368 |
| RSV_60 | -0.0369 | -0.0147 | 0.2295 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 36434
embargo_days: 2
n_oos: 5072
oos_auc: 0.4447
oos_ic: -0.1893
oos_top_quintile_hit_rate: 0.2
oos_decile_spread: -0.0563
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
