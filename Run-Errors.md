### Common Run Errors

Error:
```
NetCDF: Index exceeds dimension bound  
[fatal] [EQ->Y->M] NetCDF: Index exceeds dimension bound  
```
Probable cause: A mismatch in the number of dimensions for a NetCDF output file. Especially check any layer-specific output (TLAYER, LAYERDEPTH, etc) to ensure that the 'l' option is included in the 'layer' column of the output specifying spreadsheet.  