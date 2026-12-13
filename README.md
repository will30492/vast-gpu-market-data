# Vast.ai GPU market data

Daily summaries of the [Vast.ai](https://vast.ai) GPU rental market, one row per GPU model per day. The numbers come from my [vast-gpu-market-tracker](https://github.com/will30492/vast-gpu-market-tracker), which scans the whole marketplace every 5 minutes on my home server. A scheduled job adds the previous day's file every night, so this repo updates itself.

I started publishing this because the tracker was sitting on a lot of history that I couldn't find anywhere else. Vast shows current listings, but not how prices and utilization move over weeks.

Latest day: **2026-12-12** (48 days so far, starting October 26, 2026)

| GPU | Avg GPUs listed | Utilization | Median price ($/GPU-hr) |
|---|---:|---:|---:|
| RTX 5090 | 8,704 | 72% | 0.6267 |
| RTX 4090 | 4,634 | 53% | 0.44 |
| RTX 3090 | 2,585 | 75% | 0.204 |
| RTX 5080 | 1,568 | 65% | 0.2133 |
| RTX 3060 | 1,182 | 72% | 0.0667 |
| RTX 5060 Ti | 1,074 | 65% | 0.1333 |
| RTX PRO 6000 S | 925 | 72% | 1.648 |
| RTX PRO 6000 WS | 783 | 73% | 1.4667 |
| RTX 5070 Ti | 657 | 59% | 0.1924 |
| RTX PRO 6000 Max-Q | 601 | 68% | 1.3333 |
| A100 SXM4 | 472 | 68% | 0.9867 |
| B300 | 458 | 39% | 10.625 |
| RTX A4000 | 454 | 66% | 0.1067 |
| B200 | 387 | 72% | 8.125 |
| RTX 4070S | 338 | 72% | 0.1 |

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
