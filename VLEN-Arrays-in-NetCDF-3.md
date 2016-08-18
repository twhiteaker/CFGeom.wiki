# A Proposal for Variable Length (VLEN, AKA Ragged) Dimensions and Arrays in NetCDF 3.0.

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
		dwarf_planet_name:stop_encoding = "cra" ;  // "cra" or "vlen". Should this be part of the spec?
	int dwarf_planet_name_stop(dwarf_planet) ;
		dwarf_planet_name_stop:contiguous_ragged_dimension = "dwarf_planet_chars" ;
data:
 dwarf_planet_name = "PlutoCeresErisHaumeaMakemake" ;
 dwarf_planet_name_stop = 5, 10, 14, 20, 28 ;
}
```