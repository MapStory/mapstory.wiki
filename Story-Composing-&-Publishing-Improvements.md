## Rewrite existing Composer in StoryTools w/ new UI

To enable scaling and long-term sustainability, the existing composer needs to be re-written in StoryTools instead of existing MapLoom. The composer re-write should support all the workflows in the current composer, including:

  - Enable user to compose MapStory with metadata, Chapter Info, styled StoryLayers, multiple chapters, StoryFrames, StoryPins, Infoboxes, Legend and Timeline
     - Metadata includes Story Summary, Category and Tags
     - Chapter Info includes text for each chapter. Stretch goal would be to include imagery or videos in Chapter Info
     - Styled StoryLayers means a custom style can be applied to each layer used in the story. This includes Icons pulled from the existing Icons Commons
     - Multiple Chapters means a story can have multiple "buckets" filled with unique layers, chapter info, StoryFrames StoryPins, Legend and Timeline
     - StoryFrames define the zoom radius on the map during given time intervals throughout the chapter. A storyteller can choose to have multiple StoryFrames in a chapter, or to have one 1 StoryFrame (meaning, the story won't change zoom radius at all during the chapter)
     - StoryPins are pop-ups separate from the data in the layers that a storyteller adds. The goal of a StoryPin is to add additional nuance and context to their story. StoryPins can have text, image or video content and have a beginning and end date. A storyteller can determine if their story should pause when a StoryPin pops up, or if it should keep playing.
     - Infoboxes are the pop-ups on a feature from a layer showing the feature attribute information.
     - Legend shows the layers that are used in the chapter and the meaning of any color styles. Storyteller should be able to customize how the layer name and attribute name appear in their legend.
     - Timeline shows the date as data from the layers plays through time.
  - Enable user to upload many StoryPins at once
  - Enable user to control how StoryLayers behave on "playback", i.e. as cumulative, interval or instant
  - Enable user to publish a MapStory to the public and be played on mapstory.org in small or full screen, or as an embed on a third party site
  - Enable published MapStories to be played on a continuous loop
  - Enable user to save a story as "draft" before publishing
  - Enable a user to return a published story to "draft" to make changes, and to republish their story

## Next Gen Composer Requirements

### Storytelling Templates
Storytelling templates will make it easier for a storyteller to compose and publish a mapstory that communicates what the storyteller intends to communicate.

**Template User Story Statements**

_What kind of MapStory do you want to tell?:_ The following statements describe the most common different types of scenarios we imagine storytellers being in.

- _Base:_ "As a user I want complete control over my story. Just show me everything of what’s possible!" (Current composer design)
- _StoryPin-Centered:_ "My story aims to show just a handful of key events. I have media and text for each of these events. Therefore, I need template options that makes it easy to create StoryPins, and let me pick nice base layers(s) as background for the StoryPins displayed" (Rey’s “A” Templates).
- _Feature-centered and static:_ "My story aims to present lots of features at a single point in time. I get that MapStory is about change-over-time, but really I just need a static map that represents a single point in time." I.E. Freeze Frame (Rey’s “B-1”)
- _Feature-Centered and Dynamic:_ "My story aims to present layer features as they change over time. All that other stuff - frames, pins - is less important" (Rey’s “B-2”).
- _Feature-Centered and Mixed:_ "My storm aims to present layer features as they change over time on top of another layer that doesn’t change. For example, I want to show an explorer’s journey animate over a historic print map" (Rey’s “B-3”).
- _Timeline-Centered_ "My story is really about showing lots of features on a timeline. The map is important too, but I’m more interested in the timeline showing my events" (Rey’s “B-4” templates).
- _Aspirational!_: "For my story, I want the features on-the-map to interact with charts or graphs (statistical data) off the map" (Rey's C templates).

**Template Concepts that Achieve the User Statements**
- See Rey designs.

**New Cross-cutting Engineering Priorities Required by Templates (Draft)**
- Enable StoryFrame specs (time and zoom level) to be derived from a StoryPin location.
- Allow for StoryPin content to exist off-the-map in a sidebar
- Enable storyteller to “Freeze Frame” a layer used in a chapter. This means that on story playback, the layer will show the features from a specified moment in time for the duration of a chapter
- Allow storyteller to customize placement of timeline. Currently the timeline has one fixed location and behavior.
- Allow users to further customize their legend. Right now the legend is purely derived from the layer data, which may not make sense in all story cases.
- Let me customize ("mask") the feature-info pop-up that appears for my features. I want to be able to choose which attribute fields show up in that pop-up and mask the attribute headings.
- Enable automated chapter transitions (related to Museum Mode)

### Composer UX enhancements separate from the Templates
These UX enhancements to composer respond to user pain points with the existing composer:

- Let me see a full preview of my MapStory before I publish
- Let me more easily see all the elements I’ve added to my mapstory in composer (i.e. Table of Contents)
- Improve the StoryPin time picker, and make sure StoryPins can extend to the full time range that StoryLayers can (geologic time)
- Allow me to search/find features from a layer while in a story composer session from map or table view
- Let me copy StoryLayers to different chapters, if I want to use the same StoryLayer twice, rather than having to go back to the search modal again
- Allow me to select styles created by other storytellers and apply them to the same StoryLayer in their story
- Provide advice to users on styles that work well with particular types of layers
edit story in CSS which is directly editable, for users that are comfortable with CSS

### Museum Mode + Playlists
Museum Mode means that a mapstory can be played from start to finish - across multiple chapters if the story has multiple chapters - without any user interaction. Its ideal for a museum display setting where viewers won’t be using a mouse.

A playlist is several mapstories strung together. So, in a museum display setting you could have several mapstories be playing on a continuous loop without user interaction. 

Ideally, a user could “create” a playlist from their Profile or Organization Page. Creating a playlist would involve giving the playlist itself a name, and selecting the mapstories that will be part of the playlist, and saving. The playlist would then appear on the Profile or Organization Page where visitors of the Profile or Organization Page could play it themselves.

### Improvements for the MapStory Viewer & Story Details Page
- Promote discovery by showing “similar” stories from detail pages or in search results (see [Discovery Section](https://github.com/MapStory/mapstory/wiki/Explore-%26-Content-Discovery-Improvements) for detail).
- Generate animated thumbnails and Twitter card outputs for MapStories to enable social sharing that communicates the motion inherent in MapStories
- Make sure basic social features (comment, message, flag, favorite) are on MapStory detail pages

 ### Other
- Revamp saving model for mapstories on a "draft", "staged changes" and "published" model.
- Enable download of entire story as a geopackage

