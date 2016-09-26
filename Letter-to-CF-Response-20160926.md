Here's what I've got. Needs you guys' input, especially in bolded sections.

Dear Jonathan, 

Apologies for taking a bit to get back to you, but we wanted to be a deliberate in formulating our thoughts. We’ve responded to your sections in order rather than interleaving.

Need/purpose: Yes, you’ve got this mostly right. It’s common to have a collection of lines or polygons with associated time series, like a weather station, only the feature is a line or polygon rather than a point.

DSG wording: Our proposal would certainly necessitate changing the language in section 9.1 What it would change to depends on the outcome of this work.

Use of bounds to encode polygons: Since sets of polygons, leaving ‘meshes’ as would be encoded using UGRID aside for the moment, would never have the same number of nodes, having a dimension to hold the number of vertices, as you would for bounds, doesn’t work. Additionally, the cell bounds concept doesn’t include the structure and semantics needed to support MultiLines and MultiPolygons or holes. 

Use of UGRID: Others have already commented on this, and we’ll reiterate. The purpose of this addition to CF is to encode data stored in the typical ’simple features’ de-facto standard as is implemented by the shape file or geodatabase feature class/table types. The genesis of this work was with full knowledge of UGRID. The major difference is that this encodes polygons as independent unrelated features with no shared nodes or edges. There are details of UGRID that would complicated this use case and aspects of this that would not make sense in the context of a UGRID mesh.

Use of NetCDF4 vlen arrays: Yes, let’s leave that conversation for another time. We mostly want to be forward compatible understanding that vlen provides a more simple and some would say more elegant way of handling these data.

coordinate_index variable: Our example may not be complete enough to fully demonstrate the use case we are trying to describe. The example given, inspired by the DSG Continuous Ragged Array encoding, but uses a ‘stop’ variable rather than a ‘count’ variable. The detail that may not be apparent is that each ‘simple feature’, for which there may be the series variables, may actually be multiple polygons (with hole polygons or not) or lines. So in the example you suggest an ‘inside_outside’ variable, **we should maybe show an example where the geom dimension is more than 1 and a given ‘geom’ has multiple polygons prior to the ‘stop’ coordinate. The encoding of words was meant to convey this, but may not have been sufficient?**

Configurable break values: **I don’t remember why we did this.**

Clockwise/anticlockwise and closure: **I don’t have an opinion on this. Maybe there is an argument to be made? I think specifying how it should be done would be fine…**

Multiple Geometries: **Our example with the dimension geom=1 is meant to convey that it is incomplete. We should make one with geom=3 to be more clear? The use of ‘stop’ needs to be demonstrated with polygons.**