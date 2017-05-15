### StoryTools Refactor

- The dev team strongly recommends jettisoning maploom and running all story composing, publishing and viewing functional off of StoryTools. This refactor can be done in conjunction with the composer redesign, as discussed below.
- Enable download of entire story as a geopackage

### Composer redesign

An improved UI for the composer will build on the basic components already in place (chapters, pins, frames, styling) and enable users to: 
 - search/find features from a layer while in a story composer session by entering keywords
 - customize how the FeatureBoxes (aka Get-Feature-Info) display information in their published story.
 - more easily see all the elements they've added to their story in composer (i.e. Table of Contents)
 - click and copy StoryLayers to different chapters, if they want to use the same StoryLayer twice, rather than having to go back to the search modal
 - have the aspect ratio / zoom level of published stories match what they set in composer
 - be able to set the playback rate that a chapter will begin playback at for the viewer.
 - pick between a set of Templates that correspond with the type of ‘story’ they have in mind.
 - add information to the Chapter Info content box that can be interactive with the map interface (i.e. charts, graphs).
 - download a story in a print format that is coherent to use as a handout (i.e. pdf).
 - show features in a clustered view if there are a high number of them, to make viewing more graceful at different zoom levels.
 - have styles recommended based on the type of layer (lines vs. polygons vs. points) they add to a story
 - be able to pick styles created for a layer by other uses
 - fully control how their legend appears on a published story
 - be able to control how their timeline appears on a published story
 - make StoryPins that are not tied to geographic locations appear in the sidebar
 - define the time range for my StoryPins by clicking on the timeline, rather than selecting in a calendar box.
 - edit styles in CSS which is directly editable, for users that are comfortable with CSS
 - use MapBox GL styles

### Improvements for the MapStory Viewer & Story Details Page

- Add unique presentation for single chapter MapStories (so that story summaries and chapter info are not duplicated)
- Promote discovery by showing “similar” stories from detail pages or in search results (see [discovery](https://github.com/MapStory/mapstory/wiki/Explore-%26-Content-Discovery-Improvements#Add-%22related%22-hooks-to-MapStory-and-StoryLayer-detail-pages) for detail)
- Generate animated thumbnails and Twitter card outputs for MapStories to enable social sharing that communicates the motion inherent in MapStories
 - Give storytellers more ability to customize the viewer page for their story. For example, they should be able to update the summary or chapter info presented right from the detail page, without having to go into Composer to do so.
- Make sure basic social features (comment, message, flag, favorite) are on MapStory detail pages 

### Playback Modes
- Mode 1: Museum Mode: A story can be played from start to finish with no viewer interactivity required. All StoryPin media will play automatically, chapters will transition automatically, etc. StoryPin content can scroll in the sidebar, as well as on the map.
- Once Museum mode is implemented, we can introduce "Playlists". Playlists are a preset sequence of stories that can be added to a user's profile or an Organization Page. Starting a playlist means that the first story in the playlist begins playing in Museum Mode and can continue playing, and transition into the next story, with out a viewer having to interact with the screen at all. The main use case of a playlist is a public display setting, where a museum is displaying content on a loop for viewers passing by.
- Mode 2: Interactive Mode: While the storyteller can set the playback settings that the story will begin with, the viewer can click pause and interact with content in the story. A button will let a viewer "return to origin settings" of the chapter in a story and begin the chapter again with the original default playback settings in tact that the storyteller wanted. Zoom controls allow zoom setting to persist in story playback if the viewer changes the setting. In ineractive mode, show a search box for the gazetteer so place names can be searched for in the story (and lyer). Allow viewer to toggle different basemaps. Allow viewer to toggle layers and legend on/off 

### Timeline Improvements
 - Research question: What is the best way to offer visualizations/styles on the timeline (as opposed to on the map)?
 - Once geologic time and gazetteer are implemented, consider how Eras can be presented on timeline rather than only true dates.
 
