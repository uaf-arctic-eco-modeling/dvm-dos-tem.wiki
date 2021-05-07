
In order to run larger regional areas, we utilize a computer cluster at UAF named Chinook. These instructions should roughly work for any cluster, but will include examples specific to Chinook. 

We require some packages to be built differently than the default provided packages (this may not be necessary on other clusters). After installation, add the required paths to the build system or environment setup script.

#### Boost 1.55  
```
$ ./bootstrap.sh --prefix=. --with-libraries=mpi  
$ ./b2 install
```

#### jsoncpp 0.5.0  
Build as instructed in the README (uses Scons)

#### lapack 3.8.0  
Build the lapack and lapacke libs with the default make.inc file, following the instructions in the README.

#### OpenMPI 4.1.0  
`
$ ./configure --prefix=/home/rarutter/custom_software/openmpi-4.1.0 --with-slurm
`

#### HDF5 1.8.19  
`
$ ./configure --enable-parallel CFLAGS=-fPIC
`  
As per notes May 2018, skipping make all check  
`
$ make install
`

#### NetCDF4 4.4.1.1  
```
$ CC=$HOME/custom_software/openmpi-4.1.0/bin/mpicc H5DIR=$HOME/custom_software/hdf5-1.8.19/hdf5 CPPFLAGS=-I${H5DIR}/include LDFLAGS=-L${H5DIR}/lib ./configure --enable-parallel-tests --prefix=$HOME/custom_software/netcdf-4.4.1.1/netcdf  
$ make install
```


After login remove the default loaded modules, then reload slurm and source the environment setup script:  
```
$ module purge  
$ module load slurm  
$ source env-setup-scripts/setup-env-for-chinook.sh  
```

For now, the chinook scripts require Python 2.7 while the general dvmdostem scripts require Python 3, so load whichever is needed.  
`$ module load lang/Python/2.7.12-pic-intel-2016`  
or  
`$ module load lang/Python/3.5.2-foss-2016b`

Due to space limitations, we break regional runs into ‘batches’, which are currently subsets of the region with a specified number of cells marked in the run mask. There are a few scripts in /scripts/chinook to help with splitting, running, and merging these regional runs.
