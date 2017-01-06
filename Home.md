
# About
This project represents some kind of simple no-sql database which is based on SQL Server 2008.<br/>
The main part of the project is CleverDb Web Api which provides four main operation over the data by using json data format <br/>

    1. Insert data
    2. Get subtree of the object
    3. Find objects using special query sintax
    4. Get object by Id

# Data structure
## Object format
Distinct element in the Databse named **CleverObject** has three main fields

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


## Data structure
