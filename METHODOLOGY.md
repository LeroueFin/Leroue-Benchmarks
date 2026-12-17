# How to interpret the evidence

## Frozen inputs and study versions

All earlier measurement files are preserved unchanged; no raw results were overwritten. The current archive release is measured in `archive/real-day-current.json` (17 December 2026: every format on one machine, three whole-day runs). Previous-release summaries live in `archive/column-delta-*`; `flow/real-day-*`, the original summary, original generated archive timings and original preset/indexed study stay historical. Older studies are relabelled, never replaced.

The real day is CSV-derived canonical JSON from official Binance Vision BTCUSDT, LTCUSDT and LINKUSDT spot trades on 2024-01-01 UTC. It includes all seven columns, exact decimal spelling and source hashes. Nine-format synthetic studies are generated workloads, not exchange captures for those nine venues. Studies share inputs; message counts across versions are not unique additional traffic.

## Speed endpoints

| Measurement | Starts with | Ends with | Important limitation |
|---|---|---|---|
| Native Live field read | Existing frame | Decoded fields | ns/message; not network or strategy latency |
| Values-to-frame | Parsed values | Live frame | Does not include JSON parsing |
| Frame-to-JSON | Live frame | JSON | Different from fast native field reading |
| Native C archive encode | Existing Live frames | Complete archive | Original JSON byte count used only to normalise MB/s |
| Native C archive decode | Archive | Live frames | Does not reconstruct JSON |
| Node archive pipeline | JSON / archive | Archive / exact JSON | Includes JSON/frame conversion |
| JSON+zstd/gzip native | JSON / compressed JSON | Compressed JSON / JSON | JSON endpoint, not field reads |
| Split/backend/Arrow export | Varies per field | Transformed/compressed bytes | See source metadata; no zero-copy or backend-as-total claims |
| Parquet / ClickHouse (original study) | Full-day adapted JSON / stored data | Disk files / replay | Includes startup/disk/merge; single pass, different layout |
| Current release, Leroue native C | JSON text / archive | Archive / exact JSON text | In memory; archive-only and frames-only steps recorded beside the totals |
| Current release, Parquet | JSON text / Parquet files | Parquet files / exact JSON text | Native Arrow JSON reader; includes file write/read; JSON text rebuilt in Python, Arrow read recorded separately |
| Current release, ClickHouse | JSON file / merged part | Merged part / JSON text file | One query thread; includes start-up (recorded separately), insert and merge |

Current 384 phase rows are medians of three, fresh process per phase, Xeon 2.30 GHz, cc -O3; C decode opens an archive prepared separately. Native generated archive historical speed is best of five. Original full-day baselines are a single pass. Never replace these descriptions with a single blanket timing claim. `live/native-bench.json` carries its own repetition/CPU/library metadata; TypeScript timing columns in the 90-stream suite are not native C.

MB/s = decimal original JSON bytes / elapsed second; MB = 1,000,000 bytes; MiB = 1,048,576 bytes; KiB = 1,024 bytes; ns values are per message. Memory is whole-process peak (Linux VmHWM / reported RSS), includes runtime and allocations, and is not isolated codec working memory. Missing memory/timing values mean unmeasured/not applicable, not zero. In-memory phase tests exclude disk, network and lease renewal, unlike separate database-baseline workloads.

## Storage comparison boundaries

Current solid net totals include each shared profile once. Per-file/per-market archive byte fields exclude that aggregate charge unless named net. Plain payload bytes exclude stream frame boundaries; framed Live includes them. Reported stored bytes include complete archive files; shared profile costs are charged once in net totals. Indexed storage has its own separately measured overhead.

JSON and Parquet store 10k-trade rolling files; ClickHouse uses one merged day-part per market, includes active-part marks/indexes but not its entire installation. Baseline schemas preserve fixed scale-8 decimals; exact adapted JSON was verified. ClickHouse replay timing excludes later Python decimal-spelling normalisation/hash checking. Its measured storage is not a general claim about database queries. Results include historical losses and larger indexed configurations.

The archive upgrade does not imply speed/RAM cannot regress, or that it always beats an external compressor. Node/C/Python restore interoperably; compressed zstd bytes need not be identical across streaming versus one-shot API settings. A recorded size belongs to the engine/workload that produced it.

## Not measured here

No authorised kdb+ runtime; no interactive equivalent database-query comparison; no SBE/ITCH ranking; no real captures for all nine venues; no customer production soak, target-device validation or universal fastest/smallest guarantee. These limits do not negate the measured Live read/storage gains on the specified data.