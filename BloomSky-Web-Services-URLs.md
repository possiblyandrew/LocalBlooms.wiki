The following are the known BloomSky Web Services URLs

### STORM
URL: http://bskybackend.bloomsky.com/devc/gettimeinfo2/
* Method: POST
* Request Version: HTTP/1.1
* Content-Type: application/json
* Parameters : DeviceID, TS
* Response : application/json with two values ResponseValue (200 - likely the HTTP status code), and TS (Unix epoch timestamp)
* Purpose: Called immediately following Storm base station Power-On, after it obtains an IP address. Seems to be for confirming time (?)

URL: http://bskybackend.bloomsky.com/devc/uploadstormdata3/
* Method: POST
* Request Version: HTTP/1.1
* Content-Type: application/json

