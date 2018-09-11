# Plot by-layer soil variable(s) for a single timestep.

Make a basic plot, note all the command line args available!!

## Command Line Example
```
$ ./scripts/output_utils.py --yx 9 9 \
--timestep 25 \
--timeres monthly \
--stage tr \
soil-profiles \
--vars RH SOC \
DATA/SouthBarrow_10x10/output/
```
[[images/plots/plot-soilprofile-SOC-RH.png]]

With a command line option (`--print-full-table`) you can get a tabular printout
to the console:

[[images/plots/plot-soilprofile-datatable.png]]

## Caveats

You must have outputs for `LAYERDEPTH`, and `LAYERDZ` specified in your 
output_spec.csv file!





# Plot the fronts and soil layers for a timeseries.

## Command Line Example
```
$ ./scripts/output_utils.py --yx 0 0 \
--timeres monthly \
--stage tr \
fronts \
--show-layers \
--layer-colors \
/home/vagrant/better_fronts/
```

Here is the initial overview:
[[images/plots/plot-fronts-with-layers-overview.png]]

And to see anything useful you typically have to zoom in to a tighter time
and depth range:
![](https://github.com/ua-snap/dvm-dos-tem/wiki/images/plots/plot-fronts-zoom-in.png | width:50x100)
<!-- .element style="padding: 20px; border-color: red; border-width: 13px; background-color: red; box-shadow: None" -->


## Caveats

* There is a bug with drawing the final segment in the fronts line
[[images/plots/plot-fronts-last-segement-issue.png]]

* There is minimal error handling in case of improper argument combinations.
* When viewing a long timeseries the plot is too busy and the axes (and data)
are hard to read. Try using the matplotlib interactive zoom tool to view a
a subset of the data!
*




# Use a stacked area chart to show a variables distribution over layer across a timeseries.