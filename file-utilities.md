RagTag Version: [v2.0.0](https://github.com/malonge/RagTag/releases/tag/v2.0.0)

\* May 20, 2021 - details coming soon

## agp2fa
This utility builds sequence objects in FASTA format given an AGP file and components in FASTA format.

#### Usage

```
usage: ragtag.py agp2fa <scaffolds.agp> <components.fasta>

Build sequences in FASTA format from an AGP v2.1 file.

positional arguments:
  <scaffolds.agp>     AGP v2.1 file
  <components.fasta>  component FASTA file (can be uncompressed or bgzipped)

optional arguments:
  -h, --help          show this help message and exit
```

## agpcheck

This utility checks that the provided AGP files are properly formatted. While `agpcheck` performs the majority of necessary checks, one should additionally use the [NCBI AGP validation tool](https://www.ncbi.nlm.nih.gov/assembly/agp/AGP_Validation/) for a comprehensive validation.

#### Usage

```
usage: ragtag.py agpcheck <asm1.agp> [<asm2.agp> ... <asmN.agp>]

Check AGP v2.1 files for validity.

positional arguments:
  <asm1.agp> [<asm2.agp> ... <asmN.agp>]
                        AGP v2.1 files

optional arguments:
  -h, --help            show this help message and exit
```

If the file is invalid, an error message will be provided. Please see the [AGP specification](https://www.ncbi.nlm.nih.gov/assembly/agp/AGP_Specification/) to interpret the error messages. 

## asmstats
This utility provides simple assembly stats for a variety of assembly file formats. Supply >1 file for a table of stats.

#### Usage
```
usage: ragtag.py asmstats [options] <in.fa>|<in.fa.fai>|<in.fa.sizes>|<in.gfa>|<in.agp> [...]

Calculate assembly sequence stats.

positional arguments:
  <in.fa>|<in.fa.fai>|<in.fa.sizes>|<in.gfa>|<in.agp> [...]
                        assembly files (bgzipped or uncompressed for FASTA)

optional arguments:
  -h, --help            show this help message and exit
  -g INT                genome size for NGx [null]
```

## splitasm

## delta2paf
This utility converts a [delta](http://mummer.sourceforge.net/manual/#nucmer) file to a [PAF](https://github.com/lh3/miniasm/blob/master/PAF.md) file.

#### Usage
```
usage: ragtag_delta2paf.py [-h] <alns.delta>

Convert a Nucmer delta file to a PAF file.

positional arguments:
  <alns.delta>  delta file to convert.

optional arguments:
  -h, --help    show this help message and exit
```

## paf2delta
This utility converts a [PAF](https://github.com/lh3/miniasm/blob/master/PAF.md) file to a [delta](http://mummer.sourceforge.net/manual/#nucmer) file.

#### Usage
```
usage: ragtag_paf2delta.py [-h] [-r PATH] [-q PATH] <with-cg.paf>

Convert a PAF file to a Nucmer delta file. PAF file lines must have CIGAR strings ('-c' when using Minimap2)

positional arguments:
  <with-cg.paf>  PAF file to convert (gzip allowed).

optional arguments:
  -h, --help     show this help message and exit
  -r PATH        PATH to there reference fasta file
  -q PATH        PATH to there query fasta file
```

## updategff