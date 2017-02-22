## 比较操作符

![](https://github.com/syg13579/mongo_note/blob/master/comparison1.jpeg)

例子如下:

db.inventory.find( { qty: { $gt: 20 } } )  //查找qty>20的 结果

db.inventory.find( { qty: { $in: [ 5, 15 ] } } )  //$in操作符 

db.inventory.find( { qty: { $nin: [ 5, 15 ] } } )  //$nin操作符



