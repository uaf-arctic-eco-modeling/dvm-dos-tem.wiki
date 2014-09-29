The dvmdostem software simulates terrestrial ecosystems with dynamic vegetation, 
and dynamic soil.

We have desinged dvmdostem to run on *nix systems, although the build system is 
not robust enough to automatically configure for a given system. We have
successfully run dvmdostem on Fedora 20, Ubuntu 12.04, and MacOSX 10.9.

The main simulation software is written in C++. The supporting software
(visualization, pre processing, post processing, and analysis) is written in a 
mixture of Python, R, and shell scripts.

### Getting dvmdostem

Clone from github, checkout the devel branch

    $ git clone git@github.com:ua-snap/dvm-dos-tem

### Install dependencies

Make sure you have all the right stuff. 
 
    $ yum install -y git gcc-c++ jsoncpp-devel \
    readline-devel netcdf-devel netcdf-cxx-devel \
    boost-devel
    
    # must install after netcdf to
    # get proper netcdf build!
    $ yum install openmpi-devel

    # for the calibration viewing scripts:
    $ yum install python-matplotlib python-matplotlib-wx \
    netcdf4-python python-ipython"

### Compile the model
    
    $ make

    Or:

    $ scons

### Running

Single site, nothing special:

    $ ./dvmdostem

Multi-site

    $ ./dvmdostem --ctrl-file config/controlfile_regn.txt

Multi-site, different loop order:

    $ ./dvmdostem --ctrl-file config/controlfile_regn.txt --loop-order space-major

### Running, Calibration

Open one terminal window for running the model itself. Open a 
second terminal window for running a calibration viewing script.
In the second window, start the calibration viewer:

    $ ./calibration/ExpandingWindow.py

Now in the first window, start the simulation:

    $ ./dvmdostem --cal-mode

The simulation should run a 100 year "warm-up" period and then stop and
ask for input. The calibration viewer should update to show the progress.
In the calibration viewer, you can change the PFT that is being displayed
with the (incredibly ugly) buttons on the right. There are more options
for controlling/working with the calibration viewer. Try 
`./calibration/ExpandingWindow.py --help`

[[images/dvmdostem-cal-example.png]] 


The general technology stack (dependencies) looks like this:

[[images/dvmdostem-stack.png]]
