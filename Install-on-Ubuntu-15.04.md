#Install on Ubuntu 15.04

First, install Vigra https://github.com/saalfeldlab/vigra/wiki/Home

Clone repository

    git clone ...

Start cmake gui

    cmake-gui .

Leave build path and set

    BUILD_PYTHON_WRAPPER=true
    CMAKE_INSTALL_PREFIX=/home/saalfeld/packages/opengm
    HDF5_CORE_LIBRARY=/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5.so
    HDF5/usr/lib/x86_64-linux-gnu/libhdf5_cpp.so
    HDF5_HL_LIBRARY=/usr/lib/x86_64-linux-gnu/libhdf5_hl_cpp.so
    HDF5_INCLUDE_DIR=/usr/include/hdf5/serial/
    OPENGM_PYTHON_MODULE_INSTALL_DIR=/home/saalfeld/packages/python2.7
    PYTHON_NUMPY_INCLUDE_DIR=/usr/include
    VIGRA_IMPEX_LIBRARY=/home/saalfeld/packages/vigra/lib/libvigraimpex.so
    VIGRA_INCLUDE_DIR=/home/saalfeld/packages/vigra/include
    WITH_BLOSSOMS=true
    WITH_BOOST=true
    WITH_HDF5=true
    WITH_PLANARITY=true
    WITH_QPBO=true

Then configure, generate Makefiles and

    make all install