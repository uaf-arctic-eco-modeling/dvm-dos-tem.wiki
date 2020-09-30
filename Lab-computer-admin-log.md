Admin log for `dvmdostem-Inspiron-560`. Add entries at the bottom,
titled with the date.

### Connecting to the computer:
You must be connected to the UAF network (physically, or thru the VPN),
then `ssh <user>@137.229.65.115` and supply your password.

## 06-11-2018

Modified the room 418 computer (the actual comptuter name is `dvmdostem-Inspiron-560`):
* Added a new user admin with sudo privileges, thinking this is the account Ruth and I will use to add/remove software, changes users, etc
* Added a new user rkrasnoff for Rosalie Krasnoff, the summer REU student
* Added a new user jclein for Joy’s summer work
* Appended a ‘2’ to the pw for the original account on the machine (username “joy”) - maybe we’ll delete this account eventually, but I left it for now as it looks like there might be some notes and other leftovers we may want to consult.

And I added a shared directory for the input data catalog:
```
admin@dvmdostem-Inspiron-560:~$ sudo mkdir -p /data/
admin@dvmdostem-Inspiron-560:~$ sudo groupadd dvmdostemuser
admin@dvmdostem-Inspiron-560:~$ sudo usermod -a -G dvmdostemuser admin
admin@dvmdostem-Inspiron-560:~$ sudo usermod -a -G dvmdostemuser rkrasnoff
admin@dvmdostem-Inspiron-560:~$ sudo usermod -a -G dvmdostemuser jclein
admin@dvmdostem-Inspiron-560:~$ sudo chgrp -R dvmdostemuser /data
admin@dvmdostem-Inspiron-560:~$ sudo chmod -R 2755 /data
```

## 06-18-2019

Setting up shared data directory and the `update-mirror.sh` script so that it can be run to access `atlas`. Made an `/home/admin/.ssh/config` with the following:

```
Host atlas
HostName atlas.snap.uaf.edu
User tcarman2
```

And then modified the `update-mirror.sh` script so that it can take extra ssh parameters (path to this config file). This seems to work, but still needs someone to type in tobey's password...so this won't work under a cron job. Maybe should setup keys??

## 06-21-2019

Install ipython:

    admin@dvmdostem-Inspiron-560:/home/admin$ sudo pip install ipython==5.0
    admin@dvmdostem-Inspiron-560:/home/admin$ sudo pip install commentjson

## 06-25-2019

Firefox and Chrome both give a system error upon startup for users logged into the desktop.
Also `nco` tools (e.g. `ncdump`) are broken with a shared library loading error:

    $ admin@dvmdostem-Inspiron-560:~$ ncdump
    ncdump: error while loading shared libraries: libhdf5_hl.so.7: cannot open shared object file: No such file or directory

Also `ncview` broken, and python `netCDF4` library. However using `pip` to un/install `netCDF4`
the python scripts and `ncview`.

And the calibration viewer throws some kind of exception about `blitting` and doesn't
seem to update unless the window is resized or buttons are pressed.

## 06-26-2019

    $ sudo apt-get update
    $ sudo apt-get upgrade

Still doesn't work. Starting to think somethign was messed up during the release upgrade.
Try demo program `glxgears`:

```
admin@dvmdostem-Inspiron-560:~$ LIBGL_DEBUG=verbose glxgears
libGL: OpenDriver: trying /usr/lib/x86_64-linux-gnu/dri/tls/swrast_dri.so
libGL: OpenDriver: trying /usr/lib/x86_64-linux-gnu/dri/swrast_dri.so
libGL: Can't open configuration file /home/admin/.drirc: No such file or directory.
libGL: Can't open configuration file /home/admin/.drirc: No such file or directory.
libGL error: No matching fbConfigs or visuals found
libGL error: failed to load driver: swrast
X Error of failed request:  BadValue (integer parameter out of range for operation)
  Major opcode of failed request:  149 (GLX)
  Minor opcode of failed request:  3 (X_GLXCreateContext)
  Value in failed request:  0x0
  Serial number of failed request:  28
  Current serial number in output stream:  30
```

And try following directions here: https://askubuntu.com/questions/541343/problems-with-libgl-fbconfigs-swrast-through-each-update/566522
to update nvidia drivers. Still broken, same problem.

