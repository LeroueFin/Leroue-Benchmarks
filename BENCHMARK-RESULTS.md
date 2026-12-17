# Leroue - complete measured results

Generated only from frozen public JSON; no new timing runs.

## Real historical trade data: native Live reads

All seven fields; ns/message, not network latency. Values-to-frame excludes JSON parsing; frame-to-JSON is a separate measured endpoint.

| Market | Messages | yyjson read ns | Live read ns | Read speedup | Values → frame ns | Frame → JSON ns |
| --- | --- | --- | --- | --- | --- | --- |
| BTCUSDT | 1114623 | 178.477 | 42.711 | 4.18× | 45.617 | 221.394 |
| LTCUSDT | 65631 | 181.126 | 42.625 | 4.25× | 46.628 | 215.202 |
| LINKUSDT | 98335 | 176.293 | 43.506 | 4.05× | 48.326 | 212.187 |

## Current release: complete real trading day, every format on one machine

Same machine, same sitting, sequential, one tool at a time. Day totals are summed per run; the median run by wall time is reported and every run's wall time is kept. originalJsonMBs = original JSON megabytes per second of wall time.

Whole-process peak (Linux VmHWM, or ru_maxrss for ClickHouse) of a fresh process per market and phase; the largest market is reported. It includes the runtime and input block, and is not codec working memory.

Leroue stored bytes exclude the 292-byte shared profile (add it once for net totals). `leroue-prev-*` is the previous archive release measured the same way. MB/s = original JSON megabytes per second. Every measured row is listed, whichever format leads.

| label | phase | storedBytes | wallMs | cpuMs | originalJsonMBs | processPeakRssKiB | framesToArchiveMs | archiveToFramesMs | parquetToArrowMs | scanOnlyMs | startupMs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Leroue Fast | write | 5207774 | 3549.251 | 3547.562 | 41.96 | 8260 | 3213.661 |  |  |  |  |
| Leroue Fast | restore | 5207774 | 354.599 | 354.606 | 420.02 | 5224 |  | 142.598 |  |  |  |
| Leroue Balanced | write | 5083871 | 3946.451 | 3946.327 | 37.74 | 13432 | 3619.276 |  |  |  |  |
| Leroue Balanced | restore | 5083871 | 356.673 | 356.677 | 417.58 | 5240 |  | 142.87 |  |  |  |
| Leroue Dense | write | 4766239 | 15289.327 | 15287.148 | 9.74 | 16912 | 14957.325 |  |  |  |  |
| Leroue Dense | restore | 4766239 | 361.122 | 361.123 | 412.44 | 5304 |  | 146.734 |  |  |  |
| Leroue previous release, Fast | write | 11151712 | 3494.749 | 3494.689 | 42.62 | 7824 | 3159.599 |  |  |  |  |
| Leroue previous release, Fast | restore | 11151712 | 332.429 | 332.403 | 448.03 | 5360 |  | 125.683 |  |  |  |
| Leroue previous release, Balanced | write | 11000932 | 4009.167 | 4008.981 | 37.15 | 13352 | 3677.757 |  |  |  |  |
| Leroue previous release, Balanced | restore | 11000932 | 338.522 | 338.563 | 439.97 | 5380 |  | 128.363 |  |  |  |
| Leroue previous release, Dense | write | 10537119 | 15741.329 | 15740.874 | 9.46 | 16808 | 15410.879 |  |  |  |  |
| Leroue previous release, Dense | restore | 10537119 | 342.684 | 342.643 | 434.63 | 5364 |  | 131.297 |  |  |  |
| JSON + zstd-3 | write | 19188981 | 332.375 | 332.413 | 448.11 | 5244 | 0 |  |  |  |  |
| JSON + zstd-3 | restore | 19188981 | 87.943 | 87.976 | 1693.59 | 4900 |  | 0 |  |  |  |
| JSON + zstd-7 | write | 16754708 | 1265.477 | 1265.331 | 117.69 | 10236 | 0 |  |  |  |  |
| JSON + zstd-7 | restore | 16754708 | 75.946 | 75.946 | 1961.12 | 4980 |  | 0 |  |  |  |
| JSON + zstd-19 | write | 12574223 | 40487.517 | 40478.852 | 3.68 | 37228 | 0 |  |  |  |  |
| JSON + zstd-19 | restore | 12574223 | 63.756 | 63.712 | 2336.08 | 4876 |  | 0 |  |  |  |
| JSON + gzip-9 | write | 17086220 | 12130.502 | 12130.054 | 12.28 | 3912 | 0 |  |  |  |  |
| JSON + gzip-9 | restore | 17086220 | 214.227 | 214.22 | 695.24 | 4796 |  | 0 |  |  |  |
| Parquet + zstd-19, tuned | write | 12892714 | 3025.653 | 3222.427 | 49.23 | 93016 |  |  |  |  |  |
| Parquet + zstd-19, tuned | restore | 12892714 | 4453.419 | 4445.499 | 33.44 | 129388 |  |  | 187.545 |  |  |
| ClickHouse, tuned zstd-19 | write | 11663230 | 20627.661 | 21396.98 | 7.22 | 462528 |  |  |  |  | 166.227 |
| ClickHouse, tuned zstd-19 | restore | 11663230 | 456.056 | 582.031 | 326.58 | 177996 |  |  |  | 260.421 | 195.765 |

- Leroue: Native C SDK, one core. write = JSON text -> yyjson parse -> Live frames -> archive, one file per 10,000 trades, fresh session per file (framesToArchiveMs is the archive step alone). restore = archive -> Live frames (archiveToFramesMs) -> original JSON text, compared byte for byte. Timed in memory; file I/O and the comparison are outside the timed region. Stored bytes exclude the 292-byte shared profile.
- JSON codecs: zstd 1.5.7 one-shot / zlib gzip level 9 on the same 10,000-trade JSON blocks, in the same C program and timed the same way.
- Parquet: pyarrow, one core, one file per 10,000 trades: native JSON reader, decimals as scaled Int64, DELTA_BINARY_PACKED, no dictionary, zstd-19, statistics on. Timing includes the Parquet file write/read; parquetToArrowMs is the read to an Arrow table alone; restore then rebuilds the JSON text in Python.
- ClickHouse: clickhouse local, one query thread, one merged part per market: t UInt64 CODEC(DoubleDelta,ZSTD(19)), p Decimal64(8) CODEC(Delta(8),ZSTD(19)), q Decimal64(8) CODEC(Delta(8),ZSTD(19)), quoteQty Decimal64(8) CODEC(Delta(8),ZSTD(19)), T UInt64 CODEC(DoubleDelta,ZSTD(19)), m Bool CODEC(ZSTD(19)), M Bool CODEC(ZSTD(19)). write = start-up + JSONEachRow insert + OPTIMIZE FINAL; restore = start-up + ordered scan + JSON text to a file; scanOnlyMs = start-up + ordered scan of every column with no output; startupMs = an empty query, shown so it can be subtracted. Stored bytes are active parts on disk, marks and primary index included.
- Scope: One historical day of trades in three markets on a shared cloud VM. Not a database query benchmark, not customer traffic, not a guarantee for other feeds or hardware.

### Current release by market (write rows)

| Market | Format | Messages | Stored bytes |
| --- | --- | --- | --- |
| BTCUSDT | Leroue Fast | 1114623 | 4341924 |
| LTCUSDT | Leroue Fast | 65631 | 358852 |
| LINKUSDT | Leroue Fast | 98335 | 506998 |
| BTCUSDT | Leroue Balanced | 1114623 | 4235531 |
| LTCUSDT | Leroue Balanced | 65631 | 350366 |
| LINKUSDT | Leroue Balanced | 98335 | 497974 |
| BTCUSDT | Leroue Dense | 1114623 | 3946632 |
| LTCUSDT | Leroue Dense | 65631 | 338457 |
| LINKUSDT | Leroue Dense | 98335 | 481150 |
| BTCUSDT | Leroue previous release, Fast | 1114623 | 9460175 |
| LTCUSDT | Leroue previous release, Fast | 65631 | 689150 |
| LINKUSDT | Leroue previous release, Fast | 98335 | 1002387 |
| BTCUSDT | Leroue previous release, Balanced | 1114623 | 9329680 |
| LTCUSDT | Leroue previous release, Balanced | 65631 | 679471 |
| LINKUSDT | Leroue previous release, Balanced | 98335 | 991781 |
| BTCUSDT | Leroue previous release, Dense | 1114623 | 8908237 |
| LTCUSDT | Leroue previous release, Dense | 65631 | 661602 |
| LINKUSDT | Leroue previous release, Dense | 98335 | 967280 |
| BTCUSDT | JSON + zstd-3 | 1114623 | 16604882 |
| LTCUSDT | JSON + zstd-3 | 65631 | 1083823 |
| LINKUSDT | JSON + zstd-3 | 98335 | 1500276 |
| BTCUSDT | JSON + zstd-7 | 1114623 | 14460108 |
| LTCUSDT | JSON + zstd-7 | 65631 | 962614 |
| LINKUSDT | JSON + zstd-7 | 98335 | 1331986 |
| BTCUSDT | JSON + zstd-19 | 1114623 | 10830062 |
| LTCUSDT | JSON + zstd-19 | 65631 | 721840 |
| LINKUSDT | JSON + zstd-19 | 98335 | 1022321 |
| BTCUSDT | JSON + gzip-9 | 1114623 | 14743694 |
| LTCUSDT | JSON + gzip-9 | 65631 | 980055 |
| LINKUSDT | JSON + gzip-9 | 98335 | 1362471 |
| BTCUSDT | Parquet + zstd-19, tuned | 1114623 | 11076149 |
| LTCUSDT | Parquet + zstd-19, tuned | 65631 | 725410 |
| LINKUSDT | Parquet + zstd-19, tuned | 98335 | 1091155 |
| BTCUSDT | ClickHouse, tuned zstd-19 | 1114623 | 9848025 |
| LTCUSDT | ClickHouse, tuned zstd-19 | 65631 | 737930 |
| LINKUSDT | ClickHouse, tuned zstd-19 | 98335 | 1077275 |

