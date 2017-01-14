### Q

How do I use the "side-by-side" HTML viewer for comparing two sets of outputs?

### A

1. Run the model    

 		(TERMINAL A)$ ./dvmdostem -p 100 -e 1000 -s 250 -t 109 -n 100 -c --inter-stage-pause

2. Now decide on a name for this run: RUN1

3. Then in a new terminal window, make a directory for RUN1, and at each 
interstage pause run this to bundle up the results before they get overwritten
by the next stage:

 		(TERMINAL B)$ cd /path/to/my/archive && mkdir RUN1
 		(TERMINAL B)$ tar -czf pr-data.tar.gz /tmp/dvmdostem

 Change the command accordingly for subsequent stages (`eq-data.tar.gz`).

4. When it is all done, then generate the plots (assume your are in RUN1 directory!):

 		(TERMINAL B)$ ~/Documents/SEL/dvm-dos-tem/calibration/calibration-viewer.py \
 		    --bulk \
 		    --tar-cmtnum=4 \
 		    --save-format=pdf \
 		    --save-name="RUN1" \
 		    --from-archive pr-data.tar.gz \
 		    --archive-series eq-data.tar.gz sp-data.tar.gz tr-data.tar.gz sc-data.tar.gz

   This should result in one plot for each Suite and one for each PFT (so ~60 plots)

5. Repeat steps 1 through 4 for a second run (RUN2)

6. Then I run:

		$ ~/Documents/SEL/dvm-dos-tem/scripts/generate-html-viewer.py \
		    --left /path/to/RUN1 \
		    --center /path/to/RUN2 

7. And finally, open the creatively named "three-view.html" in my browswer

On OSX using Safari, it can nicely display in-line pdfs, but Chrome doesn't like
the pdfs. There are two possible work-arounds:

  - generate `.png` files instead of pdf (with calibration-viewer.py, `--save-format=png`) 
  - use the `--display-method=object/embed` option to the `generate-html-viewer.py` script.


### Q 
I ran `scons -j4` to compile the code, but the build seems to take forever on TEMLogger.cpp and eventually, if I stop the build with Ctrl-C, I get this error: 

    g++: internal compiler error: Killed (program cc1plus) 

What does it mean and how do I fix it?

### A
Not sure what it means, but it happens sometimes when building the model for the first time after a `scons --clean` or `make clean` or a fresh checkout from git/github. So far I have been able to fix it by simply making a serial build (`scons`) and then the problem goes away. Subsequent builds before another clean and I can use `-j4` for a parallel build.

Here is one instance of the entire error for example:

    [vagrant@localhost dvm-dos-tem] (devel)$ scons -j4
    scons: Reading SConscript files ...
    /usr/lib64/openmpi/bin/mpic++
    scons: done reading SConscript files.
    scons: Building targets ...
    /usr/lib64/openmpi/bin/mpic++ -o src/TEM.o -c -Werror -ansi -g -fPIC -DBOOST_ALL_DYN_LINK -DGNU_FPE -m64 -DWITHMPI -I/usr/include -I/usr/include/openmpi-x86_64 -I/usr/include/jsoncpp -I~/usr/local/include src/TEM.cpp
    /usr/lib64/openmpi/bin/mpic++ -o src/TEMUtilityFunctions.o -c -Werror -ansi -g -fPIC -DBOOST_ALL_DYN_LINK -DGNU_FPE -m64 -DWITHMPI -I/usr/include -I/usr/include/openmpi-x86_64 -I/usr/include/jsoncpp -I~/usr/local/include src/TEMUtilityFunctions.cpp
    /usr/lib64/openmpi/bin/mpic++ -o src/CalController.o -c -Werror -ansi -g -fPIC -DBOOST_ALL_DYN_LINK -DGNU_FPE -m64 -DWITHMPI -I/usr/include -I/usr/include/openmpi-x86_64 -I/usr/include/jsoncpp -I~/usr/local/include src/CalController.cpp
    /usr/lib64/openmpi/bin/mpic++ -o src/TEMLogger.o -c -Werror -ansi -g -fPIC -DBOOST_ALL_DYN_LINK -DGNU_FPE -m64 -DWITHMPI -I/usr/include -I/usr/include/openmpi-x86_64 -I/usr/include/jsoncpp -I~/usr/local/include src/TEMLogger.cpp
    g++: internal compiler error: Killed (program cc1plus)
    Please submit a full bug report,
    with preprocessed source if appropriate.
    See <http://bugzilla.redhat.com/bugzilla> for instructions.
    scons: *** [src/TEM.o] Error 4
    ^[[A^Cscons: *** [src/TEMLogger.o] Build interrupted.
    scons: *** [src/TEMUtilityFunctions.o] Build interrupted.
    scons: *** [src/CalController.o] Build interrupted.
    scons: Build interrupted.
    scons: building terminated because of errors.
    scons: writing .sconsign file.



### Q
What is the difference between Cohort's array of "bd" objects vs Cohort's "bdall" object? If 'all' is usually used as a prefix/suffix for a value summed across pfts, how does it make sense to have a 'gppall' value for each PFT?

### A
Turns out that the gppall for each PFT is the sum of gpp across the compartments (leaf, stem, root). Looking at `fluxes.h` and the dimensions of the members in `a2v` was helpful for remembering this.

So here is the GPP for leaf, stem and root of PFT 3

    cohort.bd[3].m_a2v.gppall



While here is the GPP for all PFTs, (presumably all compartments too):

    cohort.bdall.m_a2v.gppall