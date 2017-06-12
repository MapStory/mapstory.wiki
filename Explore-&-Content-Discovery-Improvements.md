### Add geospatial and temporal search to aid in discovery
- Allow users to search StoryLayers by time, perhaps by constraining a timeline and showing layers with start/end dates that fall within those bounds
 - We should also consider the use of Eras in temporal search as a way to standardize time outside of conventional cartesian time
- Allow users to search StoryLayers by geographic areas, perhaps by drawing a bounding box on a map interface and showing layers with a bounding box that falls inside those bounds.
- A big leap forward for MapStory search would also be the ability to search at a feature level, rather than just layers and stories. The advent of [the Gazetteer](https://github.com/MapStory/mapstory/wiki/Data-Model-Improvements#gazetteer) will generate linkages between individual features, also opening up possibilities for feature-level search.

### Add more search refinements
- Let user filter for layers that are editable versus non-editable 
- Provide visual treatments on layer cards to indicate editing permissions (editable or non editable)
- Provide sorting treatments so users can sort by layers with most edits

### Add "related" hooks to MapStory and StoryLayer detail pages
 - Show MapStories that use this StoryLayer
 - Show other MapStories by this Storyteller
 - Show MapStories that have the same tag
 - Show MapStories that have the same category
 - Show StoryLayers that have the same category.
 - Show StoryLayers that have the same tag


### Profile improvements
- Improve profile to help users think of it as a portfolio for showcasing their work, separately from a dashboard for staying current with new things on MapStory
 - Improve notifications based on user research
 - Improve activity feed based on user research
 - Let users control what’s public vs. private
 - Let users control the order and display of their StoryLayers and MapStories on their profile

### Organization Profiles
Organization Profiles will be like the MapStory equivalent of a Facebook Business page
- Org Profiles would display all of an organization's layers, all their researchers’ stories, and would serve as a good outreach mechanism to disseminate their research and show their progress and effort
- The organization profile should be at a simple URL, like www.mapstory.org/OrgName
- Organization Page can be created by using a subscription/payment page directly on MapStory
- A user should be able to be given "admin rights" over an Organization Profile. This empowers them to edit the Organization Page profile and add storytellers to the profile. Similar function to a Facebook organization page.
- The Org profile design should feel like a "home page for an organization". We should consider a nice carousel for layers and stories the Org wants to feature.
- Admins can add storytellers to the profile
- Admin should be able to swtich between acting as a regular user and acting as an organization. I.e.
  - Adding content to the "Featured Content" area (other users' StoryLayers and MapStories)
  - Importing layers as an organization
  - Uploading icons as an organization
  - Creating MapStories as an organization
  - Publishing, editing, and saving drafts of journal entries as an organization
  - Removing or deleting/undoing any of the above
- Organization Page should have an avatar that Admin can customize
- Organization Page should have a place to put "about" information about the Organization
- Organization Page should provide a place to link to social media accounts and other "links"
- Organization Page should have an activity feed
- Organization Page should show icons uploaded and tied to the organization account.
- Org Pages should be discoverable in general Search
- Stretch goal: Provide organization profile owners with an "analytics digest" that can be shared with Org Page administrators. The analytics would provide intel on use of layers by users across the site, edit history, stories published, data downloads, and other items of interest to Org Page administrators as we learn needs over time. This is an "Org Page" specific set of notifications.