## 06-29-2019
Ruth's notes:  
Saved the contents of the `Desktop` directory from the `joy` account to USB.  
Installed Ubuntu 16.04 from a bootable USB drive. This resulted in loss of remote access to the machine.  
Ran ```sudo apt-get install openssh-server```  
Attempted to manually modify the IP address, mask, default gateway, and DNS server addresses to match the static settings it was assigned before. Could not access the internet, so reverted to automatic. 

Submitted service request 265126 with the following details:  
The static IP assigned to it last time was 137.229.65.115.  
Current IP is 172.20.128.76  
MAC: B8-AC-6F-E5-41-02  
We would like access on ports 22 and 80.  
 
Ticket was successfully resolved the morning of 07-02-2019

## 07-02-2019

Add more users:

```
joy@dvmdostem-Inspiron-560:~$  sudo adduser rkrasnoff
joy@dvmdostem-Inspiron-560:~$  sudo adduser jclein
joy@dvmdostem-Inspiron-560:~$  sudo adduser admin
joy@dvmdostem-Inspiron-560:~$  sudo usermod -aG sudo admin
```

Logout, log in as admin, remove sudo privilege from user joy:

```
admin@dvmdostem-Inspiron-560:~$  sudo deluser joy sudo
```

Log in as `jclein`, make a `Desktop` folder for user `jclein`, clone dvm-dos-tem into it and work on getting dvm-dos-tem running. Looks like we will need to install a bunch of software which I am doing thru the admin account:

```
$ sudo apt-get install git
$ sudo apt-get install libjsoncpp-dev libnetcdf-dev libboost-all-dev
$ sudo apt-get install libreadline-dev
$ sudo apt-get install liblapacke liblapacke-dev
```

> Interesting side note: on this machine I had to install `libreadline-dev` but did not need `libopenblas-base` and `libopenblas-dev`, while on R. Krasnoff's VM the opposite was the case??

Also for user `jclein`, I added `export SITE_SPECIFIC_INCLUDES="-I/usr/include/jsoncpp"` to the `.bashrc` as well as the bit about git branch in the prompt and adjusting the history variables.

Install a bunch of other assorted things:
```
$ sudo apt-get install gitk git-gui xauth python-pip python-tk gdal-bin nco ncview libgeos-dev
```

And now a bunch of python stuff (logged in as admin):

```
sudo pip install ipython==5.8.0 matplotlib numpy pandas commentjson netCDF4
```

And python/matplotlib/basemap, (something about too big to host on pypi, so we install from github); needs libgeos-dev to be installed!!)

```
sudo pip install https://github.com/matplotlib/basemap/archive/v1.1.0.tar.gz
# Downgrade pyproj, otherwise you get some error about datadir
sudo pip uninstall pyproj 
sudo pip install pyproj==1.9.3
```

Added shared data directory for input data:
```
admin@dvmdostem-Inspiron-560:~$ sudo mkdir -p /data/
admin@dvmdostem-Inspiron-560:~$ sudo groupadd dvmdostemuser
admin@dvmdostem-Inspiron-560:~$ sudo usermod -a -G dvmdostemuser admin
admin@dvmdostem-Inspiron-560:~$ sudo usermod -a -G dvmdostemuser rkrasnoff
admin@dvmdostem-Inspiron-560:~$ sudo usermod -a -G dvmdostemuser jclein
admin@dvmdostem-Inspiron-560:~$ sudo chgrp -R dvmdostemuser /data
admin@dvmdostem-Inspiron-560:~$ sudo chmod -R 2755 /data
```

Clone dvmdostem into admin's home so we can use the `update_mirror.sh` script. Then setup and `.ssh/config` for the `admin` user.

> NOTE: not sure how to best do this so that Ruth can run this script too??? As is, she'd have to sign in as admin, then modify the `User` in the `/home/admin/.ssh/config` to her name and then use her PW to login...

```
admin@dvmdostem-Inspiron-560:~$ sudo mkdir -p /data/mirrors/atlas/dvmdostem-input-catalog
admin@dvmdostem-Inspiron-560:~$ sudo CUST_SSH_CONFIG="-e ssh -F /home/admin/.ssh/config" DST="/data/mirrors/atlas/dvmdostem-input-catalog" ./dvm-dos-tem/scripts/update-mirror.sh 
```

Ruth: Restored the old contents of the `joy` account's `Desktop` folder from USB.

Install various netcdf tools:
```
admin@dvmdostem-Inspiron-560:~$ sudo apt-get install netcdf-bin
```

## 07-23-2019

Install rasterio under admin account:

```
    $ sudo pip install rasterio
```

Made directory for snap data in the admin's home directory.

