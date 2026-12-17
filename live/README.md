# Leroue Live — measured size and speed

Live encoding and reading are independent of historical archive compression. The archive upgrade did not change Live bytes.

## Which results to show

- **Real historical records:** `real-native-speed.csv` / `../flow/real-native-results.json`: three markets, 1,278,589 actual Binance historical trades. Reads all seven fields in 42.625–43.506 ns/message, versus yyjson at 176.293–181.126 ns/message. Values-to-frame and full frame-to-JSON timings are separate columns, not synonyms for a field read.
- **Native generated reference:** `native-bench.csv` / `.json`: nine generated feed layouts, 100,000 messages per layout; native C encode/read and JSON read/write values, mismatches, payload sizes. Hardware/repetitions in JSON metadata.
- **Extended generated coverage:** `synthetic-90-results.csv` / `.json`: 90 seeded streams, nine feed layouts × ten seeds × 10,000 messages = 900,000 messages. `tsEncodeNs` and `tsDecodeNs` are TypeScript measurements, **not native C speed**.
- `synthetic-suite.json`: frozen generated-suite summary.

The complete real-day adapted JSON is 148,939,390 bytes; Live payload is 32,794,752 bytes and framed Live is 37,909,108 bytes. Payload savings exclude boundaries; framed savings include them. Live size comparisons do not include transport protocols or an archive's shared-profile cost.

All JSON scalar fields have matching `-all-fields.csv` exports, including metadata and summary values. See the root CSV-INDEX.md and BENCHMARK-RESULTS.md.

These real data are dated CSV-derived historical trade records, replayed in order. They are not a captured WebSocket feed, proof of end-to-end trading latency, a 24-hour soak, or real traffic recordings for every supported venue. No allocation on the native field-read path is not a whole-application RAM measurement.