## Previous release: full-day net archive storage (column deltas)

1,278,589 trades / 129 rolling files; includes the 292-byte profile once, not per file. MB = 1,000,000 bytes. Superseded by the current release above; kept as a record.

| Level | Current net bytes | Net MB | vs JSON+zstd19 smaller % | Improved files | Regressions |
| --- | --- | --- | --- | --- | --- |
| 3 | 11152004 | 11.152004 | 11.31 | 129 | 0 |
| 7 | 11001224 | 11.001224 | 12.51 | 129 | 0 |
| 19 | 10537411 | 10.537411 | 16.2 | 129 | 0 |

Indexed Fast net storage: **12,044,934 bytes**. Indexed trades seekability for size; it is not always smaller than the competitors.

| Frozen comparator | Stored bytes | Dense smaller % | Fast smaller % |
| --- | --- | --- | --- |
| JSON + zstd-19 | 12574223 | 16.2 | 11.31 |
| Parquet + zstd-19 | 12892714 | 18.27 | 13.5 |
| ClickHouse tuned zstd-19 | 11663230 | 9.65 | 4.38 |
| JSON + gzip-9 | 17086220 | 38.33 | 34.73 |

## Previous release: real-day market storage (profile excluded in per-market rows)

| Market | Level | Legacy bytes | Current bytes | Saved bytes |
| --- | --- | --- | --- | --- |
| BTCUSDT | 3 | 10827019 | 9460175 | 1366844 |
| BTCUSDT | 7 | 10662918 | 9329680 | 1333238 |
| BTCUSDT | 19 | 9884986 | 8908237 | 976749 |
| LTCUSDT | 3 | 899175 | 689150 | 210025 |
| LTCUSDT | 7 | 891618 | 679471 | 212147 |
| LTCUSDT | 19 | 716917 | 661602 | 55315 |
| LINKUSDT | 3 | 1316235 | 1002387 | 313848 |
| LINKUSDT | 7 | 1304039 | 991781 | 312258 |
| LINKUSDT | 19 | 1056012 | 967280 | 88732 |

## Generated native Live reference (nine formats)

Generated fixtures, not recordings from all nine venues. JSON and Leroue endpoints are given separately; timings use the source metadata.

| Feed | Messages | JSON bytes | Live bytes | JSON read ns | Live encode ns | Live decode ns |
| --- | --- | --- | --- | --- | --- | --- |
| Binance_A | 100000 | 13450117 | 2327356 | 184.7 | 97.1 | 17.5 |
| Binance_Book | 100000 | 10700000 | 2554636 | 146.0 | 95.3 | 18.6 |
| Binance_Depth | 100000 | 25454496 | 7071188 | 407.3 | 287.5 | 70.2 |
| Coinbase_B | 100000 | 28550261 | 5656425 | 592.2 | 109.0 | 22.0 |
| Coinbase_Ticker | 100000 | 40749734 | 5090509 | 426.3 | 173.8 | 33.8 |
| OANDA_C | 100000 | 34300000 | 5398635 | 389.2 | 175.6 | 33.5 |
| Bybit_Trade | 100000 | 29137864 | 5496882 | 647.2 | 149.0 | 32.4 |
| OKX_Trade | 100000 | 18049990 | 2493130 | 211.8 | 114.2 | 16.7 |
| Alpaca_Trade | 100000 | 12071340 | 2341137 | 217.1 | 125.9 | 22.7 |

## Current and original native/Node phase measurements - every row

Median of 3, original JSON MB/s. C archive starts from frames and restores frames; C JSON codecs restore JSON. Node includes JSON-to-frame and exact JSON replay. Disk, network, lease renewals and analytics export excluded.

Fresh process per phase, Linux VmHWM. Decode reads archives prepared by a separate encode process. Includes runtime/inputs/allocations, NOT isolated codec working memory.

`old` = original archive, `new` = complete current winner. Node includes exact JSON conversion; C archive returns frames. Never compare these as equal endpoints. Generated feeds use one seed-11 fixture; real markets use their first 10,000 trades. Process peak is not isolated codec memory.

