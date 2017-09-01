In 2015 we began a re-engineering of the MapStory prototype site which had previously soft launched in April 2012 and opened up for public registration in January 2013. This table represents the features checklist that informed the "MapStory Beta" re-engineering effort, which we aim to stamp as a 0.1.0 release in April, 2017. The [Roadmap] (https://github.com/MapStory/mapstory/wiki/MapStory.org-Road-Map) represents the development agenda for further releases beyond the 0.1.0 baseline in 2017.

There are 10 current ‘core components’ that encompass the Beta 0.1.0 release:

1. **Data importer** – allows users to upload openly licensed spatio-temporal datasets as “StoryLayers”
2. **Icon Commons**– allows user to upload openly licensed icons into a commons that all registered users can use in the MapStories they publish
3. **Create StoryLayer tool** – allows users without data to create a new StoryLayer directly in the platform and then begin adding features to it
4. **Collaborative Version Edit tool** – allows users to contribute edits to StoryLayers and track these changes by user accounts
5. **Append tool** – allows users to add multiple edits to a StoryLayer at once
6. **Composer** – allows users to style StoryLayers and add boxes, pins, and chapters with the goal of presenting a geospatially based narrative (MapStory).
7. **Publisher** – allows users to have confidence that their published MapStory will be able to be viewed by anyone, either on the platform or as an embed elsewhere, and will appear as they designed it to appear in Composer
8. **Search** - allows users to find StoryLayers and narratives by filtering through a set of categories and 	
9. **Peer Review & Peer Support** – allows users to provide feedback on StoryLayers and MapStories created by other users and to provide help and documentation that helps other users succeed on the platform
10. **Profile Management** – allows users to manage the content (StoryLayers and narratives) they produce and to represent themselves to the rest of the user community.

KEY:
- Y: Functionality works
- N: Functionality not working
- NT: Not Tested
- \-R: Needs Review
- F: Future release
- 1 (high priority), 2 (lower priority), 3 (lowest priority)

Component | Feature |  Live on MapStory.org | Live on Beta | Priority  
------------ | -------------------- | ------------ | ------------ | -------------
Data Importer | Import SHP files | Y | Y
Data Importer | Import CSV files | Y | Y
Data Importer | Importer Raster files | NT | F
Data Importer | Enable users to download datasets | Y | Y
Data Importer | Provide good documentation to user on importing | Y | Y
Icons Commons | Upload icons as svg | NT | Y
Icons Commons | Upload collections of icons as svg | NT | N | 3
Icons Commons | Use icons to style a story | NT | N | 2
Create Layer tool | Let new user create layers | Y | N | 1
Create Layer tool | Let created layers be version editable by owner | Y | Y
Create Layer tool | Let created layers be version editable by other Users | Y | N | 1
Collaborative Version Edit tool | Let layers be version editable by other users | Y-R | N (Y for Polygons) | 1
Collaborative Version Edit tool | Enable all edits to be tracked by user accounts (versioned editing) | Y | Y
Collaborative Version Edit tool | Enable user to manage editing permissions for their layer | N | F
Collaborative Version Edit tool | Enable administrator to activate and deactivate community editing on a layer | N | F
Append Tool | Enable user to upload large numbers of edits to a StoryLayer tracked in version history | N-R | N | 2
Composer | Enable user to compose geospatial narrative with styled StoryLayers, chapters, boxes and pins | Y | N (Y for points, not polygons) | 1
Composer | Enable user to customize the title of the StoryLayers as they appear in their narrative, as well as determine which attributes in a StoryLayer will appear as part of the legend | Y-R | N
Composer | Enable user to define the default playback settings of their geospatial narrative | N | N or F
Composer | Enable user to create StoryPins that extend to the same time extents as StoryLayers | N | F
Composer | Enable user to upload many StoryPins at once | NT | Y
Publisher | Enable user to publish a geospatial narrative to the public | Y | Y
Publisher | Enable user to publish a StoryLayer to the public | Y | Y
Publisher | Enable published geospatial narratives to persist styles and settings defined by user in Composer | Y | Y
Publisher | Enable published StoryLayers to persist the zoom extent, timeline and feature types as set by user who uploaded or created the StoryLayer | Y | N (with Polygons) | 1
Publisher | Enable geospatial narrative or StoryLayer to be viewed on a desktop of tablet | Y | Y
Search | Enable published StoryLayers or geospatial narratives to be filtered by categories | NT | Y
Search | Enable published StoryLayers or geospatial narratives to be filtered by tags | NT | N | 2
Search | Enable published StoryLayers or geospatial narratives to be filter by spatial and temporal filters | NT | F
Peer Review & Support | Enable users to flag layers and stories | NT | N (Narratives) | 2
Peer Review & Support | Enable users to provide threaded comments on content | NT | N (Narratives) | 2
Peer Review & Support | Enable users to rate content on a 5-star scale | NT | N (Narratives) | 2
Peer Review & Support | Enable users to send direct private messages to one another | NT | Y
Peer Review & Support | Enable users to author journal articles for all users to read | NT | N | 2
Peer Review & Support | Provide introductory trainings for users | NT | F
Peer Review & Support | Provide a way for users to join a Volunteer Technical Community | NT | Y
Profile | Enable users to manage a profile that presents all of the StoryLayers, MapStories journal entries, and icons and activities a user taken the platform | NT | Y
Profile | Enable a group or organization to manage a profile that presents the users involved in their group, and their respective StorLayers, Geospatial narratives, journal entries, icons and activities taken on the platform | NT | F
