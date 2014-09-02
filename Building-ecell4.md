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

### Mac OS X

```shell
brew install gsl boost hub
brew install homebrew/science/hdf5 --enable-cxx

wget https://bootstrap.pypa.io/get-pip.py
python get-pip.py --user
pip install cython --user
pip install setuptools --user
hub clone ecell/ecell4
cp ecell4/ecell4/core/config.h.win32 ecell4/ecell4/core/config.h
sed -i -e "s/#define WIN32_MSC 1//g" ecell4/ecell4/core/config.h
cd ecell4/python
python setup.py build_ext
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
