
# About
This project represents some kind of simple no-sql database which is based over SQL Server 2008.<br/>
The main part of the project is CleverDb Web Api which provides four main operation on the data by using json data format <br/>

    1. Insert data
    2. Get subtree of the object
    3. Find objects using special query sintax
    4. Get object by Id

# Data structure
## Object format
Distinct element in the databse named **CleverObject** and has four main fields

    - id
    - name
    - parentId
    - attributes [subobject]
Attributes of the **CleverObject** can be in three supported data types:

    - String
    - DateTime [in unix data representation (for instance: new Date(1483693654) will be equal 06.01.2017 12:08)]
    - Double


So the simple **CleverObject** might have the following form


```
{
    "id" : 123345325,
    "name" : "waterPump123",
    "parentId" : 324234,
    "attributes" : { 
      "power" : 324.342,
      "manufactured" : new Date(981115875),
      "manufacturer" : "Bosh Inc"
    }
}
```

The name of the **CleverObject** and **CleverAttribute** must be **less then 255 charachters** length,
and the attribute of String type must be **less then 3000** symbols length.


## Three hierachy

Data in the databse stored in hierachy manner. 
 
![Hierachy structure](https://goo.gl/AJPYmi)

Each **CleverObject** has [0..1] parent object, and [0..*] children.
 
# Database 
## Sample objectes description
Sample databse for this project can be downloaded via the [link](https://yadi.sk/d/NVdskj3y37HQGV). <br/>
In this database randomly generated objects of the following types:

     - Pump
     - Car 
     - Employee
     - Book

Each of which has [3-6] mandatory attributes:

    - Pump has "Дата установки", "Масса", "Производитель"
    - Car has "Дата выпуска", "Мощность двигателя", "Производитель"
    - Employee has "Год рождения", "Имя", "Фамилия", "Место жительства", "Рост", "Вес"
    - Book has "Дата выпуска", "Количество страниц", "Издательство"

To addition to this mandatory attributes each object has up to 15 randomly generated **CleverAttributes** of arbitrary type with randomly generated name and value, for example:

```
{
   dateTimeAttrName_0024K : "2007-10-12 00:00:00.000",
   dateTimeAttrName_003E1 : "1998-10-22 00:00:00.000",
   stringAttributeName_00120 : "stringValue_MH4T3",
   stringAttributeName_0033P : "stringValue_273VH",
   doubleAttrName_0028N : 417557.82,
   doubleAttrName_002UQ : 596724,41
}
```
## Data tree description
In the generated database each randomly generated object of the previously described structure has 1..4 children nodes,
total tree depth equal 10. Example of one such tree shown below:

![one tree example](https://goo.gl/GamJyG)

In the sample databse there are **44** distinct trees, and overall capacity **29691** objects.

## Database tables
### [CleverObjects]
is the main table as follows <br/>
```
+-----+-------------+----------+
|  Id |     Name    | ParentId |
+-----+-------------+----------+
|  1  | pump#263852 |   NULL   |
+-----+-------------+----------+
|  2  | pump#433595 |   NULL   |
+-----+-------------+----------+
| ... |     ...     |    ...   |
+-----+-------------+----------+
|  5  |  pump#88746 |     1    |
+-----+-------------+----------+
```
Simply contains object hierachy 

### [CleverObjectAttributes]
stores attributes attributes for each object in the following format: 
```
+-----+----------------+-------------+-------------------------+-------------+----------+----------------+
|  Id |      Name      | StringValue |      DateTimeValue      | DoubleValue |   Type   | CleverObjectId |
+-----+----------------+-------------+-------------------------+-------------+----------+----------------+
|  1  | Дата установки |     NULL    | 1998-07-27 00:00:00.000 |     NULL    | DateTime |        1       |
+-----+----------------+-------------+-------------------------+-------------+----------+----------------+
|  2  |      Масса     |     NULL    |           NULL          |     689     |  Double  |        1       |
+-----+----------------+-------------+-------------------------+-------------+----------+----------------+
|  3  |  Производитель |   Bosh Inc  |           NULL          |     NULL    |  String  |        1       |
+-----+----------------+-------------+-------------------------+-------------+----------+----------------+
| ... |       ...      |     ...     |           ...           |     ...     |    ...   |       ...      |
+-----+----------------+-------------+-------------------------+-------------+----------+----------------+
```
This table contains double primary key on fields "Name" and "CleverObjectId", so this pair must be uniq.
In other words in a signle CleverObject attribute names must distinguish. Id field is just a counter.

### [ObjectPaths]

This table looks like the following:

```
+----------+-------+----------+
| ObjectId | Depth |   Path   |
+----------+-------+----------+
|    ...   |  ...  |    ...   |
+----------+-------+----------+
|    14    |   3   | .1.6.14. |
+----------+-------+----------+
|    15    |   3   | .1.6.15. |
+----------+-------+----------+
|    16    |   3   | .2.7.16. |
+----------+-------+----------+
```
and is used to store additional accessibility information about CleverObject, and then use that information when querying hierarchical table [CleverObjects]. [ObjectPaths] table records the path to, and the depth of, each node in the [CleverObjects] table.

This approach described in [Transact-SQL Cookbook](https://www.amazon.com/Transact-SQL-Cookbook-Help-Database-Programmers-ebook/dp/B0028N4WCO/ref=mt_kindle?_encoding=UTF8&me=) and [Microsoft SQL Server 2000](https://www.amazon.com/Microsoft-Server-2000-Developer-VERSION/dp/B000050AVL)

## Stored Procedures
### [GetSubTreeForTheNode]
This procedure receives CleverObject Id as a single argument and prints all the nodes in the subtree (including root of the subtree) in the following format:

```
+----------+-------------+----------+-------+
| ObjectId |    Depth    | ParentId | Depth |
+----------+-------------+----------+-------+
|    127   | pump#661921 |    68    |   6   |
+----------+-------------+----------+-------+
|    245   | pump#682474 |    127   |   7   |
+----------+-------------+----------+-------+
|    470   | pump#507414 |    245   |   8   |
+----------+-------------+----------+-------+
|    ...   |     ...     |    ...   |  ...  |
+----------+-------------+----------+-------+
|   6039   | pump#877717 |   3174   |   12  |
+----------+-------------+----------+-------+
```
This procedure is used by API to fetch subtree for the node.

### [InsertCleverObjectAttributes]
This procedure takes single arguments of the Type [CleverAttributeType] table. And store this attributes to the  [CleverObjectAttributes] table. The [CleverAttributeType] type describes all the attributes for the newly created CleverObject. 

### [BuildSubtreePathsIterative]
This procedure takes CleverObject Id as a single argument and builds [ObjectPaths] paths for each node in the subtree for the specified CleverObject (including the object itself).

### [RebuildPathsForDb] 
This procedure colled once when database newly generated or [ObjectPaths] was dropped.  <br/>
This procedure just loops thourgh all the distinct subtree roots in the [CleverObjects] table (through nodes whoes parentId column _is null_) and calls for each root [BuildSubtreePathsIterative] procedure.

```
-- Get next objectId
SELECT TOP 1 @ObjId = Id
FROM [CleverDb].[dbo].[CleverObjects]
WHERE Id > @ObjId and ParentId is null
ORDER BY Id
```

### [CreatePathForObject]
This procedure takes single CleverObject Id argument. And builds for it a single row in [ObjectPaths] table. <br/>
Actually this procedure called when new CleverObject already created, and to maintain [ObjectPaths] table.

