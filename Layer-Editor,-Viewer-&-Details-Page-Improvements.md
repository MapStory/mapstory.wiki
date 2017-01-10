### Layer Editor Improvements
- Enable feature editing from a table rather than just on a map. 
- Edits from table view should be captured in version history and easily applied to a StoryLayer
- Users can add new attributes to a layer after it has been created or uploaded (Right now users can't change attributes of a layer once its been imported or created)
- Better leverage and display the core features of GeoGig regarding version history and editing
- If a layer is editable, can we capture the edit history, make edits, and do it at a level of scale???
 - GeoGig has gone down frequently. How do we improve uptime for GeoGig on MapStory?

### Improvements for the Layer Viewer & Layer Details Page
- Promote discovery by showing “similar” layers from detail page or in search results
 - Show StoryLayers that have the same category.
 - Show StoryLayers that have the same tag
 - Show StoryLayers that have the same time range
 - Show StoryLayers that have the same geographic range
 - Show MapStories that use this StoryLayer
- Improve FeatureBoxes (aka get-feature-info)
 - In the Layer Editor and in Composer, users can click on map features to see attribute information about a specific feature, including masks that customize attribute names
 - On the current site this is kind of a phantom feature, since FeatureBoxes are present in Composer and Layer Editor, but aren’t shown anywhere on a published story or from the viewer. Viewers can’t click on features to see FeatureBoxes.
 - FeatureBoxes need to be accessible on click in interactive mode for published MapStories (see [Future Work for Composer and Story Viewer improvements](https://github.com/MapStory/mapstory/wiki/Story-Composer,-Viewer-&-Details-Page-Improvements#future-work).
 - This needs user research and better definition of requirements
 - Design consideration: If there is a legend, StoryPins, Story/Chapter summary, then clicking on a feature means there’s a LOT going on in the viewer.
 - When gazetteer work is done, FeatureBoxes should also include “did you know” info

### Improvements that require new GeoGig features
- If there are GeoGig requirements we need to be met, we need to bring in the GeoGig team and align our road maps and give them plenty of lead time.