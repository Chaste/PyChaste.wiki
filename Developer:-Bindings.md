PyChaste uses the [cppwg]( https://github.com/Chaste/cppwg.git) tool to generate wrapper code. This relies on configuration provided in the `package_info.yaml` file. The guidance below describes the process of using `cppwg` to generate wrappers for PyChaste.

### Setup cppwg
The `cppwg` tool needs `castxml` and `pygccxml` to parse C++ source code and extract the class declarations and function declarations for which wrappers will be generated. It also needs `pyyaml` to parse the configuration in `package_info.yaml`. To install the required dependencies:  
```
sudo apt-get install castxml
pip install pygccxml pyyaml
```

Clone the `cppwg` repository, which contains Python code that reads the yaml configuration, parses C++ declarations and generates the corresponding pybind11 wrappers.
```
git clone --recursive https://github.com/Chaste/cppwg.git
```

Add the path to the `cppwg` directory to the `PYTHONPATH` environment variable. This allows Python to import `cppwg` as a module:
```
export PYTHONPATH="/path/to/cppwg:${PYTHONPATH}"
```

### Setup Chaste and PyChaste
To generate bindings, `cppwg` needs the Chaste C++ source code, configuration from the PyChaste source code, and C++ headers from development releases of Chaste dependencies.

To install Chaste dependencies, see the guidance on https://chaste.github.io/docs/installguides/.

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