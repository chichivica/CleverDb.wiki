# Clever API
this project currently supports only 4 simple operations on CleverObjects:

    - insert clever object
    - get clever object by id
    - get subtree for the object by id
    - find object by using specified query sintax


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