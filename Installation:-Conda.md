`mamba` can speed up the PyChaste `conda` installation significantly. In the steps below, `conda` can be used if `mamba` is not installed, but this is not recommended. See the [mamba docs](https://mamba.readthedocs.io) for detailed guidance on how to install `mamba`. 

* To install PyChaste in a new `conda` environment (e.g. `pychaste_env`):

```
mamba create -n pychaste_env -c pychaste -c conda-forge -c bioconda chaste
conda activate pychaste_env
```

* To install PyChaste in the current `conda` environment:
```
mamba install -c pychaste -c conda-forge -c bioconda chaste
```