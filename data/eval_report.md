# Signal Evaluation — what actually works

_Generated: 2026-12-25T21:09:17.117132+00:00 · mode: from-store · horizon: 63d_

> 23792 feature snapshots across 117 dates → 13965 labeled examples at 63d horizon (pos rate 0.3015, 1572 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| annualized_vol | -0.3139 | — | -1.025 | 1.19 | -0.2851 | 75 | -5.3% | 0.1590 | 0.4240 |
| pt_upside | -0.2837 | — | -2.95 | 0.81 | -0.3425 | 51 | 4.7% | 0.1550 | 0.5790 |
| STD_20 | -0.2671 | — | -1.256 | 1.19 | -0.2619 | 75 | -6.9% | 0.2150 | 0.4240 |
| STD_10 | -0.2453 | — | -1.219 | 1.19 | -0.2250 | 75 | 1.9% | 0.2420 | 0.4560 |
| STD_60 | -0.2348 | — | -0.941 | 1.19 | -0.2257 | 75 | -7.0% | 0.2180 | 0.4000 |
| st_msg_count | -0.2200 | — | -1.84 | 0.98 | -0.1936 | 62 | -13.5% | 0.2050 | 0.3690 |
| analyst_count | 0.2143 | — | 2.532 | 0.81 | 0.2021 | 51 | 1.8% | 0.3260 | 0.3910 |
| STD_5 | -0.2062 | — | -1.058 | 1.19 | -0.1851 | 75 | 1.9% | 0.2570 | 0.5550 |
| pct_off_52w_high | 0.1857 | — | 0.873 | 1.19 | 0.2445 | 75 | -9.2% | 0.3030 | 0.4430 |
| KLEN | -0.1841 | — | -0.896 | 1.19 | -0.1484 | 75 | 11.9% | 0.2790 | 0.7600 |
| MIN_20 | 0.1633 | — | 0.848 | 1.19 | 0.1977 | 75 | 5.9% | 0.3560 | 0.3630 |
| MIN_60 | 0.1605 | — | 1.085 | 1.19 | 0.1899 | 75 | 4.0% | 0.3780 | 0.2860 |
| MIN_10 | 0.1413 | — | 0.763 | 1.19 | 0.1260 | 75 | 0.2% | 0.3360 | 0.4230 |
| MAX_60 | -0.1346 | — | -0.621 | 1.19 | -0.2251 | 75 | 0.3% | 0.2170 | 0.3830 |
| CORR_60 | -0.1306 | — | -1.609 | 1.19 | -0.1219 | 75 | -10.4% | 0.2460 | 0.4500 |
| KUP | -0.1269 | — | -0.816 | 1.19 | -0.0971 | 75 | 0.0% | 0.2670 | 0.7630 |
| MAX_5 | -0.1158 | — | -0.534 | 1.19 | -0.1432 | 75 | -7.9% | 0.2450 | 0.4830 |
| MAX_10 | -0.1125 | — | -0.573 | 1.19 | -0.1688 | 75 | -9.8% | 0.2470 | 0.4220 |
| MIN_5 | 0.1076 | — | 0.525 | 1.19 | 0.0786 | 75 | -3.9% | 0.3280 | 0.5100 |
| MAX_20 | -0.1042 | — | -0.583 | 1.19 | -0.2265 | 75 | 1.4% | 0.2210 | 0.4120 |
| CORR_20 | -0.1012 | — | -0.912 | 1.19 | -0.0945 | 75 | -1.1% | 0.2570 | 0.4930 |
| eps_rev_vs_price | -0.0926 | — | -1.122 | 0.81 | -0.0971 | 51 | -5.7% | 0.1350 | 0.5260 |
| KLOW | -0.0920 | — | -0.616 | 1.19 | -0.0833 | 75 | 6.2% | 0.2820 | 0.7870 |
| ret_63d | 0.0894 | — | 0.495 | 1.19 | 0.1256 | 75 | 3.4% | 0.3050 | 0.4770 |
| CORR_10 | -0.0781 | — | -0.584 | 1.19 | -0.0728 | 75 | -2.5% | 0.2880 | 0.5550 |
| CNTP_60 | 0.0759 | — | 0.374 | 1.19 | 0.0907 | 75 | -5.8% | 0.3270 | 0.3880 |
| CORR_5 | -0.0751 | — | -0.526 | 1.19 | -0.0706 | 75 | 0.0% | 0.2890 | 0.6720 |
| news_count | -0.0703 | — | -0.728 | 0.95 | -0.0619 | 60 | -2.5% | 0.2530 | 0.5010 |
| ROC_60 | -0.0670 | — | -0.373 | 1.19 | -0.1245 | 75 | -2.0% | 0.2250 | 0.3730 |
| pct_above_52w_low | -0.0658 | — | -0.37 | 1.19 | -0.0554 | 75 | -4.9% | 0.3180 | 0.4340 |
| SUMP_20 | -0.0594 | — | -0.37 | 1.19 | -0.0486 | 75 | -4.2% | 0.2660 | 0.4740 |
| eps_rev_90d | -0.0548 | — | -0.397 | 0.81 | -0.0214 | 51 | -16.7% | 0.1330 | 0.5440 |
| news_sentiment | 0.0508 | — | 0.728 | 0.95 | 0.0482 | 60 | -2.3% | 0.3220 | 0.6170 |
| st_trending | -0.0436 | — | -0.505 | 0.98 | 0.0163 | 62 | -4.4% | 0.2410 | 0.5350 |
| SUMP_10 | -0.0424 | — | -0.242 | 1.19 | -0.0253 | 75 | -2.0% | 0.2590 | 0.5180 |
| rsi_14 | -0.0400 | — | -0.214 | 0.98 | -0.0159 | 62 | -2.0% | 0.2520 | 0.5310 |
| st_sentiment | -0.0384 | — | -0.415 | 0.98 | -0.0385 | 62 | 2.1% | 0.3040 | 0.6420 |
| ROC_10 | 0.0365 | — | 0.202 | 1.19 | -0.0213 | 75 | 3.4% | 0.2570 | 0.4170 |
| CNTP_10 | -0.0358 | — | -0.248 | 1.19 | -0.0206 | 75 | -5.1% | 0.2630 | 0.4840 |
| volume_spike_ratio | 0.0349 | — | 0.352 | 1.19 | 0.0567 | 75 | -0.4% | 0.3050 | 0.4940 |
| ret_21d | -0.0345 | — | -0.222 | 1.19 | — | 75 | -2.2% | 0.2410 | 0.4580 |
| ROC_20 | 0.0337 | — | 0.215 | 1.19 | -0.0693 | 75 | 4.7% | 0.2490 | 0.4160 |
| VMA_5 | 0.0328 | — | 0.255 | 1.19 | 0.0337 | 75 | -6.6% | 0.2660 | 0.6490 |
| SUMP_60 | 0.0322 | — | 0.19 | 1.19 | 0.0569 | 75 | -5.3% | 0.3050 | 0.4460 |
| eps_rev_30d | -0.0300 | — | -0.284 | 0.81 | -0.0330 | 51 | -23.5% | 0.1960 | 0.5460 |
| VMA_10 | 0.0257 | — | 0.182 | 1.19 | 0.0214 | 75 | -11.3% | 0.2630 | 0.6100 |
| MA_20 | 0.0253 | — | 0.135 | 1.19 | -0.0483 | 75 | -1.3% | 0.2410 | 0.3890 |
| RSV_20 | -0.0251 | — | -0.144 | 1.19 | -0.0075 | 75 | -0.0% | 0.2690 | 0.6130 |
| CNTP_20 | -0.0244 | — | -0.159 | 1.19 | -0.0045 | 75 | -7.0% | 0.2720 | 0.4310 |
| eps_rev_breadth | -0.0227 | — | -0.169 | 0.81 | -0.0050 | 51 | 2.3% | 0.2200 | 0.6320 |
| KMID | -0.0222 | — | -0.124 | 1.19 | 0.0017 | 75 | 10.7% | 0.2880 | 0.8750 |
| CNTP_5 | -0.0196 | — | -0.118 | 1.19 | -0.0061 | 75 | 2.9% | 0.2760 | 0.5870 |
| MA_10 | 0.0185 | — | 0.094 | 1.19 | -0.0285 | 75 | -2.1% | 0.2550 | 0.4130 |
| VMA_20 | 0.0182 | — | 0.133 | 1.19 | 0.0111 | 75 | -10.8% | 0.2680 | 0.5930 |
| ret_5d | -0.0181 | — | -0.084 | 1.19 | 0.0216 | 75 | 4.8% | 0.2590 | 0.6550 |
| ROC_5 | 0.0181 | — | 0.084 | 1.19 | -0.0258 | 75 | -4.8% | 0.2670 | 0.4630 |
| wiki_views_7d | -0.0176 | — | -0.219 | 1.19 | 0.0221 | 75 | -6.8% | 0.3140 | 0.3510 |
| SUMP_5 | -0.0150 | — | -0.077 | 1.19 | 0.0009 | 75 | 11.9% | 0.2920 | 0.6150 |
| RSV_5 | 0.0117 | — | 0.058 | 1.19 | 0.0268 | 75 | 4.3% | 0.2890 | 0.7720 |
| RSV_60 | -0.0105 | — | -0.065 | 1.19 | 0.0113 | 75 | -4.9% | 0.2850 | 0.5060 |
| KMID2 | -0.0101 | — | -0.059 | 1.19 | -0.0065 | 75 | 1.4% | 0.3040 | 0.8820 |
| wiki_spike_ratio | -0.0084 | — | -0.125 | 1.19 | -0.0117 | 75 | -1.0% | 0.2830 | 0.6390 |
| VMA_60 | 0.0082 | — | 0.063 | 1.19 | -0.0004 | 75 | -5.9% | 0.2630 | 0.5790 |
| short_vol_ratio | -0.0077 | — | -0.104 | 1.19 | -0.0052 | 75 | 3.0% | 0.3360 | 0.6460 |
| MA_5 | 0.0068 | — | 0.03 | 1.19 | -0.0240 | 75 | -11.0% | 0.2530 | 0.5000 |
| RSV_10 | -0.0058 | — | -0.032 | 1.19 | 0.0135 | 75 | 4.0% | 0.2820 | 0.7070 |
| composite_score | 0.0056 | — | 0.048 | 0.98 | — | 62 | -10.9% | 0.2650 | 0.5380 |
| KSFT | -0.0039 | — | -0.022 | 1.19 | 0.0115 | 75 | 17.5% | 0.2910 | 0.8810 |
| MA_60 | 0.0027 | — | 0.016 | 1.19 | -0.0917 | 75 | 0.5% | 0.2540 | 0.3790 |
| reddit_mentions | — | — | — | — | — | 0 | -0.4% | 0.2970 | 0.4130 |
| reddit_sentiment | — | — | — | — | — | 0 | -0.4% | 0.2970 | 0.4130 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| pt_upside | -0.0923 | -0.2837 | -0.3495 |
| annualized_vol | -0.1364 | -0.3139 | -0.3436 |
| MAX_60 | -0.0279 | -0.1346 | -0.3102 |
| STD_60 | -0.0884 | -0.2348 | -0.3086 |
| STD_20 | -0.1135 | -0.2671 | -0.2969 |
| STD_10 | -0.1003 | -0.2453 | -0.2836 |
| analyst_count | 0.1063 | 0.2143 | 0.2713 |
| st_msg_count | -0.0905 | -0.2200 | -0.2566 |
| STD_5 | -0.0755 | -0.2062 | -0.2530 |
| KLEN | -0.0953 | -0.1841 | -0.2484 |
| pct_off_52w_high | 0.0397 | 0.1857 | 0.2238 |
| MA_60 | 0.0335 | 0.0027 | -0.2229 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 36964
embargo_days: 2
n_oos: 5504
oos_auc: 0.4534
oos_ic: -0.1706
oos_top_quintile_hit_rate: 0.216
oos_decile_spread: -0.0296
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
