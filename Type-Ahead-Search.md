This control makes ajax calls to a custom handler that acts as a restful service on Canterbury Maps that has searchable address values, place names and street names. 

Service: http://canterburymaps.govt.nz/ViewerWebServices/Search.ashx

### Known Issues
* The latitude and longitude values returned in the result set json are transposed - unfortunately there are legacy apps that are also referencing this service which mean a correction has not been an option at this time.  The code in the controller switches the values to the correct order before passing it along to whatever is calling it.  
* The addresses returned from the handler are based on LINZ electoral addresses, meaning that not all "real" addresses are accounted for.
* Code is using a $rootScope emit function to broadcast the location change event rather than using a service object to use as a bindabble value.  