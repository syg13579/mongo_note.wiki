## 比较操作符

![](https://github.com/syg13579/mongo_note/blob/master/comparison1.jpeg)

例子如下:

db.inventory.find( { qty: { $gt: 20 } } )  //查找qty>20的 结果

db.inventory.find( { qty: { $in: [ 5, 15 ] } } )  //$in操作符 

db.inventory.find( { qty: { $nin: [ 5, 15 ] } } )  //$nin操作符

## 逻辑符
![](https://github.com/syg13579/mongo_note/blob/master/logical1.jpeg)

例子如下：

db.inventory.find( { $or: [ { quantity: { $lt: 20 } }, { price: 10 } ] } )  //$or操作符

db.inventory.find( { $and: [ { price: { $ne: 1.99 } }, { price: { $exists: true } } ] } )  //$and操作符

db.inventory.find( { price: { $not: { $gt: 1.99 } } } )   //$not操作符

db.inventory.find( { $nor: [ { price: 1.99 }, { sale: true } ]  } )   //$nor操作符

## 元素操作符
![](https://github.com/syg13579/mongo_note/blob/master/element1.jpeg)

例子如下：

Syntax:{field:{$exists:<boolean>}}     db.inventory.find({qty:{ $exists: true}})   //$exists操作符

$type对应的类型如下：

![](https://github.com/syg13579/mongo_note/blob/master/element_type.jpeg)

db.addressBook.find( { "zipCode" : { $type : 2 } } );    //BSON type number

db.addressBook.find( { "zipCode" : { $type : "string" } } );  //String alias

## 诊断符
![](https://github.com/syg13579/mongo_note/blob/master/evalution.jpeg)

* $mod  : 取模操作
* regex  : 正则表达式

例子如下：
   db.inventory.find( { qty: { $mod: [ 4, 0 ] } } )   //查找 除4余0的结果

   { name: { $regex: /acme.*corp/i} } 

   { name: { $regex: /acme.*corp/, $options: 'i'} }

   { name: { $regex: 'acme.*corp', $options: 'i'} }





