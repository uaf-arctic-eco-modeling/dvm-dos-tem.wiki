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


