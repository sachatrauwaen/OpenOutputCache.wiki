IIS pipeline is a state machine with the following states:

* BEGIN_REQUEST
* AUTHENTICATE_REQUEST
* AUTHORIZE_REQUEST
* **RESOLVE_REQUEST_CACHE**
* MAP_REQUEST_HANDLER
* ACQUIRE_REQUEST_STATE
* PRE_EXECUTE_REQUEST_HANDLER
* EXECUTE_REQUEST_HANDLER
* RELEASE_REQUEST_STATE
* **UPDATE_REQUEST_CACHE**
* LOG_REQUEST
* END_REQUEST

**ResolveRequestCache** : Occurs when ASP.NET finishes an authorization event to let the caching modules serve requests from the cache, bypassing execution of the event handler and calling any EndRequest handlers.

**UpdateRequestCache** : Occurs when ASP.NET finishes executing an event handler in order to let caching modules store responses that will be reused to serve identical requests from the cache.

# OpenOutputCache Implemantation

### ResolveRequestCache

#### cachable  conditions :

* ContentType : text/html
* not Authenticated
* not POST request
* request to a DNN page (Default.aspx)
* no error in querystring
* is there a caching provider defined for the page

#### What define the unic cache key

* Vary by Browser ?
* Vary query parameters (includes / excludes)
* Calculate a cache key

#### Cache available

* if cache expired, delete cache page, goto 4. cache not available
* if page cached par browser and send If-Modified-Since and If-None-Match , if cache not cached , send 304 to browser with no content
* if cache available and not expired, send cached page to browser
* return the response and abort the IIS pipeline

#### Cache not availabel

* create a ResponseFilter to capture the output of the page


###UpdateRequestCache

#### Save the page output to file

* .data.resources file : page output
* .attrib.resources file : page meta data

#### Content of .attrib.resources file
* expiration date time
* current date time
* raw url
* path and query
* browser
* raw cache key
* tabid
* absolute url

