Key Concepts and Terms
======================

There are several key terms used within the dvmdostem model/framework:

* Run Stages
* Loop Order
* Run Mode
* Parameters
* Inputs/Outputs
* Cohort/Grid/Regional
* Calibration Interface
* Extrapolation Interface

There is more information about the terms in the sections below.

Run Stages
----------
In dvmdostem, the concept of a "run stage" is used to run the model
over different climatic periods of generally increasing complexity.

The primary difference between the run stages is the nature of the input 
climate dataset, and specifically whether there is annual variability 
in the driving climate data that the model uses.

A complete, future projecting, simulation is usually only made after
advancing the model through several previous "run stages" to stabilize
the system. The ending state from each stage is used as the beginning
state for each subsequent stage. 

### equlibrium (eq)

In the **`equlibrium`** stage, the climate is fixed. That is, the climate does 
not vary from year to year. There will be intra-annual variability to represent
the seasons, but from year to year the calculations will be carried out using
the same annual cycles. Equlibrium run stage is used in the calibration mode, 
and is typically the first stage run for any complete simulation. There are 
constants set in the model's source code that define the minimum and maximun
number of years to run in `eq` stage in the event that an internal equilibrium 
is not reached.

### spinup (sp)

In the **`spinup`** stage, the climate is also fixed, just as in the the 
`eq` stage. The difference between `eq` and `sp` stages is that the
`sp` stage is set to run for a fixed number of years, regardless of the
internal state that the model reaches. 

### transient (tr)
In the **`transient`** stage, the climate varies from year to year. The `tr`
stage is used to run the model over the period of historical record. The 
input climate data for the `tr` stage should be the historic climate.
This is typically the climate data for the 20th century.

### scenario (sc)
In the **`scenario`** stage, the climate also varies from year to year,
but rather than observed variability, a predicted climate scenario is
used.


Loop Order
----------

Run mode
--------

Parameters
----------

Inputs/Outputs
--------------
The dvmdostem program requires 3 types of information in order to run:

 - Options
 - Parameters
 - Input (driving) data

All outputs from dvmdostem are in the NetCDF file format, but there are several
"shapes" of NetCDF file that are produced (different dimensions, variables, 
ordering etc).

[[images/dvmdostem-overview.png]]

Cohort/Grid/Regional
--------------------

Calibration Interface
---------------------
The calibration interface to dvmdostem provides a way to dynamically view the
progress of a dvmdostem simulation in the `eq` run stage as well as pause 
the simulation and modify certain run-time variables before resuming the 
simulation.

The calibration interface relies on two primary components: 

 * Control of the simulation is handled on the "C++ side".
 * Visualization of the simulation is handled on the "Python side". 
 
The linkage between these two components is done
with `json` files that are stored in your `/tmp` directory. Provided in the 
project's' `calibration/` directory are a set of scripts for visualizing the 
progress of the simulation. The progress of the simulation is being recorded in
the `json` files in your `/tmp` directory.

The arrangement is depicted in the image below.

[[images/dvmdostem-calibration.png]]


Extrapolation Interface
-----------------------