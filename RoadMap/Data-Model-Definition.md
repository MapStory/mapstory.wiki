Data-Model-Definition

A clear and sustainable/migratable data model must be established for the project in 2018 in order to avoid past failures to maintain user data as site updates occur. StoryLayers are the base unit of content on the site, and along with narrative elements called StoryPins, one or more StoryLayers can comprise a MapStory.  Thus Data Model considerations relate to each.

## StoryLayer Data Model Considerations

### Geometry

StoryLayers support three classes of geometry:

- Points
- Lines
- Polygons

Furthermore these geometries must be projected in a well known EPSG projection. click [here](https://github.com/GeoNode/django-osgeo-importer#adding-support-for-additional-epsg-codes) for a list of supported projections

Currently, we only support strongly-typed geometries. Future consideration should be given to mixed-type geometries (such as points _and_ polygons in the same file). this is of particular concern for KML and geoJSON files.

Each StoryLayer is assigned a unique ID and within the StoryLayer, each feature has a unique ID. These IDs are used when edititing the layer.

### Time

See the [next section](https://github.com/MapStory/mapstory/wiki/Temporal-Data-Model-Enhancements)

### Attributes

StoryLayers may or _may not_ contain additional attributes for context. These attributes can be strings, datetimes, integers, or real numbers.

Furthermore, attributes can be used to populate contextual information (such as StoryPins) and used for styling of the layer based upon user-defined rules.

Attribute information should be defined within the data quality statement and users should be encouraged to use standard naming conventions where applicable. This _could_ be done via a dialog within the import process that requires the user to define each attribute field or have the option to ignore attributes for import.


### Styles

Each StoryLayer may have one or more styles attached to it by individual users, including user who are not the original author of the StoryLayer.

### Metadata

Each StoryLayer also contains metadata to maintain data quality:

- Category (_used site-wide to group StoryLayers into related categories_)
  + These categories should be a special class of `Tags/Hooks` used to discover related content
- Summary (_A brief explanation of what the story layer is about_)
- ~~Purpose (_A breif explanationof why this StoryLayer was produced_)~~
- Data Source (_A **StoryLayer Level** citation of who generated the dataset_)
- Data Quality Statement (_A description of any data related consideration ie confidence level, resolution, assumptions and/or models used to generate the data_)
  + Some Data Quality Statements should be required or separated out into multiple metadata categories. for example, the Data Quality Statement should contain the Schema definition.


### Tags

Users should be able to attach tags to StoryLayers.  These tags would serve as a form of searchable metadata.

### Schemas

An Initiative Lead can create a StoryLayer “Schema” file that allows individual users to create additional datasets that can be seamlessly appended to an existing StoryLayer, creating the opportunity for a community of users to promote the growth of large-scale StoryLayers and minimize duplication of similar layers. Available schemas will be listed in the Import module so users can select to ‘append’ their data too, rather than conduct a separate upload.


### LinkedData API Hooks

Location and Time/era information in a StoryLayer can also be tied to pre-set gazetteer hooks at the point of import, using the LinkedData API.  This will help to drive location and time/era searches at an individual feature level across large collections of linked StoryLayers through the Explore interface.

**NOTE:** StoryLayers can also be temporal sequences of rasters, or an individual raster in “freeze frame.”  For these StoryLayers, the Time, Metadata, and Tags sections above still relate.


## MapStories Data Model Considerations

MapStories are comprised of one or more StoryLayers and narrative elements called StoryPins, StoryFrames, Timelines and Legends, that can be packaged in to one or multiple Chapters.

### StoryLayers and Styles

Each MapStory will apply specific Styles to each vector StoryLayer in the MapStory.

### StoryPins

StoryPins will annotate the MapStory as narrative elements.

### StoryFrames

StoryFrames provide the sequence of spatio-temporal views through which a MapStoryteller wants a viewer to see the MapStory.

### Chapters

Chapters are packages of StoryLayers, StoryFrames, StoryPins, Legends and Timelines. A MapStory can have one or multiple Chapters.

### Metadata

Each MapStory also contains metadata to maintain data quality:

- Category (_used site-wide to group MapStories into related categories_)
  + These Categories should be a special class of `Tags/Hooks` used to discover related content
- Summary (_A brief explanation of what the MapStory is about_)
- ~~Purpose (_A brief explanation of why this MapStory was produced_)~~
- Data Source (_A **MapStory Level** citation of who generated the Narrative_)
- Data Quality Statement (_A description of any data related consideration ie confidence level, resolution, assumptions and/or models used to generate the data_)
  + Some Data Quality Statements should be required or separated out into multiple metadata categories.


### Tags

Users should be able to attach tags to MapStories.  These tags would serve as a form of searchable metadata.


[<< Previous Section](https://github.com/MapStory/mapstory/wiki/Repository-Management-and-Practices) \| [Road Map Home](https://github.com/MapStory/mapstory/wiki/MapStory-Road-Map) \| [Next Section>>](https://github.com/MapStory/mapstory/wiki/Temporal-Data-Model-Enhancements)
