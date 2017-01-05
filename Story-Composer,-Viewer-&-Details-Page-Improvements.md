### StoryTools refactor
- Needs detail and definition by development team.

### Improvements for Composer
- Now that we have all the basic components for map storytelling in place (chapters, pins, frames, styling), we need to make usability improvements to the UI. The current UI was meant as a "utilitarian" interface. Improvements should optimize the composer for novice users who aren't familiar with our terms and workflows.
- Possible User Stories
 - As a user, I need to be able to customize how the Get Feature Info appears for the features in my StoryLayers when I’m working in composer, and if a viewer of my story will be able to click on features to see Get Feature Info or not.
 - As a user, I need to be able to click on the Get Feature Info / Infobox on a feature of a published story in which the creator of that story has set it so I can click on features.
 - As a user, when I’m composing a story I need a better way to see all the elements I’ve added to my story - layers, boxes, pins (Table of Contents)
 - As a user, when composing a story I need to be able to click and drag StoryLayers to different chapters rather than having to add a StoryLayer again in the chapter
 - As a user, I need to have the zoom resolution on my published story appear as I set it when composing the story.
 - As a user, I want to be able to set the playback rate for my chapters.
 - As a user, I need to pick between a set of Templates that correspond with the type of ‘story’ I have in mind.
 - As a user, I need to add information to the Chapter Info content box that can be interactive with the map interface (i.e. charts, graphs).
 - As a user, I need to download a story in a print format that is coherent to use as a handout (i.e. pdf).
 - As a user, I need to show my features in a clustered view if there are a high number of them, to make viewing more graceful at different zoom levels.
 - As a user, I need to view stories with elevation data (4D - cesium)
 - As a user, I need to compose a story with other users also composing on that same story, at the same time
 - As a user, I need to have multiple users be assigned as “authors” of the same story, if they helped to work on it.
- Styling in Composer
 - Intelligently detect what styles to show to the user based on the type of layer (lines vs. polygons vs. points), and only present styles that are relevant for each
 - We should try to offer a similar amount of styles for each layer type
 - We can push the envelope more than competitors since we’re spatiotemporally oriented
- Customizable legend
 - We should improve on masking features by letting the storyteller "hide" any storylayers they don't want to appear in the legend. Also, the basemap toggle should be put back in the legend drop down. 
 - What is the legend and how should it function? (in composer vs. layer editing vs. viewer, etc.)
 - Basemap toggle should be put back in the legend dropdown
- Storypins
 - Allow StoryPins that are not tied to geographic locations and can appear in the viewer. Let the user choose where these StoryPins should appear: bottom left, bottom right, etc.
 - Allow StoryPins to appears on timeline (rather than on the map)

### Improvements for the MapStory Viewer & Story Details Page
- Add presentation for single chapter MapStories (so that story summaries and chapter info are not duplicated)
- Promote discovery by showing “similar” stories from detail pages or in search results
 - Show other MapStories by this Storyteller
 - Show MapStories that have the same tag
 - Show MapStories that have the same category
 - Show MapStories that have the same time range
 - Show MapStories that have the same geographic range
- Generate animated gifs and video outputs for MapStories to enable social sharing that communicates the motion inherent in MapStories
 - GeoServer has an animated gif output already. One limitation is that it won't work with base layers like Google or Open Street Map. But if we host our own tiles then it should be possible with cascading the WMS from those. We will need a UI to let people create it.
 - Another option is video. Quicktime may be a good option, or a more open format. Ideally would be same UI as the animated gif, but would have less limitations on size/frames.
 - To work with twitter cards we'd need H.264 format. See https://dev.twitter.com/docs/cards/types/player-card
- Customizable story detail pages
 - Give storytellers more ability to customize the viewer page for their story. For example, they should be able to update the summary or chapter info presented right from the detail page, without having to go into Composer.

### Future work
- Museum Mode
 - A story can be played from start to finish with no viewer interactivity required. All StoryPin media will play automatically, chapters will transition automatically, etc.
 - StoryPin media automatically plays, and then story resumes when media is complete
 - StoryPin content can scroll in the sidebar, as well as on the map.
- Interactive Mode
 - While the storyteller can set the "default playback settings" they would prefer a viewer to view the story in, the viewer can always hit "pause" and engage with content...like clicking StoryPins on and off, or scrolling back and forth on the timeline.
 - Create a button that lets a viewer "return to origin settings" of the chapter in a story and begin the chapter again with the original default playback settings in tact that the storyteller wanted
 - Provide zoom controls to the viewer and allow zoom setting to persist in story playback
 - Show gazetteer
 - Allow viewer to toggle basemaps on a story
 - Allow viewer to toggle layers and legend on/off 
- Playheads on the timeline in Composer
 - As a user, I need be able to define the time range for my StoryPins by clicking on the timeline, rather than selecting in a calendar box.
- MapStory timeline improvements
 - Variable speed, combined frames, 2x speed etc.
 - Prebuffering
 - Aggressive time sliding/scrubbing of timeline
 - Cumulative and normal playback
 - Advance one frame at a time
 - Set desired time length and have playback work backwards
 - Allows different ‘pacing’ variables by decade and month for example
 - Works with existing Composer, like a toolkit that integrates with ext.js/geoext, could do something half way and keep old controls on composer and have a new one to work with it