```
netcdf multipolygon_example {
dimensions:
 node = 47 ;
 part = 9 ;
 instance = 3 ;
 time = 5 ;
 strlen = 5 ;
variables:
 char instance_name(instance, strlen) ;
   instance_name:cf_role = "timeseries_id" ;
 double someVariable(instance) ;
   someVariable:long_name = "a variable describing a single-valued attribute of a polygon" ;
   someVariable:coordinates = "rep_x rep_y" ; // or maybe "sf" or "instance_name"?
 int time(time) ;
   time:units = "days since 2000-01-01" ;
 double someData(instance, time) ;
   someData:coordinates = "time rep_x rep_y" ; // or maybe "time sf" or "time instance_name"
   someData:featureType = "timeSeries" ;
   someData:geometry="sf";
 int sf; // containing variable -- datatype irrelevant because no data
   sf:geom_type = "multipolygon" ; // could be node_topology_type
   sf:node_count_variable="node_count";
   sf:geom_coordinates = "x y" ;
   sf:part_count = "part_node_count" ;
   sf:part_type = "part_type" ; // Note required unless polygons with holes present.
   sf:outer_ring_order = "anticlockwise" ; // not required if written in spec?
   sf:closure_convention = "last_node_equals_first" ; // not required if written in spec?
   sf:outer_type_code = 0 ; // not required if written in spec?
   sf:inner_type_code = 1 ; // not required if written in spec?
 int node_count(instance);
   node_count:long_name = “count of coordinates in each instance geometry" ;
 int part_node_count(part) ;
   part_node_count:long_name = “count of coordinates in each geometry part" ;
 int part_type(part) ;
   part_type:long_name = “type of each geometry part" ;
 double x(node) ;
   x:units = "degrees_east" ;
   x:standard_name = "longitude" ; // or projection_x_coordinate
   X:cf_role = "geometry_x_node" ;
 double y(node) ;
   y:units = "degrees_north" ;
   y:standard_name = “latitude” ; // or projection_y_coordinate
   y:cf_role = "geometry_y_node"
// global attributes:
    :Conventions = "CF-1.8" ;

data:

 instance_name =
  "flash",
  "bang",
  "pow" ;

 node_count = 25, 15, 7 ;

 part_node_count = 5, 4, 4, 4, 4, 8, 6, 8, 4 ;
 
 part_type = 0, 1, 1, 1, 0, 0, 0, 1, 0 ;

 x = 0, 20, 20, 0, 0, 1, 10, 19, 1, 5, 7, 9, 5, 11, 13, 15, 11, 5, 9, 7,
    5, 11, 15, 13, 11, -40, -20, -45, -40, -20, -10, -10, -30, -45, -20, -30, -20, -20, -30, 30, 
    45, 10, 30, 25, 50, 30, 25 ;

 y = 0, 0, 20, 20, 0, 1, 5, 1, 1, 15, 19, 15, 15, 15, 19, 15, 15, 25, 25, 29, 
    25, 25, 25, 29, 25, -40, -45, -30, -40, -35, -30, -10, -5, -20, -35, -20, -15, -25, -20, 20,
    40, 40, 20, 5, 10, 15, 5 ;

 someVariable = 1, 2, 3 ;

 time = 1, 2, 3, 4, 5 ;

 someData =
  1, 2, 3, 4, 5,
  1, 2, 3, 4, 5,
  1, 2, 3, 4, 5 ;
}
```