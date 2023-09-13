PyChaste uses the [cppwg]( https://github.com/Chaste/cppwg.git) tool to generate wrapper code. This relies on the configuration provided in the `package_info.yaml` file. The guidance below describes the process of using `cppwg` to generate wrappers for PyChaste.

### Setup CPPWG
* Install CPPWG dependencies
```
sudo apt-get install castxml
pip install pygccxml pyyaml
```

* Clone CPPWG
```
git clone --recursive https://github.com/Chaste/cppwg.git
```

* Add CPPWG to the `PYTHONPATH`
```
export PYTHONPATH="$(pwd)/cppwg:${PYTHONPATH}"
```

### Setup Chaste and PyChaste
* Install Chaste dependencies. See https://chaste.github.io/ for detailed guidance.

* Clone Chaste
```
git clone --recursive https://github.com/Chaste/Chaste.git
```

* Clone PyChaste into the Chaste projects directory
```
git clone --recursive https://github.com/Chaste/PyChaste.git Chaste/projects/PyChaste
```

* Create a build folder and configure Chaste
```
cd Chaste
mkdir build
cd build
cmake ..
```

### Wrapper generation
* Update the wrapper configuration in `PyChaste/dynamic/wrapper_generators/package_info.yaml`. See [[Package Info Yaml|Developer:-Package-Info-Yaml]] for detailed guidance.

* Generate the wrappers:
```
make -j4 project_PyChaste_Python_Bindings
```

* The wrapper code will be written to `PyChaste/dynamic/wrappers`.