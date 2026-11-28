# Media mix model WAPE 22.0%

A media mix model splits sales credit across ad channels from how spend moved over time. WAPE is the error score. Add up the absolute dollar misses. Divide by the sum of true incremental sales. Lower is closer. The media mix model’s WAPE is **22.0%**.

Attribution gives the sale to the last ad click before the order. Its WAPE is **146.3%**.

A geo test turns ads off in some places and compares sales. Its WAPE is **83.2%** on the whole book. On the paid-social window it actually measures, the miss is **5.4%**.

| Method | Error |
| --- | ---: |
| Media mix model | 22.0% WAPE |
| Attribution | 146.3% WAPE |
| Geo test | 83.2% WAPE overall, 5.4% on the paid-social window |

The mix model is closest on all five channels. Attribution’s largest miss is paid search, high by 265.2%. The geo test is close on the one channel it turns off. It does not estimate the other four.

True three-year incremental contribution: paid search $21,973,027, paid social $9,834,758, display $2,619,600, CTV $9,448,620, email $5,760,221.

The misses, the data, and the one command that reruns it are in [marketing-measurement-benchmark](https://github.com/KetakiRane/marketing-measurement-benchmark).
