# Contributing to Leroue Benchmarks

The release contains measured results and documentation only. Check file hashes against SHA256SUMS.txt; JSON is authoritative and CSV exports are provided for inspection.

Frozen measurements are never changed. New results are added separately, labelled with date, version and workload.

## Add your own benchmark

Create `community/<your-study-name>/README.md` and `results.csv` separately from the frozen release. Include only data you have permission to share. Hash source data and describe acquisition/licensing rather than uploading sensitive trade records.

Record: CPU/OS/RAM/compiler and versions, SDK release, date, input SHA-256, feed/schema, number of messages/bytes, file/chunk sizes, preset/compressor level, profile hash/byte size (not the proprietary profile itself), repetitions/selection method, exact replay hash and mismatch count. Include every tested configuration, including ties, slower runs and larger files.

For Live: record JSON/payload/framed bytes separately, JSON parsing versus values-to-frame, field reads versus complete JSON output, ns/message and the timed endpoint. For Archive: record file bytes and net batch bytes with each shared profile once, encode/decode wall and CPU, original-byte MB/s, phase-isolated process peak RSS, whole JSON replay separately from frame restore, indexed ranges and query endpoints when measured. Use the same input for each comparator and state database layout/index costs. Do not invent unmeasured fields or write zero for missing values.

Use licensed SDK calls according to the delivered SDK's documentation; those implementation materials are intentionally not in this public repository. Competitor configurations and source provenance are recorded in the measurement metadata. A new independent study is not automatically an official Leroue result.