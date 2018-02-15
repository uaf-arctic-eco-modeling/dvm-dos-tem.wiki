Scons vs Make

Atlas
------
Some packages on Atlas are installed to user directories in order to have updated versions. Before attempting to build, run:  
`$ source env-setup-scripts/setup-env-for-atlas.sh`  
Following that, either make or scons should work as expected.

The following instructions and issues are specific to NetCDF 4.4.1.1 and HDF5 1.8.19.

```
$ wget ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-4.4.1.1.tar.gz
$ wget https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.8/hdf5-1.8.19/src/hdf5-1.8.19.tar.gz
```
Edit 2/14/18: Do not attempt to use 1.8.20 or 1.10.x yet. The prior complains about invalid options to make, and the latter introduces some file structure changes.

Extract to desired directories.

Configure and install HDF5, with parallel IO enabled. Since we are using OpenMPI, `make check` will fail. See [GitHub issue](https://github.com/Unidata/netcdf-c/issues/432)
```
$ CC=/usr/lib64/openmpi/bin/mpicc ./configure --enable-parallel CFLAGS=-fPIC
$ make install
```
Add the HDF5 library directory to LD_LIBRARY_PATH.
```
$ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/UA/rarutter/downloads/hdf5-1.8.19/hdf5/lib
```

Configure NetCDF. Replace the values for H5DIR as needed.
```
$CC=/usr/lib64/openmpi/bin/mpicc H5DIR=/home/UA/rarutter/downloads/hdf5-1.8.19/hdf5 CPPFLAGS=-I${H5DIR}/include LDFLAGS=-L${H5DIR}/lib ./configure --disable-shared --enable-parallel-tests
```
The parallel test file is missing an #include, so in order for `make check` to run successfully, add `#include "err_macros.h"` to h5_test/tst_h_par.c, directly after `#include <nc_tests.h>`. See [GitHub issue](https://github.com/Unidata/netcdf-c/issues/377)
```
$ make all check
$ make install
```

In the SConstruct file, add:
* HDF5 lib directory to platform_library_path
* NetCDF include directory to platform_include_path
* NetCDF library directory to platform_library_path
* curl to libs

