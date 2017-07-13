* [MPI](#MPI)  
* [OpenMP](#OpenMP)  


MPI  
------
Enable in the Makefile or SConstruct file:  
`USEMPI = True`

Run with `mpirun`:  
`mpirun -np 2 dvmdostem -l disabled -p 2 -e 2 -s 0`


OpenMP  
------
Enable in the Makefile or SConstruct file:   
`USEOMP = True`  

OpenMP does not require a special call.