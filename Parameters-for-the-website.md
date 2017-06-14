Welcome to the public documentation of PegelAlarm REST services!

The PegelAlarm REST API provides programmatic access to read, write, ... PegelAlarm data. For questions contact us office@sobos.at.

# Displayed area
1. Zoom to station

Centers and zooms the map around the given station.  
**Parameter:** commonid  
**Example:** https://pegelalarm.at?commonid=205641-at

2. Zoom to area

Centers and zooms the map so that the region's corners fit the displayed screen.  
**Parameters:** southWestLat, southWestLon, northEastLat, northEastLon  
**Example:** https://pegelalarm.at?southWestLat=47.344695&southWestLon=12.643347&northEastLat=48.830679&northEastLon=15.061484 