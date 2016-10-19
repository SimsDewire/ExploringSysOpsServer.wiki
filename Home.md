Welcome to the ExploringSysOpsServer wiki!

#API-CALLS
####Quickie:
**GET Data From Source Within A Certain Date-Interval**  
**URL:** `/intern/update-values/:source/:from/:to`
  
**GET Number of Newest Data From Source**  
**URL:** `"/intern/update-value-latest/:sourceURL/:limit"`

**GET, ADD DATA TO DATABASE(done from external source)**  
**URL:** _"/extern/update-values/:source/:value"_

**POST, API-INFORMATION FROM PLUGIN**  
**URL:** _"/extern/request-values/"_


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
      "__v": [int],  
      "createdAt": [date]
    }
  ```  

* **Error Response:**
  * **Code:** 404 NOT FOUND  
    **Body:** `Cannot GET`

* **Sample Call:**  
  * **Call:**
  ```
  http://localhost:3000/intern/update-values/
         wwwgooglese/
         Tue Oct 17 2016 17:30:33 GMT+0200 (CEST)/
         Tue Nov 04 2016 17:30:33 GMT+0200 (CEST)
  ```
  [Try API](http://localhost:3000/intern/update-values/wwwgooglese/Tue Oct 17 2016 17:30:33 GMT+0200 (CEST)/Tue Nov 04 2016 17:30:33 GMT+0200 (CEST))
  * **Response:**  
  ```json
  [
    {
      "_id": "58060b73a167962fe4c901cc",
      "value": "1200",
      "__v": 0,
      "createdAt": "2016-10-18T11:45:55.241Z"
    },
    {
      "_id": "58077e8d1e3e860a00083745",
      "value": "5500",
      "__v": 0,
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
      "__v": [int],  
      "createdAt": [date]
    }
  ```  

* **Error Response:**
  * **Code:** 404 NOT FOUND  
    **Body:** `Cannot GET`

* **Sample Call:**  
  * **Call:**
  ```
  http://localhost:3000/intern/update-value-latest/  
         wwwgooglese/  
         3
  ```
  [Try API](http://localhost:3000/intern/update-value-latest/wwwgooglese/3)
  * **Response:**  
  ```json
  [
    {
      "_id": "58077e8d1e3e860a00083745",
      "value": "5500",
      "__v": 0,
      "createdAt": "2016-10-19T14:09:17.372Z"
    },
    {
      "_id": "58060b73a167962fe4c901cc",
      "value": "1200",
      "__v": 0,
      "createdAt": "2016-10-18T11:45:55.241Z"
    },
    {
      "_id": "57fe2d8b33688429f0c58e51",
      "value": "1992",
      "__v": 0,
      "createdAt": "2016-10-12T12:33:15.572Z"
    }
  ]
  ```
----

##Push Data To The Database From Source 
  Returns the data that was pushed.

* **URL**  
/extern/update-values/:source/:value  
  
* **Method:**  
`GET`  
  
* **URL Params**  
  `source=[string]`  
  `value=[JSON]`    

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

* **Sample Call:**  
  * **Call:**
  ```
  http://localhost:3000/extern/update-values/
         testSource/
         {"value": 1200}
  ```
  [Try API](http://localhost:3000/extern/update-values/testSource/{"value": 1200})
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
      "__v": [int],  
      "createdAt": [date]
  }
  ```  

* **Error Response:**
  * **Code:** 404 NOT FOUND  
    **Body:** `Cannot GET`

* **Sample Call:**  
  * **Call([Postman](https://chrome.google.com/webstore/detail/postman-launcher/igofndmniooofoabmmpfonmdnhgchoka)):**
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
      "__v": 0,
      "createdAt": "2016-10-19T14:09:17.372Z"
    },
    {
      "_id": "58060b73a167962fe4c901cc",
      "value": "1200",
      "__v": 0,
      "createdAt": "2016-10-18T11:45:55.241Z"
    }
  ]
  ```
----










###GET INTERVAL
**app.get("/intern/update-values/:sourceURL/:from/:to", function(req, res)**  
_PARAMETERS:_  
* sourceURL, the name of the datasource where the data should be found.  
* from, the start date of a given interval.  
* to, the end date of a given interval.  

The dates should be in the following format:  
"Tue Oct 04 2016 17:24:00 GMT+0200 (CEST)"  

_FUNCTION:_ returns all the data from a certain interval that is specified by the caller.  
_RETURNS:_ BSON containing the result from the search.   

_EXAMPLE:_  
_GET: "http://ServerIP:ServerPort/intern/update-values/wwwgooglese/Tue Sep 10 2016 17:30:33 GMT+0200 (CEST)/Tue Oct 04 2016 17:30:33 GMT+0200 (CEST)"_  
Will give:  
_{  
  "_id": "57fb9d990ea2c61ed4c7f522",  
  "value": "c0C6r",  
  "__v": 0,  
  "createdAt": "2016-10-04T01:09:10.845Z"  
},  
{  
  "_id": "57fb9d990ea2c61ed4c7f527",  
  "value": "vn3A4",  
  "__v": 0,  
  "createdAt": "2016-09-16T07:40:47.867Z"  
}_  


###GET AMOUNT OF LATEST UPDATES
**app.get("/intern/update-value-latest/:sourceURL/:limit", function(req, res)**  
_PARAMETERS:_ 
* sourceURL, the name of the datasource where the data should be found.  
  
_FUNCTION:_ returns the latest value from a certain source specified by the caller.  
_RETURNS:_ BSON containing the latest value.  

_EXAMPLE:_  
_GET: "http://ServerIP:ServerPort/intern/update-value-latest/wwwgooglese/2"_  
Will give:  
_{  
  "_id": "57fb9d990ea2c61ed4c7f517",  
  "value": "u8xGu",  
  "__v": 0,  
  "createdAt": "2016-10-07T20:40:48.096Z"  
},  
{  
  "_id": "57fb9c453f473d3364af71fa",  
  "value": "cZg2n",  
  "__v": 0,  
  "createdAt": "2016-10-06T21:58:42.891Z"  
}_


###GET, ADD DATA TO DATABASE(done from external source)
**app.get("/extern/update-values/:source/:value", function(req, res)**  
_PARAMETERS:_  
* source, the name of the datasource where the data is sent from.  
* value, the value that will be stored in the database.  


_FUNCTION:_ Is used by external sources to store data in the database.  
_RETURNS:_ The same value that was sent by the source.  

_EXAMPLE:_  
_GET: "http://ServerIP:ServerPort/extern/update-values/wwwgooglese/{"value": 1200}"_  
Will return:  
_{  
    "value": "1200",  
    "_id": "58060b2fa167962fe4c901ca",  
    "createdAt": "2016-10-18T11:44:47.504Z"  
}_  


###POST, API-INFORMATION FROM PLUGIN  

**app.get("/extern/request-values/", function(req, res)**  
_PARAMETERS:_
* sourceURL, the host.  
* port, the port number.  
* path, the path of the api.  
* method, which method that will be called.  

_FUNCTION:_ To be called from the plugin to get information from certain API.  
_RETURNS:_ A JSON object that is the same as the external API sends.  

_EXAMPLE:_  
_POST: "http://ServerIP:ServerPort/extern/request-values/"_  
_sourceURL: _ "localhost"  
_port: _ "3000"  
_path: _ "/intern/update-value-latest/wwwgooglese/2"  
_method: _ "GET"  

Will return:  
_[
    {  
        "_id": "58060b73a167962fe4c901cc",  
        "value": "1200",  
        "__v": 0,  
        "createdAt": "2016-10-18T11:45:55.241Z"  
    },  
    {  
        "_id": "57fe2d8b33688429f0c58e51",  
        "value": "1992",  
        "__v": 0,  
        "createdAt": "2016-10-12T12:33:15.572Z"  
    }
]_  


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
