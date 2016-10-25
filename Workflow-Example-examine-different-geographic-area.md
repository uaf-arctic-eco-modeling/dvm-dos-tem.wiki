# How to setup and run `dvmdostem` over a different geogrpahic area

For this example, we will select and setup the input driving data for running dvmdostem over a different geographic area. 

In this case, we have the input data for a 10x10km selection of pixels around Toolik Field Station, and we have been running one pixel - the default lower left corner, which is tussock tundra, or "community type 05" in the IEM project. What we'd like to do now is find a pixel in a different part of the state that is also "community type 5" and prepare a dataset with that pixel so that we can run the same community type, but with a differnt climate.

Therefore, we have three tasks:
1. Using the full spatial domain input data map, find a "tussock tundra" pixel to use for our experiment.
2. Prepare a dataset with the selected pixel.
3. Run the model over the pixel see what differences there are between pixels of the same community type, but with different climates.

# Finding a new pixel

From field work, we have a spreadsheet with the lat/lon coordinates of several sites where the community type was classified on the ground. From field notes, we know that "Willow-birch" corresponds to IEM's "Tussock Tundra". Here are the sites:

	```
  "TT-2"        "Tussock tundra",                         65.16225,  164.80856
  "TT-3"        "Tussock tundra",                         65.16626,  164.81894
  "TT-4"        "Tussock tundra",                         65.16720,  164.81679
  "TT-5"        "Tussock tundra",                         65.15893,  164.81047
  "TT-WBT-4"    "Tussock tundra, willow-birch tundra",    65.16048,  164.81447
  "TT-WBT-5"    "Tussock tundra, willow-birch tundra",    65.16603,  164.81821
  "WBT-1"       "Willow-birch tundra",                    65.16422,  164.83080
  "WBT-3"       "Willow-birch tundra",                    65.15993,  164.81975
  "WBT-4"       "Willow-birch tundra",                    65.15939,  164.82047
  "WBT-5"       "Willow-birch tundra",                    65.16524,  164.82913
  "DSLT-1"      "Dwarf-shrub, lichen tundra",             65.16550,  164.82451
  "DSLT-2"      "Dwarf-shrub, lichen tundra",             65.15924,  164.82753
  "DSLT-3"      "Dwarf-shrub, lichen tundra",             65.16244,  164.83061
  "DSLT-4"      "Dwarf-shrub, lichen tundra",             65.15875,  164.82368
  "DSLT-5"      "Dwarf-shrub, lichen tundra",             65.16181,  164.82494
  "AS-1"        "Alder shrubland",                        65.16483,  164.82314
  "AS-2"        "Alder shrubland",                        65.15861,  164.82213
  "AS-3"        "Alder shrubland",                        65.16179,  164.83173
  "AS-4"        "Alder shrubland",                        65.16428,  164.82372
  "AS-5"        "Alder shrubland",                        65.15751,  164.82510
  "NAMC-2"      "Non-acidic mountain complex",            65.16265,  164.82611
  "NAMC-3"      "Non-acidic mountain complex",            65.16119,  164.82651
  "NAMC-4"      "Non-acidic mountain complex",            65.15863,  164.82516
  "NAMC-5"      "Non-acidic mountain complex",            65.15730,  164.82515
  ```

It would be really nice to get a visual on how these points relate to the IEM 1x1km pixel grid. Do all the points fall within one pixel? How close is the IEM vegetation map to agreeing with the classification of the field sites?

> Note: There many other ways to carry out the following process using completely different software. If you are familar with GIS software such as Q or Arc, then that might be an easier path to follow.

