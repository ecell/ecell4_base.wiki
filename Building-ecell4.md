# Building Python Wheel (including C++ module)
## Requirements (C++)
* G++
* GSL
* Boost
* HDF5(C++)

## Requirements (Python)
* Cython
* Wheel

```shell
git clone git://github.com/ecell/ecell4
cd ecell4/python
python setup.py build_ext
python setup.py bdist_wheel
```

# Building C++ module
## Requirements
* G++
* GSL
* Boost
* HDF5(C++)
* cmake

```shell
git clone git://github.com/ecell/ecell4
cd ecell4/ecell4
cmake .
make
make install
```