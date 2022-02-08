The following are the known BloomSky Web Services URLs

# STORM
### URL: http://bskybackend.bloomsky.com/devc/gettimeinfo2/
* Method: POST
* Request Version: HTTP/1.1
* Content-Type: application/json
* Parameters : DeviceID (unique device ID for the BloomSky, TS - Unix epoch timestamp)
* Response : application/json with two values ResponseValue (200 - likely the HTTP status code), and TS
* Purpose: Called immediately following Storm base station Power-On, after it obtains an IP address. Seems to be for confirming current time.  By default the value sent by STORM on boot is for Friday August 26th, 2016 5:30:40 AM (GMT) on my STORM.  Will see that holds for others.  Suggests the STORM doesn't hold a time on a power recycle.

_**Example HTTP Request sent from STORM to gettimeinfo2**_<br>
<br>
POST /devc/gettimeinfo2/ HTTP/1.1<br>
Host:bskybackend.bloomsky.com<br>
Content-Type:application/json;charset=utf8<br>
Content-Length:43<br>
Connection:close<br>
Cache-Control:no-cache<br>
<br>
{"DeviceID":"40ed98cfd000","TS":1472189440}<br>


_**Example HTTP Response sent from bskybackend.bloomsky.com to STORM (for the request example sent above)**_<br>
<br>
HTTP/1.1 200 OK<br>
Allow: POST, OPTIONS<br>
Content-Type: application/json<br>
Date: Tue, 08 Feb 2022 04:25:22 GMT<br>
Server: Apache/2.4.23 (Amazon) mod_wsgi/3.5 Python/2.7.10<br>
X-Frame-Options: SAMEORIGIN<br>
Content-Length: 37<br>
Connection: Close<br>
<br>
{"ResponseValue":200,"TS":1644294322}<br>

***

### URL: http://bskybackend.bloomsky.com/devc/uploadstormdata3/
* Method: POST
* Request Version: HTTP/1.1
* Content-Type: application/json
* Parameters : 
> 1.  Type - unknown integer (set to 1 for STORM)
> 1.  DeviceID1 - unknown integer
> 1.  DeviceID - BloomskyID (same as for other URLs)
> 1.  VERSION1 - a version number - purpose unknown (assume firmware related?)
> 1.  VERSION2 - a version number - purpose unknown (assume firmware related?)
> 1.  VERSION3 - a version number - purpose unknown (assume firmware related?)
> 1.  TS - Current unix epoch timestamp
> 1.  Rain - integer (to confirm its inches per hour etc)
> 1.  WindSpeed - integer
> 1.  WindDirection  - integer
> 1.  RecordTS - presumably the time stamp of the measurement
> 1.  Voltage - integer, presumably a voltage reading (unclear for which component)
> 1.  UV - integer UV measurement
> 1.  DebugInfo - string, unclear on purpose or value meanings - example "0-73"

* Response : application/json with three values ResponseValue (100 seems normal), RemoteMessage (seems normal), and TS
* Purpose: Called regularly by Bloomsky (approx every 30 seconds based on a small sample).  Does the actual data upload for the Storm to BloomSky.  Looks too potential check software versions and provide debug information as well<br>

_**Example HTTP Request sent from STORM to uploadstormdata3**_<br>
<br>
POST /devc/uploadstormdata3/ HTTP/1.1<br>
<br>
{"Type":"1","DeviceID1":"348488","DeviceID2":"40ed98cfd000","VERSION1":"2.1.36","VERSION2":"1.1.18","VERSION3":"2.1.32","TS":1644294366,"Data":[{"Rain":0,"WindSpeed":0,"WindDirection":5,"RecordTS":1644294366,"Voltage":215,"UV":1240,"DebugInfo":"0-73"}]}<br>

_**Example HTTP Response sent from bskybackend.bloomsky.com to STORM (for the request example sent above)**_<br>
<br>
HTTP/1.1 200 OK<br>
Allow: POST, OPTIONS<br>
Content-Type: application/json<br>
Date: Tue, 08 Feb 2022 04:26:06 GMT<br>
Server: Apache/2.4.23 (Amazon) mod_wsgi/3.5 Python/2.7.10<br>
X-Frame-Options: SAMEORIGIN<br>
Content-Length: 57<br>
Connection: Close<br>
<br>
{"ResponseValue":"100","RemoteMessage":0,"TS":1644294366}<br>
The following are the known BloomSky Web Services URLs

