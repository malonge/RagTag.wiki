RagTag Version: [v2.0.0](https://github.com/malonge/RagTag/releases/tag/v2.0.0)

## Dependencies
- [Minimap2](https://github.com/lh3/minimap2), [Unimap](https://github.com/lh3/unimap), or [Nucmer](http://mummer.sourceforge.net/)
- Python 3 (with the following auto-installed packages)
    - numpy (developed and tested on 1.18.0)
    - intervaltree (3.1.0)
    - pysam (0.16.0.1)
    - networkx (2.5)

## Installation
To install, choose from the following options:

### conda
```bash
conda install -c bioconda ragtag
```

### pip
```bash
pip install RagTag
```

### from source
```bash
git clone https://github.com/malonge/RagTag
cd RagTag
python3 setup.py install
```