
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


## Three hierachy

Data in the databse stored in hierachy manner. 
 
![Hierachy structure](https://s39h.storage.yandex.net/rdisk/3b7db8e658f1c0c94e88a58b11bdeb1a1e878ef3b5ba4b3fc8506b15a347fa5c/586f9be2/buFVWohw7MJZs_1r4jQ1MATnjIlXSXceR4n9vWKSjW4FO9X6zCC-l5qN5ye5yf0mzzehqJWKlxxWanTJis0ZKg==?uid=0&filename=HierachyStructure.jpg&disposition=inline&hash=&limit=0&content_type=image%2Fjpeg&fsize=2151315&hid=4eaaf00e7cd893ac77e94c627de83a28&media_type=image&tknv=v2&etag=a4b66adfccb5c800eabac4d1d94abc27&rtoken=kwpELmvGUTg8&force_default=no&ycrid=na-ef3ba47f8aed984480c55bcbbd22ca5d-downloader3h&ts=5456d04553c80&s=180b9410289965a34b308bea67c0991bea707ca61dfbfd47d2353957b317bdb2&bp=/29/6/data-0.18:16615718969:2151315&pb=U2FsdGVkX19xD0T09OLReNbg45q7xTOnC_7XWJ1hzJPOvQD5lXoLnialNmPaKhTz-e3Kikg4slaej33dKwQumuVYKrB0AJRFWQ-bfF1nGTo=)

Each **CleverObject** has [0..1] parent object, and [0..*] children.
 

