RagTag Version: [v1.1.0](https://github.com/malonge/RagTag/releases/tag/v1.1.0)

Large structural misassemblies are common in draft eukaryotic genome assemblies. RagTag offers a correction module that uses a reference genome to identify and correct potential misassemblies in a query assembly. RagTag also provides the option to verify putative misassemblies by aligning reads (from the same genotype) to the query assembly and observing read coverage near misassembly break points. In all cases, sequence is never added or subtracted. Query sequences are only broken at points of putative misassembly.

## Usage

```
RagTag: Reference-guided scaffolding and misassembly correction.
Version: v1.1.0

usage: ragtag.py <command> [options]
    
    assembly improvement:
      correct         misassembly correction 
      scaffold        synteny scaffolding
      merge           scaffold merging
      
    file utilities:
      agp2fasta       build a FASTA file from an AGP file
      agpcheck        check for valid AGP file format
      updategff       update gff intervals
      
    

    options:
      -c, --citation  
      -v, --version
(base) [alonge@bamdev1 00_trim]$ ragtag.py correct
usage: ragtag.py correct <reference.fa> <query.fa>

Reference-guided misassembly correction

positional arguments:
  <reference.fa>        reference fasta file (uncompressed or bgzipped)
  <query.fa>            query fasta file (uncompressed or bgzipped)

optional arguments:
  -h, --help            show this help message and exit

correction options:
  -f INT                minimum unique alignment length [1000]
  --remove-small        remove unique alignments shorter than -f
  -q INT                minimum mapq (NA for Nucmer alignments) [10]
  -d INT                alignment merge distance [100000]
  -b INT                minimum break distance from contig ends [5000]
  -e <exclude.txt>      list of reference headers to ignore [null]
  -j <skip.txt>         list of query headers to leave uncorrected [null]
  --inter               only break misassemblies between reference sequences
  --intra               only break misassemblies within reference sequences
  --gff <features.gff>  don't break sequences within gff intervals [null]

input/output options:
  -o PATH               output directory [./ragtag_output]
  -w                    overwrite intermediate files
  -u                    add suffix to unaltered sequence headers

mapping options:
  -t INT                number of minimap2 threads [1]
  --aligner PATH        whole genome aligner executable ('nucmer' or 'minimap2') [minimap2]
  --mm2-params STR      space delimited minimap2 whole genome alignment parameters ['-x asm5']
  --nucmer-params STR   space delimted nucmer whole genome alignment parameters ['-l 100 -c 500']

validation options:
  --read-aligner PATH   read aligner executable (only 'minimap2' is allowed) [minimap2]
  -R <reads.fasta>      validation reads (uncompressed or gzipped) [null]
  -F <reads.fofn>       same as '-R', but a list of files [null]
  -T STR                read type. 'sr' and 'corr' accepted for short reads and error corrected long-reads, respectively [null]
  -v INT                coverage validation window size [10000]
  --max-cov INT         break sequences at regions at or above this coverage level [AUTO]
  --min-cov INT         break sequences at regions at or below this coverage level [AUTO]
```

### correction options
The "correction options" are similar to the "scaffolding options" in the [scaffolding module](https://github.com/malonge/RagTag/wiki/Scaffolding). One can also direct RagTag to only break misassemblies between (`--inter`, query maps to >1 reference sequence) or within (`--intra`, query maps discordantly to 1 reference sequence) reference sequences. If one has annotations associated with the query assembly, provide them with the `--gff` option to ensure that the query assembly is never broken within annotation intervals. `-gff` allows users to update GFF coordinates with respect to the new broken assembly using [updategff](https://github.com/malonge/RagTag/wiki/Updating-GFFs). 

### input/output options
The "input/output options" are the same as those of the [scaffolding module](https://github.com/malonge/RagTag/wiki/Scaffolding).

### mapping options
The "mapping options" are the same as those of the [scaffolding module](https://github.com/malonge/RagTag/wiki/Scaffolding). These refer to the whole genome mapping options, whereas read mapping options are covered next in [validation options](https://github.com/malonge/RagTag/wiki/Correction#validation-options).

### validation options
Use these validation options to verify putative misassemblies by querying read coverage near misassembly break points. Without validation, the module will break at any point of reference discordance as defined by the ["correction options"](https://github.com/malonge/RagTag/wiki/Correction#correction-options). With validation, RagTag maps reads to the query assembly and verifies putative break points if they are near regions of exceptionally low or high coverage. The reads (`-R`/`-F`) used for validation should come from the same genotype as the query assembly to ensure that coverage abnormalities don't arise from true biological variation. Currently, RagTag correction only accepts short reads or error-corrected long reads (`-T`). If one has newer accurate ONT long read data, you could try using those as "error-corrected long reads", though I have not tested this myself.

One can adjust the sensitivity of misassembly validation to reduce false positives. `-v` specifies the window around the putative misassembly break point that RagTag examines for exceptionally low or high read coverage. The larger this window size, the more likely it is to find an unrelated coverage abnormality. One can also define low/high coverage thresholds with `--max-cov` and `--min-cov`.

Currently, RagTag can only use [minimap2](https://github.com/lh3/minimap2) for read alignment. If you don't have the minimap2 executable in your PATH, you can specify the path with `--read-aligner`.

## Output
All output is in `ragtag_output`, or whichever directory `-o` specifies.

**{query_prefix}.corrected.fasta**

>The corrected query assembly in FASTA format.

**ragtag.correction.agp**

> The [AGP](https://www.ncbi.nlm.nih.gov/assembly/agp/AGP_Specification/) file defining the exact coordinates of query sequence breaks. This AGP file, along with **{query_prefix}.corrected.fasta**, contains all the information needed to perfectly reconstruct the original query assembly.
>
> The "object" AGP field represents the original query sequences, while the "component" AGP field represents the broken query subsequences. If a query sequence was not broken, it will be represented as a single AGP line where the object and query share the same original sequence header. Some programs/databases don't like when the component and object are the same, so use the `-u` option to make the object header distinct from the component header (will also be reflected in the FASTA file), even though they represent the same sequence.
>
> If `-gff` was used during correction, use this AGP file to [update the GFF coordinates](https://github.com/malonge/RagTag/wiki/Updating-GFFs) to refer to the new broken query assembly. 


## Misassemblies vs. True Variation
Reference-guided misassembly signatures are sometimes caused by true biological structural variation if the reference and query assemblies represent distinct genotypes (or haplotypes). The read validation feature should help to avoid some of these misassembly false positives, and the validation sensitivity can be tuned with [command line parameters](https://github.com/malonge/RagTag/wiki/Correction#validation-options). However, it is ultimately up to the discretion of the user to decide if misassembly correction is appropriate. One should validate all RagTag results with independent data (usually physical, optical, or genetic maps), when possible.