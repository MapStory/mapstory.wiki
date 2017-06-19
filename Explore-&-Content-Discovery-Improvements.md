### Add geospatial and temporal search to aid in discovery
- Allow users to search StoryLayers by time, perhaps by constraining a timeline and showing layers with start/end dates that fall within those bounds
 - We should also consider the use of Eras in temporal search as a way to standardize time outside of conventional cartesian time
- Allow users to search StoryLayers by geographic areas, perhaps by drawing a bounding box on a map interface and showing layers with a bounding box that falls inside those bounds.
- A big leap forward for MapStory search would also be the ability to search at a feature level, rather than just layers and stories. The advent of [the Gazetteer](https://github.com/MapStory/mapstory/wiki/Data-Model-Improvements#gazetteer) will generate linkages between individual features, also opening up possibilities for feature-level search.

### Add UX to search to show editing status of StoryLayers
- Let user filter for layers that are editable versus non-editable 
- Provide visual treatments on layer cards to indicate editing permissions (editable or non editable)
- Provide sorting treatments so users can sort by layers with most edits

### Add "related" hooks to MapStory and StoryLayer detail pages
- On the StoryLayer detail page, show MapStories that use this StoryLayer
- On the StoryLayer detail page, show StoryLayers that have the same tags 
- On the MApStory detail page, show other MapStories by this Storyteller
- On the MapStory detail page, show MapStories that have the same tag

### Leaderboard filter for search
- A filter within storyteller search that lets me see things like:
  - user with most edits
  - user with stories with most views
  - perhaps those bits within each _tag_