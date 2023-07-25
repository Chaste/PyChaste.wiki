* Install Chaste dependencies. See https://chaste.github.io/ for detailed guidance.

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

* Update `PyChaste/dynamic/wrapper_generators/package_info.yaml`. See [[Package Info Yaml|Developer:-Package-Info-Yaml]] for detailed guidance.

* Generate wrappers
```
make -j4 project_PyChaste_Python_Bindings
```

* Wrappers will be created in `PyChaste/dynamic/wrappers`.