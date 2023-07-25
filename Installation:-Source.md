* Install Chaste dependencies. See https://chaste.github.io for detailed guidance.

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

* Build PyChaste
```
make chaste_project_PyChaste -j4
make chaste_project_PyChaste_Python -j4
```

* Install PyChaste
```
cd projects/PyChaste/python/chaste
pip install .
```