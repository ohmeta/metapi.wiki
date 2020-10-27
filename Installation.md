# Using mamba
```
mamba install -c bioconda mamba
```

# Using pip
```
pip install -U metapi
```

# From source and build
```
git clone https://github.com/ohmeta/metapi
cd metapi
python3 setup.py sdist bdist_wheel
python3 setup.py install
```

# From source and export
```
git clone https://github.com/ohmeta/metapi
echo "export PYTHONPATH=/path/to/metapi" >> ~/.bashrc
# using /path/to/metapi/metapi/corer.py to run metapi
```