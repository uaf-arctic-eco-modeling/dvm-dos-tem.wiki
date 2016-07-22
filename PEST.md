# (potentially) Helpful links

 * http://wiki.gridengine.info/wiki/index.php/Integrating_PEST_and_Grid_Engine
 * http://wi.water.usgs.gov/models/pestplusplus/
 * http://www.novametrixgm.com/blog/a-closer-look-at-parameter-estimation-pest-for-visual-modflow-flex-20122
 * http://pubs.usgs.gov/sir/2010/5211//
 * http://www.prinmath.com/pest/
 * http://www.inversemodeler.org
 * http://onlinelibrary.wiley.com/doi/10.1111/j.1745-6584.2010.00699.x/full
 * http://mads.lanl.gov
 * https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwjNiZKJ8IfOAhVE3GMKHTblBfAQFggcMAA&url=https%3A%2F%2Fwww.mikepoweredbydhi.com%2F-%2Fmedia%2Fshared%2520content%2Fmike%2520by%2520dhi%2Fflyers%2520and%2520pdf%2Fproduct-documentation%2Ffepest-user-guide.pdf&usg=AFQjCNF_rVl4Hm_JQ0tEYUe62GzT2XcbrQ&sig2=mvpGlLMPBXv3fuhJ6dp58Q
 * https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&cad=rja&uact=8&ved=0ahUKEwjNiZKJ8IfOAhVE3GMKHTblBfAQFggnMAI&url=http%3A%2F%2Fwww.feflow.info%2Fuploads%2Fmedia%2Fuser_manual.pdf&usg=AFQjCNEVLzpwd1AgOv80pO5DJZw-7bjlVw&sig2=2QbpszTgmMjhM0h4Tx-4pw
 * http://pubs.usgs.gov/tm/07/c12/tm7c12.pdf
 * https://pubs.usgs.gov/tm/tm7c6/pdf/TM-7-C6.pdf
 * http://www.readcube.com/articles/10.1111/gwat.12021 (doi: 10.1111/gwat.12021)
 * http://www.twdb.texas.gov/publications/reports/contracted_reports/doc/0804830820_Edwards-Trinity_PecosGAM.pdf
 * http://onlinelibrary.wiley.com/store/10.1002/wrcr.20064/asset/wrcr20064.pdf?v=1&t=iqy6tfz4&s=08f298a78d2255bf9b544f393544bac9b130ded5



# Compile/Install Notes

## Fedora 20

Problem/error:
> `ld cannot find -lm and -lc` 

Solution: 
> `sudo yum install glibc-static` 

Problem/error: 
> `ld cannot find -lgfortran` 

Solution: 
> `sudo yum install libgfortran-static`

## Atlas

Basically follow the directions in `unixpest.pdf`, but with a slight modifications. The main thing I (Tobey, 1/29/2016) encountered was that there is not a static math library on atlas (`libm.a`). So `ld` fails with the message:

        /usr/bin/ld: cannot find -lm 
 
My fix was to modify the flags in the make files so that the `-static` option is not set for `FFLAGS` or `LDFLAGS`. The top of my pest.mak file looks like this, and I modified the other make files similarly: 

        tcarman2@atlas ~/pest13 $ head -n16 pest.mak
        ######################################################################
        # PLATFORM  UNIX
        # COMPILER: GNU g95 FORTRAN95 compiler

        DEFINES= -DUNIX -DFLUSHFILE -DSLEEP
        F90=gfortran
        LD=gfortran
        FFLAGS=-c -O0
        LDFLAGS=
        ######################################################################

Here are my step by step instructions:

 - Log on to `atlas` and then download and extract the software. Not sure why `wget` ends up naming the file with "get files.php...".

        $ ssh atlas
        tcarman2@atlas ~ $ wget http://www.pesthomepage.org/getfiles.php?file=pest13.tar.zip
        tcarman2@atlas ~ $ mkdir pest13
        tcarman2@atlas ~ $ mv getfiles.php?file=pest13.tar.zip pest13/pest13.tar.zip
        tcarman2@atlas ~ $ cd pest13
        tcarman2@atlas ~/pest13 $ tar -xvzf pest13.tar.zip

 - Compiling the provided pre-processor seemed to work just fine:

        tcarman2@atlas ~$ make cppp

 - Modify each of the make files to remove the `-static` option from `FFLAGS` and `LDFLAGS`. Leave everything else the same.

 - Compile all the files as indicated in the `unixpest.pdf`:

        make -f pest.mak all
        make clean
        make -f ppest.mak all
        make clean
        make -f pestutl1.mak all
        make clean
        make -f pestutl2.mak all
        make clean
        make -f pestutl3.mak all
        make clean
        make -f pestutl4.mak all
        make clean
        make -f pestutl5.mak all
        make clean
        make -f pestutl6.mak all
        make clean
        make -f sensan.mak all
        make clean
        make –f beopest.mak all
        make clean       

 - Make yourself a `bin` directory in your home folder and make it executable. If you don't have a `~/bin` directory, then the install step fails with a semi-cryptic error - something about `addreg` if I recall.

        tcarman2@atlas ~/pest13 $ mkdir ~/bin
        tcarman2@atlas ~/pest13 $ chmod +x ~/bin

 - Install the program

        tcarman2@atlas ~/pest13 $ make install

I think thats it! 

> NOTE: I got a few warnings during the compilation. Hopefully these are not a big problem. For example:

        ....
        gfortran -c -O1  pestsub2.f
        pestsub2.f:1704.72:

             +  err=8500)                                                       
                                                                                1
        Warning: FORM specifier in OPEN statement at (1) has invalid value 'binary
        ....



## OSX

> NOTE: I (Tobey, Nov 2015) was eventually able to compile all the PEST programs using the steps/fixes below, but I don't think the software is working properly. I am able to run the various PEST utilities just fine, but when I run PEST itself, it fails with a cryptic error.

Problem/error:

```
$ make -f pest.mak all
gfortran -c -O0 -static pestdata.f
Warning: pestdata.f:312: Illegal preprocessor directive
Warning: pestdata.f:318: Illegal preprocessor directive
Warning: pestdata.f:324: Illegal preprocessor directive
Warning: pestdata.f:328: Illegal preprocessor directive
Warning: pestdata.f:330: Illegal preprocessor directive
Warning: pestdata.f:332: Illegal preprocessor directive
Warning: pestdata.f:333: Illegal preprocessor directive
Warning: pestdata.f:335: Illegal preprocessor directive
Warning: pestdata.f:337: Illegal preprocessor directive
pestdata.f:319:52:

         INTEGER                        :: MAXCOMPDIM=1 ! elements for compressed X storage
                                                    1
Error: Symbol 'maxcompdim' at (1) already has basic type of INTEGER
pestdata.f:320:50:
```

Solution:
> Something about specifying to use the `C` pre-processor. Specify `-cpp` on the compile line in the make file.

Problem/Error:

```
sensan.f:226:38:

      +    action='readwrite,denynone',blocksize=1)
                                      1
Error: Syntax error in OPEN statement at (1)
sensan.f:338:72: Error: End of nonblock DO statement at (1) is within another block
sensan.f:342.72:

```

Solution:
> This is something about different version of Fortran, and some of them not supporting the "blocksize" keyword argument. My solution was to remove this from all locations in the code (w/in the appropriate `#ifdef` pre-processor directives). 