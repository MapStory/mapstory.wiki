We will build upon the basic CSV and SHP import support we currently have in the following ways:

### General Importer Improvements

- Configure the Importer as "Initiative Driven". This means that data imported could be "cross-walked" to an Initiative schema that has rules for how data included in the Initiative must be organized. (This is a pre-req to the Gazetteer work discussed below) 
- Connect importer to remote data streams and allow syncing to keep them up to date.
- Provide Common Reference Data (like states or countries) and allow uploads of styles and statistics that can join to common geometries in the importer.
- Support all common projections or provide a method for converting to projections we support automatically.
- Extend file types, like KML

### Layer editing rules

- All layers are given a unique Geogig repo at point of import.
- Enable Layer owner to set layer to "edit-by-invite" or "edit-by-all" at point of import.
  - If layer is set to edit-by-invite, the user should be able to select users that will receive a notification that they are invited to edit the layer. If a person is not yet a mapstory user, an email address can be entered to give them an invite both to the layer, and to create an account.
  - Any user can request editing permissions on an edit-by-invite layer. Layer owners will get a notification and can "add" a user as an editor
  - An edit-by-invite layer can be transitioned to an edit-by-all layer at any time. But an edit-by-all layer cannot be transitioned to an edit-by-invite layer.
  - Once a layer has been used in a story _and has more than one user that has edited_, it cannot be returned to draft by a user. Only an admin can return the layer to draft or delete it. If a layer is used in a story but only has been edited by one user, that user can still send to draft or delete.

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

### Managing Time Information

- Allow users to upload layers without time information to start with
  - For Vector layers, automatically give all features the same date (i.e. date uploaded)
  - For Raster layers, the time information should be provided in the metadata for the layer.
- Make sure time is displayed without added levels of granularity on playback. I.E. don't add days, hours, minutes if the data doesn't have that information.
- Support data imports with time information extending to 4.5 billion years BCE 
  - 4.5 billion years exceeds carbon dating technology, but as an iterative step we could create themes for dealing with time, for example: volcanic events, elevation change models, paleomagnetic change, carbon dating data
  - This might help us know better what kind of data we want to support. For example: US geological society data structure for fossil data that might give us a way to show those date formats on a timeline without having to create a computer science model from scratch (we’d have to invent our own time structure because these aren’t epochs)
  - The Holocene Era is attainable, the most recent era prior to human history. It's not 4.5 billion years of support, but with an iterative approach we could add new eras one at a time, starting with most recent first. Starting with the Holocene Era would handles all of carbon dating time.
  - Would these timelines be incorporated into the current timelines, or would we use a completely different timeline model that can’t be mixed with modern day time supported by the standard date time model?
  - First effort: use ASU students to develop test data with plate tectonics as a sample we can work from
  - Gazetteer questions around eras for research