## 10-31-2019

Try installing slack desktop app:

```
$ mv slack-desktop-4.1.1-amd64.deb downloads/
$ sudo dpkg -i downloads/slack-desktop-4.1.1-amd64.deb
$ sudo apt-get -f install 
$ sudo dpkg -i downloads/slack-desktop-4.1.1-amd64.deb
```
Seemed to work, but get errors when trying to start:

```
admin@dvmdostem-Inspiron-560:~$ slack
libGL error: No matching fbConfigs or visuals found
libGL error: failed to load driver: swrast
Initializing local storage instance at path: /home/admin/.config/Slack/local-settings.json
libGL error: No matching fbConfigs or visuals found
libGL error: failed to load driver: swrast
Creating Slack Application

(slack:5867): libappindicator-WARNING **: Unable to get the session bus: Unknown or unsupported transport 'disabled' for address 'disabled:'

(slack:5867): LIBDBUSMENU-GLIB-WARNING **: Unable to get session bus: Unknown or unsupported transport 'disabled' for address 'disabled:'
```

Run apt-get update: `sudo apt-get update`

## 07-19-2020

Log on to admin account, dvm-dos-tem repo, update from upstream, re-build. Seems to work.

Log on to jclein account, update dvm-dos-tem repo from upstream, rebuild. Seems to work.

Then work on `python3`. Can't pip or apt-get install stuff from non-admin account. Try changing to admin user, installing `pip3`, and various other stuff, ipython, numpy, etc. Seems to work. But I can't get `ipython` to run python 3...

## 07-22-2020

Decide to try for a local install in the user's directory for Python 3, roughly following directions from here: https://github.com/EarthScientist/etc/blob/master/python_362_without_root.sh

Go with Python 3.8.0, have to install a bunch of dependencies thru the `admin` account.

    admin@dvmdostem-Inspiron-560:/home/admin $sudo apt-get install libssl-dev libncurses5-dev libsqlite3-dev libreadline-dev libtk8.5 libgdm-dev libdb4o-cil-dev libpcap-dev libffi-dev libgdbm-dev zlib1g-dev build-essential python-tk python3-tk tk-dev liblzma-dev libuuid-dev

Had to run `ldconfig` but not sure if this is because it took me several tries switching between jclein and admin account to get everything installed.

Then on the `jclein` account:

    jclein@dvmdostem-Inspiron-560:~ $ mkdir ~/src && cd ~/src
    jclein@dvmdostem-Inspiron-560: /home/jclein/src $ wget https://www.python.org/ftp/python/3.8.0/Python-3.8.0.tar.xz
    jclein@dvmdostem-Inspiron-560: /home/jclein/src $ tar xvfJ Python-3.8.0.tar.xz
    jclein@dvmdostem-Inspiron-560: /home/jclein/src $ cd Python-3.8.0
    jclein@dvmdostem-Inspiron-560: /home/jclein/src/Python-3.8.0 $ make clean
    jclein@dvmdostem-Inspiron-560: /home/jclein/src/Python-3.8.0 $ ./configure --prefix=/home/jclein/.localpython --enable-optimizations
    jclein@dvmdostem-Inspiron-560: /home/jclein/src/Python-3.8.0 $ make
    jclein@dvmdostem-Inspiron-560: /home/jclein/src/Python-3.8.0 $ make install

Now setup virtualenv:

    jclein@dvmdostem-Inspiron-560: /home/jclein/src/Python-3.8.0 $ cd ~
    jclein@dvmdostem-Inspiron-560: ~ $ ./.localpython/bin/python3 -m venv py38
    jclein@dvmdostem-Inspiron-560: ~ $ source ~/py38/bin/activate
    (py38) jclein@dvmdostem-Inspiron-560:~ $ pip install numpy
    (py38) jclein@dvmdostem-Inspiron-560:~ $ pip install pandas netCDF4 matplotlib
    (py38) jclein@dvmdostem-Inspiron-560:~ $ pip install ipython[all]

I am sure there is going to be more stuff to install with pip...
   
Also added to `~/.bashrc` so that it automatically sources the virtual environment script when logging in.


