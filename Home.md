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
        *         sourceURL, the name of the datasource where the data should be found.  
        *        from, the start date of a given interval.  
        *        to, the end date of a given interval.  
        *            The dates should be in the following format:  
        *            "Tue Oct 04 2016 17:24:00 GMT+0200 (CEST)"  

_FUNCTION:_ returns all the data from a certain interval that is specified by the caller.  
_RETURNS:_ BSON containing the result from the search.   


###GET A AMOUNT OF LATEST UPDATES
**"app.get("/intern/update-value-latest/:sourceURL", function(req, res)"**  
_PARAMETERS:_ sourceURL, the name of the datasource where the data should be found.  
  
_FUNCTION:_ returns the latest value from a certain source specified by the caller.  
_RETURNS:_ BSON containing the latest value.  
