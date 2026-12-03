# Signal Evaluation — what actually works

_Generated: 2026-12-03T13:04:19.383368+00:00 · mode: from-store · horizon: 63d_

> 19824 feature snapshots across 100 dates → 10547 labeled examples at 63d horizon (pos rate 0.3125, 1321 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| pt_upside | -0.3210 | — | -3.69 | 0.56 | -0.4317 | 35 | 11.3% | 0.1290 | 0.6080 |
| annualized_vol | -0.2964 | — | -0.876 | 0.94 | -0.2675 | 59 | -3.9% | 0.1600 | 0.4060 |
| analyst_count | 0.2460 | — | 2.977 | 0.56 | 0.2405 | 35 | -2.5% | 0.3530 | 0.4330 |
| STD_20 | -0.2425 | — | -1.054 | 0.94 | -0.2532 | 59 | -6.9% | 0.2350 | 0.4160 |
| STD_10 | -0.2265 | — | -1.047 | 0.94 | -0.2205 | 59 | 5.5% | 0.2570 | 0.4500 |
| st_msg_count | -0.2244 | — | -1.943 | 0.73 | -0.1997 | 46 | -9.8% | 0.2140 | 0.3620 |
| STD_60 | -0.2125 | — | -0.77 | 0.94 | -0.2252 | 59 | -7.7% | 0.2230 | 0.3670 |
| MIN_20 | 0.1940 | — | 0.974 | 0.94 | 0.2030 | 59 | 6.3% | 0.3940 | 0.3370 |
| STD_5 | -0.1868 | — | -0.906 | 0.94 | -0.1779 | 59 | 6.4% | 0.2740 | 0.5400 |
| KLEN | -0.1863 | — | -0.828 | 0.94 | -0.1493 | 59 | 15.0% | 0.2760 | 0.7360 |
| MIN_10 | 0.1741 | — | 0.949 | 0.94 | 0.1441 | 59 | 0.0% | 0.3670 | 0.3950 |
| pct_off_52w_high | 0.1730 | — | 0.73 | 0.94 | 0.2534 | 59 | -13.4% | 0.3040 | 0.4370 |
| MIN_60 | 0.1700 | — | 1.067 | 0.94 | 0.1714 | 59 | 3.8% | 0.4050 | 0.2670 |
| CORR_60 | -0.1345 | — | -1.671 | 0.94 | -0.1150 | 59 | -9.3% | 0.2470 | 0.4160 |
| MIN_5 | 0.1331 | — | 0.649 | 0.94 | 0.0943 | 59 | -4.7% | 0.3500 | 0.4880 |
| KUP | -0.1185 | — | -0.725 | 0.94 | -0.0880 | 59 | 3.8% | 0.2770 | 0.7480 |
| rsi_14 | -0.1142 | — | -0.807 | 0.73 | -0.0637 | 46 | -3.0% | 0.2300 | 0.5460 |
| MAX_60 | -0.1108 | — | -0.468 | 0.94 | -0.2372 | 59 | -0.1% | 0.2330 | 0.3590 |
| CORR_20 | -0.1081 | — | -0.993 | 0.94 | -0.0892 | 59 | -6.3% | 0.2620 | 0.4740 |
| SUMP_10 | -0.1059 | — | -0.801 | 0.94 | -0.0699 | 59 | -3.4% | 0.2460 | 0.5140 |
| ret_63d | 0.1054 | — | 0.532 | 0.94 | 0.1771 | 59 | 7.1% | 0.3190 | 0.4620 |
| SUMP_20 | -0.1041 | — | -0.802 | 0.94 | -0.0673 | 59 | -4.3% | 0.2610 | 0.4730 |
| eps_rev_vs_price | -0.1036 | — | -1.172 | 0.56 | -0.1194 | 35 | -7.7% | 0.1080 | 0.5450 |
| ROC_10 | 0.0986 | — | 0.688 | 0.94 | 0.0146 | 59 | 9.6% | 0.2960 | 0.4210 |
| CNTP_10 | -0.0890 | — | -0.866 | 0.94 | -0.0580 | 59 | -6.3% | 0.2400 | 0.4750 |
| CNTP_60 | 0.0883 | — | 0.395 | 0.94 | 0.1162 | 59 | -0.7% | 0.3620 | 0.3860 |
| ROC_60 | -0.0838 | — | -0.437 | 0.94 | -0.1772 | 59 | -5.9% | 0.2090 | 0.3560 |
| MA_20 | 0.0833 | — | 0.538 | 0.94 | -0.0134 | 59 | -2.6% | 0.2860 | 0.3810 |
| RSV_20 | -0.0822 | — | -0.579 | 0.94 | -0.0436 | 59 | -1.6% | 0.2570 | 0.6090 |
| KLOW | -0.0788 | — | -0.519 | 0.94 | -0.0726 | 59 | 11.7% | 0.2860 | 0.7820 |
| MA_10 | 0.0770 | — | 0.468 | 0.94 | 0.0059 | 59 | -1.8% | 0.2990 | 0.4130 |
| ret_21d | -0.0748 | — | -0.57 | 0.94 | — | 59 | 0.8% | 0.2320 | 0.4470 |
| ROC_20 | 0.0739 | — | 0.573 | 0.94 | -0.0617 | 59 | 3.1% | 0.2740 | 0.4040 |
| ret_5d | -0.0730 | — | -0.385 | 0.94 | -0.0113 | 59 | 0.5% | 0.2410 | 0.6240 |
| ROC_5 | 0.0730 | — | 0.385 | 0.94 | 0.0064 | 59 | -0.5% | 0.3080 | 0.4680 |
| CORR_5 | -0.0721 | — | -0.56 | 0.94 | -0.0640 | 59 | 0.8% | 0.2800 | 0.6500 |
| CORR_10 | -0.0720 | — | -0.669 | 0.94 | -0.0594 | 59 | -1.7% | 0.3020 | 0.5300 |
| MAX_5 | -0.0705 | — | -0.342 | 0.94 | -0.1244 | 59 | -1.3% | 0.2740 | 0.4880 |
| SUMP_5 | -0.0676 | — | -0.41 | 0.94 | -0.0353 | 59 | 11.8% | 0.2790 | 0.6010 |
| pct_above_52w_low | -0.0673 | — | -0.341 | 0.94 | -0.0221 | 59 | -5.1% | 0.3170 | 0.4100 |
| news_count | -0.0670 | — | -0.765 | 0.7 | -0.0564 | 44 | 2.1% | 0.2700 | 0.5120 |
| CNTP_20 | -0.0665 | — | -0.53 | 0.94 | -0.0302 | 59 | -9.0% | 0.2660 | 0.4320 |
| RSV_10 | -0.0648 | — | -0.454 | 0.94 | -0.0246 | 59 | 1.8% | 0.2690 | 0.6960 |
| CNTP_5 | -0.0643 | — | -0.478 | 0.94 | -0.0359 | 59 | -3.3% | 0.2610 | 0.5690 |
| MAX_10 | -0.0618 | — | -0.346 | 0.94 | -0.1501 | 59 | -1.9% | 0.2780 | 0.4210 |
| news_sentiment | 0.0577 | — | 0.86 | 0.7 | 0.0589 | 44 | -2.9% | 0.3240 | 0.6130 |
| MA_5 | 0.0554 | — | 0.258 | 0.94 | 0.0076 | 59 | -10.8% | 0.2880 | 0.5050 |
| MAX_20 | -0.0553 | — | -0.339 | 0.94 | -0.2142 | 59 | 3.7% | 0.2450 | 0.4000 |
| SUMP_60 | 0.0517 | — | 0.285 | 0.94 | 0.1075 | 59 | -0.9% | 0.3160 | 0.4240 |
| volume_spike_ratio | 0.0506 | — | 0.509 | 0.94 | 0.0646 | 59 | 1.4% | 0.3200 | 0.4900 |
| st_sentiment | -0.0432 | — | -0.462 | 0.73 | -0.0380 | 46 | 4.4% | 0.3190 | 0.6470 |
| RSV_5 | -0.0381 | — | -0.216 | 0.94 | -0.0065 | 59 | 2.2% | 0.2760 | 0.7540 |
| st_trending | -0.0362 | — | -0.457 | 0.73 | 0.0044 | 46 | 6.9% | 0.2850 | 0.5410 |
| VMA_5 | 0.0358 | — | 0.273 | 0.94 | 0.0355 | 59 | -10.1% | 0.3030 | 0.6450 |
| RSV_60 | -0.0353 | — | -0.21 | 0.94 | 0.0182 | 59 | -4.3% | 0.2930 | 0.5040 |
| KMID | -0.0352 | — | -0.21 | 0.94 | -0.0080 | 59 | 14.7% | 0.2760 | 0.8590 |
| KMID2 | -0.0309 | — | -0.198 | 0.94 | -0.0154 | 59 | 0.4% | 0.2970 | 0.8680 |
| MA_60 | 0.0295 | — | 0.171 | 0.94 | -0.1068 | 59 | -2.0% | 0.2710 | 0.3630 |
| VMA_10 | 0.0219 | — | 0.156 | 0.94 | 0.0159 | 59 | -14.6% | 0.3020 | 0.6060 |
| composite_score | 0.0217 | — | 0.206 | 0.73 | — | 46 | -8.8% | 0.2650 | 0.5490 |
| eps_rev_90d | -0.0205 | — | -0.146 | 0.56 | 0.0096 | 35 | -22.0% | 0.1390 | 0.5800 |
| KSFT | -0.0173 | — | -0.104 | 0.94 | 0.0031 | 59 | 22.0% | 0.2790 | 0.8650 |
| short_vol_ratio | -0.0121 | — | -0.168 | 0.94 | -0.0076 | 59 | 2.0% | 0.3410 | 0.6260 |
| VMA_20 | 0.0069 | — | 0.051 | 0.94 | -0.0006 | 59 | -7.5% | 0.3120 | 0.5870 |
| wiki_views_7d | -0.0058 | — | -0.072 | 0.94 | 0.0165 | 59 | -12.0% | 0.3150 | 0.3340 |
| eps_rev_breadth | 0.0037 | — | 0.026 | 0.56 | 0.0268 | 35 | 2.3% | 0.1940 | 0.6550 |
| wiki_spike_ratio | 0.0033 | — | 0.051 | 0.94 | 0.0021 | 59 | -0.8% | 0.2980 | 0.6220 |
| eps_rev_30d | -0.0006 | — | -0.006 | 0.56 | -0.0013 | 35 | -31.8% | 0.2010 | 0.5700 |
| VMA_60 | -0.0003 | — | -0.002 | 0.94 | -0.0115 | 59 | -8.2% | 0.3030 | 0.5670 |
| reddit_mentions | — | — | — | — | — | 0 | -8.5% | 0.2810 | 0.4150 |
| reddit_sentiment | — | — | — | — | — | 0 | -8.5% | 0.2810 | 0.4150 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| ret_21d | -0.0268 | -0.0748 | 0.4190 |
| ROC_20 | 0.0324 | 0.0739 | -0.4013 |
| SUMP_20 | -0.0380 | -0.1041 | 0.3838 |
| pt_upside | -0.1240 | -0.3210 | — |
| annualized_vol | -0.1690 | -0.2964 | -0.2254 |
| MAX_60 | -0.0333 | -0.1108 | -0.2903 |
| MAX_20 | -0.0360 | -0.0553 | -0.2871 |
| MA_60 | 0.0386 | 0.0295 | -0.2761 |
| CNTP_20 | -0.0042 | -0.0665 | 0.2656 |
| rsi_14 | -0.0151 | -0.1142 | 0.2634 |
| MA_20 | 0.0270 | 0.0833 | -0.2613 |
| RSV_20 | -0.0205 | -0.0822 | 0.2476 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 34435
embargo_days: 2
n_oos: 2084
oos_auc: 0.3891
oos_ic: -0.298
oos_top_quintile_hit_rate: 0.17
oos_decile_spread: -0.1043
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
