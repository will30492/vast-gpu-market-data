# Vast.ai GPU market data

Daily summaries of the [Vast.ai](https://vast.ai) GPU rental market, one row per GPU model per day. The numbers come from my [vast-gpu-market-tracker](https://github.com/will30492/vast-gpu-market-tracker), which scans the whole marketplace every 5 minutes on my home server. A scheduled job adds the previous day's file every night, so this repo updates itself.

I started publishing this because the tracker was sitting on a lot of history that I couldn't find anywhere else. Vast shows current listings, but not how prices and utilization move over weeks.

Latest day: **2026-12-11** (47 days so far, starting October 26, 2026)

| GPU | Avg GPUs listed | Utilization | Median price ($/GPU-hr) |
|---|---:|---:|---:|
| RTX 5090 | 8,703 | 73% | 0.6267 |
| RTX 4090 | 4,624 | 61% | 0.4533 |
| RTX 3090 | 2,571 | 78% | 0.2053 |
| RTX 5080 | 1,521 | 70% | 0.2133 |
| RTX 3060 | 1,182 | 68% | 0.0667 |
| RTX 5060 Ti | 1,082 | 64% | 0.1333 |
| RTX PRO 6000 S | 911 | 71% | 1.6267 |
| RTX PRO 6000 WS | 771 | 77% | 1.4667 |
| RTX 5070 Ti | 661 | 63% | 0.1964 |
| RTX PRO 6000 Max-Q | 566 | 75% | 1.3333 |
| A100 SXM4 | 476 | 74% | 1.0387 |
| RTX A4000 | 453 | 66% | 0.1067 |
| B300 | 441 | 46% | 10.625 |
| B200 | 387 | 81% | 8.125 |
| RTX 4060 Ti | 344 | 69% | 0.1218 |

Top 15 models by GPUs listed. The full list (100+ models) is in the CSVs.

## Files

- `data/daily/YYYY-MM-DD.csv`: one file per UTC day
- `data/market_daily.csv`: every day in one file

## Columns

| Column | Meaning |
|---|---|
| `snapshots` | stat samples that day for this model. The tracker scans every 5 minutes but saves per-model stats every 15 minutes (every 5 for the RTX 4090, the model I focus on), so a full day is usually 96 or 288. Some early days have fewer. |
| `avg_machines`, `avg_gpus` | average number of machines and GPUs listed |
| `avg_rented` | average GPUs that were rented |
| `avg_utilization` | rented GPUs / listed GPUs, averaged over the day |
| `median_price_p50` (`_p10`, `_p90`) | the daily median of each scan's GPU-weighted price percentile, in $/GPU-hour |
| `median_available_price_p50` | the same, but only for GPUs that were free to rent |
| `rent_events`, `release_events` | times a machine's rented GPU count went up or down between two scans |

A few caveats:

- Prices are the host's base price (`dph_base`). Renters pay more than this because Vast adds its fee on top.
- A rent event is an observed increase in a machine's rented GPU count. It isn't a confirmed booking or a unique customer.
- The source is a public mirror of the marketplace, so a scan can occasionally catch a machine mid-change. Days with missing scans just have a lower `snapshots` count.
