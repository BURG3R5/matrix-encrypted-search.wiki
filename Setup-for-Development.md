# Requirements
- Python **3.9+**: [Windows](https://www.python.org/downloads/windows/), [MacOS](https://www.python.org/downloads/macos/), [Linux](https://www.linuxcapable.com/how-to-install-python-3-10-on-ubuntu-20-04/)
- Git

# Clone this repository
```bash
git clone https://github.com/BURG3R5/matrix-encrypted-search.git
# Or git clone git@github.com:BURG3R5/matrix-encrypted-search.git
cd matrix-encrypted-search
```

# Create and activate a virtual environment

### MacOS and Linux
```bash
python -m venv .venv  # Or, if your system contains both Python 2 and 3, use `python3`
source .venv/bin/activate
```

### Windows
```cmd
python -m venv .venv
.venv\Scripts\activate
```

# Install dependencies
```bash
pip install -r requirements.txt                    # Or, if your system contains both Python 2 and 3, use `pip3`
pip install -r requirements-dev.txt                # If you want to contribute to the library
pip install -r examples/requirements-examples.txt  # If you want to run the examples using matrix-nio
```

## Install pre-commit hooks (for developers)
```bash
pre-commit install
pre-commit run --all-files
```

# Download NLTK data
```bash
python -m nltk.downloader punkt stopwords
```

# Run unittests
```bash
python -m unittest
```