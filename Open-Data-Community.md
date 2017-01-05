By improving individual users’ experiences (Composer, Layer Editing, and Explore improvements) we pave a runway for the user base to grow, and once it grows there will be more incentive to focus on improving community features (thus "Open Data Community"'s placement on the farther-future part of the road map).

### Organization pages
- Organization Pages will be like the MapStory equivalent of a Facebook Business page
- Do we provide org page owners a digest of info that would be interesting to them to motivate them to create an org page? Like an org-specific set of notifications
- There are some example orgs that could be considered during personas work, like CIESIN.org
- Org Pages would display all of an organization's layers, all their researchers’ stories, and would serve as a good outreach mechanism to disseminate their research and show their progress and effort
- Provide organization page owners with an "analytics digest" that can be shared with Org Page administrators. The analytics would provide intel on use of layers by users across the site, edit history, stories published, data downloads, and other items of interest to Org Page administrators as we learn needs over time.
- The organization page should be at a simple URL, like www.mapstory.org/OrgName
- A user should be able to be given "admin rights" over an Organization Page. This empowers them to edit the Organization Page profile and add storytellers to the profile. Similar function to a Facebook organization page.
- The Org page design should feel like a "home page for an organization". We should consider a nice carousel for layers and stories the Org wants to feature.
- Admins can add storytellers to the profile (like github orgs)
- Needs exploration/user research to determine what’s most useful to users

### Community Initiatives
- Organization Pages will be like the MapStory equivalent of a Facebook Group page to promote discussion and collaboration around certain initiatives.
- Improve dev ops process that doesn’t lose content for Initiative Pages (currently deploying to production means a lot of the data and content on Initiative Pages disappears)
- Improve design and user experience of Community Initiative page
  - Add leaderboard, metrics, and other features that will set an Initiative Page apart from the design for an Organization Page
  - Think of the Community Initiative as a homepage for progress within an Initiative
  - Display Layers that are part share the same schema
  - Show how many edits to specific layers
- Improve Journal
 - The Journal is designed as a place for all registered users to author posts that can be shared with the community. Community Initiatives also have their own journal pages. Posts might be about events users are hosting, updates on projects they are working on, links to resources, general thought pieces, and more.
 - Add WYSIWYG editor (bold, italics, underline, headers, ordered and unordered bulleted lists, blockquotes, hyperlinks)
 - Add basic filters for finding posts like “most recent” vs. “most read”
 - Let author upload images as part of their post.
 - Let any author add tags to their post. Have auto-complete for tags to promote common spellings
 - Let administrator add tags to any post
 - Let administrator set select posts as "featured", which keeps them at the top despite publishing date
 - Let reader target posts by clicking on tags and filtering content
 - Let reader target posts by toggling between "most recent" or "most read"
- Allow Community Initiatives to define their own schemas 
 - Needs more user research and definition of requirements
 - As a user, I want to be able to lead a Community Initiatives. A community initiative is a mass crowdsourcing/crowd editing effort on a specific set of layers with defined schemas. They are given their own page as a home-base for participants in the initiative to track progress on the layers that are part of the initiative. The MapStory Foundation gives administrative power to a set of users that manage the Initiative page.
 - Initiative Leads need to be able to define a pre-set schema with common attribute requirements and vocabularies that must apply to any StoryLayers that become part of the Initiative (this requirement overlaps with the [Gazetteer work](https://github.com/MapStory/mapstory/wiki/Data-Model-Improvements#gazetteer))
 - MapStory administrators should be able to create an "Initiative Page" through the django-admin backend. The Initiative Page should display the StoryLayers that are considered part of the Initiative; the users that are considered the "Leads"; Journal Entries that have a Tag for the Initiative; etc.

### Improve Notifications
- As a user, I want to be able to decide on how I am notified by email, or via my personal profile, about certain actions that occur on MapStory.org
- MapStory.org currently lets users opt-in to a set of Notifications, using stock GeoNode options, but we should review and update these options
- Create a notification summary space on the profile, as well as email notification
- We should add a place on the user profile (private view) where a user can see their latest notifications so that "email" isn't the only option.
- Make sure users can track any activity on content they created
- Make it easy for users to follow activity on issues they care about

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
