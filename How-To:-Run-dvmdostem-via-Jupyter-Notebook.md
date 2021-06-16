In this tutorial we will execute a `dvmdostem` simulation from a Jupiter Notebook (IPython Notebook). The tutorial assumes:
* You have built all the `dvmdostem` Docker images. 
* You can launch the stack using `docker compose`.
* You have installed the Jupyter package and can run jupyter notebooks, specifically an `IPython` notebook in an environment with all the `dmvdostem` dependencies installed.

For convenience we will add the `dvm-dos-tem` repo directory to our `PATH` before launching the notebook:

```bash
$ cd ~/path/to/your/dvm-dos-tem
$ export PATH=$(PWD):$PATH
```

Now start the notebook server:
