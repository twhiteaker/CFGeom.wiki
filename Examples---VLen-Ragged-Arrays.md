# Examples - VLen Ragged Arrays (NetCDF4 Only)
Created 2016-06-28 14:56:25.934638

## Point (2D)
Well-Known Text (WKT): ```POINT (30 10)```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 1 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "point" ;
    string coordinate_index:coordinates = "x y" ;
    coordinate_index:multipart_break_value = -1LL ;
  double x(node) ;
  double y(node) ;
data:

 coordinate_index = {0, 1} ;

 x = 30 ;

 y = 10 ;
}
```
## Point (3D)
Well-Known Text (WKT): ```POINT Z (30 10 100)```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 1 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "point" ;
    string coordinate_index:coordinates = "x y z" ;
    coordinate_index:multipart_break_value = -1LL ;
  double x(node) ;
  double y(node) ;
  double z(node) ;
data:

 coordinate_index = {0, 1, 2} ;

 x = 30 ;

 y = 10 ;

 z = 100 ;
}
```
## LineString (2D)
Well-Known Text (WKT): ```LINESTRING (30 10, 10 30, 40 40)```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 3 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "linestring" ;
    string coordinate_index:coordinates = "x y" ;
    coordinate_index:multipart_break_value = -1LL ;
  double x(node) ;
  double y(node) ;
