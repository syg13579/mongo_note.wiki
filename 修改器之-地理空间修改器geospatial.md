## 地理空间修改器
![](https://github.com/syg13579/mongo_note/blob/master/geospatial1.png)

![](https://github.com/syg13579/mongo_note/blob/master/geospatial2.png)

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


