# Deprecated - A Proposal for Variable Length (VLEN, AKA Ragged) Dimensions and Arrays in NetCDF 3.0.

This was part of a progression toward the current proposal. This approach is deprecated but may be of interest to future efforts. While this approach has the advantage of random access to a given item, it was seen by the CF community as a second way of accomplishing the same thing as the current CF DSG CRA approach, and in practice computing a stop index on the fly from a CRA index takes little time (0.1 seconds for a CRA index into 2.7 million geometries as tested on a mediocre PC). The approach also has the disadvantage of requiring disambiguation regarding whether the index is zero- or one-based.

This is a general system for VLEN dimensions and arrays that is very similar to the Discrete Sampling Geometry (DSG) Contiguous Ragged Array (CRA) system.

Use cases:

* The ugrid proposal currently being developed includes a custom system for VLEN arrays.
* The Simple Geometries proposal currently being developed includes a custom system for VLEN arrays. A given geometry may have a few nodes or 10's or 1000's.
* Discrete Sampling Geometry. This would be an alternative to the current system for Contiguous Ragged Arrays.

Rationale: 

In all of the use cases, a standard NetCDF 3.0 system for VLEN dimensions and arrays would offer a much more compact, appropriate, and standard data structure for the VLEN data. It would be a general solution to the use cases above and a wide variety of other use cases. It would allow the CF 1.0 standard to avoid having different systems for ragged arrays in different sections of the standard.

Since VLEN dimensions/arrays and VLEN Strings are already supported by the NetCDF-C and -Java API's, it should be possible to enhance the library to use the same methods/interface to support reading VLEN dimensions/arrays
and Strings from an enhanced NetCDF-3 file.

Since VLEN dimensions/arrays are in NetCDF-4 files and will presumably be in CF 2.0, this proposal offers a bridge between NetCDF-3 and NetCDF-4 files, respectively. This extends the life and usefulness of NetCDF-3 files.

## Sample CDL showing 2 variables (polyLat and polyLon) that share the same VLEN dimension

```
dimensions:
    timeseries = 2 ;
    obs = 7 ;
variables:
    int timeseries_stop(timeseries) ;
    timeseries_stop:contiguous_ragged_dimension = "obs" ;
    double polyLat(obs) ;
    double polyLon(obs) ;

Sample values are:
timeseries_stop = {3, 7}; //the first timeseries has 3 values; the second has 4
polyLat = {22.1, 22.2, 22.3, 37.1, 37.2, 37.3, 37.4};
polyLon = {-141.1, -141.2, -141.3, 98.1, 98.2, 98.3, 98.4};
```
The variable names are not relevant to this proposal.

The attribute "contiguous_ragged_dimension" and its value (the name of a dimension) are the key to this proposal. A variable with this attribute MUST be an integer type (byte, short, or int) and may be a scalar or multidimensional.

Any variable that uses that named dimension is to be interpreted using the information encoded in timeseries_stop (in this case, the stop index for each timeseries feature). [The DSG CRA system encodes the length of each feature. By storing the stop index of each feature instead, we can make each VLEN chunk randomly accessible.]
More than one variable in a file can have a "contiguous_ragged_dimension" attribute, but each such attribute must have a different value.

If a variable with "contiguous_ragged_dimension" is a multidimensional variable, then you treat it as a 1-dimensional array by looking at all the dimension permutations in row-major order. (See the example below.)
This gives us a system in CF 1.x/netcdf-3 to parallel VLEN dimensions/arrays in CF 2.0/netcdf-4.
The approach described here works when the VLEN dimension is the rightmost dimension. It is possible to chain these structures to have the VLEN dimension in a different location or have a variable with multiple VLEN dimensions.

## A complete multidimensional example