data:

 coordinate_index = {0, 1, 2} ;

 x = 30, 10, 40 ;

 y = 10, 30, 40 ;
}
```
## LineString (3D)
Well-Known Text (WKT): ```LINESTRING Z (30 10 100, 10 30 200, 40 40 300)```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 3 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "linestring" ;
    string coordinate_index:coordinates = "x y z" ;
    coordinate_index:multipart_break_value = -1LL ;
  double x(node) ;
  double y(node) ;
  double z(node) ;
data:

 coordinate_index = {0, 1, 2} ;

 x = 30, 10, 40 ;

 y = 10, 30, 40 ;

 z = 100, 200, 300 ;
}
```
## Polygon (2D)
Well-Known Text (WKT): ```POLYGON ((30 10, 40 40, 20 40, 10 20, 30 10))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 5 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "polygon" ;
    string coordinate_index:coordinates = "x y" ;
    coordinate_index:multipart_break_value = -1LL ;
    coordinate_index:hole_break_value = -2LL ;
    string coordinate_index:outer_ring_order = "anticlockwise" ;
    string coordinate_index:closure_convention = "last_node_equals_first" ;
  double x(node) ;
  double y(node) ;
data:

 coordinate_index = {0, 1, 2, 3, 4} ;

 x = 30, 40, 20, 10, 30 ;

 y = 10, 40, 40, 20, 10 ;
}
```
## Polygon (3D)
Well-Known Text (WKT): ```POLYGON Z ((30 10 100, 40 40 200, 20 40 300, 10 20 400, 30 10 500))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 5 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "polygon" ;
    string coordinate_index:coordinates = "x y z" ;
    coordinate_index:multipart_break_value = -1LL ;
    coordinate_index:hole_break_value = -2LL ;
    string coordinate_index:outer_ring_order = "anticlockwise" ;
    string coordinate_index:closure_convention = "last_node_equals_first" ;
  double x(node) ;
  double y(node) ;
  double z(node) ;
data:

 coordinate_index = {0, 1, 2, 3, 4} ;

 x = 30, 40, 20, 10, 30 ;

 y = 10, 40, 40, 20, 10 ;

 z = 100, 200, 300, 400, 500 ;
}
```
## MultiPoint (2D)
Well-Known Text (WKT): ```MULTIPOINT ((10 40), (40 30), (20 20), (30 10))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 4 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "multipoint" ;
    string coordinate_index:coordinates = "x y" ;
    coordinate_index:multipart_break_value = -1LL ;
  double x(node) ;
  double y(node) ;
data:

 coordinate_index = {0, 1, -1, 2, 3, -1, 4, 5, -1, 6, 7} ;

 x = 10, 40, 20, 30 ;

 y = 40, 30, 20, 10 ;
}
```
## MultiPoint (3D)
Well-Known Text (WKT): ```MULTIPOINT Z ((10 40 100), (40 30 200), (20 20 300), (30 10 400))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 4 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "multipoint" ;
    string coordinate_index:coordinates = "x y z" ;
    coordinate_index:multipart_break_value = -1LL ;
  double x(node) ;
  double y(node) ;
  double z(node) ;
data:

 coordinate_index = {0, 1, 2, -1, 3, 4, 5, -1, 6, 7, 8, -1, 9, 10, 11} ;

 x = 10, 40, 20, 30 ;

 y = 40, 30, 20, 10 ;

 z = 100, 200, 300, 400 ;
}
```
## MultiLineString (2D)
Well-Known Text (WKT): ```MULTILINESTRING ((10 10, 20 20, 10 40), (40 40, 30 30, 40 20, 30 10))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 7 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "multilinestring" ;
    string coordinate_index:coordinates = "x y" ;
    coordinate_index:multipart_break_value = -1LL ;
  double x(node) ;
  double y(node) ;
data:

 coordinate_index = {0, 1, 2, -1, 3, 4, 5, 6} ;

 x = 10, 20, 10, 40, 30, 40, 30 ;

 y = 10, 20, 40, 40, 30, 20, 10 ;
}
```
## MultiLineString (3D)
Well-Known Text (WKT): ```MULTILINESTRING Z ((10 10 100, 20 20 200, 10 40 300), (40 40 100, 30 30 200, 40 20 300, 30 10 400))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 7 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "multilinestring" ;
    string coordinate_index:coordinates = "x y z" ;
    coordinate_index:multipart_break_value = -1LL ;
  double x(node) ;
  double y(node) ;
  double z(node) ;
data:

 coordinate_index = {0, 1, 2, -1, 3, 4, 5, 6} ;

 x = 10, 20, 10, 40, 30, 40, 30 ;

 y = 10, 20, 40, 40, 30, 20, 10 ;

 z = 100, 200, 300, 100, 200, 300, 400 ;
}
```
## MultiPolygon (2D)
Well-Known Text (WKT): ```MULTIPOLYGON (((30 20, 45 40, 10 40, 30 20)), ((15 5, 40 10, 10 20, 5 10, 15 5)))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 9 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "multipolygon" ;
    string coordinate_index:coordinates = "x y" ;
    coordinate_index:multipart_break_value = -1LL ;
    coordinate_index:hole_break_value = -2LL ;
    string coordinate_index:outer_ring_order = "anticlockwise" ;
    string coordinate_index:closure_convention = "last_node_equals_first" ;
  double x(node) ;
  double y(node) ;
data:

 coordinate_index = {0, 1, 2, 3, -1, 4, 5, 6, 7, 8} ;

 x = 30, 45, 10, 30, 15, 40, 10, 5, 15 ;

 y = 20, 40, 40, 20, 5, 10, 20, 10, 5 ;
}
```
## MultiPolygon (3D)
Well-Known Text (WKT): ```MULTIPOLYGON Z (((30 20 100, 45 40 200, 10 40 300, 30 20 400)), ((15 5 100, 40 10 200, 10 20 300, 5 10 400, 15 5 500)))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 9 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "multipolygon" ;
    string coordinate_index:coordinates = "x y z" ;
    coordinate_index:multipart_break_value = -1LL ;
    coordinate_index:hole_break_value = -2LL ;
    string coordinate_index:outer_ring_order = "anticlockwise" ;
    string coordinate_index:closure_convention = "last_node_equals_first" ;
  double x(node) ;
  double y(node) ;
  double z(node) ;
data:

 coordinate_index = {0, 1, 2, 3, -1, 4, 5, 6, 7, 8} ;

 x = 30, 45, 10, 30, 15, 40, 10, 5, 15 ;

 y = 20, 40, 40, 20, 5, 10, 20, 10, 5 ;

 z = 100, 200, 300, 400, 100, 200, 300, 400, 500 ;
}
```
## Polygon with One Interior Ring (2D)
Well-Known Text (WKT): ```POLYGON ((35 10, 45 45, 15 40, 10 20, 35 10), (20 30, 35 35, 30 20, 20 30))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 9 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "polygon" ;
    string coordinate_index:coordinates = "x y" ;
    coordinate_index:multipart_break_value = -1LL ;
    coordinate_index:hole_break_value = -2LL ;
    string coordinate_index:outer_ring_order = "anticlockwise" ;
    string coordinate_index:closure_convention = "last_node_equals_first" ;
  double x(node) ;
  double y(node) ;
data:

 coordinate_index = {0, 1, 2, 3, 4, -2, 5, 6, 7, 8} ;

 x = 35, 45, 15, 10, 35, 20, 35, 30, 20 ;

 y = 10, 45, 40, 20, 10, 30, 35, 20, 30 ;
}
```
## Polygon with One Interior Ring (3D)
Well-Known Text (WKT): ```POLYGON Z ((35 10 100, 45 45 200, 15 40 300, 10 20 400, 35 10 500), (20 30 100, 35 35 200, 30 20 300, 20 30 400))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 9 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "polygon" ;
    string coordinate_index:coordinates = "x y z" ;
    coordinate_index:multipart_break_value = -1LL ;
    coordinate_index:hole_break_value = -2LL ;
    string coordinate_index:outer_ring_order = "anticlockwise" ;
    string coordinate_index:closure_convention = "last_node_equals_first" ;
  double x(node) ;
  double y(node) ;
  double z(node) ;
data:

 coordinate_index = {0, 1, 2, 3, 4, -2, 5, 6, 7, 8} ;

 x = 35, 45, 15, 10, 35, 20, 35, 30, 20 ;

 y = 10, 45, 40, 20, 10, 30, 35, 20, 30 ;

 z = 100, 200, 300, 400, 500, 100, 200, 300, 400 ;
}
```
## MultiPolygon with One Interior Ring (2D)
Well-Known Text (WKT): ```MULTIPOLYGON (((40 40, 20 45, 45 30, 40 40)), ((20 35, 10 30, 10 10, 30 5, 45 20, 20 35), (30 20, 20 15, 20 25, 30 20)))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 14 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "multipolygon" ;
    string coordinate_index:coordinates = "x y" ;
    coordinate_index:multipart_break_value = -1LL ;
    coordinate_index:hole_break_value = -2LL ;
    string coordinate_index:outer_ring_order = "anticlockwise" ;
    string coordinate_index:closure_convention = "last_node_equals_first" ;
  double x(node) ;
  double y(node) ;
data:

 coordinate_index = {0, 1, 2, 3, -1, 4, 5, 6, 7, 8, 9, -2, 10, 11, 12, 13} ;

 x = 40, 20, 45, 40, 20, 10, 10, 30, 45, 20, 30, 20, 20, 30 ;

 y = 40, 45, 30, 40, 35, 30, 10, 5, 20, 35, 20, 15, 25, 20 ;
}
```
## MultiPolygon with One Interior Ring (3D)
Well-Known Text (WKT): ```MULTIPOLYGON Z (((40 40 100, 20 45 200, 45 30 300, 40 40 400)), ((20 35 100, 10 30 200, 10 10 300, 30 5 400, 45 20 500, 20 35 600), (30 20 100, 20 15 200, 20 25 300, 30 20 400)))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 14 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "multipolygon" ;
    string coordinate_index:coordinates = "x y z" ;
    coordinate_index:multipart_break_value = -1LL ;
    coordinate_index:hole_break_value = -2LL ;
    string coordinate_index:outer_ring_order = "anticlockwise" ;
    string coordinate_index:closure_convention = "last_node_equals_first" ;
  double x(node) ;
  double y(node) ;
  double z(node) ;
data:

 coordinate_index = {0, 1, 2, 3, -1, 4, 5, 6, 7, 8, 9, -2, 10, 11, 12, 13} ;

 x = 40, 20, 45, 40, 20, 10, 10, 30, 45, 20, 30, 20, 20, 30 ;

 y = 40, 45, 30, 40, 35, 30, 10, 5, 20, 35, 20, 15, 25, 20 ;

 z = 100, 200, 300, 400, 100, 200, 300, 400, 500, 600, 100, 200, 300, 400 ;
}
```
## Multiple MultiPolygons with Interior Rings (2D)
Well-Known Text (WKT): ```MULTIPOLYGON(((0 0, 20 0, 20 20, 0 20, 0 0), (1 1, 10 5, 19 1, 1 1), (5 15, 7 19, 9 15, 5 15), (11 15, 13 19, 15 15, 11 15)), ((5 25, 9 25, 7 29, 5 25)), ((11 25, 15 25, 13 29, 11 25)))```

Common Data Language (CDL):
```
netcdf _ncsg_describe_ {
types:
  int64(*) geom_VLType ;
dimensions:
  node = 25 ;
  geom = 1 ;
variables:
  geom_VLType coordinate_index(geom) ;
    string coordinate_index:geom_type = "multipolygon" ;
    string coordinate_index:coordinates = "x y" ;
    coordinate_index:multipart_break_value = -1LL ;
    coordinate_index:hole_break_value = -2LL ;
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