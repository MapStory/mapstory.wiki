The current layer editor uses the MapLoom interface and lets a user do simple add, edit and delete of features. We need to build on this foundation to make editing fast, intuitive and accurate so that the largest community of people possible feels comfortable editing in MapStory. Priorities include:

### Layer Editor Improvements
- Enable feature editing from a table rather than just on a map. 
- Edits from table view should be captured in version history and easily applied to a StoryLayer
- Users can add new attributes to a layer after it has been created or uploaded (Right now users can't change attributes of a layer once its been imported or created)
- Better leverage and display the core features of GeoGig regarding version history and editing.To include: add exact time-of-day an edit is made, rather than only the day; explain more clearly that red means delete, yellow means modify and green means add.
- Provide more tooltips and guidance for user when editing (i.e. a welcome 'training model' at start of session).
- Users should be able to toggle the basemap that is used in an edit session
- Users should be able to pick and choose a style (i.e. lens) they want to view data in during an editing session. This will require creating some kind of style creator in the editor as well. So an editor could generate a style, save it and share it for others to apply to the layer when they are viewing or editing a layer.
- Users should be able to search/find features while in a edit session by entering keywords


### Improvements for the Layer Viewer & Layer Details Page
- Promote discovery by showing “similar” layers from detail page or in search results (See explore)
- Enable thumbnails to appear as animated GIFS so that change in the data is apparent in explore and social media sharing.
- When gazetteer work is done, FeatureBoxes should also include “did you know” info
- Show the frequency and density of edits on a layer (like the Github heatmap and sparklines on repos and user profiles) on the viewer page, and provide similar summary information on the Layer card.
- Implement a Leaderboard on the layer detail page to clearly show which users have contributed the most edits to a layer
- Let any user that contributes an edit to a StoryLayer also edit the metadata (all metadata edits need to be versioned and tracked by users)
- Let a viewer select the style or "lens" they want to view the layer data in.

### Improvements that require new GeoGig features
- Is Geogig designed for scale? MapStory expects thousands of layers to be edited by thousands of users. We need to be sure the Geogig team is planning for this
- Visually differentiate between features that have had many edits, and those that only one user has added (communicating "confidence")
- Allow users to add notes about their edits. For example, an editor may want to note that evidence they have to support an edit, or uncertainty that they have despite making an edit.
- Make sure administrators can turn on and off community editing powers on a StoryLayer
- make sure users that have edited a layer get notifications whenever that layer is edited/modified in the future.
