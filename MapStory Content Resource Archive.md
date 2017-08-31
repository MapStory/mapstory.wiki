# Workflow and Structure for Content Resource Archive

The purpose of this document is to outline the directory structure and workflow of archiving content uploaded to instances of mapstory in order to create an easily scriptable re-import method for major platform changes and data migration.

## General workflow

1. Content Resource Capture
  - for a given instance/version of mapstory a _snapshot_ will capture the current content and all associated information
  - This will then be stored in a directory structure of **component data** that has the basic elements of each resource.
  - Examples of **component data** include:
    + shapefiles in zipped format
      - potentially also location of geoGig repo
    + Metadata for the layer itself (Title, Purpose, Data quality statement etc.)
    + Metadata for Mapstory platform (User, associated Stories)
    + Community elements (Comments, rating status)
    + Styling (if _not_ basic styling, the relevant SLD files that can be applied to the layer)
2. Content Resource Maintenance
  - at an interval determined by the management team, a script will add new resources to the existing archive, update changes in existing archive and check health of storage mechanism.
3. Content Resource Recovery
  - from the archive, a translation script will parse through the resources and automate re-upload into the target instance of MapStory via the user-facing import/entry methods so as to maintain data model integrity.
  - incompatibility issues (such as new feature or unused resource) would be addressed through default settings or omissions.

_Note: Translation scripts should function bi-directionally. Both extraction, update, and entry of data should be supported for a given instance of MapStory platform_


## Content Archive Structure and Rational

### Rational

While it may seem that the built-in backup functionality of the tools we use would be sufficient to capture user-created data. The possibility significant changes in the core-technologies used or re-factored data models creates the need for **component data** (_data that would be supplied by the user in the normal workflow of creating a layer and/or story; both external and internal to the platform_).

For example, If we were to switch from Postgres/PostGIS to Cassandra/GeoMesa back-end, a simple table migration may not be feasible or possible. However, the **component data** of existing layers could be re-imported and assigned to the appropriate user(s) for a seamless transition from the User perspective.

Furthermore, I am proposing that **StoryLayers** represent the granual unit that we archive. A layer is the most widely interacted with element of our data at the moment.  

### Proposed Structure - Subject to change

```Text
Archive Directory/
  |- Translation Scripts/
  |  |- beta.py
  |  |- retro.py
  |  |- v1.0.py
  |  |- etc...
  |
  |- Layers/
  |  |- Layer_Alpha/
  |  |  |- Layer_Alpha_Layer_Metadata.JSON
  |  |  |- Layer_Alpha_Platform_Metadata.JSON
  |  |  |- Layer_Alpha_Community_Elements.JSON
  |  |  |- Layer_Alpha_Geometry/
  |  |  |  |- Layer_Alpha_Shapefile.zip
  |  |  |  |- GeoGig Export (?)
  |  |  |  |
  |  |  |- Layer_Alpha_Styling/
  |  |  |  |- Style_A.SLD
  |  |  |  |- Style_B.SLD
  |  |  |  |- etc...
  |  |  |  |
  |  |- Layer_Beta/
  |  |- Layer_Gamma/
  |  |- etc...
  |
  |- Additional_Resources/ (If Deemed Necessary)
  |  |
```

This structure is subject to feedback from the development and management team for coverage and community needs.

There are a number of structural decisions to be made (ie naming conventions, JSON formats, etc.) that will inform the usefulness of this strategy

Furthermore, the initial setup of this tool will inform an assessment of current resources, dependencies of said resources, and states of layer completeness.
