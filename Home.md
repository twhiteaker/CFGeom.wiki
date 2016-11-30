_Version 0.01.0_

# DRAFT - NetCDF-CF Convention for Representing Simple Geometries

## Overview

 * Describe purpose and provide justification. 
 * Identify the scope of the specification.

## Terminology

 * Contiguous Ragged Array
 * Exterior
 * Geometry
 * Geometry Type
 * Hole
 * Interior
 * Multi-Part Geometry
 * Ragged Array
 * Single-Part Geometry
 * Start Index

## New Attributes and Standard Names

### For lines and geometries
**geom_type**
Options: point, multipolygon, multiline  
Carried by a coordinate index and indicates the type of geometry present.

**geom_coordinates**  
Carried by a coordinate index and indicates the x and y variables the index refers to.

**geom_dimension**
Carried by a coordinate index. Indicates the so-called instance dimension that has the same length as the number of geometries represented by the coordinate index.

**stop_encoding**
Options: vlen, cra  
Carried by a coordinate index and indicates the type of encoding used at to terminate each geometry.

**outer_ring_order**
Options: anticlockwise, clockwise  
Carried by a coordinate index for polygons only and indicates the ring order used for encoded polygons.

**closure_convention**
Options: last_node_equals_first, last_node_independent_of_first
Carried by a coordinate index for polygons only and indicates the convention used to close polygons.

**hole_break_value**
Carried by a coordinate index for polygons only. Indicates the numerical value used to indicate a hole is the next coordinate ring.

**multipart_break_value**
Carried by a coordinate index for multilines and multipolygons. Indicates the numerical value used to indicate that the next coordinate ring is an additional polygon in the current geometry.

**contiguous_ragged_dimension**
Carried by a contiguous ragged array geometry stop variable. Indicates the dimension that should be interpreted with the values in this variable.

**standard_name = "geometry x node"**  
Also: "geometry y node" and "geometry z node"  
Carried by variables containing geospatial coordinate information. 

### For extension of the CF timeSeries featureType. (Proposed)
**featureType = "timeSeries"**
Allow this attribute to be carried by any variable indicating that it should be interpreted as a timeSeries featureType. 

**standard_name = "instance_id"**
This proposed new standard name could be used like 'station_id' but is more appropriate for identifying any feature type. 

This proposal adopts all over aspects of the timeSeries feature type such as _cf_role_ for feature identifiers, 

## Enhanced Data Model (NetCDF 4 Ragged Arrays)

 * CDL for Point, LineString, and Polygon + Descriptions

## Legacy Data Model (NetCDF 3 or 4 Contiguous Ragged Arrays)

 * CDL for Point, LineString, and Polygon + Descriptions

## Encoding Multi-Part Geometries

For multipart geometries, the coordinate index variable shall include a negative integer flagging the start of each new part to the current feature with the exception of the first part. The variable shall include an attribute named `multipart_break_value` to indicate the value of the flag.

## Polygon Encoding Considerations

The ecosystem of polygon specifications and software implementations of those specifications varies in how polygons are encoded. For example, some specifications require the last node of a polygon to be equivalent to the first as in the triangle described by the four nodes (0 0, 2 0, 1 2, 0 0), whereas others can represent a triangle with only three nodes as in (0 0, 2 0, 1 2).  In general, we recommend following conventions described in [ [OGC_SFA] ](#ogc_sfa), which define a polygon as follows:

> A Polygon is a planar Surface defined by 1 exterior boundary and 0 or more interior boundaries. Each interior
> boundary defines a hole in the Polygon.

### Polygon Node Order within Rings (Polygon Holes)

For coordinate index variables with attribute `geom_type = "polygon"` or `geom_type = "multipolygon"`, if holes are present in one or more polygon features, the coordinate index values shall include a negative integer flagging the start of each hole. In this case, the variable shall include a `hole_break_value` attribute to indicate the flag value. Hole indices must be preceded by the coordinate indices of the polygon exterior (i.e. exterior indices - hole break value - hole/interior indices).

Nodes within a polygon exterior or interior boundary (also known as a ring) are encoded clockwise or anticlockwise around the polygon.  Geospatial software may use the [ [Shoelace-alrogithm] ](#shoelace) to compute polygon area. This method requires that the order of nodes within the outer ring is opposite that of any holes. Therefore, we require that node orientation of holes is opposite that of outer rings. We recommend following the [ [OGC_SFA] ](#ogc_sfa) convention of using anticlockwise order for outer rings and clockwise order for holes.

We recommend that the polygon node order be specified by the attribute `outer_ring_order` which is assigned to the coordinate index variable for the polygon geometry. The values currently defined for `outer_ring_order` are: 

`anticlockwise`  
Node order for the outer polygon ring is anticlockwise. Node order of any inner polygon rings is clockwise.

`clockwise`  
Node order for the outer polygon ring is clockwise. Node order of any inner polygon rings is anticlockwise.

### First and Last Node Equivalence

We recommend following the [ [OGC_SFA] ](#ogc_sfa) convention of topologically closing polygons by making the first and last polygon node coordinates within a ring equivalent. We recommend that the closure convention be specified by the attribute `closure_convention` which is assigned to the coordinate index variable for the polygon geometry. The values currently defined for `closure_convention` are: 

`last_node_equals_first`  
The last node in the coordinates of each polygon ring is equivalent to the first node in the same ring.

`last_node_independent_of_first`  
The last node in the coordinates of each polygon ring may or may not be equivalent to the first node in the same ring.

## Multiple Geometry Abstractions (Point and Polygon) In a Single Group

## Adding a Coordinate Reference System (CRS)

## Associating Geometries with Data Variables

## Reference Implementations

### Python

### R

## Bibliography

### References

* <a name="ogc_sfa"></a>[OGC_SFA] [OpenGIS Implementation Standard for Geographic information - Simple feature access - Part 1: Common architecture](http://www.opengeospatial.org/standards/sfa). OGC document 06-103r4 version 1.2.1. 28 May 2011.
* <a name="shoelace"></a>[Shoelace-alrogithm] [Shoelace formula](https://en.wikipedia.org/wiki/Shoelace_formula). Wikipedia.