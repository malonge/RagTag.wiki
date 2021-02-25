RagTag Version: [v1.1.1](https://github.com/malonge/RagTag/releases/tag/v1.1.1)

RagTag offers multiple utilities for reference-guided genome assembly improvement. After [installing RagTag](https://github.com/malonge/RagTag/wiki/Installation), use the `ragtag.py` command to see a list and brief description of these utilities. 

```
RagTag: Reference-guided scaffolding and misassembly correction.
Version: v1.1.1

usage: ragtag.py <command> [options]
    
    assembly improvement:
      correct         misassembly correction 
      scaffold        synteny scaffolding
      merge           scaffold merging
      
    file utilities:
      agp2fasta       build a FASTA file from an AGP file
      agpcheck        check for valid AGP file format
      updategff       update gff intervals
      asmstats        assembly statistics
      
    

    options:
      -c, --citation  
      -v, --version
```

Each utility is invoked with the `ragtag.py <command> [options]` syntax. Please refer to the Wiki for detailed documentation for the [`correct`](https://github.com/malonge/RagTag/wiki/Correction), [`scaffold`](https://github.com/malonge/RagTag/wiki/Scaffolding), [`merge`](https://github.com/malonge/RagTag/wiki/merge), [`updategff`](https://github.com/malonge/RagTag/wiki/Updating-GFFs) and [`agp2fasta`/`agpcheck`](https://github.com/malonge/RagTag/wiki/AGP-Utilities)utilities. 