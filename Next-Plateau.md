### 3D MapStories
- Enable 3D Mapstories 
- There are several cool WebGL toolkits that may let us view MapStories not just in 2D but in 3D, over time. We should incorporate these so that users can render data that shows height. Cesium is the top of the list.
- To do this truly right there's some backend infrastructure in GeoServer/GeoTools to enable. And there's some cool w3ds stuff being done in GeoServer. Be able to bring in collada models and the like potentially.

### Crowdsourced Translation
- Translate MapStory into many languages
- Implement i18n tags
- Start a crowd-sourced localization effort
- Contribute translation effort to GeoNode and OSS community where possible
- Transifex is the library GeoNode uses for translation. We have it enabled. Just need to ensure tags are there for all strings.

### Developers Tab on Details Pages
- Add a developers’ tab to StoryLayer and MapStory detail pages (like 'share', ‘contributions’ etc.) 
- Filtered capabilities endpoint for each layer, or we'd figure out on the server side how to group the layers in a map in one capabilities document
- Display the capabilities endpoints
- Display self-documenting snippets for that layer, showing how to use it on Open Layers, Google Maps, and with demo requests. 
- Static image at a time slice (use a WMS reflector request, then they can play and learn about WMS)
- Dynamic map in Open Layers and/or GeoExplorer, ideally working with time animation properly.
- Google Map at a time slice, show the exact javascript to use with Google Maps API, at a valid time slice.
- Possibly KML - though it'd be good to get time working automatically in GeoServer. Should be able to, all the plumbing is there, just not connected.
- WFS Query, likely best to do a couple to get across the power. With both GeoJSON and with XML. And CQL for filtering, make it simpler
- Desktop GIS, like described above with capabilities end point. It is less 'developer' so maybe call the tab something else or put this in another tab.
- Tile access, just some sample tile requests, to TMS or XYZ tiles
- May need to do some GeoServer WPS calls and possibly make some processes to get sample values.

### Tools.mapstory.org
- Organize a suite of tools that will help MapStorytellers get their data "mapstory ready". The first of these tools is already in development - warpper.mapstory.org. This tool helps users with raster maps geo-reference them so they can be imported into MapStory as raster layers.
- Future tools could include: 
  - a geocoding service so that tabular data with addresses can easily become geocoded