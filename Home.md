# Settings

## Page Settings 

**Duration (sec)** : duration (in seconds) to cache the page

**Include/Exclude Params by Default (Default)** : If set to INCLUDE, all querystring parameter value variations will result in a new item in the output cache. If set to EXCLUDE, querystring parameters will not be used to vary the cached page.

**Include Params in Cache Variation (Except)** : A list of querystring parameter names (separated by commas) to be INCLUDED in the variations of cached pages. This setting is only valid when the default above is set to EXCLUDE querystring parameters from cached page variations.

**Vary By Limit (Max count)** : Enter the maximum number of variations to cache for this page. This must be an integer. (Note, this feature prevents potential denial of service attacks.)

**Count** : Actual Cache Variations in cache.

## Default settings

**Cache Mode** : 
* No Cache : No cache at all
* Server Cache : a cached version is returned by the server if present
* Server Cache & Client Cache with Server Check If Modified : a cached version is returned by the server if present only if client cache version is not valid. If valid return http status 304
* Server Cache & Client Cache Expire Delay : Like privious. Plus communicate a expiration delay to the client. So client use his own cache (no server request)

**Vary By Browser** : manage a different cache  by Browser.

**Client Expire Delay** : delay for the client side cache (only used with Cache mode = Server Cache & Client Cache Expire Delay).