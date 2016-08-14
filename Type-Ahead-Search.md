This control makes ajax calls to a custom handler that acts as a restful service on Canterbury Maps that has searchable address values, place names and street names. It utilises a Angular-UI typeahead directive to perform the UI.  

Service: http://canterburymaps.govt.nz/ViewerWebServices/Search.ashx

### Code
**Controller Code:**  \\app\searchbox\searchbox-controller.js

### Dependencies
**Settings:** \\app\searchbox\app.core-searchSettings.js (lists the handler endpoint and default parameter settings).  
**Events:** \\app\app.core-events.js  
**Template for dropdown list:** \\app\searchbox\itemTpl.html   
**Proxy.ashx & Proxy.config:** handler that relays the service calls.  

### Known Issues
* The latitude and longitude values returned in the result set json are transposed - unfortunately there are legacy apps that are also referencing this service which mean a correction has not been an option at this time.  The code in the controller switches the values to the correct order before passing it along to whatever is calling it.  
* The addresses returned from the handler are based on LINZ electoral addresses, meaning that not all "real" addresses are accounted for.
* Code is using a $rootScope emit function to broadcast the location change event rather than using a service object to use as a bindable value.
* To get around cross-origin errors the service calls a proxy page handler that relays the request instead of calling the service directly. This is adding latency to the calls (and load to the host web server).  

### Potential Future Development Options
* Component could be replaced with ESRI locator widget
* Move data request to an angular service object.
* Rewrite as a directive