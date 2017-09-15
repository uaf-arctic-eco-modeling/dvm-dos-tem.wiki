Loop Order
----------

Loop order refers to whether the simulation progresses 
"time major" or "space major". Using nested loops to process
the time and space dimensions of the model space, we are using 
major to refer to the outer loop. For example space-major loop 
order will drive the model like this:

```
for each grid cell
    for each year
```

While time-major will first loop over the time dimension and use
grid cells for the inner loop:

```
for each year
    for each grid cell
```

As of September 2017, time-major loop order has not been implemented.