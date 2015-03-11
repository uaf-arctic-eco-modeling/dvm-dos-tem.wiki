A list of reminders for how we are using Git to help manage 
the software development for `dvmdostem` and related tools.

 * Your `git` remote repositories should be appropriately named:
   * `origin` should point at your fork,
   * `upstream` should point at `ua-snap`s github repo.

* Your should go to the effort to display the current `git branch` 
in your terminal prompt.

* We are using the "Integration Manager" workflow. 

* We are using 2 long-running branches: `master` and `devel`. 
Master is our "production" code. Papers should typically be written 
based on code in the master branch. The `devel` branch is our 
"almost production" code. We perform some tests before merging 
into `devel` and generally try to keep the `devel` branch stable 
and readily usable.

