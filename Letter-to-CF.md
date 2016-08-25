As part of an EarthCube project for [advancing netCDF-CF](http://earthcube.org/group/advancing-netcdf-cf), we're developing an approach to represent simple geometries in netCDF-3 and enhanced netCDF-4. This could be used to associate stream discharge with river lines or surface runoff with watershed polygons for example.  We've drafted an initial approach and reference implementation on a GitHub [netCDF-CF-simple-geometry project](https://github.com/bekozi/netCDF-CF-simple-geometry), and now would greatly appreciate feedback from the CF community to make sure our scope is appropriate and that our approach would be acceptable.

## Scope

The result of this effort should be a standard that the CF timeSeries feature type could use to specify spatial 'coordinates' of a timeSeries variable.  A question for the CF community is, What are the geometry types that we should be targeting?  Speaking in terms of [WKT geometry types](https://en.wikipedia.org/wiki/Well-known_text), at a minimum, we will include Point, LineString, Polygon, Multipoint, MultiLineString, and MultiPolygon (i.e., WKT primitives and multipart geometries). Though they are not well-represented in WKT, we would also like to include circles and ellipses.  Should the other WKT types be included?  What about additional non-WKT types such as Bezier curves?

Deciding on what geometry types are important for CF users will greatly influence our design. If we stick with WKT primitives and multipart geometries, we can use an approach that feels very CF-like. The complexity involved with including other geometry types would steer us toward adopting an existing approach like WKT rather than inventing our own. 

## VLEN in netCDF-3

Driven by the possibility that different features will require different numbers of coordinates to describe their geometries, all of the approaches we've considered take advantage of variable length (VLEN) arrays in enhanced netCDF-4. To support netCDF-3, this required us to create a [VLEN approach for netCDF-3](https://github.com/bekozi/netCDF-CF-simple-geometry/wiki/VLEN-Arrays-in-NetCDF-3). Inspired by CF continuous ragged arrays (CRA), our approach drops the CRA **count** variable in favor of a **stop** variable that stores the stop index for each geometry within an array of geometry coordinates, thus allowing each geometry to be randomly accessible. The **stop** variable includes a `contiguous_ragged_dimension` attribute whose value is the name of the dimension for which stop indices apply (similar to the CRA `sample_dimension` attribute).  An example showing how strings can be stored with this approach is shown below.

```js
netcdf dwarf_planets {
dimensions:
	dwarf_planet = 5 ;  // number of dwarf planets described in this file
	dwarf_planet_chars = 28 ;  // total number of characters for all planet names
variables:
	char dwarf_planet_name(dwarf_planet_chars) ;
	int dwarf_planet_name_stop(dwarf_planet) ;
		dwarf_planet_name_stop:contiguous_ragged_dimension = "dwarf_planet_chars" ;
data:
 dwarf_planet_name = "PlutoCeresErisHaumeaMakemake" ;
 dwarf_planet_name_stop = 5, 10, 14, 20, 28 ;
}
```
See our [wiki page on GitHub](https://github.com/bekozi/netCDF-CF-simple-geometry/wiki/VLEN-Arrays-in-NetCDF-3) for more details and more complex examples.

## Simple Geometry Approaches

### With Only WKT Primitives and Multipart Geometries in Scope

With this narrower scope, we propose a CF-like solution including a VLEN **coordinate_index** variable which identifies the indices of geometry coordinates in separate coordinate arrays. The **coordinate_index** variable includes a `coordinates` attribute which stores the names of the coordinate variables and a `geom_type` attribute to indicate the geometry type.

For multipart geometries, the coordinate index variable shall include a negative integer flagging the start of each new part to the current feature with the exception of the first part. The variable shall include an attribute named `multipart_break_value` to indicate the value of the flag.

For polygon geometries with holes, the coordinate index values shall include a negative integer flagging the start of each hole. In this case, the variable shall include a `hole_break_value` attribute to indicate the flag value.

Other attributes on the coordinate index variable describe clockwise or anticlockwise node order for polygons and polygon closure convention. For additional details, see the [wiki](https://github.com/bekozi/netCDF-CF-simple-geometry/wiki).  With these concepts defined, an example for multipolygons with holes is shown below.  You can copy the WKT description below into [Wicket](https://arthur-e.github.io/Wicket/sandbox-gmaps3.html) if you'd like to see what the geometry in this example looks like.

Well-Known Text (WKT): ```MULTIPOLYGON(((0 0, 20 0, 20 20, 0 20, 0 0), (1 1, 10 5, 19 1, 1 1), (5 15, 7 19, 9 15, 5 15), (11 15, 13 19, 15 15, 11 15)), ((5 25, 9 25, 7 29, 5 25)), ((11 25, 15 25, 13 29, 11 25)))```

Common Data Language (CDL):
```js
netcdf multipolygon_example {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 25 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "multipolygon" ;
    string coordinate_index:coordinates = "x y" ;
    coordinate_index:multipart_break_value = -1 ;
    coordinate_index:hole_break_value = -2 ;
    string coordinate_index:outer_ring_order = "anticlockwise" ;
    string coordinate_index:closure_convention = "last_node_equals_first" ;
  double x(node) ;
  double y(node) ;
data:

 coordinate_index = 
    {0, 1, 2, 3, 4, -2, 5, 6, 7, 8, -2, 9, 10, 11, 12, -2, 13, 14, 15, 16, -1, 17, 18, 19, 20, -1, 21, 22, 23, 24} ;

 x = 0, 20, 20, 0, 0, 1, 10, 19, 1, 5, 7, 9, 5, 11, 13, 15, 11, 5, 9, 7, 5, 
    11, 15, 13, 11 ;

 y = 0, 0, 20, 20, 0, 1, 5, 1, 1, 15, 19, 15, 15, 15, 19, 15, 15, 25, 25, 29, 
    25, 25, 25, 29, 25 ;
}
```

You'll find additional examples on our [wiki](https://github.com/bekozi/netCDF-CF-simple-geometry/wiki/Examples---VLen-Ragged-Arrays). 

If more WKT types such as compound curves were to be included, the additional flags that would be required begins to make this approach a bit cumbersome for our taste. Thus using this approach hinges upon restricting our scope to primitives and multipart geometries. 

### With Additional WKT Types in Scope

If the goal is to support all WKT types, then we suggest adopting the WKT approach. One option might be to store well-known binary (WKB) directly, though this isn't very friendly to FORTRAN or netCDF-3.  Therefore, we suggest either storing WKT as a string or mimicking WKB with a float or double coordinate variable.

Storing WKT as a string would have the benefit of being human readable. NetCDF software developers could also take advantage of existing WKT parsers in Java and Python (though we haven't vetted the capabilities of such parsers) instead of writing their own. However, the inefficiency of WKT strings could become a problem for storing, e.g., all 2.7 million catchments within the National Hydrography Dataset.

An example using WKT for a multipolygon with two polygons is shown below.

```js
netcdf wkt_example {
dimensions:
    geom = 1 ;
    wkt_chars = 81 ;
variables:
    char wkt(wkt_chars) ;
    int wkt_stop(geom) ;
        wkt_stop:contiguous_ragged_dimension = "wkt_chars" ;
data:
 wkt = "MULTIPOLYGON (((30 20, 45 40, 10 40, 30 20)), ((15 5, 40 10, 10 20, 5 10, 15 5)))" ;
 wkt_stop = 81 ;
}
```

A more efficient approach would be to store coordinate values and WKB flags in a float or double coordinate variable. (See [this page](http://edndoc.esri.com/arcsde/9.1/general_topics/wkb_representation.htm) for WKB flags and an example.) However, this WKB-like approach is much less human readable. It may also require a custom parser to be written, though one could write the sequence of values for a given geometry to WKB and then utilize an existing WKB parser. 

Below is the same multipolygon with two polygons example using the WKB-like approach. 

```js
netcdf multipolygon_wkb_style {
dimensions:
    geom = 1 ;
    wkb_node = 26 ;
variables:
    int crs() ;
    int wkb(wkb_node) ;
    int wkb_stop(geom) ;
        wkb_stop:contiguous_ragged_dimension = "wkb_node" ;
data:

 wkb = 6, 2, 3, 1, 4, 30, 20, 45, 40, 10, 40, 30, 20, 3, 1, 5, 15, 5, 40, 10, 10, 20, 5, 10, 15, 5 ;

 wkb_stop = 26 ;
}
```

The wkb values explained:
6 - I am a multipolygon  
2 - I have two polygons  
3 - Polygon-1 says I am a polygon  
1 - I have one ring  
4 - My ring has four points  
30, 20, 45, 40, 10, 40, 30, 20 - first polygon's coordinates  
3 - Polygon-2 says I am a polygon  
1 - I have one ring  
5 - My ring has five points  
15, 5, 40, 10, 10, 20, 5, 10, 15, 5 - second polygon's coordinates  

## Summary of Questions for the CF Community

1. Is our VLEN netCDF-3 approach acceptable?
2. Is a scope of [multi]point|line|polygon + ellipses enough, or should we accommodate all WKT types?
3. If we plan to support all WKT types, do you prefer the WKB-like or the WKT approach?

Thank you very much for considering our ideas and helping us with your valuable feedback!