# STORM
### URL: http://bskybackend.bloomsky.com/devc/gettimeinfo2/
* Method: POST
* Request Version: HTTP/1.1
* Content-Type: application/json
* Parameters : DeviceID (unique device ID for the BloomSky, TS - Unix epoch timestamp)
* Response : application/json with two values ResponseValue (200 - likely the HTTP status code), and TS
* Purpose: Called immediately following Storm base station Power-On, after it obtains an IP address. Seems to be for confirming current time.  By default the value sent by STORM on boot is for Friday August 26th, 2016 5:30:40 AM (GMT) on my STORM.  Will see that holds for others.  Suggests the STORM doesn't hold a time on a power recycle.

_**Example HTTP Request sent from STORM to gettimeinfo2**_<br>
<br>
POST /devc/gettimeinfo2/ HTTP/1.1<br>
Host:bskybackend.bloomsky.com<br>
Content-Type:application/json;charset=utf8<br>
Content-Length:43<br>
Connection:close<br>
Cache-Control:no-cache<br>
<br>
{"DeviceID":"40ed98cfd000","TS":1472189440}<br>


_**Example HTTP Response sent from bskybackend.bloomsky.com to STORM (for the request example sent above)**_<br>
<br>
HTTP/1.1 200 OK<br>
Allow: POST, OPTIONS<br>
Content-Type: application/json<br>
Date: Tue, 08 Feb 2022 04:25:22 GMT<br>
Server: Apache/2.4.23 (Amazon) mod_wsgi/3.5 Python/2.7.10<br>
X-Frame-Options: SAMEORIGIN<br>
Content-Length: 37<br>
Connection: Close<br>
<br>
{"ResponseValue":200,"TS":1644294322}<br>

***

### URL: http://bskybackend.bloomsky.com/devc/uploadstormdata3/
* Method: POST
* Request Version: HTTP/1.1
* Content-Type: application/json
* Parameters : 
> 1.  Type - unknown integer (set to 1 for STORM)
> 1.  DeviceID1 - unknown integer
> 1.  DeviceID - BloomskyID (same as for other URLs)
> 1.  VERSION1 - a version number - purpose unknown (assume firmware related?)
> 1.  VERSION2 - a version number - purpose unknown (assume firmware related?)
> 1.  VERSION3 - a version number - purpose unknown (assume firmware related?)
> 1.  TS - Current unix epoch timestamp
> 1.  Rain - integer (to confirm its inches per hour etc)
> 1.  WindSpeed - integer
> 1.  WindDirection  - integer
> 1.  RecordTS - presumably the time stamp of the measurement
> 1.  Voltage - integer, presumably a voltage reading (unclear for which component)
> 1.  UV - integer UV measurement
> 1.  DebugInfo - string, unclear on purpose or value meanings - example "0-73"

* Response : application/json with three values ResponseValue (100 seems normal), RemoteMessage (seems normal), and TS
* Purpose: Called regularly by Bloomsky (approx every 30 seconds based on a small sample).  Does the actual data upload for the Storm to BloomSky.  Looks too potential check software versions and provide debug information as well<br>

_**Example HTTP Request sent from STORM to uploadstormdata3**_<br>
<br>
POST /devc/uploadstormdata3/ HTTP/1.1<br>
<br>
{"Type":"1","DeviceID1":"348488","DeviceID2":"40ed98cfd000","VERSION1":"2.1.36","VERSION2":"1.1.18","VERSION3":"2.1.32","TS":1644294366,"Data":[{"Rain":0,"WindSpeed":0,"WindDirection":5,"RecordTS":1644294366,"Voltage":215,"UV":1240,"DebugInfo":"0-73"}]}<br>

_**Example HTTP Response sent from bskybackend.bloomsky.com to STORM (for the request example sent above)**_<br>
<br>
HTTP/1.1 200 OK<br>
Allow: POST, OPTIONS<br>
Content-Type: application/json<br>
Date: Tue, 08 Feb 2022 04:26:06 GMT<br>
Server: Apache/2.4.23 (Amazon) mod_wsgi/3.5 Python/2.7.10<br>
X-Frame-Options: SAMEORIGIN<br>
Content-Length: 57<br>
Connection: Close<br>
<br>
{"ResponseValue":"100","RemoteMessage":0,"TS":1644294366}<br>

