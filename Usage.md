RagTag Version: [v1.0.2](https://github.com/malonge/RagTag/releases/tag/v1.0.2)

RagTag offers multiple utilities for reference-guided genome assembly improvement. After [installing RagTag](https://github.com/malonge/RagTag/wiki/Installation), use the `ragtag.py` command to see a list and brief description of these utilities. 

```bash
Version: v1.0.2

usage: ragtag.py <command> [options]
    
    assembly improvement:
      correct         misassembly correction 
      scaffold        synteny scaffolding
      
    file utilities:
      agp2fasta       build a FASTA file from an AGP file
      agpcheck        check for valid AGP file format
      updategff       update gff intervals
      
    

    options:
      -c, --citation  
      -v, --version
```

Each utility is invoked with the `ragtag.py <command> [options]` syntax. Please refer to the Wiki for detailed documentation for the [`correct`](https://github.com/malonge/RagTag/wiki/Correction), [`scaffold`](https://github.com/malonge/RagTag/wiki/Scaffolding), [`updategff`](https://github.com/malonge/RagTag/wiki/Updating-GFFs) and [`agp2fasta`/`agpcheck`](https://github.com/malonge/RagTag/wiki/AGP-Utilities)utilities. 