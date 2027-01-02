# GATK

GATK identifies, genotypes and filters germline and somatic variants in sequencing data.

GATK is developed by the [GATK project](https://gatk.broadinstitute.org/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `gatk` · `4.7.0.0-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/gatk/4.7.0.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/gatk) and [GHCR](https://github.com/taffish/gatk/pkgs/container/gatk).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

GATK 4.7.0.0 includes Broad's Linux amd64 runtime. Select a program after the launcher.

- **Variant analysis** — `gatk` is the default. Tool names are subcommands of `gatk`. Use `gatk --list` for the full catalog.
- **File utilities** — Bundled helpers include `samtools` for alignments, `bcftools` for variants, `bedtools` for intervals and `tabix` for indexing.

Reference datasets are separate. GATK writes CRAM 3.1 by default.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install gatk 4.7.0.0-r1
```

## Quick Start

Use a local reference FASTA named `ref.fa` in a writable directory with no existing `ref.dict`.

```sh
taf-gatk-v4.7.0.0-r1 gatk CreateSequenceDictionary -R ref.fa -O ref.dict
```

Inspect `ref.dict` for the sequence dictionary corresponding to `ref.fa`.

## Usage

Show TAFFISH app help:

```sh
taf-gatk --help
```

Show the TAFFISH package version:

```sh
taf-gatk --version
```

Show the upstream GATK version:

```sh
taf-gatk gatk --version
taf-gatk -- --version
```

List upstream GATK tools:

```sh
taf-gatk gatk --list
taf-gatk -- --list
```

Show help for an upstream GATK tool:

```sh
taf-gatk gatk HaplotypeCaller --help
taf-gatk gatk Mutect2 --help
```

Run a common germline variant-calling step:

```sh
taf-gatk gatk HaplotypeCaller \
  -R ref.fa \
  -I sample.bam \
  -O sample.g.vcf.gz \
  -ERC GVCF
```

Create a sequence dictionary:

```sh
taf-gatk gatk CreateSequenceDictionary -R ref.fa -O ref.dict
```

Index a VCF:

```sh
taf-gatk gatk IndexFeatureFile -I calls.vcf.gz
```

Convert a GATK read-counts file to SV depth evidence using the experimental
tool added in 4.7.0.0:

```sh
taf-gatk gatk ConvertCountsToDepthFile \
  --counts-filename sample.counts.tsv \
  --sequence-dictionary ref.dict \
  -O sample.rd.txt.gz
```

GATK 4.7.0.0 writes CRAM 3.1 by default. Select the output format explicitly
when compatibility with CRAM 3.0-only software is required:

```sh
taf-gatk gatk PrintReads -R ref.fa -I sample.bam -O sample.cram \
  --output-cram-version 3.1
```

Pass JVM options to GATK:

```sh
taf-gatk gatk --java-options "-Xmx8g" HaplotypeCaller \
  -R ref.fa \
  -I sample.bam \
  -O sample.g.vcf.gz \
  -ERC GVCF
```

Run a local Spark tool:

```sh
taf-gatk gatk PrintReadsSpark \
  -I input.bam \
  -O output.bam \
  -- \
  --spark-runner LOCAL \
  --spark-master 'local[4]'
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
the in-container command. GATK tool names such as `HaplotypeCaller`, `Mutect2`,
and `GenotypeGVCFs` are subcommands of the upstream `gatk` launcher, not
standalone executables. The clearest and recommended form is therefore:

```sh
taf-gatk gatk HaplotypeCaller ...
taf-gatk gatk Mutect2 ...
taf-gatk gatk GenotypeGVCFs ...
```

The `--` separator is useful for option-leading arguments sent to the default
`gatk` command:

```sh
taf-gatk -- --help
taf-gatk -- --version
taf-gatk -- --list
```

The official image also exposes helper executables that Broad includes in the
GATK Docker runtime:

```sh
taf-gatk samtools --version
taf-gatk bcftools --version
taf-gatk bedtools --version
taf-gatk tabix --help
```

For normal TAFFISH workflows, prefer the dedicated TAFFISH apps for those tools
when they are separate workflow steps. They are kept inside this image because
they are part of Broad's official GATK Docker runtime and are useful for GATK
adjacent operations.

This README lists common usage patterns, not the full upstream manual. Use
upstream help for the complete tool list and option surface:

```sh
taf-gatk gatk --list
taf-gatk gatk ToolName --help
```

### GATK 4.7.0.0 update

This release upgrades HTSJDK to 5.0.0, Picard to 3.5.0, and GKL to 0.9.1.
Upstream highlights include CRAM 3.1 writing, the new experimental
`ConvertCountsToDepthFile` tool, GenotypeGVCFs somatic/DRAGEN SQ support,
HaplotypeCaller ALT-read weighting, Funcotator MANE fixes, and
SVConcordance/SVStratify improvements. Consult upstream help before using new
experimental or model-specific options in production.

### TAFFISH help

```sh
taf-gatk-v4.7.0.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/gatk/4.7.0.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

A reference sequence dictionary (`.dict`) and a FASTA index are distinct files. Many analyses also require BAM indexes or external reference datasets. GATK 4.7 writes CRAM 3.1 by default.

## Technical Details

Release: [v4.7.0.0-r1](https://github.com/taffish/gatk/tree/v4.7.0.0-r1) · [Package manifest](https://github.com/taffish/gatk/blob/9dd30c6d5c6b971249944db807d6372048226029/taffish.toml) · Image: `ghcr.io/taffish/gatk:4.7.0.0-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [GATK](https://gatk.broadinstitute.org/), the Genome
Analysis Toolkit 4 from the Broad Institute.

This repository packages upstream GATK 4.7.0.0 as a TAFFISH tool app. It uses
the official `broadinstitute/gatk:4.7.0.0` Docker image as the runtime base and
exposes the upstream `gatk` launcher through the versioned `taf-gatk` command.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install gatk
```

Install the exact release:

```sh
taf install gatk 4.7.0.0-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: gatk
command: taf-gatk
version: 4.7.0.0-r1
kind: tool
image: ghcr.io/taffish/gatk:4.7.0.0-r1
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile` using the official
`broadinstitute/gatk:4.7.0.0` image as the base. The upstream tag is pinned by
its official manifest digest in this app's Dockerfile.

This app intentionally keeps the official GATK runtime instead of rebuilding a
minimal Java-only image. GATK 4.7.0.0 requires Java 17, uses Python for the
`gatk` frontend and Python-based tools, and includes a Broad-maintained conda
environment with Python and R packages used by selected GATK tools and plotting
paths. The official image also includes `samtools`, `bcftools`, `bedtools`, and
`tabix`.

Those bundled tools and the roughly 4 GiB conda environment make the image
large, but removing them would create a lighter image with a less faithful GATK
command surface. A future `gatk-lite` or workflow-specific app could be useful
for a narrow Java-only subset, but this `gatk` package is intended to track the
official upstream Docker runtime.

The official upstream Docker tag is a single-architecture image. This TAFFISH
release therefore declares native support for:

```text
linux/amd64
```

For Docker and Podman, `src/main.taf` declares `--platform linux/amd64`, so
Apple Silicon or other arm64 hosts may run this image through amd64 emulation
without setting a global platform variable. That is a compatibility mode, not
native arm64 support:

```sh
TAFFISH_CONTAINER_BACKEND=docker \
taf-gatk gatk --version
```

```sh
TAFFISH_CONTAINER_BACKEND=podman \
taf-gatk gatk --version
```

Apptainer behavior depends on the host and available architecture support.

The TAFFISH metadata declares a Docker smoke check:

```text
exist: gatk, java, python, python3, R, Rscript, samtools, bcftools, bedtools, tabix
test:  gatk reports upstream version 4.7.0.0
test:  gatk --list includes representative tools such as HaplotypeCaller and Mutect2
test:  HaplotypeCaller help is available
test:  CreateSequenceDictionary works on a tiny reference FASTA
test:  IndexFeatureFile works on a tiny VCF
test:  PrintReads can round-trip a tiny synthetic BAM
test:  HaplotypeCaller can run on a tiny synthetic BAM and emit VCF
test:  ConvertCountsToDepthFile converts tiny counts to indexed depth evidence
test:  PrintReads writes CRAM 3.1 with the expected CRAM magic bytes
```

These smoke checks verify the container runtime, the 4.7.0.0 update surface,
and representative local GATK paths. They do not download reference bundles,
validate Best Practices scientific output, run cloud authentication paths, or
exercise external Spark, Dataproc, or large cohort workflows.

The source tree includes `scripts/dataproc-cluster-ui`, a host-side helper that
opens an external cluster UI through `gcloud`, SSH, and Chrome. The official
container has no Chrome executable, GUI entry point, exposed browser service,
or listening port; that helper is outside this CLI app's supported container
interface and is not a TAFFISH GUI surface.

Each smoke command is self-contained because the public index runs every
`[smoke].test` entry in a fresh temporary container. No smoke entry depends on
files created by an earlier entry.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: Apache-2.0.

### Upstream

- Source: <https://github.com/broadinstitute/gatk>
- Documentation: <https://gatk.broadinstitute.org/>
- Docker image: <https://hub.docker.com/r/broadinstitute/gatk>
- Release: <https://github.com/broadinstitute/gatk/releases/tag/4.7.0.0>
- Upstream license: Apache-2.0
- Citation: McKenna et al. 2010
- DOI: `10.1101/gr.107524.110`
- PMID: `20644199`

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
