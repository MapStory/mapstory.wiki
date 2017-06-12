We will build upon the basic CSV and SHP import support we currently have in the following ways:

### Raster Support

- Test and document support for geotiff individual files and zipped sequences.
- Relaunch and support warper.mapstory.org to allow users to upload unscanned maps and warp them to be georeferenced
- Establish seamless sync between warper.mapstory.org and MapStory Importer so that georeferenced images don't have to be downloaded from warper and re-uploaded to mapstory but instead can be added to mapstory in a single process.
- Integrate logins across mapstory.org, warper, and other tools
- Rasters cannot be version edited
- Rasters are more like another form of basement. When added to composer, there should be an option to "view for duration of chapter" or "view for a specific length of time (start to end).

### Gazetteer

A gazetteer will enable linked data mappings on features across layers. Right now layers are "islands" with no linking of features across one another. Features that a gazetteer implementation will make possible include:
- Add "Did you know?" hooks to FeatureBoxes that appear on StoryLayers and MapStories (in edit, composer and viewer modes) 
- Add Open Linked Data API information to search indexes so that a search for a “place” generates results showing, for example, all the StoryLayers and StoryScapes that reference that “place”
- Enable "zoom to place" search in mapstories (that aren't in Museum Mode)
- Add pre-set schema support to importer, so that if a user has a "place name" in their import, they are coached to present that place name in accordance with a format supported in the gazetteer
- Add "eras" support for time

### Importer Improvements
- Connect importer to remote data streams like WMS, GeoRSS, KML, etc. and allow syncing to keep them up to date.  - 
- Support/enable Initiatives' schemas and encourage users to support Initiatives' efforts/themes (see [Features to enhance Initiatives](https://github.com/MapStory/mapstory/wiki/Data-Model-Improvements#features-to-enhance-initiatives))
- Support Raster data upload (images, old print maps, etc)
- Allow KML upload
- Provide Common Reference Data (like states or countries)
- Allow uploads of styles and statistics that can join to common geometries
- Support all common projections

### Features to enhance Initiatives
Community Initiatives help a community of users crowd-edit data around a defined schema that one or multiple layers abide by. In 2017 we need to make it easier and more common for users to strengthen existing schemas rather than creating new ones that are similar to what exists. This includes:
- Enable Community Initiative Leads to define pre-set Schemas for data imported or appended to initiative StoryLayers
- On import, show users which initiatives their layer could be a part of, and provide intelligent suggestions of what changes they could make to their layer's schema

### Robust Support for Geologic Time
- Support data imports with time information extending to 4.5 billion years BCE 
 - 4.5 billion years exceeds carbon dating technology, but as an iterative step we could create themes for dealing with time, for example: volcanic events, elevation change models, paleomagnetic change, carbon dating data
 - This might help us know better what kind of data we want to support. For example: US geological society data structure for fossil data that might give us a way to show those date formats on a timeline without having to create a computer science model from scratch (we’d have to invent our own time structure because these aren’t epochs)
 - The Holocene Era is attainable, the most recent era prior to human history. It's not 4.5 billion years of support, but with an iterative approach we could add new eras one at a time, starting with most recent first. Starting with the Holocene Era would handles all of carbon dating time.
- Would these timelines be incorporated into the current timelines, or would we use a completely different timeline model that can’t be mixed with modern day time supported by the standard date time model?
- First effort: use ASU students to develop test data with plate tectonics as a sample we can work from
- Gazetteer questions around eras for research

