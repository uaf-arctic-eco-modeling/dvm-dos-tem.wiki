On a computer with Windows 10, the easiest way to run tem is via the Windows Subsystem for Linux. 
The steps to set it up and acces it via the Windows Terminal can be seen here: https://docs.microsoft.com/en-us/windows/wsl/install-win10
The Linux subsystem can then be accesed by opening the Windows terminal and entering wsl.exe

Then these things should be installed: 
*    sudo apt update
*    sudo apt install libnetcdf-dev
*    sudo apt-get install libjsoncpp-dev libnetcdf-dev libboost-all-dev
*    sudo apt install build-essential
*    sudo apt-get install libreadline-dev
*    sudo apt-get install liblapacke liblapacke-dev
*    sudo apt-get install gitk git-gui xauth python3-pip python3-tk gdal-bin nco ncview libgeos-dev
*    sudo apt-get install libopenblas-base libopenblas-dev
*    sudo apt-get install qgis
*    sudo apt-get install netcdf-bin nco ncview
*    sudo apt-get install vim
*    sudo apt-get install net-tools
*    sudo apt-get install openconnect network-manager-openconnect
*    sudo apt-get install network-manager-openconnect-gnome

Then, the forked dvm-dos-tem repository can be cloned:
* git clone [here personal address]

The original repository can be added as an upstream:
*  git remote add upstream https://github.com/ua-snap/dvm-dos-tem.git

The next steps:
* sudo apt update
* cat env-setup-scripts/setup-env-for-pecanVM.sh
* source env-setup-scripts/setup-env-for-pecanVM.sh
* make

Then you can run the model:
*  ./dvmdostem


Installing python via pyenv, so that different versions can be used for different projects:
* sudo add-apt-repository --enable-source 'http://archive.ubuntu.com/ubuntu/ main'
* sudo apt update
* sudo apt build-dep python3.8
* curl https://pyenv.run | bash
* logout
* [log back in]
* pyenv install -v 3.8.6
* pyenv virtualenv 3.8.6 TEM [or different names, creates a python environment]

To set the whole shell to python 3.8.6:
* pyenv shell 3.8.6

Installing things for that python environment:
* pyenv activate TEM
* pip install ipython
* pip install numpy
* pip install pandas netCDF4 matplotlib xarray
* pip install commentjson

Accessing Linux files:
* explorer.exe . (in the wsl)
* \\wsl$ in the file explorer
Note here, that issues are common and a known problem. If one way works, use that one. 

Set up a new experiment:
* ../dvm-dos-tem/scripts/setup_working_directory.py --input-data-path ../dvmdostem-input-catalog/cru-ts40_ar5
    _rcp85_mri-cgcm3_MurphyDome_10x10/ [name of experiment]



