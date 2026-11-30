# Signal Evaluation — what actually works

_Generated: 2026-11-30T23:53:43.669574+00:00 · mode: from-store · horizon: 63d_

> 19172 feature snapshots across 97 dates → 10179 labeled examples at 63d horizon (pos rate 0.3139, 1306 tickers).

> ⚠️ Positive in-sample IC is easy to find by luck. Trust a signal only when the mean IC is **consistent across independent forward windows** (|t-stat| ≥ 2, which requires n_eff ≥ 2) AND the walk-forward out-of-sample numbers below hold up. While the archive is shorter than a couple of horizons, every t-stat reads `—` by design: a large |IC| with n_eff < 1 is a single overlapping observation, not a finding. Everything here is research, not advice.

## Per-signal edge (63d forward return)

IC = cross-sectional Spearman corr of signal vs forward return, averaged over dates. A consistent mean IC ≥ ~0.03 with |t-stat| ≥ 2 is a genuinely useful signal.

`n_eff` is the number of INDEPENDENT (non-overlapping) forward windows behind the IC series: dates / (horizon / sampling interval). Daily snapshots against a 63-day horizon overlap 63x, so 53 dates carry n_eff = 0.84 — less than one independent observation. Below n_eff = 2 no t-stat is computed (shown as `—`), because there are no degrees of freedom to test with; `IC ratio` is mean/std of the IC series, a descriptive ratio and *not* evidence of significance.