| feed | engine | kind | level | phase | storedBytes | wallMs | cpuMs | originalJsonMBs | processPeakRssKiB | exact |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Alpaca_Trade | C | old | 3 | encode | 66827 | 8.81059 | 8.811178 | 138.146 | 4724 | True |
| Alpaca_Trade | C | old | 3 | decode | 66827 | 0.929245 | 0.929438 | 1309.825 | 3212 | True |
| Alpaca_Trade | C | old | 7 | encode | 65932 | 11.522108 | 11.522969 | 105.636 | 7304 | True |
| Alpaca_Trade | C | old | 7 | decode | 65932 | 0.931152 | 0.931844 | 1307.142 | 3324 | True |
| Alpaca_Trade | C | old | 19 | encode | 62936 | 81.956028 | 81.957315 | 14.851 | 9164 | True |
| Alpaca_Trade | C | old | 19 | decode | 62936 | 0.941075 | 0.941239 | 1293.359 | 3240 | True |
| Alpaca_Trade | C | new | 3 | encode | 66827 | 18.098075 | 18.098501 | 67.253 | 5116 | True |
| Alpaca_Trade | C | new | 3 | decode | 66827 | 0.898177 | 0.898286 | 1355.132 | 3240 | True |
| Alpaca_Trade | C | new | 7 | encode | 65932 | 20.742507 | 20.743245 | 58.679 | 7212 | True |
| Alpaca_Trade | C | new | 7 | decode | 65932 | 0.887923 | 0.888078 | 1370.781 | 3300 | True |
| Alpaca_Trade | C | new | 19 | encode | 62936 | 96.912882 | 96.91276 | 12.559 | 9168 | True |
| Alpaca_Trade | C | new | 19 | decode | 62936 | 0.928918 | 0.929144 | 1310.286 | 3272 | True |
| Alpaca_Trade | C | json-zstd | 3 | encode | 180353 | 2.51213 | 2.50338 | 484.508 | 4604 | True |
| Alpaca_Trade | C | json-zstd | 3 | decode | 180353 | 0.91355 | 0.863859 | 1332.328 | 4904 | True |
| Alpaca_Trade | C | json-zstd | 7 | encode | 152369 | 10.815071 | 10.815676 | 112.542 | 9072 | True |
| Alpaca_Trade | C | json-zstd | 7 | decode | 152369 | 0.744583 | 0.744607 | 1634.671 | 4844 | True |
| Alpaca_Trade | C | json-zstd | 19 | encode | 114818 | 280.953112 | 280.941416 | 4.332 | 36968 | True |
| Alpaca_Trade | C | json-zstd | 19 | decode | 114818 | 0.757619 | 0.757589 | 1606.544 | 4832 | True |
| Alpaca_Trade | C | json-gzip | 9 | encode | 146029 | 58.7178 | 58.718227 | 20.729 | 3772 | True |
| Alpaca_Trade | C | json-gzip | 9 | decode | 146029 | 2.403586 | 2.40447 | 506.388 | 4636 | True |
| Alpaca_Trade | Node | old | 3 | encode | 66827 | 145.89591900000002 | 196.551 | 8.342577423293108 | 126324 | True |
| Alpaca_Trade | Node | old | 3 | decode | 66827 | 63.887088000000006 | 99.124 | 19.051549195668457 | 113392 | True |
| Alpaca_Trade | Node | old | 7 | encode | 65932 | 138.11113899999998 | 184.762 | 8.81281559773394 | 130064 | True |
| Alpaca_Trade | Node | old | 7 | decode | 65932 | 63.29960200000001 | 96.958 | 19.228367344237014 | 110696 | True |
| Alpaca_Trade | Node | old | 19 | encode | 62936 | 216.32735399999996 | 262.203 | 5.6264174525058 | 140132 | True |
| Alpaca_Trade | Node | old | 19 | decode | 62936 | 63.58569 | 97.17 | 19.141854086980892 | 111104 | True |
| Alpaca_Trade | Node | new | 3 | encode | 66827 | 176.78443900000002 | 217.577 | 6.884927241814535 | 173880 | True |
| Alpaca_Trade | Node | new | 3 | decode | 66827 | 65.12550300000001 | 99.449 | 18.689268319355627 | 111568 | True |
| Alpaca_Trade | Node | new | 7 | encode | 65932 | 175.712646 | 222.342 | 6.926923176605058 | 180048 | True |
| Alpaca_Trade | Node | new | 7 | decode | 65932 | 64.813097 | 98.454 | 18.77935257437243 | 110796 | True |
| Alpaca_Trade | Node | new | 19 | encode | 62936 | 269.981319 | 312.55 | 4.508267477573143 | 181916 | True |
| Alpaca_Trade | Node | new | 19 | decode | 62936 | 63.19724099999999 | 96.969 | 19.259511661276484 | 111428 | True |
| BTCUSDT | C | old | 3 | encode | 99703 | 11.271466 | 11.272242 | 103.833 | 4940 | True |
| BTCUSDT | C | old | 3 | decode | 99703 | 0.995978 | 0.996727 | 1175.077 | 3148 | True |
| BTCUSDT | C | old | 7 | encode | 98569 | 15.970487 | 15.971421 | 73.282 | 10108 | True |
| BTCUSDT | C | old | 7 | decode | 98569 | 0.991337 | 0.991329 | 1180.578 | 3176 | True |
| BTCUSDT | C | old | 19 | encode | 91215 | 84.635501 | 84.61247 | 13.828 | 13636 | True |
| BTCUSDT | C | old | 19 | decode | 91215 | 1.053188 | 1.053363 | 1111.246 | 3244 | True |
| BTCUSDT | C | new | 3 | encode | 87206 | 23.168272 | 23.168819 | 50.515 | 5756 | True |
| BTCUSDT | C | new | 3 | decode | 87206 | 0.897438 | 0.897549 | 1304.102 | 3272 | True |
| BTCUSDT | C | new | 7 | encode | 86201 | 27.916267 | 27.917555 | 41.924 | 10056 | True |
| BTCUSDT | C | new | 7 | decode | 86201 | 0.891378 | 0.891606 | 1312.968 | 3368 | True |
| BTCUSDT | C | new | 19 | encode | 82768 | 111.264341 | 111.258234 | 10.519 | 13456 | True |
| BTCUSDT | C | new | 19 | decode | 82768 | 0.942242 | 0.942386 | 1242.092 | 3172 | True |
| BTCUSDT | C | json-zstd | 3 | encode | 152908 | 2.409862 | 2.410321 | 485.651 | 4484 | True |
| BTCUSDT | C | json-zstd | 3 | decode | 152908 | 0.853313 | 0.853463 | 1371.538 | 4772 | True |
| BTCUSDT | C | json-zstd | 7 | encode | 133714 | 10.016267 | 10.017044 | 116.845 | 8908 | True |
| BTCUSDT | C | json-zstd | 7 | decode | 133714 | 0.796822 | 0.797596 | 1468.773 | 4740 | True |
| BTCUSDT | C | json-zstd | 19 | encode | 100877 | 315.051548 | 315.052475 | 3.715 | 36928 | True |
| BTCUSDT | C | json-zstd | 19 | decode | 100877 | 0.767145 | 0.767308 | 1525.593 | 4796 | True |
| BTCUSDT | C | json-gzip | 9 | encode | 134997 | 92.099084 | 92.083597 | 12.708 | 3668 | True |
| BTCUSDT | C | json-gzip | 9 | decode | 134997 | 1.921297 | 1.921586 | 609.146 | 4556 | True |
| BTCUSDT | Node | old | 3 | encode | 99703 | 140.561619 | 188.215 | 8.326248718008861 | 136352 | True |
| BTCUSDT | Node | old | 3 | decode | 99703 | 60.709731000000005 | 99.226 | 19.277815610812045 | 109348 | True |
| BTCUSDT | Node | old | 7 | encode | 98569 | 141.62210700000003 | 187.904 | 8.263900494009736 | 139944 | True |
| BTCUSDT | Node | old | 7 | decode | 98569 | 58.649439 | 93.957 | 19.955024633739463 | 112360 | True |
| BTCUSDT | Node | old | 19 | encode | 91215 | 219.10497800000007 | 265.214 | 5.341508032738533 | 147280 | True |
| BTCUSDT | Node | old | 19 | decode | 91215 | 58.417991000000015 | 93.775 | 20.0340850475327 | 108664 | True |
| BTCUSDT | Node | new | 3 | encode | 87206 | 178.81601 | 204.955 | 6.545001199836636 | 184312 | True |
| BTCUSDT | Node | new | 3 | decode | 87206 | 56.779269 | 91.115 | 20.612294251269773 | 108592 | True |
| BTCUSDT | Node | new | 7 | encode | 86201 | 190.327289 | 216.652 | 6.14914974173777 | 191644 | True |
| BTCUSDT | Node | new | 7 | decode | 86201 | 64.83219100000001 | 101.398 | 18.05200444328651 | 107416 | True |
| BTCUSDT | Node | new | 19 | encode | 82768 | 286.30103499999996 | 313.055 | 4.087833632875271 | 194504 | True |
| BTCUSDT | Node | new | 19 | decode | 82768 | 57.235915000000006 | 91.819 | 20.447842932186894 | 108692 | True |
| Binance_A | C | old | 3 | encode | 68763 | 12.001432 | 11.995927 | 112.901 | 4988 | True |
| Binance_A | C | old | 3 | decode | 68763 | 0.866358 | 0.866472 | 1563.994 | 3336 | True |
| Binance_A | C | old | 7 | encode | 68729 | 14.875341 | 14.870202 | 91.089 | 7728 | True |
| Binance_A | C | old | 7 | decode | 68729 | 0.909472 | 0.90982 | 1489.852 | 3468 | True |
| Binance_A | C | old | 19 | encode | 64193 | 82.303297 | 82.299324 | 16.463 | 9556 | True |
| Binance_A | C | old | 19 | decode | 64193 | 0.854693 | 0.854855 | 1585.34 | 3336 | True |
| Binance_A | C | new | 3 | encode | 68763 | 24.947555 | 24.928708 | 54.313 | 5292 | True |
| Binance_A | C | new | 3 | decode | 68763 | 0.838504 | 0.838584 | 1615.948 | 3384 | True |
| Binance_A | C | new | 7 | encode | 68729 | 27.795259 | 27.795898 | 48.749 | 7752 | True |
| Binance_A | C | new | 7 | decode | 68729 | 0.834171 | 0.834282 | 1624.342 | 3400 | True |
| Binance_A | C | new | 19 | encode | 64193 | 94.395236 | 94.396243 | 14.354 | 9696 | True |
| Binance_A | C | new | 19 | decode | 64193 | 0.846074 | 0.846147 | 1601.49 | 3364 | True |
| Binance_A | C | json-zstd | 3 | encode | 190151 | 2.880712 | 2.881502 | 470.363 | 4776 | True |
| Binance_A | C | json-zstd | 3 | decode | 190151 | 0.864529 | 0.864542 | 1567.303 | 5144 | True |
| Binance_A | C | json-zstd | 7 | encode | 174559 | 12.330843 | 12.331373 | 109.885 | 9236 | True |
| Binance_A | C | json-zstd | 7 | decode | 174559 | 0.811166 | 0.81127 | 1670.409 | 5196 | True |
| Binance_A | C | json-zstd | 19 | encode | 114844 | 291.987272 | 291.982996 | 4.641 | 37196 | True |
| Binance_A | C | json-zstd | 19 | decode | 114844 | 0.830697 | 0.830963 | 1631.135 | 5084 | True |
| Binance_A | C | json-gzip | 9 | encode | 170315 | 89.552246 | 89.552419 | 15.131 | 3892 | True |
| Binance_A | C | json-gzip | 9 | decode | 170315 | 2.083886 | 2.084263 | 650.217 | 4896 | True |
| Binance_A | Node | old | 3 | encode | 68763 | 134.483228 | 176.997 | 10.07544970589195 | 131368 | True |
| Binance_A | Node | old | 3 | decode | 68763 | 58.966267999999985 | 93.021 | 22.97888345248508 | 110352 | True |
| Binance_A | Node | old | 7 | encode | 68729 | 139.741184 | 181.752 | 9.696346926615421 | 137856 | True |
| Binance_A | Node | old | 7 | decode | 68729 | 59.33644500000001 | 93.715 | 22.83552713682122 | 112632 | True |
| Binance_A | Node | old | 19 | encode | 64193 | 213.606829 | 262.13 | 6.343331841698751 | 140400 | True |
| Binance_A | Node | old | 19 | decode | 64193 | 58.018434 | 93.632 | 23.354284260757538 | 110636 | True |
| Binance_A | Node | new | 3 | encode | 68763 | 180.17354200000005 | 192.679 | 7.520410516212195 | 181536 | True |
| Binance_A | Node | new | 3 | decode | 68763 | 58.767928999999995 | 93.958 | 23.056436104801314 | 110724 | True |
| Binance_A | Node | new | 7 | encode | 68729 | 182.55361899999997 | 196.502 | 7.422361755534412 | 186148 | True |
| Binance_A | Node | new | 7 | decode | 68729 | 56.629874999999984 | 91.393 | 23.92692902818522 | 111156 | True |
| Binance_A | Node | new | 19 | encode | 64193 | 253.62575600000002 | 269.926 | 5.3424345435958 | 187132 | True |
| Binance_A | Node | new | 19 | decode | 64193 | 59.574895 | 93.753 | 22.744127371101534 | 109588 | True |
| Binance_Book | C | old | 3 | encode | 102200 | 13.428609 | 13.426026 | 80.425 | 5140 | True |
| Binance_Book | C | old | 3 | decode | 102200 | 0.768416 | 0.768577 | 1405.489 | 3140 | True |
| Binance_Book | C | old | 7 | encode | 102208 | 16.326472 | 16.327943 | 66.15 | 9972 | True |
| Binance_Book | C | old | 7 | decode | 102208 | 0.863971 | 0.864495 | 1250.042 | 3140 | True |
| Binance_Book | C | old | 19 | encode | 98309 | 65.815265 | 65.816369 | 16.41 | 13552 | True |
| Binance_Book | C | old | 19 | decode | 98309 | 0.817723 | 0.817854 | 1320.741 | 3276 | True |
| Binance_Book | C | new | 3 | encode | 102200 | 27.076267 | 27.076724 | 39.887 | 5892 | True |
| Binance_Book | C | new | 3 | decode | 102200 | 0.843792 | 0.844366 | 1279.936 | 3124 | True |
| Binance_Book | C | new | 7 | encode | 102208 | 30.423926 | 30.424361 | 35.498 | 10188 | True |
| Binance_Book | C | new | 7 | decode | 102208 | 0.804246 | 0.804302 | 1342.873 | 3216 | True |
| Binance_Book | C | new | 19 | encode | 98309 | 82.166048 | 82.160844 | 13.144 | 13552 | True |
| Binance_Book | C | new | 19 | decode | 98309 | 0.859513 | 0.850562 | 1256.525 | 3212 | True |
| Binance_Book | C | json-zstd | 3 | encode | 216389 | 3.264013 | 3.265221 | 330.881 | 4572 | True |
| Binance_Book | C | json-zstd | 3 | decode | 216389 | 0.923957 | 0.924374 | 1168.886 | 4628 | True |
| Binance_Book | C | json-zstd | 7 | encode | 200658 | 11.68683 | 11.687417 | 92.412 | 9092 | True |
| Binance_Book | C | json-zstd | 7 | decode | 200658 | 0.820124 | 0.820262 | 1316.874 | 4624 | True |
| Binance_Book | C | json-zstd | 19 | encode | 145434 | 280.741895 | 280.736714 | 3.847 | 36936 | True |
| Binance_Book | C | json-zstd | 19 | decode | 145434 | 0.861915 | 0.862065 | 1253.024 | 4576 | True |
| Binance_Book | C | json-gzip | 9 | encode | 205241 | 143.122261 | 143.122739 | 7.546 | 3688 | True |
| Binance_Book | C | json-gzip | 9 | decode | 205241 | 2.331275 | 2.331657 | 463.266 | 4448 | True |
| Binance_Book | Node | old | 3 | encode | 102200 | 134.12736700000002 | 189.519 | 8.052048020893453 | 137384 | True |
| Binance_Book | Node | old | 3 | decode | 102200 | 57.939981999999986 | 95.093 | 18.63997817603741 | 109352 | True |
| Binance_Book | Node | old | 7 | encode | 102208 | 138.70653 | 184.384 | 7.786223186464257 | 141680 | True |
| Binance_Book | Node | old | 7 | decode | 102208 | 58.993937 | 95.763 | 18.306966019236857 | 108464 | True |
| Binance_Book | Node | old | 19 | encode | 98318 | 199.366066 | 246.029 | 5.417170643272863 | 153496 | True |
| Binance_Book | Node | old | 19 | decode | 98309 | 58.11613199999999 | 95.56 | 18.583480400932395 | 110004 | True |
| Binance_Book | Node | new | 3 | encode | 102200 | 179.429687 | 206.133 | 6.019070857544326 | 186908 | True |
| Binance_Book | Node | new | 3 | decode | 102200 | 57.539972000000006 | 94.313 | 18.769560749873147 | 110044 | True |
| Binance_Book | Node | new | 7 | encode | 102208 | 183.127179 | 207.406 | 5.897540746805256 | 185760 | True |
| Binance_Book | Node | new | 7 | decode | 102208 | 56.55086900000002 | 93.103 | 19.0978497607172 | 109424 | True |
| Binance_Book | Node | new | 19 | encode | 98318 | 245.20489999999995 | 270.881 | 4.404479682094445 | 188256 | True |
| Binance_Book | Node | new | 19 | decode | 98309 | 57.35870899999999 | 94.017 | 18.828875663850805 | 109128 | True |
| Binance_Depth | C | old | 3 | encode | 241427 | 32.280266 | 32.28119 | 79.501 | 8460 | True |
| Binance_Depth | C | old | 3 | decode | 241427 | 2.746006 | 2.746279 | 934.559 | 5028 | True |
| Binance_Depth | C | old | 7 | encode | 239690 | 43.34283 | 43.343398 | 59.209 | 13984 | True |
| Binance_Depth | C | old | 7 | decode | 239690 | 2.65933 | 2.659531 | 965.019 | 5112 | True |
| Binance_Depth | C | old | 19 | encode | 231843 | 203.578687 | 203.572729 | 12.606 | 25912 | True |
| Binance_Depth | C | old | 19 | decode | 231843 | 2.690784 | 2.691198 | 953.738 | 5064 | True |
| Binance_Depth | C | new | 3 | encode | 241427 | 67.092653 | 67.093216 | 38.25 | 11148 | True |
| Binance_Depth | C | new | 3 | decode | 241427 | 2.644983 | 2.645245 | 970.253 | 4892 | True |
| Binance_Depth | C | new | 7 | encode | 239690 | 77.420093 | 77.420904 | 33.148 | 14780 | True |
| Binance_Depth | C | new | 7 | decode | 239690 | 2.63031 | 2.630629 | 975.666 | 5132 | True |
| Binance_Depth | C | new | 19 | encode | 231843 | 241.095996 | 241.097698 | 10.644 | 26784 | True |
| Binance_Depth | C | new | 19 | decode | 231843 | 2.678574 | 2.678863 | 958.086 | 5000 | True |
| Binance_Depth | C | json-zstd | 3 | encode | 516883 | 8.664033 | 8.663666 | 296.202 | 6276 | True |
| Binance_Depth | C | json-zstd | 3 | decode | 516883 | 2.270866 | 2.270701 | 1130.099 | 7988 | True |
| Binance_Depth | C | json-zstd | 7 | encode | 480395 | 27.515675 | 27.516231 | 93.267 | 10696 | True |
| Binance_Depth | C | json-zstd | 7 | decode | 480395 | 2.269524 | 2.269554 | 1130.768 | 7756 | True |
| Binance_Depth | C | json-zstd | 19 | encode | 350937 | 723.942749 | 723.929827 | 3.545 | 54932 | True |
| Binance_Depth | C | json-zstd | 19 | decode | 350937 | 2.148771 | 2.148923 | 1194.312 | 7692 | True |
| Binance_Depth | C | json-gzip | 9 | encode | 474138 | 395.425282 | 395.401747 | 6.49 | 5392 | True |
| Binance_Depth | C | json-gzip | 9 | decode | 474138 | 5.71799 | 5.718399 | 448.812 | 7680 | True |
| Binance_Depth | Node | old | 3 | encode | 241984 | 294.746411 | 347.013 | 8.706820182451688 | 191672 | True |
| Binance_Depth | Node | old | 3 | decode | 241427 | 129.212878 | 168.47 | 19.861054406666803 | 166020 | True |
| Binance_Depth | Node | old | 7 | encode | 240431 | 302.789645 | 353.886 | 8.475534227730938 | 195416 | True |
| Binance_Depth | Node | old | 7 | decode | 239690 | 131.49754399999995 | 171.478 | 19.515984268116835 | 163940 | True |
| Binance_Depth | Node | old | 19 | encode | 231904 | 494.09227799999996 | 546.609 | 5.193977146107109 | 228628 | True |
| Binance_Depth | Node | old | 19 | decode | 231843 | 130.39441 | 170.868 | 19.681089089631985 | 163920 | True |
| Binance_Depth | Node | new | 3 | encode | 241984 | 426.595921 | 478.722 | 6.01577247617424 | 265864 | True |
| Binance_Depth | Node | new | 3 | decode | 241427 | 132.414919 | 173.327 | 19.380776874545383 | 167508 | True |
| Binance_Depth | Node | new | 7 | encode | 240431 | 431.41078100000004 | 483.444 | 5.948632053309766 | 268356 | True |
| Binance_Depth | Node | new | 7 | decode | 239690 | 133.905283 | 173.894 | 19.165069088424243 | 165588 | True |
| Binance_Depth | Node | new | 19 | encode | 231904 | 621.4657390000001 | 672.227 | 4.129437616511953 | 291760 | True |
| Binance_Depth | Node | new | 19 | decode | 231843 | 132.623042 | 174.739 | 19.35036296332277 | 163904 | True |
| Bybit_Trade | C | old | 3 | encode | 296116 | 15.161087 | 15.162088 | 192.86 | 6504 | True |
| Bybit_Trade | C | old | 3 | decode | 296116 | 1.494406 | 1.494371 | 1956.603 | 5288 | True |
| Bybit_Trade | C | old | 7 | encode | 295315 | 20.803606 | 20.804546 | 140.551 | 12432 | True |
| Bybit_Trade | C | old | 7 | decode | 295315 | 1.517303 | 1.517499 | 1927.077 | 5240 | True |
| Bybit_Trade | C | old | 19 | encode | 293633 | 124.189692 | 124.183022 | 23.544 | 24068 | True |
| Bybit_Trade | C | old | 19 | decode | 293633 | 1.620998 | 1.621053 | 1803.802 | 5260 | True |
| Bybit_Trade | C | new | 3 | encode | 296116 | 31.538573 | 31.53895 | 92.711 | 8096 | True |
| Bybit_Trade | C | new | 3 | decode | 296116 | 1.648342 | 1.649272 | 1773.879 | 5084 | True |
| Bybit_Trade | C | new | 7 | encode | 295315 | 35.854343 | 35.855299 | 81.551 | 12932 | True |
| Bybit_Trade | C | new | 7 | decode | 295315 | 1.509781 | 1.509937 | 1936.678 | 5188 | True |
| Bybit_Trade | C | new | 19 | encode | 293633 | 135.451742 | 135.446032 | 21.587 | 24592 | True |
| Bybit_Trade | C | new | 19 | decode | 293633 | 1.526105 | 1.526347 | 1915.963 | 5288 | True |
| Bybit_Trade | C | json-zstd | 3 | encode | 561122 | 8.143289 | 8.143738 | 359.064 | 6740 | True |
| Bybit_Trade | C | json-zstd | 3 | decode | 561122 | 2.292185 | 2.292741 | 1275.621 | 8728 | True |
| Bybit_Trade | C | json-zstd | 7 | encode | 533905 | 25.465494 | 25.466004 | 114.82 | 11200 | True |
| Bybit_Trade | C | json-zstd | 7 | decode | 533905 | 2.105015 | 2.105164 | 1389.045 | 8632 | True |
| Bybit_Trade | C | json-zstd | 19 | encode | 460366 | 764.693918 | 764.689603 | 3.824 | 55548 | True |
| Bybit_Trade | C | json-zstd | 19 | decode | 460366 | 1.949336 | 1.949495 | 1499.977 | 8444 | True |
| Bybit_Trade | C | json-gzip | 9 | encode | 553207 | 170.308103 | 170.303553 | 17.169 | 5760 | True |
| Bybit_Trade | C | json-gzip | 9 | decode | 553207 | 6.078012 | 6.078112 | 481.072 | 8424 | True |
| Bybit_Trade | Node | old | 3 | encode | 299429 | 236.11459200000007 | 282.716 | 12.383648021211663 | 142136 | True |
| Bybit_Trade | Node | old | 3 | decode | 296116 | 126.64003500000001 | 159.359 | 23.088749146350125 | 166920 | True |
| Bybit_Trade | Node | old | 7 | encode | 298763 | 244.25703399999998 | 300.072 | 11.970832332304502 | 148560 | True |
| Bybit_Trade | Node | old | 7 | decode | 295315 | 126.54740900000002 | 159.208 | 23.105648887682875 | 167148 | True |
| Bybit_Trade | Node | old | 19 | encode | 294048 | 354.34684000000004 | 402.622 | 8.25168922065172 | 169368 | True |
| Bybit_Trade | Node | old | 19 | decode | 293633 | 127.93212199999999 | 160.727 | 22.85555773084105 | 168984 | True |
| Bybit_Trade | Node | new | 3 | encode | 299429 | 276.71197699999993 | 320.178 | 10.566799571527042 | 188680 | True |
| Bybit_Trade | Node | new | 3 | decode | 296116 | 129.17682399999995 | 161.561 | 22.63532969350602 | 167352 | True |
| Bybit_Trade | Node | new | 7 | encode | 298763 | 281.72933 | 324.746 | 10.378614111636868 | 192100 | True |
| Bybit_Trade | Node | new | 7 | decode | 295315 | 125.76185299999997 | 158.078 | 23.249975491375757 | 167472 | True |
| Bybit_Trade | Node | new | 19 | encode | 294048 | 393.8779279999999 | 437.084 | 7.4235182835632285 | 210172 | True |
| Bybit_Trade | Node | new | 19 | decode | 293633 | 129.31216 | 162.416 | 22.611639926206472 | 169960 | True |
| Coinbase_B | C | old | 3 | encode | 419943 | 14.199512 | 14.200716 | 201.763 | 6272 | True |
| Coinbase_B | C | old | 3 | decode | 419943 | 0.952448 | 0.952586 | 3007.969 | 5260 | True |
| Coinbase_B | C | old | 7 | encode | 419383 | 18.729027 | 18.730186 | 152.968 | 11696 | True |
| Coinbase_B | C | old | 7 | decode | 419383 | 0.927659 | 0.927882 | 3088.348 | 5176 | True |
| Coinbase_B | C | old | 19 | encode | 413813 | 94.269955 | 94.256373 | 30.391 | 23416 | True |
| Coinbase_B | C | old | 19 | decode | 413813 | 0.97481 | 0.975307 | 2938.967 | 5176 | True |
| Coinbase_B | C | new | 3 | encode | 419943 | 29.394962 | 29.395444 | 97.463 | 8008 | True |
| Coinbase_B | C | new | 3 | decode | 419943 | 0.956014 | 0.956345 | 2996.749 | 5256 | True |
| Coinbase_B | C | new | 7 | encode | 419383 | 32.866458 | 32.861424 | 87.169 | 12284 | True |
| Coinbase_B | C | new | 7 | decode | 419383 | 0.934904 | 0.935604 | 3064.415 | 5288 | True |
| Coinbase_B | C | new | 19 | encode | 413813 | 107.946596 | 107.947767 | 26.54 | 23952 | True |
| Coinbase_B | C | new | 19 | decode | 413813 | 1.015528 | 1.015802 | 2821.128 | 5144 | True |
| Coinbase_B | C | json-zstd | 3 | encode | 694987 | 9.183732 | 9.184219 | 311.957 | 6896 | True |
| Coinbase_B | C | json-zstd | 3 | decode | 694987 | 2.039984 | 2.040081 | 1404.39 | 8568 | True |
| Coinbase_B | C | json-zstd | 7 | encode | 679736 | 29.504327 | 29.505128 | 97.102 | 11244 | True |
| Coinbase_B | C | json-zstd | 7 | decode | 679736 | 2.415668 | 2.41589 | 1185.98 | 8640 | True |
| Coinbase_B | C | json-zstd | 19 | encode | 566568 | 761.182756 | 761.139573 | 3.764 | 55596 | True |
| Coinbase_B | C | json-zstd | 19 | decode | 566568 | 2.085861 | 2.085903 | 1373.502 | 8524 | True |
| Coinbase_B | C | json-gzip | 9 | encode | 692896 | 158.424948 | 158.409438 | 18.084 | 5828 | True |
| Coinbase_B | C | json-gzip | 9 | decode | 692896 | 7.598214 | 7.598653 | 377.054 | 8388 | True |
| Coinbase_B | Node | old | 3 | encode | 419193 | 229.11249499999997 | 284.548 | 12.504486060439438 | 147456 | True |
| Coinbase_B | Node | old | 3 | decode | 419943 | 107.38488899999999 | 136.173 | 26.679116835516776 | 168844 | True |
| Coinbase_B | Node | old | 7 | encode | 418782 | 245.45742099999995 | 301.175 | 11.671816595840468 | 154424 | True |
| Coinbase_B | Node | old | 7 | decode | 419383 | 107.80173500000001 | 133.965 | 26.575954459360045 | 165700 | True |
| Coinbase_B | Node | old | 19 | encode | 413694 | 326.02614 | 373.112 | 8.787436492055514 | 175928 | True |
| Coinbase_B | Node | old | 19 | decode | 413813 | 107.46146999999996 | 134.348 | 26.660104314597604 | 166408 | True |
| Coinbase_B | Node | new | 3 | encode | 419193 | 285.96431599999994 | 332.398 | 10.018501749008434 | 188308 | True |
| Coinbase_B | Node | new | 3 | decode | 419943 | 108.92462899999998 | 134.238 | 26.301985384774646 | 167088 | True |
| Coinbase_B | Node | new | 7 | encode | 418782 | 282.38460499999997 | 329.069 | 10.145503505759459 | 191312 | True |
| Coinbase_B | Node | new | 7 | decode | 419383 | 107.875362 | 139.92 | 26.557815861605174 | 165152 | True |
| Coinbase_B | Node | new | 19 | encode | 413694 | 373.45896100000004 | 420.225 | 7.671348927680436 | 215404 | True |
| Coinbase_B | Node | new | 19 | decode | 413813 | 107.82432400000005 | 136.195 | 26.570386845179748 | 166680 | True |
| Coinbase_Ticker | C | old | 3 | encode | 174539 | 27.032998 | 27.033677 | 151.109 | 8936 | True |
| Coinbase_Ticker | C | old | 3 | decode | 174539 | 1.692993 | 1.693104 | 2412.85 | 6328 | True |
| Coinbase_Ticker | C | old | 7 | encode | 174174 | 31.541063 | 31.542338 | 129.512 | 10176 | True |
| Coinbase_Ticker | C | old | 7 | decode | 174174 | 1.706131 | 1.706385 | 2394.27 | 6412 | True |
| Coinbase_Ticker | C | old | 19 | encode | 170521 | 132.778656 | 132.771808 | 30.765 | 17888 | True |
| Coinbase_Ticker | C | old | 19 | decode | 170521 | 1.79394 | 1.794314 | 2277.076 | 6344 | True |
| Coinbase_Ticker | C | new | 3 | encode | 174539 | 60.792692 | 60.793124 | 67.195 | 11384 | True |
| Coinbase_Ticker | C | new | 3 | decode | 174539 | 1.900733 | 1.900979 | 2149.138 | 6368 | True |
| Coinbase_Ticker | C | new | 7 | encode | 174174 | 64.966711 | 64.966903 | 62.877 | 11320 | True |
| Coinbase_Ticker | C | new | 7 | decode | 174174 | 1.728878 | 1.729075 | 2362.768 | 6388 | True |
| Coinbase_Ticker | C | new | 19 | encode | 170521 | 163.078131 | 163.072263 | 25.049 | 19160 | True |
| Coinbase_Ticker | C | new | 19 | decode | 170521 | 1.798631 | 1.79882 | 2271.137 | 6244 | True |
| Coinbase_Ticker | C | json-zstd | 3 | encode | 484884 | 8.476151 | 8.476762 | 481.933 | 7824 | True |
| Coinbase_Ticker | C | json-zstd | 3 | decode | 484884 | 2.68348 | 2.683511 | 1522.254 | 10788 | True |
| Coinbase_Ticker | C | json-zstd | 7 | encode | 433869 | 29.542066 | 29.542553 | 138.275 | 12188 | True |
| Coinbase_Ticker | C | json-zstd | 7 | decode | 433869 | 2.358211 | 2.357998 | 1732.219 | 10768 | True |
| Coinbase_Ticker | C | json-zstd | 19 | encode | 303984 | 1375.402861 | 1375.384432 | 2.97 | 56456 | True |
| Coinbase_Ticker | C | json-zstd | 19 | decode | 303984 | 2.175931 | 2.176032 | 1877.329 | 10744 | True |
| Coinbase_Ticker | C | json-gzip | 9 | encode | 436233 | 222.976832 | 222.976763 | 18.32 | 6852 | True |
| Coinbase_Ticker | C | json-gzip | 9 | decode | 436233 | 5.870553 | 5.870985 | 695.835 | 10520 | True |
| Coinbase_Ticker | Node | old | 3 | encode | 175424 | 296.22091200000006 | 352.356 | 13.790174273719066 | 208076 | True |
| Coinbase_Ticker | Node | old | 3 | decode | 174539 | 116.13136500000002 | 143.192 | 35.175148419206124 | 168676 | True |
| Coinbase_Ticker | Node | old | 7 | encode | 174323 | 305.080196 | 367.914 | 13.389718682362457 | 209888 | True |
| Coinbase_Ticker | Node | old | 7 | decode | 174174 | 116.089222 | 144.453 | 35.187917789646306 | 169916 | True |
| Coinbase_Ticker | Node | old | 19 | encode | 170415 | 416.4004819999999 | 467.202 | 9.810118327384647 | 211748 | True |
| Coinbase_Ticker | Node | old | 19 | decode | 170521 | 127.21128099999999 | 158.852 | 32.111444581711275 | 171232 | True |
| Coinbase_Ticker | Node | new | 3 | encode | 175424 | 416.336235 | 476.693 | 9.811632177535545 | 265408 | True |
| Coinbase_Ticker | Node | new | 3 | decode | 174539 | 116.73762499999998 | 141.522 | 34.99247136473781 | 172956 | True |
| Coinbase_Ticker | Node | new | 7 | encode | 174323 | 406.7306980000001 | 460.062 | 10.043348141870519 | 269636 | True |
| Coinbase_Ticker | Node | new | 7 | decode | 174174 | 118.26441599999998 | 147.108 | 34.54071933184028 | 170060 | True |
| Coinbase_Ticker | Node | new | 19 | encode | 170415 | 515.6926100000001 | 571.61 | 7.921265344484963 | 278748 | True |
| Coinbase_Ticker | Node | new | 19 | decode | 170521 | 118.30478700000003 | 144.02 | 34.528932459850495 | 169632 | True |
| LINKUSDT | C | old | 3 | encode | 135214 | 11.359182 | 11.359277 | 100.072 | 4852 | True |
| LINKUSDT | C | old | 3 | decode | 135214 | 0.997191 | 0.997275 | 1139.933 | 3260 | True |
| LINKUSDT | C | old | 7 | encode | 134104 | 14.463674 | 14.464289 | 78.592 | 10604 | True |
| LINKUSDT | C | old | 7 | decode | 134104 | 0.986343 | 0.986477 | 1152.47 | 3236 | True |
| LINKUSDT | C | old | 19 | encode | 107179 | 83.280197 | 83.28094 | 13.649 | 14040 | True |
| LINKUSDT | C | old | 19 | decode | 107179 | 1.105189 | 1.105327 | 1028.54 | 3296 | True |
| LINKUSDT | C | new | 3 | encode | 101752 | 23.572856 | 23.56738 | 48.222 | 5792 | True |
| LINKUSDT | C | new | 3 | decode | 101752 | 0.975589 | 0.975755 | 1165.174 | 3128 | True |
| LINKUSDT | C | new | 7 | encode | 100494 | 27.77435 | 27.770259 | 40.927 | 10880 | True |
| LINKUSDT | C | new | 7 | decode | 100494 | 0.942888 | 0.943024 | 1205.584 | 3172 | True |
| LINKUSDT | C | new | 19 | encode | 97949 | 112.683799 | 112.684507 | 10.088 | 14576 | True |
| LINKUSDT | C | new | 19 | decode | 97949 | 1.087863 | 1.088072 | 1044.921 | 3128 | True |
| LINKUSDT | C | json-zstd | 3 | encode | 153321 | 2.36434 | 2.364123 | 480.782 | 4504 | True |
| LINKUSDT | C | json-zstd | 3 | decode | 153321 | 0.799753 | 0.800002 | 1421.353 | 4708 | True |
| LINKUSDT | C | json-zstd | 7 | encode | 136374 | 10.667262 | 10.66772 | 106.563 | 8900 | True |
| LINKUSDT | C | json-zstd | 7 | decode | 136374 | 0.793554 | 0.793748 | 1432.456 | 4636 | True |
| LINKUSDT | C | json-zstd | 19 | encode | 104032 | 305.881073 | 305.873896 | 3.716 | 37012 | True |
| LINKUSDT | C | json-zstd | 19 | decode | 104032 | 0.732962 | 0.733176 | 1550.873 | 4732 | True |
| LINKUSDT | C | json-gzip | 9 | encode | 139475 | 114.14936 | 114.150166 | 9.958 | 3668 | True |
| LINKUSDT | C | json-gzip | 9 | decode | 139475 | 1.921029 | 1.921229 | 591.73 | 4440 | True |
| LINKUSDT | Node | old | 3 | encode | 135219 | 134.55436899999998 | 180.753 | 8.448116612252107 | 155748 | True |
| LINKUSDT | Node | old | 3 | decode | 135214 | 60.231414000000015 | 96.002 | 18.87272644802926 | 110264 | True |
| LINKUSDT | Node | old | 7 | encode | 134109 | 139.974465 | 185.499 | 8.120988353125693 | 149988 | True |
| LINKUSDT | Node | old | 7 | decode | 134104 | 58.51409300000002 | 93.413 | 19.4266191565167 | 110736 | True |
| LINKUSDT | Node | old | 19 | encode | 107181 | 238.67594799999995 | 283.959 | 4.762654174102203 | 160604 | True |
| LINKUSDT | Node | old | 19 | decode | 107179 | 57.594887 | 94.19 | 19.736665166128375 | 108884 | True |
| LINKUSDT | Node | new | 3 | encode | 101752 | 191.892043 | 220.333 | 5.923804771832045 | 184840 | True |
| LINKUSDT | Node | new | 3 | decode | 101752 | 59.33503200000001 | 97.041 | 19.15783916658206 | 109400 | True |
| LINKUSDT | Node | new | 7 | encode | 100494 | 201.82736 | 231.408 | 5.632194762890423 | 188820 | True |
| LINKUSDT | Node | new | 7 | decode | 100494 | 57.671419 | 94.666 | 19.710473917765054 | 109264 | True |
| LINKUSDT | Node | new | 19 | encode | 97949 | 288.836909 | 315.568 | 3.935546201264742 | 196140 | True |
| LINKUSDT | Node | new | 19 | decode | 97949 | 58.36145599999999 | 95.925 | 19.477427019641187 | 109184 | True |
| LTCUSDT | C | old | 3 | encode | 138839 | 15.144041 | 15.138308 | 74.677 | 4984 | True |
| LTCUSDT | C | old | 3 | decode | 138839 | 0.969306 | 0.969383 | 1166.72 | 3200 | True |
| LTCUSDT | C | old | 7 | encode | 137835 | 14.401386 | 14.401291 | 78.528 | 10476 | True |
| LTCUSDT | C | old | 7 | decode | 137835 | 0.979866 | 0.980093 | 1154.147 | 3236 | True |
| LTCUSDT | C | old | 19 | encode | 109818 | 82.134508 | 82.135627 | 13.769 | 14140 | True |
| LTCUSDT | C | old | 19 | decode | 109818 | 1.695685 | 1.696662 | 666.933 | 3232 | True |
| LTCUSDT | C | new | 3 | encode | 105180 | 24.133178 | 24.12666 | 46.861 | 5720 | True |
| LTCUSDT | C | new | 3 | decode | 105180 | 0.941699 | 0.941824 | 1200.924 | 3252 | True |
| LTCUSDT | C | new | 7 | encode | 103870 | 27.741402 | 27.74236 | 40.766 | 10956 | True |
| LTCUSDT | C | new | 7 | decode | 103870 | 1.494168 | 1.495163 | 756.882 | 3160 | True |
| LTCUSDT | C | new | 19 | encode | 101402 | 111.178664 | 111.17953 | 10.172 | 14468 | True |
| LTCUSDT | C | new | 19 | decode | 101402 | 0.969645 | 0.969702 | 1166.312 | 3180 | True |
| LTCUSDT | C | json-zstd | 3 | encode | 166554 | 3.526489 | 3.527338 | 320.69 | 4588 | True |
| LTCUSDT | C | json-zstd | 3 | decode | 166554 | 0.857674 | 0.857671 | 1318.577 | 4704 | True |
| LTCUSDT | C | json-zstd | 7 | encode | 147829 | 11.111742 | 11.112497 | 101.776 | 8892 | True |
| LTCUSDT | C | json-zstd | 7 | decode | 147829 | 1.136651 | 1.137206 | 994.948 | 4636 | True |
| LTCUSDT | C | json-zstd | 19 | encode | 111093 | 303.882132 | 303.883236 | 3.722 | 36980 | True |
| LTCUSDT | C | json-zstd | 19 | decode | 111093 | 0.739613 | 0.739675 | 1529.055 | 4704 | True |
| LTCUSDT | C | json-gzip | 9 | encode | 150578 | 119.170465 | 119.16418 | 9.49 | 3648 | True |
| LTCUSDT | C | json-gzip | 9 | decode | 150578 | 2.022884 | 2.023316 | 559.058 | 4444 | True |
| LTCUSDT | Node | old | 3 | encode | 138844 | 137.298728 | 183.256 | 8.236849798054939 | 154348 | True |
| LTCUSDT | Node | old | 3 | decode | 138839 | 58.673519999999996 | 94.582 | 19.274606330078715 | 111240 | True |
| LTCUSDT | Node | old | 7 | encode | 137840 | 141.26874500000002 | 188.645 | 8.00537302147053 | 177508 | True |
| LTCUSDT | Node | old | 7 | decode | 137835 | 59.621803000000014 | 97.452 | 18.968044290777314 | 108148 | True |
| LTCUSDT | Node | old | 19 | encode | 109820 | 220.83722899999998 | 269.546 | 5.121007020061822 | 181636 | True |
| LTCUSDT | Node | old | 19 | decode | 109818 | 60.83144499999999 | 98.024 | 18.59086201223726 | 108972 | True |
| LTCUSDT | Node | new | 3 | encode | 105180 | 187.922353 | 216.562 | 6.017958917319432 | 184516 | True |
| LTCUSDT | Node | new | 3 | decode | 105180 | 58.58567099999999 | 94.675 | 19.30350853197534 | 108924 | True |
| LTCUSDT | Node | new | 7 | encode | 103870 | 210.12929100000002 | 237.843 | 5.381967428805534 | 190128 | True |
| LTCUSDT | Node | new | 7 | decode | 103870 | 63.770752000000016 | 105.907 | 17.733976227848146 | 107656 | True |
| LTCUSDT | Node | new | 19 | encode | 101402 | 293.90228400000007 | 318.767 | 3.847908170730649 | 196572 | True |
| LTCUSDT | Node | new | 19 | decode | 101402 | 59.10574100000001 | 96.683 | 19.133657422550538 | 107940 | True |
| OANDA_C | C | old | 3 | encode | 43138 | 17.411643 | 17.412619 | 197.569 | 7752 | True |
| OANDA_C | C | old | 3 | decode | 43138 | 1.862287 | 1.862848 | 1847.191 | 5676 | True |
| OANDA_C | C | old | 7 | encode | 43060 | 23.47589 | 23.476273 | 146.533 | 13168 | True |
| OANDA_C | C | old | 7 | decode | 43060 | 1.869015 | 1.869314 | 1840.542 | 5580 | True |
| OANDA_C | C | old | 19 | encode | 43213 | 181.116778 | 181.114156 | 18.993 | 24792 | True |
| OANDA_C | C | old | 19 | decode | 43213 | 1.877362 | 1.877945 | 1832.358 | 5676 | True |
| OANDA_C | C | new | 3 | encode | 43138 | 38.442616 | 38.443267 | 89.484 | 9876 | True |
| OANDA_C | C | new | 3 | decode | 43138 | 1.840864 | 1.841303 | 1868.688 | 5772 | True |
| OANDA_C | C | new | 7 | encode | 43060 | 42.741362 | 42.742004 | 80.484 | 13816 | True |
| OANDA_C | C | new | 7 | decode | 43060 | 1.973518 | 1.973696 | 1743.08 | 5800 | True |
| OANDA_C | C | new | 19 | encode | 43213 | 218.11268 | 218.095226 | 15.772 | 25596 | True |
| OANDA_C | C | new | 19 | decode | 43213 | 1.945645 | 1.946228 | 1768.051 | 5580 | True |
| OANDA_C | C | json-zstd | 3 | encode | 201622 | 4.547425 | 4.547936 | 756.472 | 6756 | True |
| OANDA_C | C | json-zstd | 3 | decode | 201622 | 1.950287 | 1.950423 | 1763.843 | 9244 | True |
| OANDA_C | C | json-zstd | 7 | encode | 127614 | 14.148098 | 14.147914 | 243.142 | 11148 | True |
| OANDA_C | C | json-zstd | 7 | decode | 127614 | 1.557006 | 1.556777 | 2209.368 | 9184 | True |
| OANDA_C | C | json-zstd | 19 | encode | 86994 | 696.719027 | 696.682392 | 4.937 | 55520 | True |
| OANDA_C | C | json-zstd | 19 | decode | 86994 | 1.207841 | 1.208062 | 2848.057 | 9076 | True |
| OANDA_C | C | json-gzip | 9 | encode | 157587 | 105.532207 | 105.525694 | 32.597 | 6012 | True |
| OANDA_C | C | json-gzip | 9 | decode | 157587 | 2.855898 | 2.857085 | 1204.525 | 8984 | True |
| OANDA_C | Node | old | 3 | encode | 42970 | 258.848565 | 311.605 | 13.289623606760191 | 189436 | True |
| OANDA_C | Node | old | 3 | decode | 43138 | 123.75888900000001 | 157.56 | 27.79598320408322 | 167860 | True |
| OANDA_C | Node | old | 7 | encode | 42908 | 272.473683 | 333.546 | 12.625072491863369 | 194896 | True |
| OANDA_C | Node | old | 7 | decode | 43060 | 123.04393900000002 | 157.38 | 27.957492485672127 | 164984 | True |
| OANDA_C | Node | old | 19 | encode | 43053 | 430.64681399999995 | 483.464 | 7.987984325364127 | 237732 | True |
| OANDA_C | Node | old | 19 | decode | 43213 | 121.27690499999997 | 154.685 | 28.364839950359887 | 166724 | True |
| OANDA_C | Node | new | 3 | encode | 42970 | 345.2858490000001 | 405.925 | 9.962759869721737 | 239460 | True |
| OANDA_C | Node | new | 3 | decode | 43138 | 122.87238200000002 | 153.778 | 27.996527323772394 | 164992 | True |
| OANDA_C | Node | new | 7 | encode | 42908 | 347.23124000000007 | 382.403 | 9.906942704809623 | 253980 | True |
| OANDA_C | Node | new | 7 | decode | 43060 | 125.185138 | 157.255 | 27.479300298410823 | 165516 | True |
| OANDA_C | Node | new | 19 | encode | 43053 | 527.7592140000002 | 566.994 | 6.5181240019051545 | 302796 | True |
| OANDA_C | Node | new | 19 | decode | 43213 | 125.799374 | 156.581 | 27.345128124405452 | 165836 | True |
| OKX_Trade | C | old | 3 | encode | 63418 | 10.588768 | 10.58948 | 171.411 | 5176 | True |
| OKX_Trade | C | old | 3 | decode | 63418 | 1.09782 | 1.097838 | 1653.303 | 3736 | True |
| OKX_Trade | C | old | 7 | encode | 62792 | 13.237397 | 13.238052 | 137.114 | 7820 | True |
| OKX_Trade | C | old | 7 | decode | 62792 | 1.228104 | 1.22853 | 1477.911 | 3720 | True |
| OKX_Trade | C | old | 19 | encode | 59201 | 86.613913 | 86.614548 | 20.955 | 9712 | True |
| OKX_Trade | C | old | 19 | decode | 59201 | 1.119736 | 1.119837 | 1620.944 | 3748 | True |
| OKX_Trade | C | new | 3 | encode | 63418 | 23.835873 | 23.836315 | 76.147 | 5928 | True |
| OKX_Trade | C | new | 3 | decode | 63418 | 1.128592 | 1.128698 | 1608.224 | 3748 | True |
| OKX_Trade | C | new | 7 | encode | 62792 | 25.492348 | 25.486247 | 71.199 | 7880 | True |
| OKX_Trade | C | new | 7 | decode | 62792 | 1.100775 | 1.100897 | 1648.865 | 3756 | True |
| OKX_Trade | C | new | 19 | encode | 59201 | 96.19229 | 96.186005 | 18.869 | 9608 | True |
| OKX_Trade | C | new | 19 | decode | 59201 | 1.108539 | 1.108719 | 1637.316 | 3828 | True |
| OKX_Trade | C | json-zstd | 3 | encode | 176836 | 2.712054 | 2.712865 | 669.245 | 5320 | True |
| OKX_Trade | C | json-zstd | 3 | decode | 176836 | 1.046899 | 1.047138 | 1733.719 | 6000 | True |
| OKX_Trade | C | json-zstd | 7 | encode | 157562 | 12.444523 | 12.445014 | 145.85 | 9676 | True |
| OKX_Trade | C | json-zstd | 7 | decode | 157562 | 0.954342 | 0.955052 | 1901.864 | 6020 | True |
| OKX_Trade | C | json-zstd | 19 | encode | 119930 | 653.909251 | 653.90436 | 2.776 | 37556 | True |
| OKX_Trade | C | json-zstd | 19 | decode | 119930 | 0.978638 | 0.978616 | 1854.648 | 6008 | True |
| OKX_Trade | C | json-gzip | 9 | encode | 147646 | 104.541115 | 104.536723 | 17.362 | 4352 | True |
| OKX_Trade | C | json-gzip | 9 | decode | 147646 | 2.095428 | 2.095644 | 866.185 | 5808 | True |
| OKX_Trade | Node | old | 3 | encode | 63418 | 149.846017 | 205.231 | 12.112627591562877 | 136700 | True |
| OKX_Trade | Node | old | 3 | decode | 63418 | 67.34593500000001 | 101.943 | 26.950832295965597 | 114996 | True |
| OKX_Trade | Node | old | 7 | encode | 62792 | 148.99571199999997 | 199.132 | 12.181753257436029 | 139980 | True |
| OKX_Trade | Node | old | 7 | decode | 62792 | 68.50256300000001 | 103.478 | 26.495782354887947 | 112880 | True |
| OKX_Trade | Node | old | 19 | encode | 59201 | 221.605282 | 272.887 | 8.190368855919237 | 142816 | True |
| OKX_Trade | Node | old | 19 | decode | 59201 | 68.85182300000001 | 107.111 | 26.361378986290596 | 115584 | True |
| OKX_Trade | Node | new | 3 | encode | 63418 | 180.6993 | 206.571 | 10.04447167199873 | 183272 | True |
| OKX_Trade | Node | new | 3 | decode | 63418 | 68.133681 | 102.918 | 26.639232951467868 | 115620 | True |
| OKX_Trade | Node | new | 7 | encode | 62792 | 191.26809899999995 | 204.721 | 9.489449675557243 | 184468 | True |
| OKX_Trade | Node | new | 7 | decode | 62792 | 68.44001600000001 | 103.671 | 26.51999672238533 | 112960 | True |
| OKX_Trade | Node | new | 19 | encode | 59201 | 265.902054 | 286.322 | 6.8259307241003855 | 186000 | True |
| OKX_Trade | Node | new | 19 | decode | 59201 | 67.693392 | 103.736 | 26.81249892160818 | 114336 | True |

