We are using the software Git for version control and source code management.
The source code is in turn hosted on Github. 

Branching Model
---------------

We are using two long-running branches for this project: `master` and `devel`.
In addition we are using the "Integration Manager Workflow" and Github's Pull
Requests to manage project collaboration.

Here is a graphic depicting a few key concepts.

 - Note that we are using one more "long running" branch named `devel`
 - In general commits on `master` (or `devel`) will represent "stable" code
 while commit on other branches might be "unstable"


[[images/carman-VersionControlCollaboration.png]]