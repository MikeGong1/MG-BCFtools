# MGBCFtools

Single-core PASS filtering and indexing of four wide VCFs, retaining all samples in input order.

| Workload | Speedup | Peak RSS vs. baseline |
| --- | ---: | ---: |
| Stock BCFtools 1.25 vs MG with MGHTSlib | 1.05× | 5.5% lower |
| BCFtools 1.25 vs MG, both with MGHTSlib | 1.02× | 0.8% lower |

Compressed VCFs, indexes, sample order and indexed queries matched.
