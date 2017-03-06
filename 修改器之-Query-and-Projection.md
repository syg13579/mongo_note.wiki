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

## 数组查询符
* $all  用于查找所有数组中包含all规定的所有的字段的数据

格式：

`{ <field>: { $all: [ <value1> , <value2> ... ] } }`

例子如下：

'db.inventory.find( { tags: { $all: [ "appliance", "school", "book" ] } } ) ' 

* $elemMatch  用于查找所有数组中包含elemMatch规定的所有条件的数据

   **和 projection中$elemMatch的区别 在于：**
      * $elemMatch(projection) 是在find中的第二个{}中，$elemMatch(query)是在find中的第一个{}中
      * $elemMatch(projection) 只显示第一个符合的结果，$elemMatch(query)显示所有的符合结果

格式：

`{ <field>: { $elemMatch: { <query1>, <query2>, ... } } }`

例子如下：

`{ results: { $elemMatch: { $gte: 80, $lt: 85 } } }`

* $size  用于查找所有数组中数据的个数是size所规定数量的数据

格式：

`db.collection.find( { field: { $size: 2 } } );`

例子如下：

`db.collection.find( { score: { $size: 1 } } );`


## projection 操作符
* $ 用语查询数组中符合条件的第一个元素

例子如下：

`db.students.find( { semester: 1, grades: { $gte: 85 } },
                  { "grades.$": 1 } )`

结果如下：

`{ "_id" : 1, "grades" : [ 87 ] }`

* $elemMatch    返回第一个符合elemMatch的数组元素 .   

   **和 Array query中$elemMatch的区别 在于：**
      * $elemMatch(projection) 是在find中的第二个{}中，$elemMatch(query)是在find中的第一个{}中
      * $elemMatch(projection) 只显示第一个符合的结果，$elemMatch(query)显示所有的符合结果

例子如下：

`{
 _id: 1,
 zipcode: "63109",
 students: [
              { name: "john", school: 102, age: 10 },
              { name: "jess", school: 102, age: 11 },
              { name: "jeff", school: 108, age: 15 }
           ]
}`

`db.schools.find( { zipcode: "63109" },
                 { students: { $elemMatch: { school: 102, age: { $gt: 10} } } } )`


结果如下

`{ "_id" : 1, "students" : [ { "name" : "john", "school" : 102, "age" : 10 } ] }`

* $slice  用于显示数组中的由slice规定个数的元素 

格式：db.collection.find( { field: value }, { array: {$slice: count } } );  用于显示数据中前count个元素，count为负数时显示数据中后count个元素

     db.collection.find( { field: value }, { array: {$slice: [skip,limit] } } ); 显示过滤掉前skip个元素后的limit个元素


  
