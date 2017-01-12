### Layer Editor Improvements
- Enable feature editing from a table rather than just on a map. 
- Edits from table view should be captured in version history and easily applied to a StoryLayer
- Users can add new attributes to a layer after it has been created or uploaded (Right now users can't change attributes of a layer once its been imported or created)
- Better leverage and display the core features of GeoGig regarding version history and editing

### Improvements for the Layer Viewer & Layer Details Page
- Promote discovery by showing “similar” layers from detail page or in search results (See explore)
- Enable FeatureBox pop-ups (aka get-feature-info) in the StoryLayer viewer (currently they are only available in edit mode)
 - When gazetteer work is done, FeatureBoxes should also include “did you know” info
- Show an infographic that communicates the frequency and density of edits on a layer (like the Github heatmap and sparklines on repos and user profiles)
- Implement a Leaderboard to clearly show which users have contributed the most edits to a layer
- Let any user that contributes an edit to a StoryLayer also edit the metadata (all metadata edits need to be versioned and tracked by users)

### Improvements that require new GeoGig features
- Is Geogig designed for scale? MapStory expects thousands of layers to be edited by thousands of users. We need to be sure the Geogig team is planning for this
- Visually differentiate between features that have had many edits, and those that only one user has added (communicating "confidence")
- Allow users to add notes about their edits. For example, an editor may want to note that evidence they have to support an edit, or uncertainty that they have despite making an edit.
- Make sure administrators can turn on and off community editing powers on a StoryLayer