The following are the known BloomSky Web Services URLs

# STORM
### URL: http://bskybackend.bloomsky.com/devc/gettimeinfo2/
* Method: POST
* Request Version: HTTP/1.1
* Content-Type: application/json
* Parameters : DeviceID (unique device ID for the BloomSky, TS - Unix epoch timestamp)
* Response : application/json with two values ResponseValue (200 - likely the HTTP status code), and TS
* Purpose: Called immediately following Storm base station Power-On, after it obtains an IP address. Seems to be for confirming current time.  By default the value sent by STORM on boot is for Friday August 26th, 2016 5:30:40 AM (GMT) on my STORM.  Will see that holds for others.  Suggests the STORM doesn't hold a time on a power recycle.

_**Example HTTP Request sent from STORM to gettimeinfo2**_<br>
<br>
POST /devc/gettimeinfo2/ HTTP/1.1<br>
Host:bskybackend.bloomsky.com<br>
Content-Type:application/json;charset=utf8<br>
Content-Length:43<br>
Connection:close<br>
Cache-Control:no-cache<br>
<br>
{"DeviceID":"40ed98cfd000","TS":1472189440}<br>


_**Example HTTP Response sent from bskybackend.bloomsky.com to STORM (for the request example sent above)**_<br>
<br>
HTTP/1.1 200 OK<br>
Allow: POST, OPTIONS<br>
Content-Type: application/json<br>
Date: Tue, 08 Feb 2022 04:25:22 GMT<br>
Server: Apache/2.4.23 (Amazon) mod_wsgi/3.5 Python/2.7.10<br>
X-Frame-Options: SAMEORIGIN<br>
Content-Length: 37<br>
Connection: Close<br>
<br>
{"ResponseValue":200,"TS":1644294322}<br>

***

### URL: http://bskybackend.bloomsky.com/devc/uploadstormdata3/
* Method: POST
* Request Version: HTTP/1.1
* Content-Type: application/json
* Parameters : 
> 1.  Type - unknown integer (set to 1 for STORM)
> 1.  DeviceID1 - unknown integer
> 1.  DeviceID - BloomskyID (same as for other URLs)
> 1.  VERSION1 - a version number - purpose unknown (assume firmware related?)
> 1.  VERSION2 - a version number - purpose unknown (assume firmware related?)
> 1.  VERSION3 - a version number - purpose unknown (assume firmware related?)
> 1.  TS - Current unix epoch timestamp
> 1.  Rain - integer (to confirm its inches per hour etc)
> 1.  WindSpeed - integer
> 1.  WindDirection  - integer
> 1.  RecordTS - presumably the time stamp of the measurement
> 1.  Voltage - integer, presumably a voltage reading (unclear for which component)
> 1.  UV - integer UV measurement
> 1.  DebugInfo - string, unclear on purpose or value meanings - example "0-73"

* Response : application/json with three values ResponseValue (100 seems normal), RemoteMessage (seems normal), and TS
* Purpose: Called regularly by Bloomsky (approx every 30 seconds based on a small sample).  Does the actual data upload for the Storm to BloomSky.  Looks too potential check software versions and provide debug information as well<br>

_**Example HTTP Request sent from STORM to uploadstormdata3**_<br>
<br>
POST /devc/uploadstormdata3/ HTTP/1.1<br>
<br>
{"Type":"1","DeviceID1":"348488","DeviceID2":"40ed98cfd000","VERSION1":"2.1.36","VERSION2":"1.1.18","VERSION3":"2.1.32","TS":1644294366,"Data":[{"Rain":0,"WindSpeed":0,"WindDirection":5,"RecordTS":1644294366,"Voltage":215,"UV":1240,"DebugInfo":"0-73"}]}<br>

_**Example HTTP Response sent from bskybackend.bloomsky.com to STORM (for the request example sent above)**_<br>
<br>
HTTP/1.1 200 OK<br>
Allow: POST, OPTIONS<br>
Content-Type: application/json<br>
Date: Tue, 08 Feb 2022 04:26:06 GMT<br>
Server: Apache/2.4.23 (Amazon) mod_wsgi/3.5 Python/2.7.10<br>
X-Frame-Options: SAMEORIGIN<br>
Content-Length: 57<br>
Connection: Close<br>
<br>
{"ResponseValue":"100","RemoteMessage":0,"TS":1644294366}<br>

