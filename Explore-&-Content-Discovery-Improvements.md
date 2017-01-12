### Add geospatial and temporal search to aid in discovery
- Allow users to search StoryLayers by time
 - In retro.mapstory.org temporal and geographic search were available. The implementation for Time required the user to manually enter a Start Time and End Time, and layers and stories that had time spans within the range were shared in the search results. 
 - We should also consider the use of Eras in temporal search as a way to standardize time outside of conventional cartesian time
- Allow users to search StoryLayers by geographic areas
 - The implementation for Geographic Search on Retro was a bounding box. The user could draw a box on a map, and layers and stories that fit within the coordinates of the box appeared in the search results. 
- A big leap forward for MapStory search would also be the ability to search at a feature level, rather than just layers and stories. The advent of [the Gazetteer](https://github.com/MapStory/mapstory/wiki/Data-Model-Improvements#gazetteer) will generate linkages between individual features, also opening up possibilities for feature-level search.

### Improve search consistency
- Right now MapStory.org has a search bar on the homepage, a quick search in the header, and a search box on the Explore page. Are they consistent? Do the same search terms yield the same results?
- Getting back to core GeoNode will help resolve some of these search issues

### Add "related" hooks to MapStory and StoryLayer detail pages
 - Show other MapStories by this Storyteller
 - Show MapStories that have the same tag
 - Show MapStories that have the same category
 - Show MapStories that have the same time range
 - Show MapStories that have the same geographic range
 - Show StoryLayers that have the same category.
 - Show StoryLayers that have the same tag
 - Show StoryLayers that have the same time range
 - Show StoryLayers that have the same geographic range
 - Show MapStories that use this StoryLayer

### Profile improvements
- Improve profile to help users think of it as a portfolio for showcasing their work, separately from a dashboard for staying current with new things on MapStory
 - Improve notifications based on user research
 - Improve activity feed based on user research
 - Let users control what’s public vs. private
 - Let users control the order and display of their StoryLayers and MapStories on their profile

### Organization Profiles
Organization Profiles will be like the MapStory equivalent of a Facebook Business page
- Org Profiles would display all of an organization's layers, all their researchers’ stories, and would serve as a good outreach mechanism to disseminate their research and show their progress and effort
- Provide organization profile owners with an "analytics digest" that can be shared with Org Page administrators. The analytics would provide intel on use of layers by users across the site, edit history, stories published, data downloads, and other items of interest to Org Page administrators as we learn needs over time. This is an "Org Page" specific set of notifications.
- The organization profile should be at a simple URL, like www.mapstory.org/OrgName
- A user should be able to be given "admin rights" over an Organization Profile. This empowers them to edit the Organization Page profile and add storytellers to the profile. Similar function to a Facebook organization page.
- The Org profile design should feel like a "home page for an organization". We should consider a nice carousel for layers and stories the Org wants to feature.
- Admins can add storytellers to the profile (like github orgs)
- Org Pages should be discoverable in general Search