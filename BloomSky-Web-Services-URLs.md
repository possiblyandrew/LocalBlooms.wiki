The following are the known BloomSky Web Services URLs

### STORM
URL: http://bskybackend.bloomsky.com/devc/gettimeinfo2/
* Method: POST
* Request Version: HTTP/1.1
* Content-Type: application/json
* Parameters : DeviceID, TS
* Response : application/json with two values ResponseValue (200 - likely the HTTP status code), and TS (Unix epoch timestamp)
* Purpose: Called immediately following Storm base station Power-On, after it obtains an IP address. Seems to be for confirming time (?)

_**Example HTTP Request sent from STORM to gettimeinfo2**_

POST /devc/gettimeinfo2/ HTTP/1.1<p>
Host:bskybackend.bloomsky.com<p>
Content-Type:application/json;charset=utf8
Content-Length:43
Connection:close
Cache-Control:no-cache

{"DeviceID":"40ed98cfd660","TS":1472189440}


_**Example HTTP Response sent from bskybackend.bloomsky.com to STORM (for the request example sent above)**_
HTTP/1.1 200 OK
Allow: POST, OPTIONS
Content-Type: application/json
Date: Tue, 08 Feb 2022 04:25:22 GMT
Server: Apache/2.4.23 (Amazon) mod_wsgi/3.5 Python/2.7.10
X-Frame-Options: SAMEORIGIN
Content-Length: 37
Connection: Close

{"ResponseValue":200,"TS":1644294322}






URL: http://bskybackend.bloomsky.com/devc/uploadstormdata3/
* Method: POST
* Request Version: HTTP/1.1
* Content-Type: application/json

