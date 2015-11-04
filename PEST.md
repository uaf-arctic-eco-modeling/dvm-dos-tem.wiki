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

## OSX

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

