# Media mix WAPE 22.0% on a known answer key

On a synthetic five-channel panel, a media mix model, last-click attribution, and a geo holdout are scored against the incremental contribution the generator wrote.

| Method | Error |
| --- | ---: |
| Media mix model | 22.0% WAPE |
| Attribution | 146.3% WAPE |
| Geo holdout | 83.2% WAPE overall, 5.4% on the paid-social window |

The mix model is closest on the full book. Attribution's largest miss is paid search, over by 265.2%. The geo test is close on the channel it holds out and does not estimate the other four.

True three-year incremental contribution: paid search $21,973,027, paid social $9,834,758, display $2,619,600, CTV $9,448,620, email $5,760,221.

Study, misses, and the one command that reproduces it: [marketing-measurement-benchmark](https://github.com/KetakiRane/marketing-measurement-benchmark).