## Historical generated archive speed (frozen pre-upgrade)

Best of five native runs; not current-upgrade speeds. Restore returns Live frames, while JSON+zstd restore returns JSON.

| feed | jsonBytes | archiveBytes | jsonZstd19Bytes | archiveMBs | restoreMBs | jsonZstd19MBs | jsonUnzstdMBs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Alpaca_Trade | 1217148 | 62936 | 114818 | 14.7 | 1153.3 | 4.6 | 2360.8 |
| Binance_A | 1354979 | 64193 | 114844 | 16.2 | 1316 | 4.7 | 2216.8 |
| Binance_Book | 1080000 | 98309 | 145434 | 15.9 | 1264.6 | 4 | 1688.2 |
| Binance_Depth | 2566304 | 231843 | 350937 | 12.2 | 870.5 | 3.7 | 1603.3 |
| Bybit_Trade | 2923960 | 293633 | 460366 | 22.1 | 1495.3 | 3.8 | 1950.5 |
| Coinbase_B | 2864934 | 413813 | 566568 | 27.3 | 2619.9 | 4 | 1923.8 |
| Coinbase_Ticker | 4084938 | 170521 | 303984 | 30.1 | 2019 | 3.2 | 3098.9 |
| OANDA_C | 3440000 | 43213 | 86994 | 19.9 | 1529.9 | 5.1 | 5330.6 |
| OKX_Trade | 1815029 | 59201 | 119930 | 22.2 | 1421.8 | 2.9 | 2907.9 |

## Generated archive upgrade: all 90 streams, three levels

| Level | Original bytes | Current bytes | Saved bytes | Improved / 90 | Regressions |
| --- | --- | --- | --- | --- | --- |
| 3 | 14800105 | 14799685 | 420 | 4 | 0 |
| 7 | 14751392 | 14751008 | 384 | 3 | 0 |
| 19 | 14392724 | 14392208 | 516 | 6 | 0 |

Most generated stock profiles see no additional column-delta gain; ties and losses are retained in the downloadable tables. The complete winner rule protects size against the original archive at the same compressor/level, not against every other system.

## Full record access

Open CSV-INDEX.md for all spreadsheet exports, including every preset/indexed row, every original real-day batch, current per-batch results, baselines and source hashes. Every scalar JSON field also has an `-all-fields.csv` export. Frozen original results are retained, including larger files and slower measurements. No results have been discarded.
