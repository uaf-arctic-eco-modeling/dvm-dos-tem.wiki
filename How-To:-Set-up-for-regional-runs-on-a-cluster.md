
In order to run larger regional areas, we utilize a computer cluster at UAF named Chinook. These instructions should roughly work for any cluster, but will include examples specific to Chinook. 

## Building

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

## Running

Due to space limitations, we break regional runs into ‘batches’, which are currently subsets of the region with a specified number of cells marked in the run mask. There are a few scripts in /scripts/chinook to help with splitting, running, and merging these regional runs.

#### Splitting
The batch splitting script pulls from the config/config.js file, so make sure that is set up before running.  
Active cells per batch is set in the splitting script itself - for a smaller regional run (50x50), we usually do 25 cells per batch.  
The scriptlet near the bottom of the script holds a few SLURM settings, including:
* Which email notifications to send
* The email address to send those notifications to
* A timeout limit, after which SLURM will kill the job

When you run the script it will create a subdirectory for each batch in the specified output directory. Each subdirectory will have a copy of the config.js file and customized run-mask.nc and slurm_runner.sh files.  
Check a few batches for the correct cells set in the mask, correct time on the run script, etc.

#### Running
By default the batch running script runs a set of batches from an inclusive range defined by values provided in the call.  
Example call to run batches 0-9:  
`
$ ./scripts/chinook/batch_run_on_chinook.sh /center1/AKINTMDL/[username]/20210302_example_run_50x50/ 0 9
`  
It can instead run a set of batches with indexes manually specified in an array if needed.

Manually set the number of concurrent batches (in this example ‘3’) to submit to the SLURM queue in the following statement:  
`
while [ $(squeue | grep -c [username]) -ge 3 ];
`

#### Merging
There are a few values at the beginning of the batch merging file that you will need to set:
* OUTPUT_DIR_PREFIX - The parent directory of the batch-run subdirectory
* OUTPUT_SPEC_PATH - The output_spec.csv file used for the run
* FINAL_DIR="${OUTPUT_DIR_PREFIX}/[subdirectory name for merged files]"
* mkdir -p "${OUTPUT_DIR_PREFIX}/[this should match the string provided to FINAL_DIR]"

This script will take quite a long time to run - several hours for a large regional run.  
If it produces an incomplete merged file for a variable or two, it can be re-run for a single variable.

