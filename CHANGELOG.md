# Changelog

Versions follow [Semantic Versioning](https://semver.org): `MAJOR.MINOR.PATCH`.
Each release is a git tag `vMAJOR.MINOR.PATCH` and a GitHub release.

## [1.0.0] - 2026-12-23

First public release; the version used for the TARGET HERV / LINE-1 Data Descriptor.

- Processing pipeline (`code/`, `skills/telescope/`): BAM or FASTQ input, Trim Galore,
  Bowtie2 `-k 100`, Telescope assign (commit 4cf1859) with a measured
  `--stranded_mode` per sample.
- Merging code (`merge/`): cohort HERV and LINE-1 count matrices, locus tables and
  the TARGET sample table.
- Analysis and figure scripts of the Data Descriptor (`scripts/`).
- MIT licence.
