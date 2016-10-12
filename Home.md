Welcome to the ExploringSysOpsServer wiki!

## /*API-CALLS*/

**GET**  
**URL:** _"/intern/update-values/:sourceURL/:from/:to"_

This API-call will return all data objects from the source(sourceURL) between two dates, from and to.

The dates should be in the following format:  
_"Tue Oct 04 2016 17:24:00 GMT+0200 (CEST)"_

###GET INTERVALL
**"app.get("/intern/update-values/:sourceURL/:from/:to", function(req, res)"**  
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
**"app.get("/intern/update-value-latest/:sourceURL/:limit", function(req, res)"**  
_PARAMETERS:_ sourceURL, the name of the datasource where the data should be found.  
  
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


### **### TEST DATA**

**# TEST get api**
LINEAR TEST DATA
app.get('/test/linear', function (req, res) {...}
to call it: localhost:3002/test/linear

Returns a json object that increases linear to 10 and then decreases.
var lin ={'Test':'0'};

**# EXPONENTIAL TEST DATA**
app.get('/test/exp', function(req,res){...}
to call it: localhost:3002/test/exp

Returns a json object that increases exponential to 2200~ and then decreases to 1
var exp ={'Test':'3'};

**# ARRAY TEST DATA**
app.get('/test/barchart', function(req,res){...}
to call it: localhost:3002/test/barchart

returns a json object with a array that contains 3 randomized values
var test={"val":[0,0,0]};
