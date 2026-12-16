# Signal Evaluation — what actually works

_Generated: 2026-12-16T20:08:56.643498+00:00 · mode: from-store · horizon: 63d_

> 22044 feature snapshots across 109 dates → 12674 labeled examples at 63d horizon (pos rate 0.2934, 1480 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3205 | — | -1.002 | 1.1 | -0.2932 | 69 | -6.7% | 0.1500 | 0.4100 |
| pt_upside | -0.3021 | — | -3.29 | 0.71 | -0.3893 | 45 | 6.4% | 0.1320 | 0.5800 |
| STD_20 | -0.2695 | — | -1.207 | 1.1 | -0.2724 | 69 | -9.3% | 0.2150 | 0.4220 |
| STD_10 | -0.2547 | — | -1.199 | 1.1 | -0.2435 | 69 | 0.6% | 0.2300 | 0.4550 |
| st_msg_count | -0.2422 | — | -2.12 | 0.89 | -0.2159 | 56 | -16.0% | 0.1860 | 0.3650 |
| STD_60 | -0.2344 | — | -0.896 | 1.1 | -0.2378 | 69 | -8.3% | 0.2150 | 0.3860 |
| analyst_count | 0.2210 | — | 2.597 | 0.71 | 0.2103 | 45 | 0.1% | 0.3100 | 0.4050 |
| STD_5 | -0.2143 | — | -1.048 | 1.1 | -0.2000 | 69 | 1.4% | 0.2460 | 0.5440 |
| KLEN | -0.1929 | — | -0.914 | 1.1 | -0.1551 | 69 | 12.3% | 0.2690 | 0.7460 |
| pct_off_52w_high | 0.1888 | — | 0.844 | 1.1 | 0.2639 | 69 | -8.4% | 0.2900 | 0.4390 |
| MIN_20 | 0.1703 | — | 0.852 | 1.1 | 0.1946 | 69 | 5.4% | 0.3560 | 0.3540 |
| MIN_60 | 0.1676 | — | 1.108 | 1.1 | 0.1852 | 69 | 3.5% | 0.3750 | 0.2750 |
| MIN_10 | 0.1425 | — | 0.733 | 1.1 | 0.1194 | 69 | 0.1% | 0.3310 | 0.4130 |
| CORR_60 | -0.1374 | — | -1.759 | 1.1 | -0.1268 | 69 | -9.7% | 0.2390 | 0.4370 |
| MAX_60 | -0.1302 | — | -0.574 | 1.1 | -0.2450 | 69 | -1.3% | 0.2150 | 0.3730 |
| KUP | -0.1267 | — | -0.797 | 1.1 | -0.0959 | 69 | 1.9% | 0.2660 | 0.7600 |
| MAX_5 | -0.1219 | — | -0.525 | 1.1 | -0.1655 | 69 | -10.2% | 0.2310 | 0.4790 |
| MAX_10 | -0.1151 | — | -0.54 | 1.1 | -0.1906 | 69 | -13.1% | 0.2320 | 0.4230 |
| MIN_5 | 0.1058 | — | 0.493 | 1.1 | 0.0705 | 69 | -4.2% | 0.3240 | 0.5040 |
| CORR_20 | -0.1040 | — | -0.912 | 1.1 | -0.0931 | 69 | 0.5% | 0.2470 | 0.4860 |
| eps_rev_vs_price | -0.1035 | — | -1.285 | 0.71 | -0.1146 | 45 | -6.6% | 0.1080 | 0.5310 |
| MAX_20 | -0.0986 | — | -0.523 | 1.1 | -0.2404 | 69 | -0.8% | 0.2210 | 0.4110 |
| KLOW | -0.0975 | — | -0.644 | 1.1 | -0.0893 | 69 | 8.4% | 0.2670 | 0.7820 |
| ret_63d | 0.0970 | — | 0.52 | 1.1 | 0.1491 | 69 | 5.8% | 0.3020 | 0.4660 |
| news_count | -0.0839 | — | -0.88 | 0.86 | -0.0754 | 54 | -2.4% | 0.2320 | 0.5010 |
| CNTP_60 | 0.0820 | — | 0.389 | 1.1 | 0.1043 | 69 | -1.1% | 0.3280 | 0.3870 |
| SUMP_20 | -0.0789 | — | -0.52 | 1.1 | -0.0513 | 69 | -3.5% | 0.2490 | 0.4690 |
| CORR_10 | -0.0746 | — | -0.531 | 1.1 | -0.0671 | 69 | -0.7% | 0.2880 | 0.5420 |
| CORR_5 | -0.0730 | — | -0.479 | 1.1 | -0.0672 | 69 | 1.3% | 0.2810 | 0.6590 |
| ROC_60 | -0.0706 | — | -0.376 | 1.1 | -0.1459 | 69 | -4.0% | 0.2070 | 0.3620 |
| pct_above_52w_low | -0.0659 | — | -0.356 | 1.1 | -0.0420 | 69 | -4.6% | 0.3080 | 0.4210 |
| rsi_14 | -0.0576 | — | -0.3 | 0.89 | -0.0123 | 56 | -0.7% | 0.2350 | 0.5290 |
| eps_rev_90d | -0.0537 | — | -0.37 | 0.71 | -0.0199 | 45 | -18.2% | 0.1180 | 0.5520 |
| st_trending | -0.0532 | — | -0.604 | 0.89 | 0.0072 | 56 | -5.5% | 0.2550 | 0.5470 |
| ret_21d | -0.0526 | — | -0.356 | 1.1 | — | 69 | 0.6% | 0.2320 | 0.4460 |
| news_sentiment | 0.0523 | — | 0.727 | 0.86 | 0.0514 | 54 | -2.1% | 0.3070 | 0.6160 |
| ROC_20 | 0.0520 | — | 0.348 | 1.1 | -0.0714 | 69 | 2.3% | 0.2480 | 0.4160 |
| SUMP_10 | -0.0508 | — | -0.272 | 1.1 | -0.0188 | 69 | -0.1% | 0.2440 | 0.5100 |
| ROC_10 | 0.0470 | — | 0.247 | 1.1 | -0.0307 | 69 | 5.3% | 0.2550 | 0.4200 |
| st_sentiment | -0.0453 | — | -0.505 | 0.89 | -0.0429 | 56 | 2.8% | 0.2960 | 0.6440 |
| CNTP_20 | -0.0446 | — | -0.313 | 1.1 | -0.0148 | 69 | -7.8% | 0.2500 | 0.4270 |
| CNTP_10 | -0.0422 | — | -0.276 | 1.1 | -0.0165 | 69 | -2.6% | 0.2520 | 0.4720 |
| VMA_5 | 0.0382 | — | 0.285 | 1.1 | 0.0370 | 69 | -9.0% | 0.2540 | 0.6440 |
| MA_20 | 0.0367 | — | 0.189 | 1.1 | -0.0600 | 69 | -5.3% | 0.2430 | 0.3900 |
| SUMP_60 | 0.0361 | — | 0.205 | 1.1 | 0.0744 | 69 | -3.0% | 0.2970 | 0.4380 |
| RSV_20 | -0.0353 | — | -0.194 | 1.1 | -0.0014 | 69 | 0.1% | 0.2550 | 0.6090 |
| VMA_10 | 0.0343 | — | 0.236 | 1.1 | 0.0268 | 69 | -13.1% | 0.2500 | 0.6040 |
| volume_spike_ratio | 0.0303 | — | 0.283 | 1.1 | 0.0516 | 69 | -0.7% | 0.3020 | 0.4890 |
| VMA_20 | 0.0268 | — | 0.188 | 1.1 | 0.0166 | 69 | -12.2% | 0.2580 | 0.5880 |
| eps_rev_30d | -0.0237 | — | -0.225 | 0.71 | -0.0193 | 45 | -25.3% | 0.1880 | 0.5500 |
| eps_rev_breadth | -0.0193 | — | -0.142 | 0.71 | -0.0016 | 45 | -0.6% | 0.1880 | 0.6360 |
| RSV_60 | -0.0179 | — | -0.108 | 1.1 | 0.0202 | 69 | -3.0% | 0.2790 | 0.5040 |
| KMID | -0.0173 | — | -0.094 | 1.1 | 0.0089 | 69 | 12.0% | 0.2800 | 0.8680 |
| MA_10 | 0.0167 | — | 0.077 | 1.1 | -0.0474 | 69 | -5.8% | 0.2400 | 0.4100 |
| VMA_60 | 0.0162 | — | 0.119 | 1.1 | 0.0030 | 69 | -7.0% | 0.2500 | 0.5740 |
| wiki_views_7d | -0.0158 | — | -0.192 | 1.1 | 0.0194 | 69 | -2.3% | 0.3000 | 0.3440 |
| RSV_5 | 0.0146 | — | 0.068 | 1.1 | 0.0395 | 69 | 4.6% | 0.2770 | 0.7610 |
| CNTP_5 | -0.0138 | — | -0.077 | 1.1 | 0.0071 | 69 | 10.2% | 0.2710 | 0.5730 |
| MA_60 | 0.0132 | — | 0.075 | 1.1 | -0.1056 | 69 | -2.1% | 0.2490 | 0.3730 |
| ret_5d | -0.0121 | — | -0.052 | 1.1 | 0.0422 | 69 | 8.2% | 0.2510 | 0.6340 |
| ROC_5 | 0.0121 | — | 0.052 | 1.1 | -0.0473 | 69 | -8.2% | 0.2470 | 0.4600 |
| SUMP_5 | -0.0104 | — | -0.049 | 1.1 | 0.0154 | 69 | 14.2% | 0.2830 | 0.6000 |
| wiki_spike_ratio | -0.0078 | — | -0.113 | 1.1 | -0.0081 | 69 | -1.1% | 0.2780 | 0.6250 |
| KMID2 | -0.0072 | — | -0.041 | 1.1 | 0.0054 | 69 | 1.7% | 0.2930 | 0.8750 |
| RSV_10 | -0.0072 | — | -0.037 | 1.1 | 0.0250 | 69 | 4.5% | 0.2710 | 0.6970 |
| composite_score | -0.0055 | — | -0.046 | 0.89 | — | 56 | -11.1% | 0.2430 | 0.5380 |
| short_vol_ratio | -0.0049 | — | -0.066 | 1.1 | -0.0014 | 69 | 3.9% | 0.3280 | 0.6380 |
| MA_5 | -0.0021 | — | -0.008 | 1.1 | -0.0445 | 69 | -13.6% | 0.2370 | 0.4930 |
| KSFT | -0.0010 | — | -0.005 | 1.1 | 0.0188 | 69 | 18.8% | 0.2780 | 0.8750 |
| reddit_mentions | — | — | — | — | — | 0 | -7.3% | 0.2040 | 0.4240 |
| reddit_sentiment | — | — | — | — | — | 0 | -7.3% | 0.2040 | 0.4240 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| MAX_60 | -0.0443 | -0.1302 | -0.3401 |
| annualized_vol | -0.1621 | -0.3205 | -0.3265 |
| STD_60 | -0.1082 | -0.2344 | -0.3028 |
| pt_upside | -0.1194 | -0.3021 | — |
| STD_20 | -0.1356 | -0.2695 | -0.2887 |
| st_msg_count | -0.1155 | -0.2422 | -0.2767 |
| ret_21d | -0.0134 | -0.0526 | 0.2761 |
| STD_10 | -0.1242 | -0.2547 | -0.2758 |
| SUMP_20 | -0.0262 | -0.0789 | 0.2744 |
| MA_60 | 0.0228 | 0.0132 | -0.2733 |
| RSV_60 | -0.0298 | -0.0179 | 0.2657 |
| ROC_20 | 0.0195 | 0.0520 | -0.2565 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 36205
embargo_days: 2
n_oos: 4212
oos_auc: 0.4112
oos_ic: -0.2611
oos_top_quintile_hit_rate: 0.143
oos_decile_spread: -0.0971
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
