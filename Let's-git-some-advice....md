A list of reminders for how we are using Git to help manage 
the software development for `dvmdostem` and related tools.

 * Your `git` remote repositories should be appropriately named. If everyone 
in our group has repositories that are similarly setup and configured, it is
easier to write generic directions and to diagnose problems.
   * `origin` should point at your fork,
   * `upstream` should point at `ua-snap`s github repo.

* **Your should definitely go to the effort to display the current `git branch` 
in your terminal prompt!**.

* We are using the "Integration Manager" workflow. 

* We are using 2 long-running branches: `master` and `devel`. 
Master is our "production" code. Work done for publication should 
typically be done with code from the master branch. The `devel` branch 
is our "almost production" code. We perform tests before merging 
into `devel` and generally try to keep the `devel` branch stable 
and readily usable.

* `git-stash` is very handy. Learn to use it!

This page seems to be full of good advice: http://sethrobertson.github.io/GitBestPractices/