```
If you wanted to store a 3-D array with 
[dimA=2][dimB=3][vlen=*] doubles, with
[0,0]={12.0, 17.0}
[0,1]={14.0, 9.0, 3.0}
[0,2]={ 5.0}
[1,0]={ 8.0}
[1,1]={ 2.0, 16.0, 15.0}
[1,2]={ 7.0, 1.0}
or stated another way: 
[0,0,0]=12.0
[0,0,1]=17.0 
[0,1,0]=14.0
[0,1,1]=9.0
[0,1,2]=3.0
[0,2,0]=5.0
[1,0,0]=8.0
[1,1,0]=2.0
[1,1,1]=16.0
[1,1,2]=15.0
[1,2,0]=7.0
[1,2,1]=1.0
then the CDL for the file is: 
```
```js
dimensions:
    dimA = 2 ;
    dimB = 3 ;
    dimC = 12 ;
variables:
    int var1(dimA, dimB) ;
        var1:contiguous_ragged_dimension = "dimC" ;
    double var2(dimC);
data:
 var1 = 2, 5, 6, 7, 10, 12 ;
 var2 = 12.0, 17.0, 14.0, 9.0, 3.0, 5.0, 8.0, 2.0, 16.0, 15.0, 7.0, 1.0 ;
```
```
The size of each of the VLEN sub arrays is {{2, 3, 1},{ 1, 3, 2}}
var1 would have {{2, 5, 6},{ 7, 10, 12}}
which is the stop index (1 past the last index) for each VLEN chunk.
var2 would have {12.0, 17.0, 14.0, 9.0, 3.0, 5.0, 8.0, 2.0, 16.0, 15.0, 7.0, 1.0}
```

## String Example

This example shows how to store names of some dwarf planets: Pluto, Ceres, Eris, Haumea, and Makemake.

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

## Multipolygon Example

This example shows how to store three multipolygons following the conventions for simple geometries proposed in this GitHub project. You can visualize these geometries using [Wicket](https://arthur-e.github.io/Wicket/sandbox-gmaps3.html).

Geometry 1: Multipolygon with three parts and three holes. There are 25 nodes with 30 indices required.  
Well-Known Text (WKT): ```MULTIPOLYGON(((0 0, 20 0, 20 20, 0 20, 0 0), (1 1, 10 5, 19 1, 1 1), (5 15, 7 19, 9 15, 5 15), (11 15, 13 19, 15 15, 11 15)), ((5 25, 9 25, 7 29, 5 25)), ((11 25, 15 25, 13 29, 11 25)))```

Geometry 2: Multipolygon with two parts and one hole. There are 14 nodes with 16 indices required.  
Well-Known Text (WKT): ```MULTIPOLYGON (((-40 -40, -20 -45, -45 -30, -40 -40)), ((-20 -35, -10 -30, -10 -10, -30 -5, -45 -20, -20 -35), (-30 -20, -20 -15, -20 -25, -30 -20)))```

Geometry 3: Multipolygon with two parts. There are 8 nodes with 9 indices required.  
Well-Known Text (WKT): ```MULTIPOLYGON (((30 20, 45 40, 10 40, 30 20)), ((25 5, 50 10, 30 15, 25 5)))```

```js
netcdf multipolygon_example {
dimensions:
    node = 47 ;
    indices = 55 ;
    geom = 3 ;
variables:
  int coordinate_index(indices) ;
      coordinate_index:geom_type = "multipolygon" ;
      coordinate_index:coordinates = "x y" ;
      coordinate_index:multipart_break_value = -1 ;
      coordinate_index:hole_break_value = -2 ;
      coordinate_index:outer_ring_order = "anticlockwise" ;
      coordinate_index:closure_convention = "last_node_equals_first" ;
  int coordinate_index_stop(geom) ;
      coordinate_index_stop:contiguous_ragged_dimension = "indices" ;
  double x(node) ;
  double y(node) ;
data:
coordinate_index = 0, 1, 2, 3, 4, -2, 5, 6, 7, 8, -2, 9, 10, 11, 12, -2, 13, 14, 15, 16, -1, 17, 18, 19, 20, -1, 21, 22, 23, 24, 25, 26, 27, 28, -1, 29, 30, 31, 32, 33, 34, -2, 35, 36, 37, 38, 39, 40, 41, 42, -1, 43, 44, 45, 46 ;
coordinate_index_stop = 30, 46, 55 ;
x = 0, 20, 20, 0, 0, 1, 10, 19, 1, 5, 7, 9, 5, 11, 13, 15, 11, 5, 9, 7, 5, 11, 15, 13, 11, -40, -20, -45, -40, -20, -10, -10, -30, -45, -20, -30, -20, -20, -30, 30, 45, 10, 30, 25, 50, 30, 25 ;
y = 0, 0, 20, 20, 0, 1, 5, 1, 1, 15, 19, 15, 15, 15, 19, 15, 15, 25, 25, 29, 25, 25, 25, 29, 25, -40, -45, -30, -40, -35, -30, -10, -5, -20, -35, -20, -15, -25, -20, 20, 40, 40, 20, 5, 10, 15, 5 ;
}
```