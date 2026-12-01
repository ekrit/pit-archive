# Signal Evaluation — what actually works

_Generated: 2026-12-01T06:42:27.835855+00:00 · mode: from-store · horizon: 63d_

> 19389 feature snapshots across 98 dates → 10179 labeled examples at 63d horizon (pos rate 0.3141, 1306 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| pt_upside | -0.3258 | — | -3.86 | 0.54 | -0.4317 | 34 | 11.5% | 0.1280 | 0.6100 |
| annualized_vol | -0.2874 | — | -0.844 | 0.9 | -0.2588 | 57 | -2.6% | 0.1630 | 0.4020 |
| analyst_count | 0.2469 | — | 3.003 | 0.54 | 0.2406 | 34 | -1.2% | 0.3510 | 0.4400 |
| STD_20 | -0.2345 | — | -1.018 | 0.9 | -0.2454 | 57 | -5.9% | 0.2380 | 0.4130 |
| STD_10 | -0.2187 | — | -1.012 | 0.9 | -0.2136 | 57 | 7.0% | 0.2600 | 0.4460 |
| st_msg_count | -0.2158 | — | -1.972 | 0.7 | -0.1911 | 44 | -14.3% | 0.2220 | 0.3610 |
| STD_60 | -0.2085 | — | -0.745 | 0.9 | -0.2185 | 57 | -7.4% | 0.2220 | 0.3650 |
| MIN_20 | 0.1891 | — | 0.94 | 0.9 | 0.1965 | 57 | 5.9% | 0.3980 | 0.3340 |
| KLEN | -0.1801 | — | -0.8 | 0.9 | -0.1445 | 57 | 15.3% | 0.2730 | 0.7330 |
| STD_5 | -0.1783 | — | -0.869 | 0.9 | -0.1702 | 57 | 8.2% | 0.2770 | 0.5360 |
| MIN_10 | 0.1756 | — | 0.941 | 0.9 | 0.1470 | 57 | -0.1% | 0.3700 | 0.3920 |
| pct_off_52w_high | 0.1727 | — | 0.716 | 0.9 | 0.2487 | 57 | -13.9% | 0.3100 | 0.4370 |
| MIN_60 | 0.1622 | — | 1.036 | 0.9 | 0.1631 | 57 | 3.3% | 0.4050 | 0.2660 |
| CORR_60 | -0.1382 | — | -1.735 | 0.9 | -0.1183 | 57 | -9.5% | 0.2450 | 0.4100 |
| MIN_5 | 0.1340 | — | 0.645 | 0.9 | 0.0960 | 57 | -5.3% | 0.3530 | 0.4870 |
| MAX_60 | -0.1143 | — | -0.476 | 0.9 | -0.2310 | 57 | -0.1% | 0.2280 | 0.3580 |
| ret_63d | 0.1114 | — | 0.558 | 0.9 | 0.1804 | 57 | 7.2% | 0.3260 | 0.4620 |
| KUP | -0.1112 | — | -0.695 | 0.9 | -0.0810 | 57 | 4.3% | 0.2800 | 0.7440 |
| SUMP_10 | -0.1111 | — | -0.821 | 0.9 | -0.0826 | 57 | -3.6% | 0.2460 | 0.5160 |
| CORR_20 | -0.1098 | — | -1.02 | 0.9 | -0.0880 | 57 | -6.5% | 0.2590 | 0.4690 |
| rsi_14 | -0.1088 | — | -0.771 | 0.7 | -0.0616 | 44 | -1.4% | 0.2370 | 0.5570 |
| eps_rev_vs_price | -0.1039 | — | -1.176 | 0.54 | -0.1206 | 34 | -7.6% | 0.1010 | 0.5470 |
| ROC_10 | 0.1020 | — | 0.693 | 0.9 | 0.0287 | 57 | 9.9% | 0.3020 | 0.4210 |
| SUMP_20 | -0.1005 | — | -0.763 | 0.9 | -0.0700 | 57 | -3.9% | 0.2670 | 0.4700 |
| CNTP_10 | -0.0956 | — | -0.924 | 0.9 | -0.0691 | 57 | -5.9% | 0.2460 | 0.4780 |
| CNTP_60 | 0.0918 | — | 0.405 | 0.9 | 0.1161 | 57 | -0.5% | 0.3630 | 0.3860 |
| ROC_60 | -0.0914 | — | -0.477 | 0.9 | -0.1798 | 57 | -6.0% | 0.2050 | 0.3550 |
| RSV_20 | -0.0824 | — | -0.567 | 0.9 | -0.0493 | 57 | -1.5% | 0.2620 | 0.6100 |
| MA_10 | 0.0818 | — | 0.498 | 0.9 | 0.0167 | 57 | -1.9% | 0.3030 | 0.4100 |
| MA_20 | 0.0808 | — | 0.518 | 0.9 | -0.0056 | 57 | -3.3% | 0.2900 | 0.3770 |
| ret_5d | -0.0768 | — | -0.403 | 0.9 | -0.0186 | 57 | 0.7% | 0.2400 | 0.6250 |
| ROC_5 | 0.0768 | — | 0.403 | 0.9 | 0.0163 | 57 | -0.7% | 0.3130 | 0.4660 |
| SUMP_5 | -0.0759 | — | -0.472 | 0.9 | -0.0474 | 57 | 12.4% | 0.2750 | 0.5990 |
| KLOW | -0.0755 | — | -0.493 | 0.9 | -0.0701 | 57 | 11.5% | 0.2870 | 0.7790 |
| RSV_10 | -0.0746 | — | -0.543 | 0.9 | -0.0387 | 57 | 1.4% | 0.2630 | 0.6950 |
| CNTP_5 | -0.0732 | — | -0.57 | 0.9 | -0.0465 | 57 | 8.4% | 0.2610 | 0.5690 |
| ret_21d | -0.0695 | — | -0.534 | 0.9 | — | 57 | 1.1% | 0.2350 | 0.4450 |
| ROC_20 | 0.0693 | — | 0.537 | 0.9 | -0.0515 | 57 | 2.9% | 0.2770 | 0.4020 |
| CORR_10 | -0.0668 | — | -0.67 | 0.9 | -0.0527 | 57 | -1.5% | 0.3060 | 0.5280 |
| CORR_5 | -0.0668 | — | -0.536 | 0.9 | -0.0569 | 57 | 1.2% | 0.2850 | 0.6500 |
| CNTP_20 | -0.0651 | — | -0.506 | 0.9 | -0.0341 | 57 | -8.7% | 0.2690 | 0.4340 |
| MA_5 | 0.0613 | — | 0.288 | 0.9 | 0.0164 | 57 | -11.1% | 0.2950 | 0.5030 |
| news_sentiment | 0.0592 | — | 0.906 | 0.67 | 0.0591 | 42 | -3.0% | 0.3270 | 0.6170 |
| pct_above_52w_low | -0.0591 | — | -0.302 | 0.9 | -0.0164 | 57 | -4.7% | 0.3240 | 0.4060 |
| MAX_5 | -0.0580 | — | -0.293 | 0.9 | -0.1106 | 57 | -0.6% | 0.2790 | 0.4830 |
| SUMP_60 | 0.0580 | — | 0.32 | 0.9 | 0.1113 | 57 | -0.2% | 0.3220 | 0.4230 |
| news_count | -0.0572 | — | -0.73 | 0.67 | -0.0475 | 42 | 3.1% | 0.2860 | 0.5140 |
| MAX_20 | -0.0536 | — | -0.323 | 0.9 | -0.2047 | 57 | 3.7% | 0.2440 | 0.3980 |
| volume_spike_ratio | 0.0514 | — | 0.488 | 0.9 | 0.0675 | 57 | 1.3% | 0.3250 | 0.4910 |
| MAX_10 | -0.0513 | — | -0.295 | 0.9 | -0.1372 | 57 | -1.5% | 0.2790 | 0.4180 |
| RSV_5 | -0.0481 | — | -0.28 | 0.9 | -0.0186 | 57 | 2.0% | 0.2660 | 0.7510 |
| st_sentiment | -0.0433 | — | -0.45 | 0.7 | -0.0383 | 44 | 4.4% | 0.3180 | 0.6510 |
| KMID | -0.0418 | — | -0.25 | 0.9 | -0.0137 | 57 | 14.9% | 0.2710 | 0.8590 |
| KMID2 | -0.0372 | — | -0.241 | 0.9 | -0.0196 | 57 | 0.2% | 0.2950 | 0.8700 |
| composite_score | 0.0349 | — | 0.379 | 0.7 | — | 44 | -8.4% | 0.2710 | 0.5530 |
| st_trending | -0.0344 | — | -0.425 | 0.7 | -0.0062 | 44 | 2.9% | 0.2810 | 0.5380 |
| RSV_60 | -0.0302 | — | -0.179 | 0.9 | 0.0207 | 57 | -4.0% | 0.3020 | 0.5030 |
| KSFT | -0.0235 | — | -0.14 | 0.9 | -0.0029 | 57 | 22.7% | 0.2770 | 0.8630 |
| VMA_5 | 0.0215 | — | 0.197 | 0.9 | 0.0223 | 57 | -9.6% | 0.3210 | 0.6480 |
| MA_60 | 0.0213 | — | 0.126 | 0.9 | -0.1081 | 57 | -2.6% | 0.2710 | 0.3620 |
| VMA_60 | -0.0162 | — | -0.143 | 0.9 | -0.0266 | 57 | -1.1% | 0.3190 | 0.5660 |
| eps_rev_90d | -0.0161 | — | -0.116 | 0.54 | 0.0133 | 34 | -22.5% | 0.1370 | 0.5850 |
| short_vol_ratio | -0.0145 | — | -0.197 | 0.9 | -0.0109 | 57 | 2.1% | 0.3430 | 0.6250 |
| VMA_20 | -0.0095 | — | -0.085 | 0.9 | -0.0161 | 57 | -5.8% | 0.3270 | 0.5880 |
| eps_rev_breadth | 0.0066 | — | 0.047 | 0.54 | 0.0284 | 34 | 1.0% | 0.1910 | 0.6560 |
| VMA_10 | 0.0053 | — | 0.045 | 0.9 | 0.0003 | 57 | -13.5% | 0.3150 | 0.6070 |
| wiki_views_7d | -0.0027 | — | -0.035 | 0.9 | 0.0240 | 57 | -15.4% | 0.3200 | 0.3330 |
| wiki_spike_ratio | 0.0025 | — | 0.038 | 0.9 | 0.0001 | 57 | -0.6% | 0.3000 | 0.6200 |
| eps_rev_30d | -0.0016 | — | -0.015 | 0.54 | -0.0015 | 34 | -32.6% | 0.1970 | 0.5730 |
| reddit_mentions | — | — | — | — | — | 0 | -8.4% | 0.2810 | 0.4130 |
| reddit_sentiment | — | — | — | — | — | 0 | -8.4% | 0.2810 | 0.4130 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| ret_21d | -0.0175 | -0.0695 | 0.4293 |
| ROC_20 | 0.0239 | 0.0693 | -0.4194 |
| SUMP_20 | -0.0331 | -0.1005 | 0.3900 |
| pt_upside | -0.1445 | -0.3258 | — |
| MAX_20 | -0.0464 | -0.0536 | -0.3207 |
| MA_20 | 0.0218 | 0.0808 | -0.3085 |
| MAX_60 | -0.0451 | -0.1143 | -0.2944 |
| annualized_vol | -0.1869 | -0.2874 | -0.2241 |
| RSV_20 | -0.0186 | -0.0824 | 0.2867 |
| MA_60 | 0.0293 | 0.0213 | -0.2799 |
| CNTP_20 | -0.0063 | -0.0651 | 0.2669 |
| rsi_14 | -0.0110 | -0.1088 | 0.2633 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 34610
embargo_days: 2
n_oos: 1716
oos_auc: 0.4025
oos_ic: -0.273
oos_top_quintile_hit_rate: 0.149
oos_decile_spread: -0.1162
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
