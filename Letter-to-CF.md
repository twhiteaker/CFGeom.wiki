As part of an EarthCube project for [advancing netCDF-CF](http://earthcube.org/group/advancing-netcdf-cf), we're developing an approach to represent simple geometries in netCDF-3 and enhanced netCDF-4. This could be used to associate stream discharge with river lines or surface runoff with watershed polygons for example.  We've drafted an initial approach and reference implementation on a GitHub [netCDF-CF-simple-geometry project](https://github.com/bekozi/netCDF-CF-simple-geometry), and now would greatly appreciate feedback from the CF community to make sure our scope is appropriate and that our approach would be acceptable.

## Scope

The result of this effort should be a standard that the CF timeSeries feature type could use to specify spatial 'coordinates' of a timeSeries variable.  A question for the CF community is, What are the geometry types that we should be targeting?  Speaking in terms of [WKT geometry types](https://en.wikipedia.org/wiki/Well-known_text), at a minimum, we will include Point, LineString, Polygon, Multipoint, MultiLineString, and MultiPolygon (i.e., WKT primitives and multipart geometries). Though they are not well-represented in WKT, we would also like to include circles and ellipses.  Should the other WKT types be included?  What about additional non-WKT types such as Bezier curves?

Deciding on what geometry types are important for CF users will greatly influence our design. If we stick with WKT primitives and multipart geometries, we can use an approach that feels very CF-like. The complexity involved with including other geometry types would steer us toward adopting an existing approach like WKT rather than inventing our own. 

## VLEN in netCDF-3

Driven by the possibility that different features will require different numbers of coordinates to describe their geometries, all of the approaches we've considered take advantage of variable length (VLEN) arrays in enhanced netCDF-4. To support netCDF-3, this required us to create a [VLEN approach for netCDF-3](https://github.com/bekozi/netCDF-CF-simple-geometry/wiki/VLEN-Arrays-in-NetCDF-3). Inspired by CF continuous ragged arrays (CRA), our approach drops the CRA `count` variable in favor of a `stop` variable that stores the stop index for each geometry within an array of geometry coordinates, thus allowing each geometry to be randomly accessible. The `stop` variable includes a `contiguous_ragged_dimension` attribute whose value is the name of the dimension for which stop indices apply (similar to the CRA `sample_dimension` attribute).  An example showing how strings can be stored with this approach is shown below.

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

## Simple Geometry Approaches


### With Only WKT Primitives and Multipart Geometries in Scope


### With Additional WKT Types in Scope

## Summary of Questions for the CF Community

1. Is our VLEN netCDF-3 approach acceptable?
2. Is a scope of [multi]point|line|polygon + ellipses enough, or should we accommodate all WKT types?
3. If we plan to support all WKT types, do you prefer the WKB-like or the WKT approach?

Thank you very much for considering our ideas and helping us with your valuable feedback!