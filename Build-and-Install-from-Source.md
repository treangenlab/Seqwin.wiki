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

**Verify the installation**
```bash
seqwin --help
python -c "import seqwin; print(seqwin.__version__)"
python -c "from seqwin.btllib import indexlr; print(indexlr.__name__)"
```

**Optional non-Python dependencies**
- Mash
- NCBI BLAST+
- NCBI Datasets CLI

Install these separately only if you need workflows that depend on them. 

## Testing
Run tests from the repository root. Optional non-Python dependencies are not required. 

**Run the smoke test suite**
```bash
python -m pip install pytest
pytest -q tests/smoke
```

**Run the integration test**
```bash
python tests/run_example.py
```
This test downloads a small release dataset, runs Seqwin, and checks that the generated `seqwin-out/signatures.fasta` matches the expected output. 
