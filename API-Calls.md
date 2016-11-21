#API-CALLS
####Quickie:
**[Get Data From Source Within A Certain Date-Interval](#get-data-from-source-within-a-certain-date-interval)**  
**URL:** `/intern/update-values/:source/:from/:to`
  
**[Get Number of Newest Data From Source](#get-number-of-newest-data-from-source)**  
**URL:** `/intern/update-value-latest/:sourceURL/:limit`

**[Post Data To The Database From Source](#post-data-to-the-database-from-source)**  
**URL:** `/extern/update-values/:source/:value`

**[Post To Get Data From External Source (for plugin)](#get-data-from-external-source-for-plugin)**  
**URL:** `/extern/request-values/`

**[Post To Add New Sources To Database](#post-to-add-new-source-to-database)**  
**URL:** `/intern/add-source`


##Post To Add New Source To Database
  Adds a source to the source-collection in the database

* **URL**  
/intern/add-source  
  
* **Method:**  
`POST`  
  
* **URL Params**  
  None  

* **Data Params**  
  ``  
  ``  

* **Success Response:**
  * **Code:** 200  
    **Body:**  
  ```
    {
      "_id": [UUID],  
      #CHECK ON THIS,  
      "createdAt": [date]
    }
  ```  

* **Error Response:**
  * **Code:** 404 NOT FOUND  
    **Body:** `Cannot GET`  
    OR  
  * **Code:** 200  
    **Body:**  
  ```json
    {
      "error": "1",
      "message": "Wrong JSON object was sent!",
      "_id": "580794541e3e860a00083749"
    }
  ```  

* **Sample Call:**  
  * **Call:**
  ```
  http://localhost:3000/intern/add-source
  ```
  
  * **Response:**  
  ```json
  [
    {
      "_id": "58060b73a167962fe4c901cc",
      #CHECK ON THIS,  
      "createdAt": "2016-10-18T11:45:55.241Z"
    },
    {
      "_id": "58077e8d1e3e860a00083745",
      #CHECK ON THIS,  
      "createdAt": "2016-10-19T14:09:17.372Z"
    }
  ]
  ```
----




##Get Data From Source Within A Certain Date-Interval
  Returns all json data between two dates.

* **URL**  
/intern/update-values/:source/:from/:to  
  
* **Method:**  
`GET`  
  
* **URL Params**  
  `source=[string]`  
  `from=[date]`  
  `to=[date]`  

* **Data Params**  
  None

* **Success Response:**
  * **Code:** 200  
    **Body:**  
  ```
    {
      "_id": [UUID],  
      "value": [Specfied by Source],  
      "createdAt": [date]
    }
  ```  

* **Error Response:**
  * **Code:** 404 NOT FOUND  
    **Body:** `Cannot GET`  
    OR  
  * **Code:** 200  
    **Body:**  
  ```
    {
      "error": "1",
      "message": "Wrong JSON object was sent!",
      "_id": "580794541e3e860a00083749"
    }
  ```  

* **Sample Call:**  
  * **Call([Try](http://localhost:3000/intern/update-values/wwwgooglese/Tue Oct 17 2016 17:30:33 GMT+0200 (CEST)/Tue Nov 04 2016 17:30:33 GMT+0200 (CEST))):**
  ```
  http://localhost:3000/intern/update-values/
         wwwgooglese/
         Tue Oct 17 2016 17:30:33 GMT+0200 (CEST)/
         Tue Nov 04 2016 17:30:33 GMT+0200 (CEST)
  ```
  
  * **Response:**  
  ```json
  [
    {
      "_id": "58060b73a167962fe4c901cc",
      "value": "1200",  
      "createdAt": "2016-10-18T11:45:55.241Z"
    },
    {
      "_id": "58077e8d1e3e860a00083745",
      "value": "5500",  
      "createdAt": "2016-10-19T14:09:17.372Z"
    }
  ]
  ```
----

##Get Number of Newest Data From Source 
  Returns a specified number of objects from a specified source.

* **URL**  
/intern/update-value-latest/:source/:limit  
  
* **Method:**  
`GET`  
  
* **URL Params**  
  `source=[string]`  
  `limit=[int]`    

* **Data Params**  
  None

* **Success Response:**
  * **Code:** 200  
    **Body:**  
  ```
    {
      "_id": [UUID],  
      "value": [Specfied by Source],  
      "createdAt": [date]
    }
  ```  

* **Error Response:**
  * **Code:** 404 NOT FOUND  
    **Body:** `Cannot GET`  
    OR  
  * **Code:** 200  
    **Body:**  
  ```
    {
      "error": "1",
      "message": "Wrong JSON object was sent!",
      "_id": "580794541e3e860a00083749"
    }
  ```  

* **Sample Call:**  
  * **Call([Try](http://localhost:3000/intern/update-value-latest/wwwgooglese/3)):**
  ```
  http://localhost:3000/intern/update-value-latest/  
         wwwgooglese/  
         3
  ```
  * **Response:**  
  ```json
  [
    {
      "_id": "58077e8d1e3e860a00083745",
      "value": "5500",  
      "createdAt": "2016-10-19T14:09:17.372Z"
    },
    {
      "_id": "58060b73a167962fe4c901cc",
      "value": "1200",  
      "createdAt": "2016-10-18T11:45:55.241Z"
    },
    {
      "_id": "57fe2d8b33688429f0c58e51",
      "value": "1992",  
      "createdAt": "2016-10-12T12:33:15.572Z"
    }
  ]
  ```
----

##Post Data To The Database From Source 
  Returns the data that was posted.

* **URL**  
/extern/update-values/  
  
* **Method:**  
`POST`  
  
* **URL Params**  
  None

* **Data Params**  
  `source=[string]`  
  `value=[JSON]`  

* **Success Response:**
  * **Code:** 200  
    **Body:**  
  ```
    {
      "_id": [UUID],  
      "value": [Specfied by Source],  
      "createdAt": [date]
    }
  ```  

* **Error Response:**
  * **Code:** 404 NOT FOUND  
    **Body:** `Cannot POST`  
    OR  
  * **Code:** 200  
    **Body:**  
  ```
    {
      "error": "1",
      "message": "Wrong JSON object was sent!",
      "_id": "580794541e3e860a00083749"
    }
  ```  

* **Sample Call:**  
  * **Call:**
  ```
  http://localhost:3000/extern/update-values/

  sourceURL = "http://www.exampleAPI.com/this/is/path/"
  value     = 1200
  ``` 
  
  * **Response:**  
  ```json
  {
    "value": "1200",
    "_id": "58078ac31e3e860a00083747",
    "createdAt": "2016-10-19T15:01:23.759Z"
  }
  ```
----

##Get Data From External Source (for plugin) 
  Returns the data that the external source sends.

* **URL**  
/extern/request-values/  
  
* **Method:**  
`POST`  
  
* **URL Params**  
  None

* **Data Params**  
  `sourceHost=[string]`  
  `port=[string]`  
  `path=[string]`  
  `method=[string]`  

* **Success Response:**
  * **Code:** 200  
    **Body:**  
  ```
  {
      "_id": [UUID],  
      "value": [Specfied by Source],  
      "createdAt": [date]
  }
  ```  

* **Error Response:**
  * **Code:** 404 NOT FOUND  
    **Body:** `Cannot GET`  
    OR  
  * **Code:** 200  
    **Body:**  
  ```
    {
      "error": "1",
      "message": "Wrong JSON object was sent!",
      "_id": "580794541e3e860a00083749"
    }
  ```  

* **Sample Call:**  
  * **Call([Try With Postman](https://chrome.google.com/webstore/detail/postman-launcher/igofndmniooofoabmmpfonmdnhgchoka)):**
  ```
  http://localhost:3000/extern/request-values/

  sourceHost = localhost
  port = 3000
  path = /intern/update-value-latest/wwwgooglese/2
  method = GET
  ``` 

  * **Response:**  
  ```json
  [
    {
      "_id": "58077e8d1e3e860a00083745",
      "value": "5500",  
      "createdAt": "2016-10-19T14:09:17.372Z"
    },
    {
      "_id": "58060b73a167962fe4c901cc",
      "value": "1200",  
      "createdAt": "2016-10-18T11:45:55.241Z"
    }
  ]
  ```
----

###**TEST DATA**

#**TEST get api**
LINEAR TEST DATA
app.get('/test/linear', function (req, res) {...}
to call it: localhost:3002/test/linear

Returns a json object that increases linear to 10 and then decreases.
var lin ={'Test':'0'};

#**EXPONENTIAL TEST DATA**
app.get('/test/exp', function(req,res){...}
to call it: localhost:3002/test/exp

Returns a json object that increases exponential to 2200~ and then decreases to 1
var exp ={'Test':'3'};

#**ARRAY TEST DATA**
app.get('/test/barchart', function(req,res){...}
to call it: localhost:3002/test/barchart

returns a json object with a array that contains 3 randomized values
var test={"val":[0,0,0]};
