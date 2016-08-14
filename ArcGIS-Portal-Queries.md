ArcGIS Web Maps are going to be used to store settings related to query-able datasets and the presentation settings to be used.
   
Web maps are prepared in and stored either ArcGIS.com or an instance of Portal for ArcGIS.  Both options provide a Rest API to be able to search for and access the web map definitions.

Content in ArcGIS.com and/or in Portal can be linked through a "group" entity.  

### Group Description

_Example:_
http://www.arcgis.com/sharing/rest/community/groups/4be963328fc948528c3293c3e0bf4996?f=pjson

### Group Content

_Example:_ 
http://www.arcgis.com/sharing/rest/search?q=group:%224be963328fc948528c3293c3e0bf4996%22%20AND%20type:%22Web%20Map%22&f=pjson&num=100  
