RagTag Version: [v1.1.0](https://github.com/malonge/RagTag/releases/tag/v1.1.0)

## Dependencies
- [Minimap2](https://github.com/lh3/minimap2) or [Nucmer](http://mummer.sourceforge.net/)
- Python (>=3.6), along with the following auto-installed packages
    - numpy (>=1.16.1)
    - intervaltree (>=2.1.0)
    - pysam (>=0.15.2)
    - networkx (>=2.5)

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