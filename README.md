# MG-BCFtools

Single-core PASS filtering and indexing of four wide VCFs, retaining all samples in input order.

| Workload | Speedup | Peak RSS vs. baseline |
| --- | ---: | ---: |
| Stock BCFtools 1.25 vs MG with MG-HTSlib | 1.05× | 5.5% lower |
| BCFtools 1.25 vs MG, both with MG-HTSlib | 1.02× | 0.8% lower |

Compressed VCFs, indexes, sample order and indexed queries matched.

## Quick start

Download the Linux x86-64 archive and its SHA-256 file from [v1.0.0](https://github.com/MikeGong1/MG-BCFtools/releases/tag/v1.0.0). Run these commands in the download directory, replacing the example inputs with your own.

```bash
sha256sum -c MG-BCFtools-v1.0.0-linux-x86_64.tar.gz.sha256
tar -xzf MG-BCFtools-v1.0.0-linux-x86_64.tar.gz
export PATH="$PWD/MG-BCFtools-v1.0.0-linux-x86_64/bin:$PATH"
bcftools view -f PASS -Oz -o pass.vcf.gz input.vcf.gz
```

The package includes the main bcftools commands. Separately loaded plugins are not bundled. [Upstream documentation](https://github.com/samtools/bcftools).

## Citation and license

Cite [MikeGong1, MG-BCFtools v1.0.0](https://github.com/MikeGong1/MG-BCFtools/releases/tag/v1.0.0) and the original research listed in [CITATION.cff](CITATION.cff).

[MIT + NO CLAUDE (MITNC-1.0)](LICENSE-MG.txt) covers separately licensable original MG contributions. Upstream and third-party licenses remain in effect.
