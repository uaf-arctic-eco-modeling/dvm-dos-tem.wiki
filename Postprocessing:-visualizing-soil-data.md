We currently have three soil plots developed:

1. Plot by-layer soil variable(s) for a single timestep.
2. Plot the fronts and soil layers for a timeseries.
3. Use a stacked area chart to show a variables distribution over layer across a timeseries.


```
$ ./scripts/output_utils.py --yx 9 9 \
--timestep 25 \
--timeres monthly \
--stage tr \
soil-profiles \
--vars RH SOC \
--print-full-table \
DATA/SouthBarrow_10x10/output/
```
[[images/plots/plot-soilprofile-SOC-RH.png]]