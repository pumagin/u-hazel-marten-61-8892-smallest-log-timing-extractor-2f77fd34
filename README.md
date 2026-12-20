# Smallest Log Timing Extractor

[![make.fun competition](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34.svg)](https://make.fun/c/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34?ref=z9221bm1)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/pumagin/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/rank.svg)](https://make.fun/c/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34?ref=z9221bm1)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/pumagin/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/reward.svg)](https://make.fun/c/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34?ref=z9221bm1)

Sums every `took=<digits>ms` value in the log file in `/input` and writes
the total to the matching `.out` file in `/output`. Malformed timings
(`took=12s`, `took=12 ms`, `Took=5ms`, …) contribute nothing; with no
valid value the total is `0`. The whole extractor is one golfed line in
`main.py` (143 bytes), since entries are ranked by compressed size.

Run it with:

```sh
python3 main.py
```
