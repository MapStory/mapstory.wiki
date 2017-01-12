MapStory is much more than an app for making MapStories. As an "open data community" we encourage sustained participation in the curation of data that is available for mapstorytelling.

### Community Initiatives
- Create a front-end presence where active Initiatives can be described (who are the leads? what is the schema? how 'far along' is progress?
 - Does each initiative get an individual page, or do we create a single infinite-scroll page where info on all initiatives can live with links to the layers that are part of the initiative, or importer with the schema drop-down? 
- Improve dev ops process that doesn’t lose content for Initiative Pages (currently deploying to production means a lot of the data and content on Initiative Pages disappears)
- Allow Community Initiatives leads to define their own schemas (covered in [Gazetteer work](https://github.com/MapStory/mapstory/wiki/Data-Model-Improvements#gazetteer))
- Allow administrators to designate Community Initiative Leads in the django-admin

### Community Journal
The Journal is designed as a place for all registered users to author posts that can be shared with the community. Posts might be about events users are hosting, updates on projects they are working on, links to resources, general thought pieces, and more.
 - Add WYSIWYG editor (bold, italics, underline, headers, ordered and unordered bulleted lists, blockquotes, hyperlinks)
 - Add basic filters for finding posts like “most recent” vs. “most read”
 - Let author upload images as part of their post.
 - Let any author add tags to their post. Have auto-complete for tags to promote common spellings
 - Let administrator add tags to any post
 - Let administrator set select posts as "featured", which keeps them at the top despite publishing date
 - Let reader target posts by clicking on tags and filtering content
 - Let reader target posts by toggling between "most recent" or "most read"

### Improve Notifications
- Let user control whether they are notified by email, or via my personal profile, about certain actions that occur on MapStory.org
- review and update notification options currently allowed for in GeoNode
- Create a notification summary space on the profile so the user can see notifications there as well as receiving email
- Make sure users can track any activity on content they created
- Make it easy for users to follow activity on issues they care about ("Watch this StoryLayer")

### Community Improvements to Layer Detail pages
- Show more editing status information on StoryLayer detail pages
 - The information displayed on the StoryLayer detail page should help a user make two decisions: (1) Can/should I edit it to make it more complete and accurate? (2) Can/should I use it in a MapStory?
 - Heatmap/timeline to show density of edits over time
 - List of sources used by all editors (like Wikipedia's footnotes)
 - Contributing editors presented as a leaderboard

### Peer Review tools
- Needs more definition and requirements, good opportunity for heuristic evaluation and user research
- Star rating and flagging layers for inaccuracy, violation of terms, or being broken currently exist
  - What other peer review tools might help users understand completeness/accuracy of a layer?
