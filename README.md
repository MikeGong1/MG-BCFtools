# MGBCFtools

BCFtools 1.25 with reduced FORMAT processing in bcftools view when retaining or reordering all VCF samples.

This repository builds on [samtools/bcftools](https://github.com/samtools/bcftools). See the [baseline documentation](https://github.com/MikeGong1/MGBCFtools/blob/09795cc2d3f9275e0ac2d0b44d837855b8aceee2/README.md) and the [MG source revision](https://github.com/MikeGong1/MGBCFtools/tree/81b48ef244b4313ec9aff90f45d4ce02df0d819e) for the two code snapshots.

## What changed

- [vcfview.c](vcfview.c) — Checks the header mapping before reusing serialized FORMAT data. If all samples stay in file order, the fast path skips redundant splitting and reconstruction.
- [vcfview.c](vcfview.c) — For a full permutation, gathers each field into a reusable buffer, preserving element padding and genotype phase bits. True subsets, allele-count recalculation and incompatible options keep the original path.

## Performance and memory

Four wide VCF inputs, four single-core runs per configuration on Xeon Platinum 8358. The command selected PASS records using a full sample list, disabled AC recalculation and wrote BGZF plus a TBI. Times sum per-input medians. RSS is the largest per-input median. The first row includes the library change. The second isolates the same-order shortcut on a shared tuned library. The third compares the final release-library combination with an older 1.22 installation in a separate run.

These measurements come from development builds. Unless specified otherwise, elapsed time and peak RSS are medians across runs. A fresh build can differ with the compiler, linked libraries and input. Times are wall-clock seconds. Speedup is baseline time divided by MG time. Peak RSS is in MiB. Negative RSS changes indicate savings.

| Workload | Baseline (s) | MG (s) | Speedup | Baseline RSS | MG RSS | RSS change |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Stock 1.25 vs tuned stack | 3.02494 | 2.86991 | 1.05× | 32.36 | 30.58 | -5.5% |
| Same HTSlib, shortcut only | 2.93913 | 2.86991 | 1.02× | 30.83 | 30.58 | -0.8% |
| 1.22 vs final combination | 3.4397 | 2.80949 | 1.22× | 28.32 | 30.58 | +8.0% |

## Result agreement and limits

The measured outputs matched for compressed bytes, TBI, decoded content, sample order and indexed retrieval. Additional 216-case suites on two systems checked diagnostics, exit codes, duplicate and absent samples, VCF and BCF. The older baseline used less memory. These results cover the tested view paths only.

## Quick start

Run these commands in an environment with the [upstream prerequisites](https://github.com/MikeGong1/MGBCFtools/blob/09795cc2d3f9275e0ac2d0b44d837855b8aceee2/README.md). Replace example paths with your own.

```bash
git clone --branch mg-optimized https://github.com/MikeGong1/MGBCFtools.git
cd MGBCFtools
autoreconf -i
./configure --with-htslib=/path/to/htslib
make
./bcftools view --help
```

[Build and usage notes](MG.md) · [Source changes](https://github.com/MikeGong1/MGBCFtools/compare/09795cc2d3f9275e0ac2d0b44d837855b8aceee2...81b48ef244b4313ec9aff90f45d4ce02df0d819e)

## License

See the [upstream license](LICENSE). MITNC applies only to separately licensable original MG contributions, including the new documentation and benchmark commentary. Upstream materials, third-party components, and rights already granted remain governed by their existing terms. See [MIT + NO CLAUDE (MITNC-1.0)](LICENSE-MG.txt) for the exclusion and its scope.

## Citation

Please cite the original method and identify the software revision used in your analysis. For this MG source snapshot, cite [MikeGong1, MGBCFtools (2026), 81b48ef244b4](https://github.com/MikeGong1/MGBCFtools/tree/81b48ef244b4313ec9aff90f45d4ce02df0d819e). [CITATION.cff](CITATION.cff) contains the software citation.

- [Danecek et al. Twelve years of SAMtools and BCFtools. GigaScience, 2021](https://doi.org/10.1093/gigascience/giab008)
