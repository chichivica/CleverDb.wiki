# CleverDb API
this project currently supports only 4 simple operations on CleverObjects:

    - insert clever object
    - get clever object by id
    - get subtree for the object by id
    - find object by using specified query syntax


## Insert CleverObject
***{post} api/cleverdb/insert***

This method takes clever object in [specified format](https://github.com/chichivica/CleverDb/wiki#object-format)
```
{
    "name" : "waterPump123",
    "parentId" : 324234,
    "attributes" : { 
      "power" : 324.342,
      "manufactured" : "01.01.2017 4:06:58",
      "manufacturer" : "Bosh Inc"
    }
}
```
actually _parentId_ might be omitted, in this case this object will be root of the new Tree.
The _id_ filed will be ignorred. <br/>
If you will try to insert object with parentId which does not exists you will get **SqlException** <br/>

***Response***

API responses with the JSON document - newly inserted CleverObject and provides "id" field for it.

```
{
  "id": 29697,
  "name": "waterPump123",
  "parentId" : 324234,
  "attributes": {
    "power": 324.342,
    "manufactured": "01.01.2017 4:06:58",
    "manufacturer": "Bosh Inc"
  }
}
```

## Get CleverObject
***{get} api/cleverdb/get/{id}***

This method find the object by specified object Id. If any returns this object in JSON format. If not, returns empty object `{}`.

***Response***

```
{
  "id": 29312,
  "name": "book#502328",
  "parentId": 25131,
  "attributes": {
    "stringAttributeName_30R03": "stringValue_WEB0R",
    "stringAttributeName_7ZMQ1": "stringValue_GXR28",
    "stringAttributeName_DTTWC": "stringValue_LU8UG",
    "stringAttributeName_M2NA2": "stringValue_NWF0W",
    "stringAttributeName_W5B1I": "stringValue_Q8A4M",
    "stringAttributeName_XZ7O5": "stringValue_QTF6Y",
    "Дата выпуска": "12.04.2009 0:00:00",
    "Издательство": "YOYB71MQRRX9KF9",
    "Количество страниц": 1816
  }
}
```

## Get subtree for the CleverObject

***{get} api/cleverdb/subtree/{id}***

This method returns subtree of the object in the following format.


***Response***

(for example for object ../subtree/2033)

```
{
  "Id": 2033,
  "Name": "pump#44861",
  "Depth": 11,
  "ParentId": 1068,
  "Children": [
    {
      "Id": 3869,
      "Name": "pump#916185",
      "Depth": 12,
      "ParentId": 2033,
      "Children": []
    },
    {
      "Id": 3870,
      "Name": "pump#747000",
      "Depth": 12,
      "ParentId": 2033,
      "Children": []
    }
  ]
}
```
Each object has Id, Name, ParentId, Childred and Depth properties.

Id and Name represented as the stored in the database. <br/>
Depth field describes how deep object is stored in the Tree counting from the Root (see [Tree description](https://github.com/chichivica/CleverDb/wiki#three-hierachy)). <br/>
Children array keeps child nodes. <br/>
ParentId points to the parent node. <br/>


## Find CleverObjects 

***{post} api/cleverdb/find***

This method uses query syntax described below to find objects. 

```
[{"class": { "Name" : { "$in" : "pump#246%" } } },
{"attribute" : { "Масса" : { "$gt" : 1000 } } }]
```


***Response***

response is array of JSON documents:

```
[
  {
    "id": 3721,
    "name": "pump#246806",
    "parentId": 1949,
    "attributes": {
      "doubleAttrName_1L9EV": 483732.28,
      "doubleAttrName_4N5C3": 950077.75,
      "doubleAttrName_A0ZIL": 720903.25,
      "doubleAttrName_CF8NU": 762939.29,
      "doubleAttrName_DH6MX": 407191.46,
      "doubleAttrName_FUVT1": 842312.63,
      "doubleAttrName_J0KLW": 150932.33,
      "doubleAttrName_OIX1L": 373343.89,
      "doubleAttrName_OKDOE": 979699.77,
      "doubleAttrName_OX9IH": 102243.38,
      "doubleAttrName_XICD6": 620108.87,
      "Дата установки": "14.09.2016 0:00:00",
      "Масса": 1444,
      "Производитель": "SBUBWWJ9ENQ55LE"
    }
  },
  {
    "id": 3025,
    "name": "pump#246867",
    "parentId": 1581,
    "attributes": {  ... attributes omitted here ...  }
  },
  {
    "id": 1798,
    "name": "pump#246970",
    "parentId": 954,
    "attributes": {  ... attributes omitted here ...  }
  },
  {
    "id": 974,
    "name": "pump#246493",
    "parentId": 515,
    "attributes": {  ... attributes omitted here ...  }
  },
  {
    "id": 625,
    "name": "pump#246191",
    "parentId": 331,
    "attributes": {  ... attributes omitted here ...  }
  }
]
```


# Query syntax

Query syntax for this project was inspired by query syntax of [MongoDb] https://docs.mongodb.com/manual/reference/operator/query/). And and looks like following array of query objects:

![query syntax](http://i.imgur.com/PEslqLb.jpg)

## Entity type
The first part of the query is entity type you query about. This field can have the following values:

    + "class" - when you need to query CleverObjects fields such as "Id", "Name", "ParentId"
    + "attributes" - when you need to query attributes of CleverObjects

***Examples***

```
[{"class": { "Name" : { "$in" : "pump#123%" } } }]
[{"class": { "Name" : { "$eq" : "pump#223424234" } } }]
[{"class": { "Id" : { "$lt" : 123 } } }]
[{"class": { "ParentId" : { "$lt" : 14 } } }]
```

## Field name

This field describes the name of the field we are querying. <br/>
If we are querying CleverObjects it can be "Id", "Name", "ParentId".
If we are querying attributes of the CleverObject it can be abitrary attribute names such as "Масса", "Дата производства", "Производитель"

***Examples***

```
[{"attribute" : { "Дата установки" : { "$gt" : "2005-01-08" } } },
{"attribute" : { "Масса" : { "$lt" : 732 } } }]

[{"attribute" : { "Дата установки" : { "$gt" : "2005-01-08" } } },
{"attribute" : { "Производитель" : { "$in" : "CE%" } } }]
```

## Query operator

Each and every CleverQuery translated to raw sql syntax. Supported query operators in this projects mapped to sql operators as follows:

```
+----------------+--------------+-------------+
| CleverOperator |  Description | SqlOperator |
+----------------+--------------+-------------+
|       $gt      | greater than |      >      |
+----------------+--------------+-------------+
|       $lt      |   less than  |      <      |
+----------------+--------------+-------------+
|       $eq      |     equal    |      =      |
+----------------+--------------+-------------+
|       $in      |   contains   |     like    |
+----------------+--------------+-------------+
```

***Examples***

```
[{"class" : { "Name" : { "$in" : "pump%" } } },
{"attribute" : { "Дата установки" : { "$lt" : "2000-01-08" } } }]

[{"class" : { "Name" : { "$in" : "book#43%" } } }]

[{"attribute" : { "Издательство" : { "$eq" : "52XKC5MCER8M1DP" } } }]

//books with page count between 300 and 500 pages
[{"attribute" : { "Количество страниц" : { "$lt" : 500 } } },
{"attribute" : { "Количество страниц" : { "$gt" : 300 } } }]


[{"attribute" : { "Дата выпуска" : { "$lt" : "2005-08-15" } } },
{"attribute" : { "Количество страниц" : { "$lt" : 300 } } },
{"attribute" : { "Издательство" : { "$in" : "ZJ%" } } }]
```

Please do note, you can use Sql-like manner when query with "$in" operator --> ***use %***



# Exceptions

When something goes wrong api returns several exceptions: 

    - InvalidObjectFormatException
    - InvalidQueryFormatException
    - SqlException 
    - Some few .NET exceptions, when inner logic is giving a daisy (please notify me about that)

## InvalidObjectFormatException

Thrown when you are trying to insert object in incorrect format:

***Request***
```
{
    "1name" : "Насос",
    "attributes" : 
    { 
    	"Мощность" : 989
    }
}
```
***Response***
```
{
  "Exception": "InvalidObjectFormatException",
  "Message": "Object doesn't have name property and/or it is wrong named"
}
```
***Request***
```
{
    "name" : " blabla ...270 simbols omitted here ...blah ",
    "attributes" : 
    { 
    	"Мощность" : 989
    }
}
```
***Response***
```
{
  "Exception": "InvalidObjectFormatException",
  "Message": "Object blabla ...270 simbols omitted here ...blah has name with length greater then 255 simbols"
}
```

## InvalidQueryFormatException

Thrown when you had a mistake in CleverObject query

***Request***
```
[{"attribut" : { "Дата выпуска" : { "$lt" : "2005-08-15" } } },
{"attribute" : { "Количество страниц" : { "$lt" : 300 } } },
{"attribute" : { "Издательство" : { "$in" : "ZJ%" } } }]
```
***Response***
```
{
  "Exception": "InvalidQueryFormatException",
  "Message": "query type you have provided is invalid. You must query class or its attributes"
}
```
***Request***
```
[{"attribute" : { "Дата выпуска" : { "$l" : "2005-08-15" } } }]
```
***Response***
```
{
  "Exception": "InvalidQueryFormatException",
  "Message": "operation type you have provided is not supported. Look up the documentation to see legal operations"
}
```

## SqlException

When you provide query which produce invalid SQL query

***Request***
```
{
    "name" : "Насос29834",
    parentId: 94875,
    "attributes" : 
    { 
    	"Мощность" : 989
    }
}
```
***Response***
```
{
  "Exception": "SqlException",
  "Message": "The INSERT statement conflicted with the FOREIGN KEY SAME TABLE constraint \"FK_dbo.CleverObjects_dbo.CleverObjects_ParentId\". The conflict occurred in database \"CleverDb\", table \"dbo.CleverObjects\", column 'Id'."
}
```