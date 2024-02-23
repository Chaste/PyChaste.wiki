### Overview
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
To generate bindings, `cppwg` needs the Chaste C++ source code, configuration from the PyChaste source code, and C++ headers from releases of Chaste dependencies.

To install Chaste dependencies, see the guidance on https://chaste.github.io/docs/installguides. The source code for Chaste and PyChaste can be obtained from their respective git repositories:
```
git clone --recursive https://github.com/Chaste/Chaste.git
```

Clone PyChaste into the Chaste projects directory. PyChaste is set up as a Chaste user project which makes it straightforward for it to use Chaste's CMake configuraton and test system.
```
git clone --recursive https://github.com/Chaste/PyChaste.git /path/to/Chaste/projects/PyChaste
```

Create a build folder outside the Chaste source tree and generate the CMake configuration which, among other things, locates all dependencies and source paths.
```
mkdir build && cd build
cmake /path/to/Chaste
```

### Update the wrapper configuration 
Modify the configuration in `package_info.yaml` and add/remove classes for which wrappers should/should not be generated. For detailed guidance on the contents of `package_info.yaml`, see the documentation on [[package_info.yaml|structure-of-package_info.yaml]].

### Generate the wrappers
The CMake configuration for PyChaste contains rules for using `cppwg` to generate wrappers. To start the wrapper generation process, run:
```
make -j4 project_PyChaste_Python_Bindings
```

The code for the wrappers will be written to `PyChaste/dynamic/wrappers`.
For guidance on compiling the wrappers into a Python module, see the documentation on [building PyChaste from source](https://chaste.github.io/pychaste/installation#build-from-source).