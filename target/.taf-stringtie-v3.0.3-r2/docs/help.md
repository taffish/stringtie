taf-stringtie 3.0.3-r2

StringTie assembles and quantifies RNA-seq transcripts from coordinate-sorted
SAM/BAM/CRAM alignments. This app defaults to upstream stringtie and also
includes the Python 3 prepDE helper.

Usage:
  taf-stringtie [-h | --help]
  taf-stringtie [-v | --version]
  taf-stringtie [STRINGTIE_OPTIONS...] <alignments.bam>
  taf-stringtie -- [STRINGTIE_ARGS...]
  taf-stringtie COMMAND [ARGS...]
  taf-stringtie --compile [ARGS...]

Wrapper options:
  -h, --help       Show this TAFFISH app help
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Stop wrapper option parsing and pass following args to
                   stringtie

Default upstream command:
  taf-stringtie -- -h
  taf-stringtie -- --version
  taf-stringtie -p 8 -o sample.gtf sample.sorted.bam

Command mode:
  taf-stringtie stringtie --version
  taf-stringtie prepDE.py3 -h
  taf-stringtie prepDE.py -h

Common workflows:
  taf-stringtie -p 8 -o sample.gtf sample.sorted.bam
  taf-stringtie -p 8 -G reference.gtf -o guided.gtf sample.sorted.bam
  taf-stringtie -e -B -G reference.gtf -o ballgown/sample.gtf sample.sorted.bam
  taf-stringtie prepDE.py3 -i samples.txt
  taf-stringtie -L -o long.gtf long.sorted.bam
  taf-stringtie --mix -o mix.gtf short.sorted.bam long.sorted.bam
  taf-stringtie -N -G reference.gtf -o mature.gtf total-rna.sorted.bam
  taf-stringtie --nasc -G reference.gtf -o with-nascent.gtf total-rna.sorted.bam
  taf-stringtie --merge -G reference.gtf -o merged.gtf gtf_list.txt

Common options:
  -p INT          Threads to use
  -o FILE         Output GTF path; stdout if omitted
  -G GTF/GFF      Reference annotation to guide assembly or expression mode
  -e              Estimate expression only for reference transcripts
  -B              Write Ballgown tables beside the output GTF
  -b DIR          Write Ballgown tables under DIR
  -A FILE         Gene abundance output
  -L              Long-read mode
  --mix           Short-read BAM first, long-read BAM second
  -N              Nascent-aware assembly, mature transcripts in primary output
  --nasc          Nascent-aware assembly and retain nascent transcript records
  --merge         Merge multiple GTF files into a non-redundant transcript set
  --ref FILE      Reference FASTA for CRAM input

Inputs:
  StringTie expects RNA-seq alignments sorted by genomic coordinate. Short-read
  spliced alignments usually need XS strand tags. Long-read minimap2 splice
  alignments can use ts tags. Sort and alignment preparation are external
  steps; this app does not bundle samtools or read aligners.

Outputs:
  Typical runs write GTF transcript models with cov, FPKM, and TPM attributes.
  -A writes gene abundance tables. -B/-b writes Ballgown tables. prepDE.py3
  converts StringTie -e -G outputs into gene and transcript count matrices.

Packaged commands:
  stringtie, prepDE.py3, prepDE.py, python3, bash, diff.

Notes:
  The historical prepDE.py command name points to the Python 3-compatible
  prepDE.py3 script in this container. The upstream Python 2-only script is
  not exposed as a separate runtime command.

Platform:
  Native image builds are linux/amd64 only. The wrapper embeds Docker/Podman
  --platform linux/amd64 so arm64 hosts with container emulation can run the
  amd64 image. This is not native linux/arm64 support.

License:
  TAFFISH app packaging: Apache-2.0.
  Upstream software: MIT with bundled third-party source components in the offline package.
  Bundled components, data, models, and external resources keep their
  own license terms.

Boundaries:
  This core image does not bundle HISAT2, STAR, minimap2, GMAP, samtools, or
  the optional upstream SuperReads_RNA module. Large project validation,
  aligner/index preparation, and remote CRAM/URL access are outside smoke
  tests.
