Welcome to the ExploringSysOpsServer wiki!

# /**API-CALLS**/

GET
URL: "/intern/update-values/:sourceURL/:from/:to"

This API-call will return all data objects from the source(sourceURL) between two dates, from and to.

The dates should be in the following format:
"Tue Oct 04 2016 17:24:00 GMT+0200 (CEST)"

_"app.get("/intern/update-values/:sourceURL/:from/:to", function(req, res)"_  
**PARAMETERS:**  
        *         sourceURL, the name of the datasource where the data should be found.  
        *        from, the start date of a given interval.  
        *        to, the end date of a given interval.  
        *            The dates should be in the following format:  
        *            "Tue Oct 04 2016 17:24:00 GMT+0200 (CEST)"  

**FUNCTION:** returns all the data from a certain interval that is specified by the caller.  
**RETURNS:** BSON containing the result from the search.   

_"app.get("/intern/update-value-latest/:sourceURL", function(req, res)"_  
**PARAMETERS:** sourceURL, the name of the datasource where the data should be found.  
  
**FUNCTION:** returns the latest value from a certain source specified by the caller.  
**RETURNS:** BSON containing the latest value.  
