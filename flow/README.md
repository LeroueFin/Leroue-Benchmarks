# Real-data Live → rolling Archive → exact replay

The measured complete day contains **1,278,589 trades**, BTCUSDT/LTCUSDT/LINKUSDT, **2024-01-01 UTC**, in **129 rolling files** (10,000 rows, final files shorter). All seven adapted source fields survive exact replay, including decimal spelling. It is accelerated historical replay, not a full-day running service test.

## Included results

| File | Meaning |
|---|---|
| `sources.json`, `sources.csv` | Official Binance Vision URLs, ZIP/CSV/canonical JSON hashes, messages and timestamp span |
| `real-native-results.json`, `../live/real-native-speed.csv` | Native field reads, values→frames and full JSON output on real records |
| `real-day-results.json`, `real-day-batches.csv` | **Original pre-upgrade** real-day batches; CSV explodes four configs per batch = **516 rows** with byte sizes, wall/CPU, replay and indexed range fields |
| `summary.json`, `real-day-summary.csv` | Original pre-upgrade per-market summary, including old indexed and solid archive sizes/timings |
| `original-real-day-totals.csv` | Original pre-upgrade aggregate; do not use these archive sizes as current headlines |
| `../archive/column-delta-real.json` / `.csv` | **Previous-release** archive per-batch results on the unchanged profile and input |
| `../archive/current-real-day-totals.csv` | Previous-release full-day solid net storage, profile once |

Nested config/range arrays in summary CSVs use dot/bracket column names. Every source JSON also has a two-column `-all-fields.csv` with paths and JSON-encoded scalar values, retaining all metadata and fields exactly.

Do not sum a repeated batch field once per config: `real-day-batches.csv` repeats parent JSON/live sizes and original live encode timing across the four configs. Filter one config or use the unique batches in JSON. The current per-batch CSV repeats indexedFastBytes across three solid-level rows; count it once per batch. Source rows describe the same underlying day in every study, not independent extra events to add to a test count.

Shared profile size (292 bytes) is included once per complete aggregate in current net totals. Raw payload, framed Live, archive file bytes, merged database part bytes and net batch storage are intentionally separate accounting measures.