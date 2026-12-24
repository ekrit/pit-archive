# Signal Evaluation — what actually works

_Generated: 2026-12-24T21:04:39.099725+00:00 · mode: from-store · horizon: 63d_

> 23573 feature snapshots across 116 dates → 13751 labeled examples at 63d horizon (pos rate 0.3009, 1544 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3128 | — | -1.015 | 1.17 | -0.2853 | 74 | -6.0% | 0.1590 | 0.4200 |
| pt_upside | -0.2853 | — | -2.934 | 0.79 | -0.3551 | 50 | 4.6% | 0.1520 | 0.5740 |
| STD_20 | -0.2654 | — | -1.241 | 1.17 | -0.2616 | 74 | -7.9% | 0.2160 | 0.4210 |
| STD_10 | -0.2450 | — | -1.209 | 1.17 | -0.2257 | 74 | 2.1% | 0.2440 | 0.4520 |
| STD_60 | -0.2342 | — | -0.932 | 1.17 | -0.2296 | 74 | -7.9% | 0.2180 | 0.3960 |
| st_msg_count | -0.2238 | — | -1.903 | 0.97 | -0.1979 | 61 | -15.6% | 0.2010 | 0.3650 |
| analyst_count | 0.2168 | — | 2.576 | 0.79 | 0.2042 | 50 | 1.9% | 0.3250 | 0.3910 |
| STD_5 | -0.2049 | — | -1.044 | 1.17 | -0.1841 | 74 | 2.2% | 0.2570 | 0.5520 |
| KLEN | -0.1879 | — | -0.921 | 1.17 | -0.1508 | 74 | 11.8% | 0.2780 | 0.7580 |
| pct_off_52w_high | 0.1848 | — | 0.863 | 1.17 | 0.2483 | 74 | -8.4% | 0.3000 | 0.4420 |
| MIN_20 | 0.1656 | — | 0.858 | 1.17 | 0.1975 | 74 | 6.2% | 0.3560 | 0.3620 |
| MIN_60 | 0.1621 | — | 1.095 | 1.17 | 0.1888 | 74 | 3.8% | 0.3790 | 0.2830 |
| MIN_10 | 0.1420 | — | 0.763 | 1.17 | 0.1251 | 74 | -0.1% | 0.3360 | 0.4220 |
| MAX_60 | -0.1326 | — | -0.61 | 1.17 | -0.2299 | 74 | -0.4% | 0.2160 | 0.3790 |
| KUP | -0.1298 | — | -0.841 | 1.17 | -0.0980 | 74 | -0.1% | 0.2660 | 0.7600 |
| CORR_60 | -0.1288 | — | -1.587 | 1.17 | -0.1211 | 74 | -10.3% | 0.2450 | 0.4460 |
| MAX_5 | -0.1144 | — | -0.523 | 1.17 | -0.1465 | 74 | -7.9% | 0.2460 | 0.4790 |
| MAX_10 | -0.1106 | — | -0.56 | 1.17 | -0.1717 | 74 | -9.8% | 0.2460 | 0.4180 |
| MIN_5 | 0.1069 | — | 0.519 | 1.17 | 0.0768 | 74 | -4.1% | 0.3240 | 0.5100 |
| CORR_20 | -0.1001 | — | -0.903 | 1.17 | -0.0954 | 74 | -0.8% | 0.2540 | 0.4890 |
| MAX_20 | -0.1001 | — | -0.565 | 1.17 | -0.2264 | 74 | 0.8% | 0.2230 | 0.4090 |
| eps_rev_vs_price | -0.0927 | — | -1.107 | 0.79 | -0.0993 | 50 | -5.8% | 0.1310 | 0.5230 |
| ret_63d | 0.0904 | — | 0.498 | 1.17 | 0.1302 | 74 | 4.4% | 0.3050 | 0.4770 |
| KLOW | -0.0903 | — | -0.601 | 1.17 | -0.0797 | 74 | 7.5% | 0.2810 | 0.7850 |
| CORR_10 | -0.0783 | — | -0.582 | 1.17 | -0.0747 | 74 | -2.5% | 0.2880 | 0.5510 |
| CNTP_60 | 0.0782 | — | 0.384 | 1.17 | 0.0946 | 74 | -1.8% | 0.3310 | 0.3880 |
| CORR_5 | -0.0744 | — | -0.519 | 1.17 | -0.0716 | 74 | 0.4% | 0.2870 | 0.6670 |
| news_count | -0.0710 | — | -0.729 | 0.94 | -0.0624 | 59 | -1.7% | 0.2510 | 0.4990 |
| ROC_60 | -0.0670 | — | -0.371 | 1.17 | -0.1292 | 74 | -3.1% | 0.2230 | 0.3700 |
| pct_above_52w_low | -0.0656 | — | -0.367 | 1.17 | -0.0522 | 74 | -4.9% | 0.3190 | 0.4330 |
| SUMP_20 | -0.0648 | — | -0.418 | 1.17 | -0.0509 | 74 | -4.4% | 0.2620 | 0.4730 |
| eps_rev_90d | -0.0525 | — | -0.377 | 0.79 | -0.0180 | 50 | -17.1% | 0.1320 | 0.5450 |
| news_sentiment | 0.0502 | — | 0.718 | 0.94 | 0.0482 | 59 | -2.3% | 0.3190 | 0.6170 |
| SUMP_10 | -0.0464 | — | -0.268 | 1.17 | -0.0261 | 74 | -2.0% | 0.2570 | 0.5170 |
| rsi_14 | -0.0456 | — | -0.248 | 0.97 | -0.0172 | 61 | -2.2% | 0.2480 | 0.5290 |
| st_trending | -0.0451 | — | -0.521 | 0.97 | 0.0108 | 61 | -3.8% | 0.2440 | 0.5340 |
| ROC_10 | 0.0406 | — | 0.227 | 1.17 | -0.0222 | 74 | 3.5% | 0.2590 | 0.4120 |
| st_sentiment | -0.0397 | — | -0.429 | 0.97 | -0.0393 | 61 | 2.1% | 0.3040 | 0.6460 |
| ret_21d | -0.0393 | — | -0.261 | 1.17 | — | 74 | -1.4% | 0.2390 | 0.4560 |
| ROC_20 | 0.0389 | — | 0.256 | 1.17 | -0.0678 | 74 | 3.8% | 0.2520 | 0.4140 |
| CNTP_10 | -0.0376 | — | -0.261 | 1.17 | -0.0204 | 74 | -5.5% | 0.2670 | 0.4820 |
| volume_spike_ratio | 0.0359 | — | 0.36 | 1.17 | 0.0590 | 74 | 0.7% | 0.3040 | 0.4930 |
| VMA_5 | 0.0335 | — | 0.259 | 1.17 | 0.0336 | 74 | -8.4% | 0.2640 | 0.6490 |
| SUMP_60 | 0.0321 | — | 0.188 | 1.17 | 0.0603 | 74 | -4.4% | 0.3040 | 0.4440 |
| MA_20 | 0.0299 | — | 0.162 | 1.17 | -0.0490 | 74 | -2.1% | 0.2440 | 0.3870 |
| RSV_20 | -0.0295 | — | -0.171 | 1.17 | -0.0091 | 74 | -0.3% | 0.2650 | 0.6130 |
| CNTP_20 | -0.0289 | — | -0.193 | 1.17 | -0.0063 | 74 | -8.5% | 0.2630 | 0.4300 |
| eps_rev_30d | -0.0259 | — | -0.247 | 0.79 | -0.0279 | 50 | -24.1% | 0.1970 | 0.5470 |
| VMA_10 | 0.0259 | — | 0.182 | 1.17 | 0.0204 | 74 | -13.4% | 0.2650 | 0.6090 |
| KMID | -0.0249 | — | -0.139 | 1.17 | -0.0020 | 74 | 11.5% | 0.2860 | 0.8740 |
| MA_10 | 0.0202 | — | 0.102 | 1.17 | -0.0300 | 74 | -1.9% | 0.2540 | 0.4090 |
| eps_rev_breadth | -0.0196 | — | -0.147 | 0.79 | -0.0028 | 50 | 0.4% | 0.2190 | 0.6360 |
| CNTP_5 | -0.0188 | — | -0.112 | 1.17 | -0.0040 | 74 | 5.6% | 0.2730 | 0.5870 |
| VMA_20 | 0.0183 | — | 0.133 | 1.17 | 0.0094 | 74 | -12.2% | 0.2720 | 0.5920 |
| ret_5d | -0.0180 | — | -0.083 | 1.17 | 0.0233 | 74 | 4.8% | 0.2570 | 0.6510 |
| ROC_5 | 0.0180 | — | 0.083 | 1.17 | -0.0276 | 74 | -4.8% | 0.2660 | 0.4590 |
| wiki_views_7d | -0.0161 | — | -0.201 | 1.17 | 0.0195 | 74 | -10.3% | 0.3110 | 0.3490 |
| SUMP_5 | -0.0152 | — | -0.078 | 1.17 | 0.0018 | 74 | 12.2% | 0.2910 | 0.6120 |
| RSV_60 | -0.0131 | — | -0.082 | 1.17 | 0.0122 | 74 | -4.1% | 0.2830 | 0.5060 |
| KMID2 | -0.0129 | — | -0.076 | 1.17 | -0.0022 | 74 | 2.1% | 0.3010 | 0.8800 |
| RSV_5 | 0.0102 | — | 0.051 | 1.17 | 0.0279 | 74 | 4.2% | 0.2860 | 0.7710 |
| RSV_10 | -0.0084 | — | -0.046 | 1.17 | 0.0140 | 74 | 3.9% | 0.2790 | 0.7060 |
| short_vol_ratio | -0.0083 | — | -0.111 | 1.17 | -0.0059 | 74 | 3.1% | 0.3350 | 0.6450 |
| VMA_60 | 0.0081 | — | 0.062 | 1.17 | -0.0033 | 74 | -7.9% | 0.2630 | 0.5790 |
| wiki_spike_ratio | -0.0078 | — | -0.116 | 1.17 | -0.0100 | 74 | -1.1% | 0.2820 | 0.6370 |
| MA_5 | 0.0077 | — | 0.033 | 1.17 | -0.0257 | 74 | -11.1% | 0.2530 | 0.4970 |
| KSFT | -0.0053 | — | -0.03 | 1.17 | 0.0121 | 74 | 18.7% | 0.2890 | 0.8800 |
| MA_60 | 0.0051 | — | 0.03 | 1.17 | -0.0962 | 74 | -0.4% | 0.2550 | 0.3760 |
| composite_score | 0.0040 | — | 0.034 | 0.97 | — | 61 | -10.0% | 0.2620 | 0.5370 |
| reddit_mentions | — | — | — | — | — | 0 | -1.9% | 0.2840 | 0.4140 |
| reddit_sentiment | — | — | — | — | — | 0 | -1.9% | 0.2840 | 0.4140 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| pt_upside | -0.0952 | -0.2853 | -0.3565 |
| annualized_vol | -0.1388 | -0.3128 | -0.3392 |
| MAX_60 | -0.0300 | -0.1326 | -0.3120 |
| STD_60 | -0.0907 | -0.2342 | -0.3062 |
| STD_20 | -0.1163 | -0.2654 | -0.2943 |
| STD_10 | -0.1026 | -0.2450 | -0.2785 |
| analyst_count | 0.1070 | 0.2168 | 0.2745 |
| st_msg_count | -0.0938 | -0.2238 | -0.2577 |
| STD_5 | -0.0763 | -0.2049 | -0.2512 |
| KLEN | -0.0982 | -0.1879 | -0.2480 |
| MA_60 | 0.0319 | 0.0051 | -0.2284 |
| RSV_60 | -0.0373 | -0.0131 | 0.2196 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 36640
embargo_days: 2
n_oos: 5288
oos_auc: 0.4505
oos_ic: -0.1759
oos_top_quintile_hit_rate: 0.205
oos_decile_spread: -0.0601
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