First I want to simply plot the field sites on a basemap and see where they are. This is accomplished (after some frustration) with the `mpl_toolkit.basemap` package:

	```
	#!/usr/bin/env python

	import numpy as np
	import matplotlib.pyplot as plt
	from mpl_toolkits.basemap import Basemap

	# Copied from excel sheet to a text editor and then used block editing
	# to add commas, etc...
	field_sites = [
	  ["TT-2"    , "Tussock tundra",                      65.16225,  164.80856,],
	  ["TT-3"    , "Tussock tundra",                      65.16626,  164.81894,],
	  ["TT-4"    , "Tussock tundra",                      65.16720,  164.81679,],
	  ["TT-5"    , "Tussock tundra",                      65.15893,  164.81047,],
	  ["TT-WBT-4", "Tussock tundra, willow-birch tundra", 65.16048,  164.81447,],
	  ["TT-WBT-5", "Tussock tundra, willow-birch tundra", 65.16603,  164.81821,],
	  ["WBT-1"   , "Willow-birch tundra",                 65.16422,  164.83080,],
	  ["WBT-3"   , "Willow-birch tundra",                 65.15993,  164.81975,],
	  ["WBT-4"   , "Willow-birch tundra",                 65.15939,  164.82047,],
	  ["WBT-5"   , "Willow-birch tundra",                 65.16524,  164.82913,],
	  ["DSLT-1"  , "Dwarf-shrub, lichen tundra",          65.16550,  164.82451,],
	  ["DSLT-2"  , "Dwarf-shrub, lichen tundra",          65.15924,  164.82753,],
	  ["DSLT-3"  , "Dwarf-shrub, lichen tundra",          65.16244,  164.83061,],
	  ["DSLT-4"  , "Dwarf-shrub, lichen tundra",          65.15875,  164.82368,],
	  ["DSLT-5"  , "Dwarf-shrub, lichen tundra",          65.16181,  164.82494,],
	  ["AS-1"    , "Alder shrubland",                     65.16483,  164.82314,],
	  ["AS-2"    , "Alder shrubland",                     65.15861,  164.82213,],
	  ["AS-3"    , "Alder shrubland",                     65.16179,  164.83173,],
	  ["AS-4"    , "Alder shrubland",                     65.16428,  164.82372,],
	  ["AS-5"    , "Alder shrubland",                     65.15751,  164.82510,],
	  ["NAMC-2"  , "Non-acidic mountain complex",         65.16265,  164.82611,],
	  ["NAMC-3"  , "Non-acidic mountain complex",         65.16119,  164.82651,],
	  ["NAMC-4"  , "Non-acidic mountain complex",         65.15863,  164.82516,],
	  ["NAMC-5"  , "Non-acidic mountain complex",         65.15730,  164.82515,],
	]

	# Field point min/max
	#
	#    +---------- 65.16720 -----------+ 
	#    |                               |
	# 164.83173                    164.80856
	#    |                               |
	#    +---------- 65.15730 -----------+
	  
	# Resolution options: coarse, low, intermediate, high, fine (clihf)
	# High resolution is slow...
	m = Basemap(
			width=600000, 
			height=437500, 
			resolution='i', 
			projection='laea', 
			lon_0=-163.606, lat_0=65.56
	)
	m.drawcoastlines()
	m.drawcountries()
	m.fillcontinents(color='coral',lake_color='aqua', zorder=0) # <-- zorder IS ESSENTIAL!!!!
	m.drawmapboundary(fill_color='aqua')

	# Convert from geographic coordinates to map coordinates (meters from origin?)
	lats = [i[2] for i in field_sites]
	lons = [-1.0*i[3]for i in field_sites] # <-- "-165"
	lons2 = 180+(180-(-1*np.array(lons)))  # <-- "195"
	x, y = m(lons2, lats)

	points = m.scatter(x,y, marker='o', color='k')

	plt.show(block=False)
	```

> Note: Using `IPython.embed()` after the `plt.show()`, you should be able to run the remainder of the snippets in this example.

[[  basic map with points ]]
[[ map, but zoom in to see arangement of points ]]


Next I want to look at the IEM vegetation map (from SNAP), just to get an idea of what the area looks like. The SNAP data is distributed as a `.tif` file, and due to the way color scaling works for OSX Preview, it is not very useful to look at the `.tif`:

[[images/workflow-example-examine-different-area/preview-tif.png]]

So my process is to convert the `.tif` to `.nc` and then use the `ncview` program to view the file:

  $ gdalwarp -of netCDF -co WRITE_LONLAT=YES iem_ancillary_data/Landcover/LandCover_iem_TEM_2005.tif temopoary-veg.nc

Using `ncview` is also nice because it has a bunch of features for looking at both the data in the `tif` file and also the geographic coordinates associated with the data.

	$ ncview temporary-veg.nc

[[images/workflow-example-examine-different-geographic-area/]] # image of ncview, overview...

Using `ncview`'s readout of both latitude and longitude as well as the pixel coordinates, (i and j), we could carefully examine all the coordinates of the field sites and get an idea where the sites are in relation to the IEM pixels. But that would be very tedious. So ideally we can find a way to overlay the IEM vegetation map pixels with the field site pixels. The first step is simply opening the vegetation mapm and displaying it:


  ```
  vf = nc.Dataset("../snap-data/temporary-veg.nc", 'r')
	plt.figure()
  plt.imshow(vf.variables['Band1'][1000:1500,50:550], origin='lower')

  ```

We have to specify `origin='lower'` because the default for `matplotlib` is to use the upper left corner as the (0,0) point, whereas `ncview` defaults to lower left. Also, we've taken a crude slice of the data, just to zoom in on our area of interest a bit more. The values to use for the slice were chosen by a combination of trial and error, and examining the (i,j) pixel coordinates with `ncview`.

To get the field site points overlaid on the image of the IEM vegetation map data, my first instinct was to use another call to `plt.imshow()`, but then I realized that I would need to be able build a regular rectangular grid of points and then color in only the pixels that contain the field-site (lat, lon) pairs. This is not totally straight forward as the IEM vegetation map projection means that the longitude and latitude don't vary perfectly linearly across the map. You can see this by viewing the "Lat" or "Lon" variables in `temporary-veg.nc` using `ncview`.

Then I realized that the `mpl_toolkits.basemap` package has a facility for translating between latitude and longitude and "map coordinates" (I think in meters from the origin of the projected map?). So instead of plotting the field points on the vegetation image, I ended up plotting the IEM vegetation points on a Basemap with the field points.

This method of plotting will draw one circle for every IEM vegetation pixel (1x1km cell), and I've found that the `plt.scatter()` function can be slow with many points, so it makes sense to select a subset of the full IEM vegetation map. Also, it was also necessary to re-work the Longitude coordinates to fit the form expected by `mpl_toolkits.basemap` (from +/-180 degees to 0-360 degrees). For a subsequent step, it was also helpful to "flatten" the 2-D array that was returned by slicing the data from the netcdf file.

	```
  LATS = vf.variables['lat'][1200:1275,200:275].reshape(5625,)
  LONS = 180+(180-(-1*np.array(vf.variables['lon'][1200:1275,200:275].reshape(5625,))))
	```

Then we can find our X, Y coordinate vectors using the `Basemap()` instance we created above:

	```
	X, Y = m(LONS, LATS)
	```

Finally, we can actually plot the points on the map, assigning a different color for each vegetation class. The default name for the 

	```
  veg_values = vf.variables['Band1'][1200:1275, 200:275].reshape(5625,)
  color_map = ['r', 'orange','y','g','c','b','m','k','w']
  color_vec = [color_map[i] for i in veg_values]
  veg_legend = [
    "BLANK",
    "black spruce forest",
    "white spruce forest",
    "deciduous forest",
    "shrub tundra",
    "tussock tundra",
    "wet sedge tundra",
    "heath tundra",
    "maritime forest"
  ]
  color_label_vec = [veg_legend[i] for i in veg_values]


  X, Y = m(LONS, LATS)
  points = m.scatter(X, Y, marker='o', color=color_vec)
  for i in np.arange(0,8):
    p = plt.scatter(np.arange(0,8), np.arange(0,8), marker='o', color=color_map[i], label=veg_legend[i])
  plt.legend()
  ```

