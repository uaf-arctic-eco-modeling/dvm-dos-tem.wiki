The computer in IAB 418 has been setup with a fresh installation of Ubuntu 16.04 (07-01-2019). Hopefully all the packages have been installed and everything will work, if not, contact Tobey or Ruth!

* User 'jclein'
* The source code for the model has been cloned into a folder on the Desktop
* The input data catalog is in `/data/mirrors/atlas/dvmdostem-input-catalog`

# General workflow

1. Sign in, open a terminal, and `cd ~/Desktop`
2. Run the setup script, giving it the name of your new working directory and (optionally) a path to the input data you'd like to use, e.g.:
```
jclein@dvmdostem-Inspiron-560:~/Desktop$ ./dvm-dos-tem/scripts/setup_working_directory.py --input-data-path /data/mirrors/atlas/dvmdostem-input-catalog/cru-ts40_ar5_rcp85_mri-cgcm3_Kougarok_10x10/ TEST_1
```
3. Change into your new directory (TEST_1 in this case)
4. Notice that there is a `config/config.js` file and a `run-mask.nc` file.
5. Notice that the paths have been set as you specified in the config.js file and that the output, parameters and run-mask.nc file paths are all relative to the current location!
6. Notice the location for the "caldata_tree_loc" setting. You may need this later in order to get the calibration-viewer.py to look in the correct location for the json files!
7. You may want to adjust the output_spec.csv file (only for NetCDF outputs) or turn on/off the NetCDF outputs in the config.js file.
8. You will likely need to adjust the run mask! Something like this:
```
jclein@dvmdostem-Inspiron-560:~/Desktop/TEST_1$ ../dvm-dos-tem/scripts/runmask-util.py --reset --yx 0 0 run-mask.nc 
Setting all pixels in runmask to '0' (OFF).
Turning pixel(y,x) (0,0) to '1', (ON).
```
9. Run the model, e.g.:
```
jclein@dvmdostem-Inspiron-560:~/Desktop/TEST_1$ ../dvm-dos-tem/dvmdostem -c
Setting up logging...
[warn] [] Argument validation/verification NOT fully implemented yet!
[err] [PRE-RUN->Y] y: 0 x: 0 Year: 0
[err] [PRE-RUN->Y] y: 0 x: 0 Year: 1
[err] [PRE-RUN->Y] y: 0 x: 0 Year: 2
[err] [PRE-RUN->Y] y: 0 x: 0 Year: 3
...
```
Hit Ctrl+C to send the interrupt signal and pause the model.

10. Open second terminal window, sign in, and change into your new working directory (TEST_1 in this case).
11. Run the `calibration-viewer.py`; you will need to use the option that lets you specify the path to the json files noted above, e.g.:
```
jclein@dvmdostem-Inspiron-560:~/Desktop/TEST_1$ ../dvm-dos-tem/calibration/calibration-viewer.py --data-path /tmp/TEST_1/dvmdostem/ --no-blit
```
> NOTE: You'll have to add `dvmdostem` to the `--data-path` argument for the calibration-viewer.py. Sorry about this!

> NOTE: There is a new option `--no-blit` which you will likely need for the plots to update appropriately!