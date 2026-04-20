## Prerequisites
Seqwin builds from source with `pip` using the `scikit-build-core` build backend and CMake. 

Supported platforms: Linux, macOS, Windows. 

**You need installed locally**
- Python 3.10+ with `pip`
- A C++17 compiler toolchain

**Build tools used during installation**
- CMake 3.18+
- Ninja 1.10+ (or `make`, where supported)

If suitable local versions are not available, these tools may be downloaded automatically during installation. 

**Downloaded automatically during installation**
- `scikit-build-core`
- `pybind11`
- `zlib`

## Installation

```bash
git clone https://github.com/treangenlab/Seqwin.git
cd Seqwin
python -m pip install --upgrade pip
python -m pip install . -v
```

**Optional non-Python dependencies**
- Mash
- NCBI BLAST+
- NCBI Datasets CLI

## Verify the installation
Run a few quick checks after installation:
```bash
seqwin --help
python -c "import seqwin; print(seqwin.__version__)"
python -c "from seqwin.btllib import indexlr; print(indexlr.__name__)"
```

## Run the integration test
From the repository root:
```bash
python test/run_test.py
```
This test downloads a small release dataset, runs Seqwin, and checks that the generated `seqwin-out/signatures.fasta` matches the expected output. 