| Signal | mean IC | IC t-stat | IC ratio | n_eff | neut IC | dates | decile spread | top-quintile hit | turnover |
|--------|--------:|----------:|---------:|------:|--------:|------:|--------------:|-----------------:|---------:|
| pt_upside | -0.3265 | — | -3.872 | 0.54 | -0.4332 | 34 | 11.5% | 0.1280 | 0.6100 |
| annualized_vol | -0.2880 | — | -0.844 | 0.9 | -0.2591 | 57 | -2.7% | 0.1640 | 0.4020 |
| analyst_count | 0.2479 | — | 3.009 | 0.54 | 0.2416 | 34 | 1.4% | 0.3530 | 0.4400 |
| STD_20 | -0.2349 | — | -1.018 | 0.9 | -0.2460 | 57 | -5.9% | 0.2380 | 0.4130 |
| STD_10 | -0.2190 | — | -1.012 | 0.9 | -0.2140 | 57 | 7.0% | 0.2600 | 0.4460 |
| st_msg_count | -0.2155 | — | -1.974 | 0.7 | -0.1906 | 44 | -11.4% | 0.2220 | 0.3610 |
| STD_60 | -0.2091 | — | -0.746 | 0.9 | -0.2193 | 57 | -7.5% | 0.2220 | 0.3650 |
| MIN_20 | 0.1900 | — | 0.941 | 0.9 | 0.1971 | 57 | 6.0% | 0.3970 | 0.3340 |
| KLEN | -0.1811 | — | -0.802 | 0.9 | -0.1452 | 57 | 12.4% | 0.2740 | 0.7330 |
| STD_5 | -0.1789 | — | -0.87 | 0.9 | -0.1706 | 57 | 8.1% | 0.2780 | 0.5360 |
| MIN_10 | 0.1765 | — | 0.942 | 0.9 | 0.1475 | 57 | 0.0% | 0.3700 | 0.3920 |
| pct_off_52w_high | 0.1730 | — | 0.717 | 0.9 | 0.2493 | 57 | -13.9% | 0.3090 | 0.4370 |
| MIN_60 | 0.1627 | — | 1.035 | 0.9 | 0.1631 | 57 | 3.4% | 0.4040 | 0.2660 |
| CORR_60 | -0.1387 | — | -1.735 | 0.9 | -0.1186 | 57 | -9.6% | 0.2440 | 0.4100 |
| MIN_5 | 0.1350 | — | 0.649 | 0.9 | 0.0967 | 57 | -5.2% | 0.3520 | 0.4870 |
| MAX_60 | -0.1145 | — | -0.476 | 0.9 | -0.2319 | 57 | -0.2% | 0.2280 | 0.3580 |
| ret_63d | 0.1116 | — | 0.559 | 0.9 | 0.1809 | 57 | 7.2% | 0.3260 | 0.4620 |
| SUMP_10 | -0.1116 | — | -0.822 | 0.9 | -0.0829 | 57 | -3.7% | 0.2460 | 0.5160 |
| KUP | -0.1113 | — | -0.695 | 0.9 | -0.0809 | 57 | 7.0% | 0.2800 | 0.7440 |
| CORR_20 | -0.1101 | — | -1.021 | 0.9 | -0.0881 | 57 | -6.5% | 0.2590 | 0.4690 |
| rsi_14 | -0.1095 | — | -0.772 | 0.7 | -0.0619 | 44 | -4.7% | 0.2360 | 0.5570 |
| eps_rev_vs_price | -0.1042 | — | -1.175 | 0.54 | -0.1218 | 34 | -7.5% | 0.1010 | 0.5470 |
| ROC_10 | 0.1024 | — | 0.694 | 0.9 | 0.0285 | 57 | 10.0% | 0.3020 | 0.4210 |
| SUMP_20 | -0.1012 | — | -0.762 | 0.9 | -0.0706 | 57 | -6.7% | 0.2660 | 0.4700 |
| CNTP_10 | -0.0960 | — | -0.927 | 0.9 | -0.0693 | 57 | -6.5% | 0.2350 | 0.4790 |
| CNTP_60 | 0.0919 | — | 0.405 | 0.9 | 0.1162 | 57 | 1.8% | 0.3630 | 0.3860 |
| ROC_60 | -0.0914 | — | -0.478 | 0.9 | -0.1805 | 57 | -6.0% | 0.2050 | 0.3550 |
| RSV_20 | -0.0830 | — | -0.569 | 0.9 | -0.0496 | 57 | -4.3% | 0.2620 | 0.6100 |
| MA_10 | 0.0824 | — | 0.5 | 0.9 | 0.0168 | 57 | -1.9% | 0.3020 | 0.4100 |
| MA_20 | 0.0812 | — | 0.519 | 0.9 | -0.0056 | 57 | -3.2% | 0.2900 | 0.3770 |
| ret_5d | -0.0775 | — | -0.406 | 0.9 | -0.0189 | 57 | 0.6% | 0.2410 | 0.6250 |
| ROC_5 | 0.0775 | — | 0.406 | 0.9 | 0.0165 | 57 | -0.6% | 0.3120 | 0.4660 |
| SUMP_5 | -0.0766 | — | -0.476 | 0.9 | -0.0479 | 57 | 9.6% | 0.2750 | 0.5990 |
| KLOW | -0.0759 | — | -0.494 | 0.9 | -0.0705 | 57 | 8.7% | 0.2870 | 0.7790 |
| RSV_10 | -0.0752 | — | -0.545 | 0.9 | -0.0391 | 57 | -1.4% | 0.2630 | 0.6950 |
| CNTP_5 | -0.0737 | — | -0.574 | 0.9 | -0.0469 | 57 | -8.7% | 0.2690 | 0.5700 |
| ret_21d | -0.0700 | — | -0.536 | 0.9 | — | 57 | 1.1% | 0.2350 | 0.4450 |
| ROC_20 | 0.0698 | — | 0.538 | 0.9 | -0.0516 | 57 | 2.9% | 0.2780 | 0.4020 |
| CORR_5 | -0.0672 | — | -0.538 | 0.9 | -0.0572 | 57 | 1.2% | 0.2850 | 0.6500 |
| CORR_10 | -0.0671 | — | -0.672 | 0.9 | -0.0529 | 57 | -1.5% | 0.3050 | 0.5280 |
| CNTP_20 | -0.0656 | — | -0.508 | 0.9 | -0.0343 | 57 | -8.5% | 0.2640 | 0.4320 |
| MA_5 | 0.0622 | — | 0.292 | 0.9 | 0.0167 | 57 | -11.0% | 0.2950 | 0.5030 |
| pct_above_52w_low | -0.0593 | — | -0.303 | 0.9 | -0.0160 | 57 | -4.7% | 0.3240 | 0.4060 |
| news_sentiment | 0.0584 | — | 0.884 | 0.67 | 0.0584 | 42 | -3.2% | 0.3270 | 0.6170 |
| SUMP_60 | 0.0580 | — | 0.319 | 0.9 | 0.1116 | 57 | -0.2% | 0.3220 | 0.4230 |
| MAX_5 | -0.0574 | — | -0.29 | 0.9 | -0.1107 | 57 | 2.2% | 0.2790 | 0.4830 |
| news_count | -0.0571 | — | -0.729 | 0.67 | -0.0473 | 42 | 3.0% | 0.2860 | 0.5140 |
| MAX_20 | -0.0535 | — | -0.323 | 0.9 | -0.2053 | 57 | 6.4% | 0.2440 | 0.3980 |
| MAX_10 | -0.0511 | — | -0.294 | 0.9 | -0.1376 | 57 | 1.2% | 0.2790 | 0.4180 |
| volume_spike_ratio | 0.0510 | — | 0.49 | 0.9 | 0.0674 | 57 | 3.9% | 0.3240 | 0.4910 |
| RSV_5 | -0.0491 | — | -0.286 | 0.9 | -0.0193 | 57 | -0.8% | 0.2650 | 0.7510 |
| st_sentiment | -0.0432 | — | -0.449 | 0.7 | -0.0381 | 44 | 4.4% | 0.3180 | 0.6510 |
| KMID | -0.0429 | — | -0.257 | 0.9 | -0.0146 | 57 | 12.1% | 0.2710 | 0.8590 |
| KMID2 | -0.0382 | — | -0.248 | 0.9 | -0.0205 | 57 | 0.2% | 0.2960 | 0.8700 |
| composite_score | 0.0348 | — | 0.377 | 0.7 | — | 44 | -8.5% | 0.2700 | 0.5530 |
| st_trending | -0.0345 | — | -0.427 | 0.7 | -0.0059 | 44 | 6.5% | 0.2810 | 0.5380 |
| RSV_60 | -0.0304 | — | -0.18 | 0.9 | 0.0210 | 57 | -4.0% | 0.3010 | 0.5030 |
| KSFT | -0.0245 | — | -0.146 | 0.9 | -0.0037 | 57 | 19.8% | 0.2770 | 0.8630 |
| VMA_5 | 0.0218 | — | 0.2 | 0.9 | 0.0226 | 57 | -6.8% | 0.3200 | 0.6480 |
| MA_60 | 0.0214 | — | 0.126 | 0.9 | -0.1088 | 57 | -2.5% | 0.2710 | 0.3620 |
| VMA_60 | -0.0160 | — | -0.141 | 0.9 | -0.0265 | 57 | -1.1% | 0.3180 | 0.5660 |
| eps_rev_90d | -0.0159 | — | -0.115 | 0.54 | 0.0126 | 34 | -22.4% | 0.1370 | 0.5850 |
| short_vol_ratio | -0.0147 | — | -0.2 | 0.9 | -0.0110 | 57 | 2.0% | 0.3440 | 0.6250 |
| VMA_20 | -0.0093 | — | -0.083 | 0.9 | -0.0160 | 57 | -5.8% | 0.3260 | 0.5880 |
| eps_rev_breadth | 0.0065 | — | 0.046 | 0.54 | 0.0284 | 34 | 6.0% | 0.2070 | 0.6560 |
| VMA_10 | 0.0055 | — | 0.046 | 0.9 | 0.0004 | 57 | -10.7% | 0.3140 | 0.6070 |
| wiki_views_7d | -0.0028 | — | -0.035 | 0.9 | 0.0240 | 57 | -12.2% | 0.3190 | 0.3330 |
| wiki_spike_ratio | 0.0024 | — | 0.037 | 0.9 | 0.0001 | 57 | -0.7% | 0.3010 | 0.6200 |
| eps_rev_30d | -0.0013 | — | -0.012 | 0.54 | -0.0013 | 34 | -28.6% | 0.1970 | 0.5730 |
| reddit_mentions | — | — | — | — | — | 0 | -8.4% | 0.2800 | 0.4130 |
| reddit_sentiment | — | — | — | — | — | 0 | -8.4% | 0.2800 | 0.4130 |

