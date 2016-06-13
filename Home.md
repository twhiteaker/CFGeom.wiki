_Version 0.01.0_

# DRAFT - NetCDF-CF Convention for Representing Simple Geometries

## Overview

 * Describe purpose and provide justification. 
 * Identify the scope of the specification.

## Terminology

 * Continuous Ragged Array
 * Exterior
 * Geometry
 * Geometry Type
 * Hole
 * Interior
 * Multi-Part Geometry
 * Ragged Array
 * Single-Part Geometry
 * Start Index

## Enhanced Data Model (NetCDF 4 Ragged Arrays)

 * CDL for Point, LineString, and Polygon + Descriptions

## Legacy Data Model (NetCDF 3 or 4 Continuous Ragged Arrays)

 * CDL for Point, LineString, and Polygon + Descriptions

## Encoding Multi-Part Geometries

## Polygon Encoding Considerations

### First and Last Node Equivalence

Some polygon specifications and geospatial software require the last node defining polygon geometry to be equivalent to the first, while others do not.  For example, the nodes of a triangle could be represented as (0 0, 1 2, 2 0, 0 0) or (0 0, 1 2, 2 0). We recommend following the [ [OGC_SFA] ](#ogc_sfa) convention of topologically closing polygons by making the first and last polygon node coordinates equivalent. We recommend that the closure convention be specified by the attribute `closure_convention` which is assigned to the coordinate index variable for the polygon geometry. The values currently defined for `closure_convention` are: 

`last_node_equals_first`  
The last node in the coordinates of each polygon ring is equivalent to the first node in the same ring.

`last_node_independent_of_first`  
The last node in the coordinates of each polygon ring may or may not be equivalent to the first node in the same ring.

### Polygon Ring Order



## Multiple Geometry Abstractions (Point and Polygon) In a Single Group

## Associating Geometries with Data Variables

## Reference Implementations

### Python

### R

## Bibliography

### References

* <a name="ogc_sfa"></a>[OGC_SFA] [OpenGIS Implementation Standard for Geographic information - Simple feature access - Part 1: Common architecture](http://www.opengeospatial.org/standards/sfa). OGC document 06-103r4 version 1.2.1. 28 May 2011.