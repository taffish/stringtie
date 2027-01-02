# StringTie

StringTie reconstructs transcripts and estimates their abundance from coordinate-sorted RNA-seq alignments.

StringTie is developed by the [StringTie project](https://ccb.jhu.edu/software/stringtie/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `stringtie` · `3.0.3-r2`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/stringtie/3.0.3-r2/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/stringtie) and [GHCR](https://github.com/taffish/stringtie/pkgs/container/stringtie).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**StringTie 3.0.3** provides `stringtie` for transcript assembly and quantification from coordinate-sorted alignments. Select `prepDE.py3` after the launcher for count matrices. The alias `prepDE.py` runs the same Python 3 script. This Linux amd64 image excludes read aligners, SAMtools and the optional SuperReads module.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install stringtie 3.0.3-r2
```

## Quick Start

Supply coordinate-sorted `sample.sorted.bam`. Reserve a new output filename.

```sh
taf-stringtie-v3.0.3-r2 -p 8 -o sample.gtf sample.sorted.bam
```

Inspect the transcripts in `sample.gtf`.

## Usage

TAFFISH wrapper help:

```sh
taf-stringtie --help
taf-stringtie --version
taf-stringtie --compile
```

Upstream StringTie help and version:

```sh
taf-stringtie -- -h
taf-stringtie -- --version
taf-stringtie stringtie --version
```

Assemble transcripts from a coordinate-sorted BAM:

```sh
taf-stringtie -p 8 -o sample.gtf sample.sorted.bam
```

Use a guide annotation:

```sh
taf-stringtie -p 8 -G reference.gtf -o sample.guided.gtf sample.sorted.bam
```

Estimate expression against a guide annotation:

```sh
taf-stringtie -e -B -G reference.gtf -o ballgown/sample.gtf sample.sorted.bam
taf-stringtie prepDE.py3 -i samples.txt
```

Long-read, mixed-read, nascent-aware, and merge examples:

```sh
taf-stringtie -L -o long.gtf long.sorted.bam
taf-stringtie --mix -o mix.gtf short.sorted.bam long.sorted.bam
taf-stringtie -N -G reference.gtf -o total-rna.mature.gtf sample.sorted.bam
taf-stringtie --nasc -G reference.gtf -o total-rna.with-nascent.gtf sample.sorted.bam
taf-stringtie --merge -G reference.gtf -o merged.gtf gtf_list.txt
```

### Wrapper Semantics

`taf-stringtie` defaults to the upstream `stringtie` command. Because StringTie
uses option-led arguments, common calls such as `taf-stringtie -o out.gtf
input.bam` are passed directly to StringTie.

Command mode remains enabled. If the first argument is another executable name,
TAFFISH runs that command in the same container:

```sh
taf-stringtie stringtie --version
taf-stringtie prepDE.py3 -h
taf-stringtie prepDE.py -h
```

The historical `prepDE.py` command name is provided as a symlink to the
Python 3-compatible `prepDE.py3`, because upstream's original `prepDE.py`
script has a Python 2 shebang and Python 2 is not included in Debian 12.

### TAFFISH help

```sh
taf-stringtie-v3.0.3-r2 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/stringtie/3.0.3-r2/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Input And Output

StringTie expects coordinate-sorted SAM, BAM, or CRAM alignments from RNA-seq
read mapping. Spliced short-read alignments generally need `XS` strand tags;
long-read alignments from minimap2 can use `ts` tags. CRAM input can use
`--ref` or `--cram-ref` to provide the reference FASTA.

Typical outputs are GTF files containing assembled transcripts and expression
attributes such as coverage, FPKM, and TPM. With `-A`, StringTie writes gene
abundance tables. With `-B` or `-b`, it writes Ballgown table files. With
`-e -G`, `prepDE.py3` can convert StringTie GTF outputs into gene and
transcript count matrices.

## Technical Details

Release: [v3.0.3-r2](https://github.com/taffish/stringtie/tree/v3.0.3-r2) · [Package manifest](https://github.com/taffish/stringtie/blob/4d5f430ca8581d7cc2c44a2cdcf250a4afa31dcf/taffish.toml) · Image: `ghcr.io/taffish/stringtie:3.0.3-r2`

<details>
<summary>Package overview</summary>

TAFFISH app for [StringTie](https://ccb.jhu.edu/software/stringtie/), a
transcript assembly and quantification tool for RNA-seq alignments.

</details>

<details>
<summary>Package Identity</summary>

- name: `stringtie`
- command: `taf-stringtie`
- version: `3.0.3-r2`
- kind: `tool`
- image: `ghcr.io/taffish/stringtie:3.0.3-r2`
- upstream: StringTie `3.0.3`
- runtime version: `3.0.3`
- default command: `stringtie`
- native platforms: `linux/amd64`

This app builds StringTie from the official `stringtie-3.0.3.offline.tar.gz`
source package, which includes the upstream test data and bundled build-time
source dependencies. The main `stringtie` binary and the Python 3-compatible
`prepDE.py3` helper are installed in `PATH`.

</details>

<details>
<summary>Installation notes and alternatives</summary>

```sh
taf install stringtie
```

</details>

<details>
<summary>Runtime Contents</summary>

The Dockerfile verifies this upstream archive checksum:

```text
stringtie-3.0.3.offline.tar.gz
884bc6523c4af0d7b05518db5bbcf38e39d1804be9b3f8ee01d7078712b1262a
```

Installed runtime commands include:

- `stringtie`
- `prepDE.py3`
- `prepDE.py` as a compatibility symlink to `prepDE.py3`
- `python3`, `bash`, and `diff`

The image also keeps the upstream StringTie test data under:

```text
/opt/stringtie/tests
```

The `stringtie` binary is built with upstream's bundled HTSlib-related source
components from the offline package. Runtime dynamic dependencies are kept
small and include `libstdc++6` and `zlib1g`.

</details>

<details>
<summary>Platform Notes</summary>

This release is a native `linux/amd64` package. The upstream offline build
currently drives bundled HTSlib with x86-specific compiler flags such as
`-msse4.1`, `-mssse3`, and `-mpopcnt`, so native `linux/arm64` builds are not
declared for this app.

The TAFFISH wrapper embeds Docker and Podman `--platform linux/amd64` runtime
arguments. On an arm64 host with Docker or Podman emulation configured, normal
TAFFISH calls still run the amd64 image through container emulation. This is
not the same as native arm64 support. Apptainer compatibility depends on the
host and image execution setup.

</details>

<details>
<summary>Boundaries</summary>

This core StringTie app does not bundle read aligners or preprocessing tools
such as HISAT2, STAR, minimap2, GMAP, or samtools. Those tools can be run as
separate TAFFISH apps before StringTie. StringTie itself does not call them
during normal assembly or quantification.

The optional upstream `SuperReads_RNA` module is not built or exposed in this
core image. That module has its own installation path and runtime dependencies
including Python, Perl, HISAT2, GMAP, and samtools; it is better handled as a
separate app or flow if needed.

The smoke tests validate representative local runs on upstream test BAM/GFF
fixtures. They do not replace full biological validation on large RNA-seq
projects, remote CRAM/URL access testing, or aligner/index preparation.

</details>

<details>
<summary>Smoke Coverage</summary>

Smoke tests cover:

- version binding and dynamic-library checks
- upstream help for `--merge`, `--mix`, and nascent-aware options
- `prepDE.py3` and the compatibility `prepDE.py` name
- short-read assembly
- long-read guided assembly
- mixed-read and nascent-aware modes
- transcript merge mode
- expression-only/Ballgown output and `prepDE.py3` count-matrix generation

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT with bundled third-party source components in the offline package.

### License Boundary

The TAFFISH app packaging files are licensed under Apache-2.0. The packaged upstream StringTie software is covered by: MIT with bundled third-party source components in the offline package. Bundled third-party components, datasets, models, and external resources keep their own license terms.

StringTie is released under the MIT License. The offline source package also
contains bundled third-party source components used during compilation; see
the upstream package for their notices.

Please cite the relevant StringTie publications:

- Pertea et al. 2015, Nature Biotechnology. DOI: `10.1038/nbt.3122`;
  PMID: `25690850`
- Pertea et al. 2016, Nature Protocols. DOI: `10.1038/nprot.2016.095`;
  PMID: `27560171`
- Kovaka et al. 2019, Genome Biology. DOI: `10.1186/s13059-019-1910-1`;
  PMID: `31842956`
- Shumate et al. 2022, PLOS Computational Biology.
  DOI: `10.1371/journal.pcbi.1009730`; PMID: `35793599`
- Shinder et al. 2025, StringTie 3 preprint.
  DOI: `10.1101/2025.05.21.655404`

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
