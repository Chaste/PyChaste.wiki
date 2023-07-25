Clone Chaste
```
git clone --recursive https://github.com/Chaste/Chaste.git
```

Clone PyChaste into the Chaste projects directory
```
git clone --recursive https://github.com/Chaste/PyChaste.git Chaste/projects/PyChaste
```

Create a build folder and configure Chaste
```
mkdir -p Chaste/build
cd Chaste/build
cmake ..
```

Build PyChaste
```
make chaste_project_PyChaste -j4
make chaste_project_PyChaste_Python -j4
```

Install PyChaste
```
cd projects/PyChaste/python/chaste
pip install .
```