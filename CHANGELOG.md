# sanger-tol/readmapping: Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [[v2.1.3](https://github.com/sanger-tol/readmapping/releases/tag/2.1.3)] - Chinese Fireball (patch 3) - [2026-12-04]

### Enhancements & fixes

- Fix retry on error and CPU for ONT strategy for FastQC

## [[v2.1.2](https://github.com/sanger-tol/readmapping/releases/tag/2.1.2)] - Chinese Fireball (patch 2) - [2026-11-30]

### Enhancements & fixes

- Updated the memory limit for FastQC in line with nf-core module

## [[v2.1.1](https://github.com/sanger-tol/readmapping/releases/tag/2.1.1)] - Chinese Fireball (patch 1) - [2026-11-11]

### Enhancements & fixes

- Upgraded to the nf-core template v4.2.0

### Software dependencies

Note, since the pipeline is using Nextflow DSL2, each process will be run with its own [Biocontainer](https://biocontainers.pro/#/registry). This means that on occasion it is entirely possible for the pipeline to be using different versions of the same tool. However, the overall software dependency changes compared to the last release have been listed below for reference.

| Dependency | Old version | New version |
| ---------- | ----------- | ----------- |
| `fastqc`   | 0.12.1      | 0.13.0      |

> **NB:** Dependency has been **updated** if both old and new version information is present. </br> **NB:** Dependency has been **added** if just the new version information is present. </br> **NB:** Dependency has been **removed** if version information isn't present.

## [[v2.1.0](https://github.com/sanger-tol/readmapping/releases/tag/2.1.0)] - Chinese Fireball - [2026-10-12]

### Enhancements & fixes

- Removed fixed nextflow version for test download
- Fix FASTA file name for test_full profile
- Upgraded to the nf-core template v4.1.0
- Slack / Teams functionality now moved to Nextflow plugins ([nf-slack](https://github.com/seqeralabs/nf-slack), [nf-teams](https://github.com/nvnieuwk/nf-teams))
- Add check for BAM/CRAM headers in nf-test
- Preserve PG lines from original BAM/CRAM files and processing steps in final alignment outputs
- Add Hifi_trimmer trimming statistics to the MultiQC report
- Add MultiQC report per datatype
- Support PacBio PiMmS and Ampli-Fi data

### Parameters

| Old parameter | New parameter        |
| ------------- | -------------------- |
| `--outfmt`    | `--alignment_format` |

> **NB:** Parameter has been **updated** if both old and new parameter information is present. </br> **NB:** Parameter has been **added** if just the new parameter information is present. </br> **NB:** Parameter has been **removed** if new parameter information isn't present.

### Software dependencies

Note, since the pipeline is using Nextflow DSL2, each process will be run with its own [Biocontainer](https://biocontainers.pro/#/registry). This means that on occasion it is entirely possible for the pipeline to be using different versions of the same tool. However, the overall software dependency changes compared to the last release have been listed below for reference.

| Dependency     | Old version              | New version                    |
| -------------- | ------------------------ | ------------------------------ |
| `hifi-trimmer` | 2.2.0                    | 5.0.1                          |
| `multiqc`      | 1.33                     | 1.35                           |
| `samtools`     | 1.22.1, 1.23, and 1.23.1 | 1.22.1, 1.23, 1.23.1, and 1.24 |
| `gawk`         | 5.3.0                    | 5.3.1                          |
| `blobtk depth` | 0.7.1                    | 0.8.0                          |

> **NB:** Dependency has been **updated** if both old and new version information is present. </br> **NB:** Dependency has been **added** if just the new version information is present. </br> **NB:** Dependency has been **removed** if version information isn't present.

## [[v2.0.4](https://github.com/sanger-tol/readmapping/releases/tag/2.0.4)] - Hungarian Horntail (patch 4) - [2026-07-24]

### Enhancements & fixes

- Accept a prebuilt blast DB for HiFi adapters
- Fix BigDecimal error when running under Nextflow 26.04

### Parameters

| Old parameter            | New parameter      |
| ------------------------ | ------------------ |
| `--pacbio_adapter_fasta` | `--pacbio_adapter` |

> **NB:** Parameter has been **updated** if both old and new parameter information is present. </br> **NB:** Parameter has been **added** if just the new parameter information is present. </br> **NB:** Parameter has been **removed** if new parameter information isn't present.

## [[v2.0.3](https://github.com/sanger-tol/readmapping/releases/tag/2.0.3)] - Hungarian Horntail (patch 3) - [2026-05-15]

### Enhancements & fixes

- Handle empty barcode in the samplesheet

## [[v2.0.2](https://github.com/sanger-tol/readmapping/releases/tag/2.0.2)] - Hungarian Horntail (patch 2) - [2026-05-07]

### Enhancements & fixes

- Chaining command to avoid ambiguous error if samtools/merge fail (#239)

## [[v2.0.1](https://github.com/sanger-tol/readmapping/releases/tag/2.0.1)] - Hungarian Horntail (patch 1) - [2026-04-30]

### Enhancements & fixes

- Removed ".unmasked" from output file names

## [[v2.0.0](https://github.com/sanger-tol/readmapping/releases/tag/2.0.0)] - Hungarian Horntail - [2026-04-27]

### Enhancements & fixes

- Add [Blobtk depth](https://github.com/genomehubs/blobtk/wiki/blobtk-depth) to calculate read coverage
- Add [FastQC](https://github.com/s-andrews/FastQC/releases/tag/v0.12.1) for quality control of reads
- Add [Lima](https://github.com/PacificBiosciences/barcoding) to trim ULI adapter and demultiplex ULI reads. In case the reads are already trimmed/demultiplexed, this process can be skipped by setting `--pacbio_uli_adapter` to `false`.
- Add [pbmarkdup](https://github.com/PacificBiosciences/pbmarkdup) to remove ULI duplicates
- Add [hifi-trimmer](https://github.com/sanger-tol/hifi-trimmer) instead of [HifiAdapterFilt](https://github.com/sheinasim-USDA/HiFiAdapterFilt) approach to filter PacBio reads. Disable by setting `--pacbio_adapter_fasta` and `--pacbio_adapter_yaml` to `false`
- Align data in chunks with [sanger-tol/cram_map_long_read](https://github.com/sanger-tol/nf-core-modules/blob/main/subworkflows/sanger-tol/cram_map_long_reads) and [sanger-tol/cram_map_illumina_hic](https://github.com/sanger-tol/nf-core-modules/blob/main/subworkflows/sanger-tol/cram_map_illumina_hic)
- Add [MultiQC](https://github.com/MultiQC/MultiQC) to aggregate quality control statistics
- Migrate local modules to [nf-core](https://nf-co.re/modules/) and [sanger-tol](https://github.com/sanger-tol/nf-core-modules/tree/main) central modules repository
- Replace `sample` column in samplesheet with `specimen` & `run`; and update output structures accordingly (see [outputs.md](/docs/output.md))
- Upgrade Samtools version to allow CRAM, archive, level 8
- Remove read names in output short-read CRAM files to reduce file size
- Compress samtools stats files to reduce storage usage
- Switched to not merging alignments by specimen by default. Merged alignment can be re-enabled with the new `--merge_output`.
- Perform CRAM file reheadering after converting BAM to CRAM (previously done before conversion) to ensure provided headers are retained

### Parameters

| Old parameter     | New parameter                  |
| ----------------- | ------------------------------ |
| `--vector_db`     |                                |
| `--bwamem2_index` |                                |
|                   | `--pacbio_adapter_fasta`       |
|                   | `--pacbio_adapter_yaml`        |
|                   | `--pacbio_uli_adapter`         |
|                   | `--short_aligner`              |
|                   | `--long_reads_map_chunk_size`  |
|                   | `--short_reads_map_chunk_size` |
|                   | `--merge_output`               |
|                   | `--window_size`                |

> **NB:** Parameter has been **updated** if both old and new parameter information is present. </br> **NB:** Parameter has been **added** if just the new parameter information is present. </br> **NB:** Parameter has been **removed** if new parameter information isn't present.

### Software dependencies

Note, since the pipeline is using Nextflow DSL2, each process will be run with its own [Biocontainer](https://biocontainers.pro/#/registry). This means that on occasion it is entirely possible for the pipeline to be using different versions of the same tool. However, the overall software dependency changes compared to the last release have been listed below for reference.

| Dependency     | Old version | New version              |
| -------------- | ----------- | ------------------------ |
| `blastn`       | 2.15        | 2.17                     |
| `bwa-mem2`     | 2.2.1       | 2.3                      |
| `blobtk depth` |             | 0.7.1                    |
| `fastqc`       |             | 0.12.1                   |
| `gawk`         |             | 5.3.0                    |
| `hifi-trimmer` |             | 2.2.0                    |
| `lima`         |             | 2.12.0                   |
| `minimap2`     | 2.28        | 2.30                     |
| `multiqc`      |             | 1.33                     |
| `pbmarkdup`    |             | 1.2.0                    |
| `pigz`         |             | 2.8                      |
| `samtools`     | 1.21        | 1.22.1, 1.23, and 1.23.1 |

> **NB:** Dependency has been **updated** if both old and new version information is present. </br> **NB:** Dependency has been **added** if just the new version information is present. </br> **NB:** Dependency has been **removed** if version information isn't present.

## [[1.3.4](https://github.com/sanger-tol/readmapping/releases/tag/1.3.4)] - Antipodean Opaleye (patch 4) - [2025-03-18]

### Enhancements & fixes

- Even more memory for CRUMBLE

## [[1.3.3](https://github.com/sanger-tol/readmapping/releases/tag/1.3.3)] - Antipodean Opaleye (patch 3) - [2025-02-10]

### Enhancements & fixes

- Fixed the resource requirements of SAMTOOLS_COLLATETOFASTQ, CRUMBLE, and SEQKIT_FQ2FA

## [[1.3.2](https://github.com/sanger-tol/readmapping/releases/tag/1.3.2)] - Antipodean Opaleye (patch 2) - [2025-01-14]

### Enhancements & fixes

- Dependency version updates
- Remove references to Anaconda channels

### Software dependencies

Note, since the pipeline is using Nextflow DSL2, each process will be run with its own [Biocontainer](https://biocontainers.pro/#/registry). This means that on occasion it is entirely possible for the pipeline to be using different versions of the same tool. However, the overall software dependency changes compared to the last release have been listed below for reference.

| Dependency | Old version | New version |
| ---------- | ----------- | ----------- |
| `bbtools`  | 39.01       | 39.10       |
| `samtools` | 1.20        | 1.21        |

> **NB:** Dependency has been **updated** if both old and new version information is present. </br> **NB:** Dependency has been **added** if just the new version information is present. </br> **NB:** Dependency has been **removed** if version information isn't present.

## [[1.3.1](https://github.com/sanger-tol/readmapping/releases/tag/1.3.1)] - Antipodean Opaleye (patch 1) - [2024-09-24]

### Enhancements & fixes

- Fixed bug in handling CRAM HiC inputs introduced in 1.1.0
- Fixed bug in handling PacBio FASTQ inputs introduced in 1.3.0

### Software dependencies

Note, since the pipeline is using Nextflow DSL2, each process will be run with its own [Biocontainer](https://biocontainers.pro/#/registry). This means that on occasion it is entirely possible for the pipeline to be using different versions of the same tool. However, the overall software dependency changes compared to the last release have been listed below for reference.

| Dependency | Old version | New version |
| ---------- | ----------- | ----------- |
| `bbtools`  |             | 39.01       |
| `seqtk`    | 1.4         |             |

> **NB:** Dependency has been **updated** if both old and new version information is present. </br> **NB:** Dependency has been **added** if just the new version information is present. </br> **NB:** Dependency has been **removed** if version information isn't present.

## [[1.3.0](https://github.com/sanger-tol/readmapping/releases/tag/1.3.0)] - Antipodean Opaleye - [2024-08-23]

### Enhancements & fixes

- Combined steps to improve the efficiency of the pipeline, especially on large genomes
- "crumble" is now run on _every_ data type, not just PacBio
- Added options for output format and to turn on/off crumble compression (https://github.com/sanger-tol/readmapping/pull/107)
- Added `fastq` as possible input type for PacBio (https://github.com/sanger-tol/readmapping/pull/106) and Illumina/HiC (https://github.com/sanger-tol/readmapping/pull/96)
- Disabled running `bwa index` when no short-read data provided (https://github.com/sanger-tol/readmapping/pull/100)
- Added support for optional custom SAM header (https://github.com/sanger-tol/readmapping/pull/95)
- Switch to `nf-validation` (https://github.com/sanger-tol/readmapping/pull/99) and further updates for nf-core v2.14 compliance (https://github.com/sanger-tol/readmapping/pull/98)

### Software dependencies

Note, since the pipeline is using Nextflow DSL2, each process will be run with its own [Biocontainer](https://biocontainers.pro/#/registry). This means that on occasion it is entirely possible for the pipeline to be using different versions of the same tool. However, the overall software dependency changes compared to the last release have been listed below for reference.

| Dependency | Old version   | New version |
| ---------- | ------------- | ----------- |
| `blastn`   | 2.13          | 2.15        |
| `minimap2` | 2.24          | 2.28        |
| `samtools` | 1.14 and 1.17 | 1.20        |
| `seqkit`   |               | 2.8.1       |
| `seqtk`    |               | 1.4         |

> **NB:** Dependency has been **updated** if both old and new version information is present. </br> **NB:** Dependency has been **added** if just the new version information is present. </br> **NB:** Dependency has been **removed** if version information isn't present.

### Parameters

| Old parameter | New parameter   |
| ------------- | --------------- |
|               | `--header`      |
|               | `--outfmt`      |
|               | `--compression` |

> **NB:** Parameter has been **updated** if both old and new parameter information is present. </br> **NB:** Parameter has been **added** if just the new parameter information is present. </br> **NB:** Parameter has been **removed** if new parameter information isn't present.

## [[1.2.2](https://github.com/sanger-tol/readmapping/releases/tag/1.2.2)] - Norwegian Ridgeback (patch 2) - [2024-05-23]

### Enhancements & fixes

- Fixed the bug in the filtering of multiple PacBio files

## [[1.2.1](https://github.com/sanger-tol/readmapping/releases/tag/1.2.1)] - Norwegian Ridgeback (patch 1) - [2024-02-29]

### Enhancements & fixes

- Increased the memory requests for reruns of BWAMEM2_MEM and SAMTOOLS_SORMADUP.

## [[1.2.0](https://github.com/sanger-tol/readmapping/releases/tag/1.2.0)] – Norwegian Ridgeback - [2023-12-19]

### Enhancements & fixes

- Restored recording read-groups (`@RG`) in the BAM/CRAM files.
- Updated the CI procedure to use "sanger-tol" rather than "nf-core" names.
- [crumble](https://github.com/jkbonfield/crumble) now used to compress the
  PacBio HiFi alignments.
- Execution statistics now under `pipeline_info/readmapping/` (to be consistent
  with the other sanger-tol pipelines).
- All resource requirements (memory, time, CPUs) now fit the actual usage. This
  is achieved by automatically adjusting to the size of the input whenever
  possible.
- Added the `--use_work_dir_as_temp` parameter to make SAMTOOLS_COLLATE use its
  work directory for temporary files instead of `$TMPDIR`. It can be used to avoid
  leaving unwanted temporary files on a HPC.

### Parameters

| Old parameter | New parameter            |
| ------------- | ------------------------ |
|               | `--use_work_dir_as_temp` |

> **NB:** Parameter has been **updated** if both old and new parameter information is present. </br> **NB:** Parameter has been **added** if just the new parameter information is present. </br> **NB:** Parameter has been **removed** if new parameter information isn't present.

### Software dependencies

Note, since the pipeline is using Nextflow DSL2, each process will be run with its own [Biocontainer](https://biocontainers.pro/#/registry). This means that on occasion it is entirely possible for the pipeline to be using different versions of the same tool. However, the overall software dependency changes compared to the last release have been listed below for reference.

| Dependency | Old version     | New version   |
| ---------- | --------------- | ------------- |
| `blast`    | 2.12.0          | 2.13.0        |
| `crumble`  |                 | 0.9.1         |
| `samtools` | 1.14 and 1.16.1 | 1.14 and 1.17 |
| `multiqc`  | 1.13            | 1.14          |

> **NB:** Dependency has been **updated** if both old and new version information is present. </br> **NB:** Dependency has been **added** if just the new version information is present. </br> **NB:** Dependency has been **removed** if version information isn't present.

## [[1.1.0](https://github.com/sanger-tol/readmapping/releases/tag/1.1.0)] – Hebridean Black - [2023-03-16]

### Enhancements & fixes

- Bump minimum Nextflow version from `22.04.0` -> `22.10.1`
- Updated pipeline template to [nf-core/tools 2.7.1](https://github.com/nf-core/tools/releases/tag/2.7.1)
- Added nf-core modules to replace most local modules
- Added improved resource settings
- Added support for unit and full tests on Sanger HPC via Nextflow Tower
- Added all unit test data on a S3 bucket
- Added statistics subworkflow functionality to the alignment subworkflows
- Removed support for iGenomes
- Removed samtools faidx and minimap index module, it now happens on the fly

### Parameters

| Old parameter      | New parameter |
| ------------------ | ------------- |
| `--enable_conda`   |               |
| `--minimap2_index` |               |
| `--samtools_index` |               |

> **NB:** Parameter has been **updated** if both old and new parameter information is present. </br> **NB:** Parameter has been **added** if just the new parameter information is present. </br> **NB:** Parameter has been **removed** if new parameter information isn't present.

### Software dependencies

Note, since the pipeline is using Nextflow DSL2, each process will be run with its own [Biocontainer](https://biocontainers.pro/#/registry). This means that on occasion it is entirely possible for the pipeline to be using different versions of the same tool. However, the overall software dependency changes compared to the last release have been listed below for reference.

| Dependency  | Old version     | New version     |
| ----------- | --------------- | --------------- |
| `minimap2`  | 2.21            | 2.24            |
| `samtools`  | 1.15 and 1.15.1 | 1.14 and 1.16.1 |
| `multiqc`   | 1.11 and 1.12   | 1.13            |
| `bam2fastx` | 1.3.1           |                 |
| `pbbam`     | 2.1.0           |                 |

> **NB:** Dependency has been **updated** if both old and new version information is present. </br> **NB:** Dependency has been **added** if just the new version information is present. </br> **NB:** Dependency has been **removed** if version information isn't present.

## [[v1.0.0](https://github.com/sanger-tol/readmapping/releases/tag/1.0.0)] – Ukrainian Ironbelly - [2022-05-19]

Initial release of sanger-tol/readmapping, created with the [nf-core](https://nf-co.re/) template.

### `Added`

- HiC and Illumina read alignment to genome
- PacBio CLR and CCS read alignment to genome after filtering
- Nanopore read alignment to genome
- Mark duplicates for HiC and Illumina alignments
- Convert to CRAM and calculate statistics for all alignments

### `Fixed`

### `Dependencies`

- `nextflow`
- `singularity` or `docker`

### `Deprecated`
