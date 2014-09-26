`dmvdostem` has two primary "modes":
 * Extrapolation Mode
 * Calibration Mode

Calibration Mode (interface)
----------------------------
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

Extrapolation Mode (interface)
------------------------------