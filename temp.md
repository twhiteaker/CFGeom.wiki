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
  int geom_count(instance) ; // equivalent to the count variable in 9.3.3 contiguous ragged.
  	geom_count:geom_type = "multipolygon" ;
  	geom_count:geom_coordinates = "x y" ;
    geom_count:long_name = “count of coordinates in each instance geometry" ;
	geom_count:node_dimension = "node" ; // equivalent to sample_dimension attribute.
  int geom_part_count(part) ;
  	geom_part:node_count_variable = "geom_count" ;
    geom_part_count:outer_ring_order = "anticlockwise" ;
    geom_part_count:closure_convention = "last_node_equals_first" ;
  int geom_part_type(part) ;
	geom_part_type:part_count_variable = "geom_part_count" ;
    geom_part_type:outter_type_code = 0 ; // not required if written in spec?
    geom_part_type:inner_type_code = 1 ; // not required if written in spec?
  double x(node) ;
    x:units = "degrees_east" ;
    x:standard_name = "longitude" ; // or projection_x_coordinate
    X:cf_role = "geometry_x_node" ;
  double y(node) ;
    y:units = "degrees_north" ;
    y:standard_name = “latitude” ; // or projection_y_coordinate
    y:cf_role = "geometry_y_node"
  double someVariable(instance) ;
    someVariable:long_name = "a variable describing a single-valued attribute of a polygon" ;
  int time(time) ;
    time:units = "days since 2000-01-01" ;
  double someData(instance, time) ;
    someData:coordinates = "time x y" ;
    someData:featureType = "timeSeries" ;
// global attributes:
    :Conventions = "CF-1.8" ;
    :featureType = "timeSeries"

data:

 instance_name =
  "flash",
  "bang",
  "pow" ;

 geom_count = 25, 15, 7 ;

 geom_part_count = 5, 4, 4, 4, 4, 8, 6, 8, 4 ;
 
 geom_part_type = 0, 1, 1, 1, 0, 0, 0, 1, 0 ;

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