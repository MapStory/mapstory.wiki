## MVP Spec for Layer Editing

The first goal is to provide the minimum baseline of community editing in MapStory so that users can begin to edit layers and provide evidence to inform future redesign and improvement. Therefore, a user should be able to:

- ~~upload a layer and have it be "community editable" by any logged in user~~
- ~~Generate a unique geogig repo for each layer~~
- ~~Click "edit features" from a layer detail page and be taken into the maploom-based editing interface (_use of current maploom editor until a story-tools based redesign is built upon user feedback_)~~
- Click on a feature to see its attribute information
- ~~Click on a table view to see all attribute information at once in a table~~
- ~~Add or delete a feature~~
- ~~Modify the geometry or attribute information for a feature~~
- ~~See all additions/deletions/modifications in an Edit History log~~
- Zoom to a feature from the edit history log
- ~~See the before/after diff for a feature that has been edited~~
- ~~Have layer edits persist to the updated playback for the layer in the layer viewer~~
- ~~Have an edit history on the layer detail page that shows how often the layer has been edited and by what users.~~

## Layers as repositories

The key conceptual shift for the next generation editing implementation is that a single StoryLayer in MapStory is, in effect, a repository of its own. This enables workflows for _layer creators_ and _layer editors_ as follows:

_Layer creators_:

1. User can create a new layer by uploading data or creating an empty layer with the "create layer" option
2. Once created, user becomes the "owner" of this layer/repository
3. User has option to define rules for the layer. These options include:
  - Will the layer be editable by the whole community? By no one besides owner? Or by select invited users? If by select invited users, these users should receive a notification when they've been invited. On the public layer detail page, all users with edit privileges should be shown for transparency.
  - Will edits require review by the layer owner, or be automatically merged into the layer?

_Layer editors_:

1. If a user seeks to edit a layer, they can go to the layer's page
2. When a user begins editing, they essentially create a "branch" off the layer master. This is sort of a "sandbox" for layer editing.
3. The user can either make individual edits in the browser or upload (append) many features into the sandbox. 
4. When the user is ready, they can "submit" their edits (similar to a pull request). Depending on the permissions that have been set by the Layer Owner, these edits could be automatically added to the layer, or added after review. If automatic, the user should see their edits immediately after submission without having to refresh. If review, user should receive a notification when their edits have been approved.
5. The user could also save the edits in that sandbox session and return later to submit them.

## The editing experience 

Users have expressed a desire to build on the existing editing experience in the following ways. Please see [this doc](https://docs.google.com/document/d/1dpz921eR3Sxb9duHVbY0MsqA3LxjNinfOyjzqGjhhn4/edit?usp=sharing) for a complete set of Layer Editing userstories: 

 - Make edits from a table rather than just on the map. This would make it easier to edit text attributes, for example.
 - Allow searching and sorting in the table, so I can find all the features that have a particular place name that I want to edit
- Allow layer owners to add new attributes to a layer after it has been created or uploaded (Right now users can't change attributes of a layer once its been imported or created)
- Allow user to "flag" individual features to encourage editing. Users could filter for all "flagged" features.
- Add exact time-of-day an edit is made, rather than only the day as is currently done. 
- Explain more clearly that red means delete, yellow means modify and green means add.
- Provide more tooltips and guidance for user when editing (i.e. a welcome 'training model' at start of session).
- Allow users to add data sources to individual features, rather than only at a metadata level
- Users should be able to toggle the basemap that is used in an edit session
- Allow users to add notes about their edits. For example, an editor may want to note that evidence they have to support an edit, or uncertainty that they have despite making an edit.
- Stretch Goal: Users should be able to pick and choose a style (i.e. lens) they want to view data in during an editing session. This will require creating some kind of style creator in the editor as well. So an editor could generate a style, save it and share it for others to apply to the layer when they are viewing or editing a layer.

## Layer Viewer & Detail Page Improvements

- When gazetteer work is done, FeatureBoxes should also include “did you know” info
- Show the frequency and density of edits on a layer (like the Github heatmap and sparklines on repos and user profiles) on the viewer page, and provide similar summary information on the Layer card.
- Show edits by the usernames that have the most edits, in addition to showing by most recent edits made
- Let any user that contributes an edit to a StoryLayer also edit the metadata (all metadata edits need to be versioned and tracked by users)
- Let a viewer toggle the basemap they are viewing the layer in
- Stretch Goal: Let a viewer select the style or "lens" they want to view the layer data in.

## Implications for stories

- In the area on MapStory detail page where we list the layers used, the "story owner" view of the page should have information on the latest edit updates to the layer and an option to "use the latest version of the layer". 
- A story owner could also opt to get notifications whenever a layer they use in their story is edited/updated
- A story owner could also select to "automatically update my story when layers I used are updated". The default would be for the story to use the version of the layer as it was when the story was published and only be changed if the storyteller manually decides to update. Updating layer versions could very well disrupt alignment with StoryPins, StoryFrames and other elements of the story that that storyteller will need to be address to make sure their story looks correct.

## Administrative powers

- Administrators can change editing powers on a layer (i.e. change edit-by-all to edit-by-owner only)
- Administrators can roll back layers to previous versions
- Editors can unpublish layers and have a notification sent out to owners of stories that use the layer.
