### Overview
PyChaste uses the [cppwg]( https://github.com/Chaste/cppwg.git) package to generate [Pybind11](https://pybind11.readthedocs.io/en/stable/) wrappers around Chaste classes. The cppwg package reads an input `package_info.yaml` configuration file to determine which classes to wrap. The guidance below describes how to `cppwg` to generate PyChaste wrappers.

### Setup cppwg
See the [cppwg]( https://github.com/Chaste/cppwg.git) repository for setup instructions.

### Setup Chaste and PyChaste
To generate bindings, `cppwg` needs the C++ headers from Chaste and its dependencies. See the [Chaste install guides](https://chaste.github.io/docs/installguides) for instructions on installing Chaste dependencies.

Get the source code for Chaste and PyChaste:

```sh
git clone --recursive https://github.com/Chaste/Chaste.git
git clone --recursive https://github.com/Chaste/PyChaste.git Chaste/projects/PyChaste
```

Configure Chaste and PyChaste:

```sh
cd Chaste
mkdir build
cd build
cmake ..
```

### Update the wrapper configuration 
Modify the configuration in `package_info.yaml` to add new classes to be wrapped. See [[package_info.yaml|structure-of-package_info.yaml]] for more details.

### Generate the wrappers
The following calls `cppwg` to generate the wrappers:

```sh
make project_PyChaste_Python_Bindings
```

The wrappers will be written to `PyChaste/dynamic/wrappers`.

### Compiling the wrappers

For a guide on compiling the wrappers into a Python module, see [Building PyChaste from Source](https://chaste.github.io/pychaste/installation#build-from-source).