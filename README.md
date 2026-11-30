# Ketaki Rane

I am a marketing analytics professional. When I was learning, there was not one source where I found the resources. I am putting what I learned in one guide, from basics to intermediate to pro, so others can refer to it. The guide is in progress.

Skilled in incrementality testing, attribution, channel performance, and dbt data modeling, using SQL, Python, Looker, and Tableau.

## Measurement benchmark

This is the proof piece. It scores three methods against a known answer key.

A media mix model splits sales credit across ad channels from how spend moved over time. Incremental contribution is the sales the ads added above the sales that would have happened with no ads. WAPE is the sum of absolute dollar misses divided by total true incremental contribution. The media mix model’s WAPE is **22.0%**.

Attribution gives each sale to the last ad click before the order. Its WAPE is **146.3%**. Its largest miss is paid search, high by 265.2%.

A geo test turns a channel off in some places and compares sales with places that kept it. Its WAPE is **83.2%**. On the paid-social window it measures, the miss is **5.4%**.

True incremental contribution: paid search $21,973,027, paid social $9,834,758, display $2,619,600, CTV $9,448,620, email $5,760,221.

The misses, the data, and the one command that reruns it are in [marketing-measurement-benchmark](https://github.com/KetakiRane/marketing-measurement-benchmark).

[LinkedIn](https://www.linkedin.com/in/raneketaki/) · [Substack](https://substack.com/@ketaki04)