## 09-22-2020
Setup for Joy's new laptop.
Installed Ubuntu 20.04.1 as dual-boot with a very very small Windows partition.
```
ruth@UAF-IAB-DDT-laptop:~$ sudo adduser admin
ruth@UAF-IAB-DDT-laptop:~$ sudo adduser jclein
ruth@UAF-IAB-DDT-laptop:~$ sudo usermod -aG sudo admin

ruth@UAF-IAB-DDT-laptop:~$ sudo mkdir -p /data/
ruth@UAF-IAB-DDT-laptop:~$ sudo groupadd dvmdostemuser
ruth@UAF-IAB-DDT-laptop:~$ sudo usermod -aG dvmdostemuser admin
ruth@UAF-IAB-DDT-laptop:~$ sudo usermod -aG dvmdostemuser jclein
ruth@UAF-IAB-DDT-laptop:~$ sudo usermod -aG dvmdostemuser ruth
ruth@UAF-IAB-DDT-laptop:~$ sudo chgrp -R dvmdostemuser /data/
ruth@UAF-IAB-DDT-laptop:~$ sudo chmod -R 2755 /data/
ruth@UAF-IAB-DDT-laptop:~$ sudo mkdir -p /data/mirrors/atlas/dvmdostem-input-catalog

ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install git
ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install libjsoncpp-dev libnetcdf-dev libboost-all-dev
ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install libreadline-dev
ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install liblapacke liblapacke-dev
ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install gitk git-gui xauth python3-pip python3-tk gdal-bin nco ncview libgeos-dev
ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install libopenblas-base libopenblas-dev 
ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install qgis
ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install netcdf-bin nco ncview
ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install vim
ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install net-tools
```

For accessing UA VPNs with the new provider:
```
ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install openconnect network-manager-openconnect
ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install network-manager-openconnect-gnome 
```

The following four should not have been done:
```
ruth@UAF-IAB-DDT-laptop:~$ sudo apt-get install ipython3
ruth@UAF-IAB-DDT-laptop:~$ sudo pip3 install matplotlib
ruth@UAF-IAB-DDT-laptop:~$ sudo pip3 install numpy pandas commentjson netCDF4
ruth@UAF-IAB-DDT-laptop:~$ sudo pip3 install rasterio
```

Modify ~/.bashrc and ~/.vimrc based on notes in the Ubuntu 16.04 scripts for Vagrant

Clone dvm-dos-tem
```
ruth@UAF-IAB-DDT-laptop:~/development/dvm-dos-tem$ sudo CUST_SSH_CONFIG="-e ssh -F /home/ruth/.ssh/config" DST="/data/mirrors/atlas/dvmdostem-input-catalog/" ./scripts/update-mirror.sh
```

For pyenv:
```
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev \
libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl

jclein@UAF-IAB-DDT-laptop:~$ curl https://pyenv.run | bash
jclein@UAF-IAB-DDT-laptop:~ $ pyenv install 3.8.5
jclein@UAF-IAB-DDT-laptop:~ $ pyenv global 3.8.5
```

add to .bashrc:
```
export PATH="/home/jclein/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
eval "$(pyenv global 3.8.5)"
```

```
jclein@UAF-IAB-DDT-laptop:~$ pip install matplotlib
jclein@UAF-IAB-DDT-laptop:~$ pip install numpy pandas commentjson netCDF4 rasterio
```
Cloned dvm-dos-tem into /home/jclein/Desktop  
Added Slack, Zoom, and Terminal to jclein's favorites bar.

## 09-29-2020

Trying to setup access for new users in our group to be able to sync with the input catalog.
Problem is that Atlas (where our main input catalog is stored) is not really designed
to be a publicly accessible server and to grant access to new users we need to go thru SNAP. 
Using the lab computer means we can add/remove users as needed. The solution presented here is 
still not fully publicly accessible (intentionally) because it requires the user 
to be connected to UAF VPN or on campus to connect to the the lab computer!

Considered just adding users to `admin`'s authorized_keys file, but ended up with this solution
because it seems more secure and doesn't require a user to deal with ssh keys.

On the lab computer:
1. add package "restricted ssh" (`rssh`) to lab computer: `$ sudo apt install rush`)
2. edit the `/etc/rssh.conf`, simply uncomment the lines for `scp`, `rsync`, `sftp`.
3. add new user (`iocatalog`) whose shell is `rssh`: `$ sudo useradd --create-home --shell /usr/bin/rssh iocatalog`
4. set password for the new user: `$ sudo passwd iocatalog` (pw: temdl)

And on a local computer:
1. test the command from another computer:

        $ rsync -rv iocatalog@137.229.65.115:/data/mirrors/atlas/dvmdostem-input-catalog/ /path/to/where/ever/you/want/data

Seemed to work. I don't think the `iocatalog` user has write access to the `/data` directory so it 
should be safe enough for now.