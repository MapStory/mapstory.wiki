Currently users an import data into MapStory either by creating an empty layer with a schema, or by uploading CSV or Shapefiles. We need to build on this basic workflow in the following ways:
### Initiative Driven Importer

- Configure the Importer as "Initiative Driven". This means that:
  - data imported could be "cross-walked" to an Initiative schema that has rules for how data included in the Initiative must be organized. (This is a pre-req to the Gazetteer work discussed below) 
  - An Initiative Lead can be set who determines the Initiative schema rules
  - The "append" option is integrated into the importer workflow to encourage users to add features to existing layers that are very similar, rather than create new. Ideally, add machine learning over time: "your layer looks very similar to this one. Rather than create a new layer, would you like to append your features to this existing one?"

### Gazetteer

A gazetteer is an extension of an Initiative-Driven Importer. Right now layers are "islands" with no linking of features across one another. Features that a gazetteer implementation will make possible include:
 - Add "Did you know?" hooks to FeatureBoxes that appear on StoryLayers and MapStories (in edit, composer and viewer modes) 
  - Add Open Linked Data API information to search indexes so that a search for a “place” generates results showing, for example, all the StoryLayers and StoryScapes that reference that “place”
  - Enable "zoom to place" search in mapstories (that aren't in Museum Mode)
  - Add pre-set schema support to importer, so that if a user has a "place name" in their import, they are coached to present that place name in accordance with a format supported in the gazetteer
  - Add "eras" support for time

Notes for the gazetteer effort are available [here](https://github.com/MapStory/mapstory/milestone/26).

### Raster Support

- Test and document support for geotiff individual files and zipped sequences.
- Relaunch and support warper.mapstory.org to allow users to upload unscanned maps and warp them to be georeferenced
- Establish seamless sync between warper.mapstory.org and MapStory Importer so that georeferenced images don't have to be downloaded from warper and re-uploaded to mapstory but instead can be added to mapstory in a single process.
- Integrate logins across mapstory.org, warper, and other tools
- Rasters cannot be version edited
- Rasters are more like another form of base map. When added to composer, there should be an option to "view for duration of chapter" or "view for a specific length of time (start to end).

### Remote Data Feeds

The MapStory importer should support users in accessing streaming data, as well as data manually uploaded via the MapStory importer. Remote data feed priorities include:

- GeoRSS
- KML network feeds
- GeoSMS

### Managing Time Information

- All users should have a time field in their vector upload, even if they don't yet have time info for their features.
- For Raster layers, the time information should be provided in the metadata for the layer.
- Make sure time is displayed without added levels of granularity on playback. I.E. don't add days, hours, minutes if the data doesn't have that information.
- Support data imports with time information extending to 4.5 billion years BCE 
- Gazetteer questions around eras for research
- StoryPins timepicker needs to support the same temporal extents as layers so that you can tell stories with all layers in MapStory

### Additional file types

- Add KML support and document workflow for users
- Add geojson support and document workfklow for users
- Research other potential data types and consider integrating based on user demand