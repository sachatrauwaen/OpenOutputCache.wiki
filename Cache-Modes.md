
## Server Cache
* pages are cached server side
* cache is returned to browser if available and not expired (Duration)
* Cache-Control: no-cache

## Server Cache & Client Cache with Server Check If Modified
* like Server cache **+ browser cache if not modified server check**
* Cache-Control:public, max-age=0
* ETag : [cach key]
* Last-Modified: [date time]


## Server Cache & Client Cache Expire Delay
* Server Cache & Client Cache with Server Check If Modified **+ browser cache with expiry delay**
* Cache-Control:public, max-age=[Expire Delay]
* Vary : Cookie


[More info about http caching](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/http-caching?hl=en)