## IC decay across horizons

How each signal's predictive power changes with holding period — a real signal usually decays smoothly; a leak or fluke jumps around.

| Signal | 21d IC | 63d IC | 126d IC |
|--------|-------:|-------:|-------:|
| ret_21d | -0.0171 | -0.0700 | 0.4313 |
| ROC_20 | 0.0235 | 0.0698 | -0.4218 |
| SUMP_20 | -0.0328 | -0.1012 | 0.3919 |
| pt_upside | -0.1445 | -0.3265 | — |
| MAX_20 | -0.0464 | -0.0535 | -0.3218 |
| MA_20 | 0.0219 | 0.0812 | -0.3103 |
| MAX_60 | -0.0449 | -0.1145 | -0.2942 |
| annualized_vol | -0.1868 | -0.2880 | -0.2239 |
| RSV_20 | -0.0188 | -0.0830 | 0.2874 |
| MA_60 | 0.0293 | 0.0214 | -0.2794 |
| CNTP_20 | -0.0064 | -0.0656 | 0.2700 |
| rsi_14 | -0.0110 | -0.1095 | 0.2669 |

## Walk-forward model (out-of-sample)

A model that learns the weights, evaluated strictly on future data it never trained on:

```
backend: sklearn-HGB
n_folds_used: 4
dead_features_max: 16
purged_rows: 34610
embargo_days: 2
n_oos: 1716
oos_auc: 0.4073
oos_ic: -0.2716
oos_top_quintile_hit_rate: 0.149
oos_decile_spread: -0.1167
feature_keys: ['ret_5d', 'ret_21d', 'ret_63d', 'volume_spike_ratio', 'rsi_14', 'pct_off_52w_high', 'pct_above_52w_low', 'annualized_vol', 'news_count', 'news_sentiment', 'reddit_mentions', 'reddit_sentiment', 'sec_form4_recent', 'sec_8k_recent', 'st_trending', 'st_msg_count', 'st_sentiment', 'wiki_views_7d', 'wiki_spike_ratio', 'short_vol_ratio', 'eps_rev_30d', 'eps_rev_90d', 'eps_rev_breadth', 'eps_rev_vs_price', 'analyst_count', 'pt_upside', 'KMID', 'KLEN', 'KMID2', 'KUP', 'KLOW', 'KSFT', 'ROC_5', 'ROC_10', 'ROC_20', 'ROC_60', 'MA_5', 'MA_10', 'MA_20', 'MA_60', 'STD_5', 'STD_10', 'STD_20', 'STD_60', 'MAX_5', 'MAX_10', 'MAX_20', 'MAX_60', 'MIN_5', 'MIN_10', 'MIN_20', 'MIN_60', 'RSV_5', 'RSV_10', 'RSV_20', 'RSV_60', 'CORR_5', 'CORR_10', 'CORR_20', 'CORR_60', 'CNTP_5', 'CNTP_10', 'CNTP_20', 'CNTP_60', 'SUMP_5', 'SUMP_10', 'SUMP_20', 'SUMP_60', 'VMA_5', 'VMA_10', 'VMA_20', 'VMA_60']
```
