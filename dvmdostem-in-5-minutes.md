The dvmdostem software simulates terrestrial ecosystems with dynamic vegetation, 
and dynamic soil.

We have desinged dvmdostem to run on *nix systems, although the build system is 
not robust enough to automatically configure for a given system. We have
successfully run dvmdostem on Fedora 20, Ubuntu 12.04, and MacOSX 10.9.

The main simulation software is written in C++. The supporting software
(visualization, pre processing, post processing, and analysis) is written in a 
mixture of Python, R, and shell scripts.

The general technology stack (dependencies) looks like this:

[[images/dvmdostem-stack.png]]

