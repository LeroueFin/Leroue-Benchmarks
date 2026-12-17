# Leroue Archive — storage, write/restore speed, memory and indexed reads

## Current archive release (17 December 2026)

- `real-day-current.json` / `.csv` / `-markets.csv`: the complete real trading day (1,278,589 trades, 129 rolling files) measured end to end on one machine in one sitting, three whole-day runs, median reported and every run kept. Rows: Leroue Fast/3 **5,207,774 B**, Balanced/7 **5,083,871 B**, Dense/19 **4,766,239 B** (add the 292-byte profile once), the previous Leroue release, JSON + zstd-3/7/19, JSON + gzip-9, tuned Parquet **12,892,714 B** and tuned ClickHouse **11,663,230 B**. Each row has write and restore wall/CPU time, original-JSON MB/s and whole-process peak memory; every restore was compared with the source.
- Leroue native C starts from JSON text and returns the exact JSON text; `framesToArchiveMs` and `archiveToFramesMs` are the archive steps alone. Parquet timing includes its file write and read; ClickHouse includes start-up, insert and merge. Read the metadata before comparing endpoints. Other formats lead on some measures; all rows are included.
- The gain over the previous release comes from feeds that publish a value derived from other fields (here the trade value beside price and size). Feeds without one write the same archive as before. Indexed archives were not re-measured for this release.

## Previous archive release (column deltas)

- `column-delta-summary.json`: current whole-day, per-market and generated-suite upgrade summaries; current whole-day **net** bytes include the 292-byte profile once.
- `current-real-day-totals.csv`: Fast/3 **11,152,004 B**, Balanced/7 **11,001,224 B**, Dense/19 **10,537,411 B**. Respective savings versus frozen JSON+zstd19 are **11.31%, 12.51%, 16.20%** on the complete measured historical day.
- `current-real-day-markets.csv`: all three presets per market, excluding the shared profile from these market totals.
- `current-competitors.csv`: same-day storage comparisons to JSON+zstd19, JSON+gzip9, tuned Parquet and tuned ClickHouse. Size comparisons are not database query benchmarks.
- `column-delta-real.csv`: all 129 real rolling files × three solid levels = **387 rows**, current/original bytes, exactness and input hashes; indexed Fast bytes are a batch-level field repeated across level rows, **do not sum them three times**. Whole-day indexed Fast is **12,044,934 B net**.
- `column-delta-synthetic.csv`: 90 generated streams × three levels = **270 rows**. Most stock-generated feeds gain little or nothing from the new candidate; zero-saving rows are retained.
- `column-delta-results.csv`: original combined generated/real comparison export, preserved unchanged.
- `column-delta-phases.csv`: **384** measured phase rows: C/Node, current/original, archive/JSON codec, encode/decode, wall/CPU time, original-JSON MB/s, stored bytes, whole-process peak RSS and exactness. Generated feeds use first seed fixtures; real feeds use first 10,000-trade batches.

Current C archive encode begins with existing Live frames and decode returns Live frames. Node includes JSON-to-frame encoding and complete exact JSON replay. Their endpoints are different; do not rank them as if identical. All values and less favourable results are in the CSV and complete report.

## Frozen historical measurements (still included)

- `synthetic-90-results.csv` / `.json`: original dense archive sizes for all 90 generated streams, including JSON+zstd19 and framed-Leroue+zstd19 comparators.
- `synthetic-90-tests.json` and `native-archive-speed.csv`: original generated archive summary and nine native timings (best of five), **not current upgrade timings**.
- `synthetic-presets-indexed.csv` / `.json`: **54** original generated preset/indexed rows, including range100, split/backend timings, exactness and whole-worker peak RAM. Arrow/Parquet export is a supported workflow, not timed in that file. Read individual metadata and fields; absent values are not zero.
- `real-day-baselines.csv` / `.json`: full-day tuned Parquet and ClickHouse sizes, wall/CPU, replay verification hashes, runtime versions/settings, and available process peaks. Single-pass, includes disk/startup/merge; not directly comparable to in-memory first-batch timings. The Python/PyArrow process peak spans its combined study, not isolated per-phase Parquet RAM.

## Measurement accounting

Stored bytes count complete archive files. Current net totals add the shared profile once. Fast/3, Balanced/7 and Dense/19 are distinct measured choices; indexed results belong to a separately labelled historical study, not the current full-day release.

Arrow export materialises decoded values, preserving decimal strings. Archive restoration, complete JSON replay and Arrow reading are distinct endpoints. Every JSON has an `-all-fields.csv` for recorded metadata and nested measurements. No implementations or proprietary profiles are included.
