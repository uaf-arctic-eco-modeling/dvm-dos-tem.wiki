## Concept

Given the current estimated runtime of dvmdostem, the only way to reach a feasible runtime is to drastically reduce the number of cells that need to be run. One way to achieve this would be to share the EQ calculations among similar cells, since EQ consumes the vast majority of the runtime. There are two major decisions to be made: how to define "similar", and how to select cells and redistribute the results in a defensible manner.

For now, "similar" sets are defined based on lat/lon, CMT, and drainage. FRI should also be included, at the 100 year resolution. Latitude should be kept to 1/2 degree or less, for internal radiation calculations.

List of parameterizations for dvmdostem, 5/18/16  
Note: Does not include FRI, so there are more than 15 sets.  
1. Black Spruce, dry  
2. Black Spruce, wet  
3. White Spruce, dry  
4. White Spruce, wet  
5. Deciduous Forest, dry  
6. Deciduous Forest, wet  
7. Tussock Tundra  
8. Shrub Tundra  
9. Heath Tundra  
10. Wetsedge Tundra  
11. Maritime Upland Forest  
12. Maritime Lowland Forest  
13. Maritime Fen  
14. Maritime Alder Shrubland  
[15. Boreal Shrubland]  

## Approach

### Averaging Climate
Break the map into 50x50 megacells.
Define "similar" cells using CMT, drainage, FRI in a 50x50 megacell. Average inputs for each set of similar cells. Run a single cell with these input values, then distribute the results across every cell in that set.


### Statistical Selection