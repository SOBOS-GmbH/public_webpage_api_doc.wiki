Welcome to the public documentation of PegelAlarm Web!

This documentation teaches you how to configure the look and feel of the PegelAlarm website. For questions contact us office@sobos.at.

# Displayed area
1. Zoom to a station  

Centers and zooms the map around the given station. Also opens the water chart and SMS/email registration dialog.  
**Parameter:** commonid  
**Example:** https://pegelalarm.at/paw?commonid=205641-at

2. Zoom to an area  

Centers and zooms the map so that the region's corners fit the displayed screen.  
**Parameters:** southWestLat, southWestLon, northEastLat, northEastLon  
**Example:** https://pegelalarm.at/paw?southWestLon=13.8880810930436&southWestLat=47.9683281339185&northEastLon=14.3811237315271&northEastLat=48.1521857926752

3. Zoom to a point

Moves the map camera to the given point and zooms to the given level.
**Parameters:** latitude, longitude, zoom
**Example:** https://pegelalarm.at/paw?latitude=48.39603&longitude=15.516087&zoom=14


# Welcome dialog

Defines whether the Welcome dialog is shown or not.  
**Parameters:** welcome  
**Example:** https://pegelalarm.at/paw/?welcome=false