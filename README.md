# Leroue Benchmarks - Live Speed, Archive Storage and the Complete Flow

Measured, reproducible benchmarks for **Leroue**, the lossless codec for financial market data.
Website: [leroue.com](https://leroue.com) · [Benchmarks](https://leroue.com/benchmarks) · [Live speed test](https://leroue.com/speed-test)

**Complete public evidence release:** Live + Archive + real-day flow together, with all original JSON results preserved, complete CSV exports, current and historical measurements clearly separated, and SHA-256 checksums. No proprietary SDKs, generated profiles, licence keys or private operator instructions are included.

**Start here:** [Complete results](BENCHMARK-RESULTS.md) · [CSV directory](CSV-INDEX.md) · [Methodology and limits](METHODOLOGY.md) · [Contributing](CONTRIBUTING.md).

This repository publishes measured results and methodology only. Leroue implementations and benchmark runners are not included. Results are frozen measurement files, not a new benchmark run.

---

## What is Leroue?

Leroue replaces verbose JSON market feeds (trades, quotes, order-book updates, tickers) with compact, feed-specific binary frames, and stores history in a compact archive. Every price, quantity, timestamp and flag is restored exactly - no rounding, no lost decimals.

One feed profile and one licence give you two modes. Use either on its own, or both as one complete flow:

| Mode | Built for | Headline (real exchange trades) |
|---|---|---|
| **Leroue Live** - speed first | Wire, shared memory, trading and risk systems | **42 ns** native C field reads - **over 4× faster than yyjson**; **74–78% less bandwidth** (3.9–4.5× smaller) with **no block-buffering delay** |
| **Leroue Archive** - storage first | Tick history, end-of-day files, compliance copies, research | **59.1% smaller than ClickHouse**, **63.0% smaller than Parquet**, **62.1% smaller than JSON + zstd-19** - less than half the size in every preset |
| **Complete flow** - Live → Archive → Replay | Firms that trade on the feed and keep its history | Receive and read at 42 ns, roll straight into archive, restore at about **1.0 GB/s** back into Live frames |

### Choose the archive preset that suits you

| Preset | Best for | Measured highlight (native C, complete real trading day, JSON in to archive out) |
|---|---|---|
| **Fast** (level 3) | Rolling files during the trading day | Writes at **42.0 MB/s** in about **8.1 MiB** of memory - **5.8× faster than ClickHouse in 56× less memory**, and 55.3% smaller |
| **Balanced** (level 7) | Daily tick archives | Writes at **37.7 MB/s**, smaller again than Fast (56.4% below ClickHouse) |
| **Dense** (level 19) | Cold storage, audit and compliance | **2.6× faster writes** than JSON + zstd-19 (9.7 vs 3.7 MB/s) with **55% less memory** (16.5 vs 36.4 MiB), and the smallest files: 59.1% below ClickHouse |
| **Indexed** (opt-in) | Reading selected rows or time windows | Independent 1,000-message chunks behind a small directory, so a range opens only the chunks it needs |

---

## Advantages at a glance

**Live**
- **Over 4× faster reads than yyjson:** all seven trade fields read in **42.6–43.5 ns** vs **176.3–181.1 ns** for yyjson, one of the fastest C JSON parsers.
- **74–78% less bandwidth:** live messages **3.9–4.5× smaller** than JSON.
- **No batching delay:** every message is encoded and read on its own.
- **No allocation on the read path** and exact decimals on every field.

**Archive**
- **All three solid presets are less than half the size of every storage baseline on the measured whole day:** Dense **59.1% smaller than ClickHouse**, **63.0% smaller than tuned Parquet**, **62.1% smaller than JSON + zstd-19**, **72.1% smaller than JSON + gzip-9**. This covers solid archives of a trade feed that publishes a trade value; indexed archives were not re-measured for this release.
- **Fast is less than half too:** 55.3% below ClickHouse, 59.6% below Parquet, 58.6% below JSON + zstd-19.
- **31.2× smaller than the raw feed** (148.94 MB → 4.77 MB), and **85.5% smaller than the Live stream itself**.
- **Fast writes 5.8× faster than ClickHouse in 56× less memory**; Dense writes **2.6× faster than JSON + zstd-19 with 55% less memory**.
- **About 1.0 GB/s restore in about 5 MiB**, returning frames ready for 42 ns reads; 24–34× less restore memory than Parquet or ClickHouse.
- **Smallest stored form in every market tested** (BTCUSDT, LTCUSDT, LINKUSDT).
- **Exact restoration:** all recorded archive restores preserve the original values and decimal spelling; results are scoped to the measured workloads.
- **Node.js, Python and C** all restore each other's archives exactly; Python exports to **Apache Arrow and Parquet** with exact decimal strings.

---

## The dataset: a complete real trading day

- Official **Binance Vision** spot trades for **BTCUSDT, LTCUSDT and LINKUSDT**, **1 January 2024 UTC** - **1,278,589 trades**.
- All seven fields kept: trade id, price, quantity, quote quantity, timestamp, buyer-maker flag, best-match flag. Every decimal digit kept; no events invented.
- Processed as **129 rolling files of 10,000 trades**. Source checksums are in `flow/sources.json`.
- **Every trade restored exactly**; whole-day counts and SHA-256 hashes match.

---

## 1. Live speed results

Native C, reading all seven fields of every trade (median of three passes):

| Market | Trades | yyjson | **Leroue Live** | **Faster** |
|---|---:|---:|---:|---:|
| BTCUSDT | 1,114,623 | 178.5 ns | **42.7 ns** | **4.2×** |
| LTCUSDT | 65,631 | 181.1 ns | **42.6 ns** | **4.2×** |
| LINKUSDT | 98,335 | 176.3 ns | **43.5 ns** | **4.1×** |

| Live size, full day | Size | vs raw JSON |
|---|---:|---:|
| Raw JSON | 148.94 MB | — |
| **Leroue Live payload** | **32.79 MB** | **78.0% smaller (4.5×)** |
| **Leroue Live with frame boundaries** | **37.91 MB** | **74.5% smaller (3.9×)** |

---

## 2. Archive results

### Full-day storage (1,278,589 trades; Leroue includes its 292-byte shared profile once)

| Stored as | Size | **Leroue Fast · 5.21 MB** | **Leroue Balanced · 5.08 MB** | **Leroue Dense · 4.77 MB** |
|---|---:|---:|---:|---:|
| ClickHouse, tuned zstd-19 | 11.66 MB | **55.3% smaller** | **56.4% smaller** | **59.1% smaller** |
| JSON + zstd-19 | 12.57 MB | **58.6% smaller** | **59.6% smaller** | **62.1% smaller** |
| Parquet + zstd-19, tuned | 12.89 MB | **59.6% smaller** | **60.6% smaller** | **63.0% smaller** |
| JSON + zstd-7 | 16.75 MB | **68.9% smaller** | **69.7% smaller** | **71.6% smaller** |
| JSON + gzip-9 | 17.09 MB | **69.5% smaller** | **70.2% smaller** | **72.1% smaller** |
| JSON + zstd-3 | 19.19 MB | **72.9% smaller** | **73.5% smaller** | **75.2% smaller** |
| Leroue Live stream (not archived) | 32.79 MB | **84.1% smaller** | **84.5% smaller** | **85.5% smaller** |
| Raw JSON | 148.94 MB | **28.6× smaller** | **29.3× smaller** | **31.2× smaller** |

These trades publish a trade value beside price and size, which is where the current archive gains most. Feeds without such a field keep their existing archive results.

### By market (archive bytes, before the shared profile)

| Market | ClickHouse, tuned | JSON + zstd-19 | Parquet, tuned | **Leroue Fast** | **Leroue Balanced** | **Leroue Dense** | **Dense vs ClickHouse** |
|---|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 9.85 MB | 10.83 MB | 11.08 MB | **4.34 MB** | **4.24 MB** | **3.95 MB** | **59.9% smaller** |
| LTCUSDT | 0.74 MB | 0.72 MB | 0.73 MB | **0.36 MB** | **0.35 MB** | **0.34 MB** | **54.1% smaller** |
| LINKUSDT | 1.08 MB | 1.02 MB | 1.09 MB | **0.51 MB** | **0.50 MB** | **0.48 MB** | **55.3% smaller** |

### The three presets in full (native C, whole day, one core)

| Preset | Stored | Write: JSON in, archive out | Write memory | Restore to Live frames | Replay to original JSON | Restore memory |
|---|---:|---:|---:|---:|---:|---:|
| **Fast** | **5.21 MB** | **42.0 MB/s** | **8.1 MiB** | **1,044 MB/s** | **420 MB/s** | **5.1 MiB** |
| **Balanced** | **5.08 MB** | **37.7 MB/s** | **13.1 MiB** | **1,042 MB/s** | **418 MB/s** | **5.1 MiB** |
| **Dense** | **4.77 MB** | **9.7 MB/s** | **16.5 MiB** | **1,015 MB/s** | **412 MB/s** | **5.2 MiB** |

### Leroue against the top three alternatives

| Compared with | Storage reduction | Write memory | Restore memory |
|---|---|---|---|
| ClickHouse, tuned zstd-19 | **55.3–59.1% smaller** | **27–56× less (8.1–16.5 vs 451.7 MiB)** | **34× less (5.1–5.2 vs 173.8 MiB)** |
| Parquet + zstd-19, tuned | **59.6–63.0% smaller** | **5.5–11× less (8.1–16.5 vs 90.8 MiB)** | **24–25× less (5.1–5.2 vs 126.4 MiB)** |
| JSON + zstd-19 | **58.6–62.1% smaller** | **2.2–4.5× less (8.1–16.5 vs 36.4 MiB)** | Within 0.4 MiB (5.1–5.2 vs 4.8 MiB) |

### Leroue vs ClickHouse

All three presets lead on the measured full-day trades test: **55.3–59.1% smaller archives**, **1.3–5.8× faster writes** (ClickHouse: 7.2 MB/s), **27–56× less write memory** and **34× less restore memory**.

Same machine, one core per tool, median of three whole-day runs. Memory is whole-process peak, not codec working memory. These are archive measurements, not equivalent database-query or restore-speed comparisons. Parquet writes faster; plain zstd and gzip restore JSON faster. Every measured row, including historical results, remains in `archive/real-day-current.csv` and `BENCHMARK-RESULTS.md`.

---

## 3. The complete flow

```text
 Exchange feed
      |
      v
 1. RECEIVE   Live frames, 3.9-4.5x smaller than JSON, no batching delay
      |
      v
 2. ACT       native C reads every field in ~42 ns, over 4x faster than yyjson
      |
      v
 3. ROLL      every 10,000 messages into an independent archive file
      |
      v
 4. STORE     Fast / Balanced / Dense, or Indexed for range reads
              Dense: 59.1% < ClickHouse, 63.0% < Parquet, 62.1% < JSON + zstd-19
      |
      v
 5. REPLAY    about 1.0 GB/s back to Live frames, exact original JSON,
              or Arrow / Parquet for analytics
```

1. **Receive:** each feed runs one ordered Live session; sender and receiver share the profile.
2. **Act:** your execution, risk or monitoring code reads exact fields straight from the frame.
3. **Roll:** history is cut into independent files so any file opens on its own.
4. **Store:** choose Fast, Balanced or Dense for independent, lossless archive files.
5. **Replay:** restore a whole day, a row range or a time window, in Node.js, Python or C.

Measured on this day: every trade restored exactly in Live and all three solid archive presets. Indexed range measurements belong to the separately labelled historical study.

---

## 4. Nine feed formats

Leroue ships layouts for nine venue formats: Binance trades, best bid/ask and order-book updates, Coinbase matches and ticker, OANDA FX pricing, Bybit perpetual trades, OKX trades and Alpaca US stock trades. All nine were checked on 90 generated streams of 10,000 messages at every preset with the previous archive release: every message restored exactly, and no file grew. None of these layouts publishes a derived trade value, so the current release writes the same archives for them (checked byte for byte on 54 generated streams). Results are in `archive/column-delta-synthetic.json` and `live/`. Your own feed will have its own numbers - send a sample for a measured pilot.

---

## Repository layout

| Folder | Contents |
|---|---|
| `live/` | Native C read benchmarks and nine-format live results |
| `archive/` | Full-day archive results, per-market and per-file rows, speed and memory phases, competitor baselines |
| `flow/` | Real-day per-batch results, native read results, summary and source checksums |
| `wire/` | Measured binary payload sizes and clearly labelled transmission-time estimates |

Each result folder includes its own README. Every source JSON has a matching `-all-fields.csv`, preserving all scalar values (including metadata, hashes and historical totals), in addition to convenient measurement tables. Current results use `archive/real-day-current.*`; `archive/column-delta-*` and `archive/current-*` hold the **previous archive release**, and `flow/summary.json` and its CSVs preserve the **original** study. Do not substitute those older totals for the current headline.

### Evidence and integrity

JSON results are authoritative. CSV exports include per-market, per-preset and phase measurements. `SHA256SUMS.txt` records file hashes and `RELEASE-MANIFEST.json` records the public inventory. Source dataset URLs and hashes are in `flow/sources.json`; raw exchange data is not redistributed.

The binary payload study in `wire/binary-wire-results.json` is generated reference data. Transmission estimates count payload bytes at a stated link rate, not real network latency. It contains no measured end-to-end ranking against SBE, Protobuf, FlatBuffers or MessagePack.

## How it was measured

- Intel Xeon 2.30 GHz cloud VM, gcc -O3, Node.js v22. Current-release whole-day figures: every format in the same sitting, one core per tool, median of three whole-day runs. Earlier phase measurements use median of three; historical native generated archive timings use best of five; the original Parquet/ClickHouse study used a single full-day pass. See each JSON's metadata. MB/s means original JSON bytes per second, not compressed bytes.
- Memory is whole-process peak (Linux VmHWM), each step in its own process.
- Current-release native C timing starts from JSON text and ends with the archive, then goes back to the exact JSON text; the archive-only and frames-only steps are recorded beside it. Leroue and the JSON codecs are timed in memory; Parquet timing includes its file write, and ClickHouse includes start-up, insert and merge. Network and licence checks are excluded. Earlier native C phase rows start from Live frames and end with Live frames.
- Field-read times are per-message codec reads, not network latency or strategy time.
- JSON and Parquet use 10,000-trade files like Leroue; ClickHouse uses one merged part per market including marks and indexes. ClickHouse and Parquet also restored every value exactly.
- This is an accelerated replay of a historical day, not a 24-hour live soak. kdb+ was not tested (no licensed runtime).
- Results are for this dataset and hardware; repeat on yours before you buy.

---

## Links

[Leroue website](https://leroue.com) · [GitHub](https://github.com/LeroueFin) · [Medium](https://medium.com/@bengrenier)

© 2026 Leroue · All Rights Reserved. Results and documentation only; no codec, SDK, profiles or keys.