[[ zoomed out view of veg points on map ]]

Zooming in, we can find the field points in the lower part of the grid of IEM vegetation map points. All the field points fall within a roughly 1x1km area and we can see that the IEM veg map points are on a regular grid. Also, while the field points cover 6 vegetation types, the pixels near the field points are only 'shrub tundra'. The nearest 'tussock tundra' pixel is about 4km to the east.

[[ zoomed in, regular slice]]

One way to find the (i,j) coordinates of tussock tundra pixel is to run the plotting commands again, but experimenting with the slice of data to grab from the IEM vegetation map file. For example, using slice `1205:1215, 228:238`, we can easily count the offset to the closest for the 'tussock tundra' pixel in the IEM Vegetation map. We can actually just use this slice (or these pixel coordinates) to create a sample 10x10km input dataset for `dvmdostem`, using the `create_region_input.py` script.

[[ zoomed in, pared down slice ]]

# Preparing the dataset

With the slice selected, now we can move on to preparing the dataset. This is quite easy using the `scripts/create_region_input.py`. There are a few small idiosyncracies with the script, but with those addressed, it is not difficult. Two of the odd points with the script are: on some computers, it won't create datasets smaller than 10x10pixels (some kind GDAL error), and the default location where the prepared datasets end up is usually not quite right and you have to manually move the files into their final home.

With some trial and error, I discovered that the `gdal_translate` call that is is used to do the subsetting in our `create_region_input.py` script does it's referncing from the upper left corner, while `ncview` and `matplotlib` (due to passing `origin='lower'` to `plt.imshow()`) use the lower left corner for the zero-zero point. So to find the offset we need, we have to convert. For this it is handy to find the pixel dimensions:

	$ gdalinfo ../snap-data/temporary-veg.nc 
	Driver: netCDF/Network Common Data Format
	Files: ../snap-data/temporary-veg.nc
	Size is 2560, 1850
	Coordinate System is:
	PROJCS["Albers_Conic_Equal_Area",
	...

Then we can convert our offset from the lower left corner to an offset from the upper right corner:

	1850 - 1215 = 635

And finally, try calling the input-creation script. For prototyping we will ask for just 10 years because it is faster. Actually for preparing the veg dataset, this is not important, as it does not have a time dimension, but when we are working with the climate, (or fire), preparing all the years can be a little slow.

	$ ./scripts/create_region_input.py --tifs ../snap-data/ --tag SewardPen --years 10 --yoff 635 --xoff 228 --xsize 10 --ysize 10 --which veg
	Parsing command line arguments
	args:  Namespace(crtf_only=False, outdir='some-dvmdostem-inputs', start_year=0, tag='SewardPen', tifs='../snap-data/', which='veg', xoff='228', xsize=10, years=10, yoff='635', ysize=10)
	Will be looking for files in:       ../snap-data/
	Will be (over)writing files to:     some-dvmdostem-inputs/SewardPen_10x10
	Creating a vegetation classification file, 10 by 10 pixels. Fill with random data?: None
	Input file size is 2560, 1850
	0...10...20...30...40...50...60...70...80...90...100 - done.
	DONE
	
This creates a file in some-dvmdostem-inputs/SewarcPen_10x10 that we can then compare with our plotted dots to make sure that we have the offsets specified correctly:

[[ image of plotted dots, zoomed in ]]
[[ image of ncview of new file, showing same pattern ]]

Finally, with this done, we can create the entire input dataset. 

	$ ./scripts/create_region_input.py --tifs ../snap-data/ --tag Seward --years -1 --yoff 635 --xoff 228 --xsize 10 --ysize 10 --which all

> This takes about 30 minutes on a laptop; the script has not been parallelized, and could probably be made much more efficient.































