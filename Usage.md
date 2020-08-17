RagTag Version: [v1.0.1](https://github.com/malonge/RagTag/releases/tag/v1.0.1)

RagTag offers multiple utilities for reference-guided genome assembly improvement. After [installing RagTag](https://github.com/malonge/RagTag/wiki/Installation), use the `ragtag.py` command to see a list and brief description of these utilities. 

```bash
Version: v1.0.1

usage: ragtag.py <command> [options]
    
    commands:
      correct         correct contig misassemblies 
      scaffold        scaffold contigs
      updategff       update gff intervals

    options:
      -c, --citation  
      -v, --version
```

Each utility is invoked with the `ragtag.py <command> [options]` syntax. Please refer to the Wiki for detailed documentation for the [`correct`](https://github.com/malonge/RagTag/wiki/Correction), [`scaffold`](https://github.com/malonge/RagTag/wiki/Scaffolding), and [`updategff`](https://github.com/malonge/RagTag/wiki/Updating-GFFs) utilities. 