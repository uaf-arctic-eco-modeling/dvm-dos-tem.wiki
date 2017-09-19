* [New I/O Overview](#new-io-overview)  
 * [Process](#Process)  
* [Inputs](#inputs)  
* [Outputs](#outputs)  
 * [Calibration JSON](#calibration-json)  
 * [Extrapolation NetCDF](#extrapolation-netcdf)

NEW I/O Overview
---------------------------

We are in the process of re-working the I/O format for dvmdostem.
The reasons for the redesigning the format are:

 * reduce pre- and post-processing effort
 * use standard tools for viewing NetCDF
 * use standard tools for pre- and post-processing

> Note: We think the reason for the old structure was to reduce the space
needed to store the data. This was done by "indexing" all the pixels in the 
IEM domain that have data. December 2014, we did a test that showed that the
compression available with the NetCDF format would allow us to get acceptable
sizes without having to change formats.

[[images/dvmdostem-new-inputs-overview.png]]

Process
-------

We currently have a scripted process for building `dvmdostem` input data
from tifs provided by SNAP (for the IEM project). 

* Start by collecting all the data you need from SNAP and or your colleagues. 
As of 09/18/2017 this includes:
   - tif files for the 4 climate variables for the historic period
   - tif files for the 4 climate variables for the projected period
   - tif files for vegetation cover, soil type, drainage, and topography
All the files you use as source material must have the projection information
with them.
* Subset the original files (rectangular subset, pixel coordinates). Use the
`create_region_input.py` script to carry out the subsetting.
* All files must have the same spatial extent and the same projection. 
The model is currently "dumb" in that it does not figure out or guess
anything about the inputs.
* Run the `gapfill.py` script to interpolate over single missing data points
along the time axis
* Run the `--conform-mask-to-inputs` option


Some details are described in the thread for [Issue 135](https://github.com/ua-snap/dvm-dos-tem/issues/135#issuecomment-143900174)


Inputs
------



Outputs
-------
### Calibration JSON  

### Extrapolation NetCDF
#### Output Selection
NetCDF outputs are specified in a csv file named in config/config.js. The csv file specifies a variable name (for identification only - it does not correspond to the variable name in the code), a short description, units, and what level of detail to output on (timestep and variable part).  
[Link to default file after PR merge]  

`Variable name, Description, Units, Yearly, Monthly, Daily, PFT, Compartment, Layer,`

Example entry: `VEGC,Total veg. biomass C,gC/m2,y,m,,p,c,,`  
This will output VegC every month, and provide both PFT and PFT compartment values.  

The file is more user-friendly when viewed in a spreadsheet.  
[example]  

A complete list of output combinations can be found at [Issue #252](https://github.com/ua-snap/dvm-dos-tem/issues/252#issue-200331512)   

LAYERDEPTH, LAYERDZ, and LAYERTYPE should be automatically output if the user specifies any by-layer output. They are not currently, so ensure that they are specified on the same timestep as the desired output.  

HKLAYER, LAYERDEPTH, LAYERDZ, LAYERTYPE, TCLAYER, TLAYER, and VWCLAYER must have the layer option specified or they will generate NetCDF dimension bound errors.  

#### Process
A single output file will be produced for each entry in the specifying file, based on variable name, timestep, and run stage.  
    `VEGC_monthly_eq.nc`  

At the beginning of the model run, an output file will be constructed for each variable specified, for each run stage where NetCDF output is indicated and that has more than 0 years of run time.  

Currently the model tracks the variables specified for each timestep as separate sets (i.e. monthly separate from yearly, etc). This reduces the number of map lookups every time the output function is called, but increases the number of monthly vs. yearly string comparisons.