## 地理空间修改器
![](https://github.com/syg13579/mongo_note/blob/master/geospatial1.png)

![](https://github.com/syg13579/mongo_note/blob/master/geospatial2.png)


### 数据库存物理地址的格式

{ type: "<GeoJSON type>" , coordinates: <coordinates> }

{ type: "Point", coordinates: [ 40, 5 ] }

{ type: "LineString", coordinates: [ [ 40, 5 ], [ 41, 6 ] ] }

{
  type: "Polygon",
  coordinates: [ [ [ 0 , 0 ] , [ 3 , 6 ] , [ 6 , 1 ] , [ 0 , 0  ] ] ]
}等等
### geoWithin
寻找在某个地理范围内的数据 ，与之相配的形状有
* $box
* $polygon
* $center (defines a circle), and
* $centerSphere (defines a circle on a sphere)

例子如下：
``

	db.places.find(
			   {
			     loc: {
			       $geoWithin: {
			          $geometry: {
			             type : "Polygon" ,
			             coordinates: [ [ [ 0, 0 ], [ 3, 6 ], [ 6, 1 ], [ 0, 0 ] ] ]
			          }
			       }
			     }
			   }
			)

### geoIntersects

例子如下：
``

	db.places.find(
			   {
			     loc: {
			       $geoIntersects: {
			          $geometry: {
			             type: "Polygon" ,
			             coordinates: [
			               [ [ 0, 0 ], [ 3, 6 ], [ 6, 1 ], [ 0, 0 ] ]
			             ]
			          }
			       }
			     }
			   }
			)


### near
寻找在某个点附近的数据 ，与之相配的type有
* $point

例子如下：
``

	db.places.find(
			   {
			     location:
			       { $near :
			          {
			            $geometry: { type: "Point",  coordinates: [ -73.9667, 40.78 ] },
			            $minDistance: 1000,
			            $maxDistance: 5000
			          }
			       }
			   }
			)

### nearSphere
寻找在某个点附近的数据 ，与之相配的type有
* $point

例子如下：
``

	db.places.find(
			   {
			     location: {
			        $nearSphere: {
			           $geometry: {
			              type : "Point",
			              coordinates : [ -73.9667, 40.78 ]
			           },
			           $minDistance: 1000,
			           $maxDistance: 5000
			        }
			     }
			   }
			)


