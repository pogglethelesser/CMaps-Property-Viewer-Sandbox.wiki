ArcGIS Web Maps are going to be used to store settings related to query-able datasets and the presentation settings to be used.
   
Web maps are prepared in and stored either ArcGIS.com or an instance of Portal for ArcGIS.  Both options provide a Rest API to be able to search for and access the web map definitions.

Content in ArcGIS.com and/or in Portal can be linked through a "group" entity. All content items in ArcGIS.com or Portal for ArcGIS (including groups and webmaps) are identified by a unique GUID. 

### Group Description
The following URL pattern can be used to retrieve the json object that describes a group including details such as its display title and summary, a more detailed description, the date of creation and last modification, and a the name of a thumbnail image.

http://www.arcgis.com/sharing/rest/community/groups/{group_guid}?f=json

_Example:_
http://www.arcgis.com/sharing/rest/community/groups/4be963328fc948528c3293c3e0bf4996?f=json

### Group Content
The following URL pattern can be used to retrieve a collection of json description objects for the WebMaps that are part of an ArcGIS.com or Portal group.  Each object includes details such as its display title and summary of the web map, a more detailed description, the date of creation and last modification, and a the name of a thumbnail image.  

http://www.arcgis.com/sharing/rest/search?q=group:%22{group_guid}%22%20AND%20type:%22Web%20Map%22&f=json&num=100  

_Example:_ 
http://www.arcgis.com/sharing/rest/search?q=group:%224be963328fc948528c3293c3e0bf4996%22%20AND%20type:%22Web%20Map%22&f=json&num=100  

### Web Map Definition
The following URL pattern can be used to retrieve the json definition object for the WebMap.  The object includes information about the layers that are displayed in the map (including the ArcGIS Server Rest service URL).  It also includes the definition of any display popups configured for that map.  The popup definition is what will be used to define how the results are displayed.  

http://www.arcgis.com/sharing/rest/content/items/{webmapitem_guid}/data/?f=json

_Example:_
http://www.arcgis.com/sharing/rest/content/items/9ac1f8370dfe4a44808bec8fb1dccb24/data/?f=json  

Note:  All of the methods can also use &f=pjson parameter instead of &f=json to return the data in pretty json format for better readability.

### Web Map Thumbnail
The following URL pattern can be used to retrieve the thumbnail image associated with the WebMap.  It requires the thumbnail property from the webmap item description (from the groups query or from a direct item query).

http://www.arcgis.com/sharing/rest/content/items/{webmapitem_guid}/info/{webmapitem_thumbnail_property}

_Example:_ http://www.arcgis.com/sharing/rest/content/items/9ac1f8370dfe4a44808bec8fb1dccb24/info/thumbnail/Canterbury_Maps_Logo.jpg