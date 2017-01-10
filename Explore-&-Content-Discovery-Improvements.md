### Add geospatial and temporal search to aid in discovery
- As a space-time atlas, it is very important that visitors be able to Explore along the dimensions of time and space. They should be able to ask themselves "what time periods am I interested in seeing content about?" or "what geographic areas am I interested in seeing content about?"
- Allow users to search StoryLayers by time
 - In retro.mapstory.org temporal and geographic search were available. The implementation for Time required the user to manually enter a Start Time and End Time, and layers and stories that had time spans within the range were shared in the search results. In the new MapStory build, this is no longer feasible since MapStories may have multiple chapters and, thus, multiple timelines. StoryLayers will still have a single timeline with a start and end, though. The ideal solution would be if the search could generate and read an earliest date and latest date for every StoryLayer and MapStory. Maybe instead of manually entering a time into a search box, the user can interact with a timeline on which they could draw a timespan that they are interested in filtering content for. Even better would be a visual that showed the user the densities of StoryLayers and MapStories available across a timeline (something like the activity heat map on user profiles in Github).
 - We should also consider the use of Eras in temporal search as a way to standardize time outside of conventional cartesian time)
- Allow users to search StoryLayers by geographic areas
 - As a user visting MapStory.org, I should be able to discover StoryLayers and MapStories based on time spans and geographic locations that interest me
 - The implementation for Geographic Search on Retro was a bounding box. The user could draw a box on a map, and layers and stories that fit within the coordinates of the box appeared in the search results. Again, this is made more difficult by the advent of multi-chapter MapStories. Drawing a bounding box on a map still seems like a cool way to search for layers and stories geographically. Even cooler would be a heat map that shows the density of layers and stories available in different locations.
- A big leap forward for MapStory search would also be the ability to search at a feature level, rather than just layers and stories. The advent of [the Gazetteer](https://github.com/MapStory/mapstory/wiki/Data-Model-Improvements#gazetteer) will generate linkages between individual features, also opening up possibilities for feature-level search.

### Improve search consistency
- Right now MapStory.org has a search bar on the homepage, a quick search in the header, and a search box on the Explore page. Are they consistent? Do the same search terms yield the same results? Should they be consolidated or improved in some way?
- Getting back to core GeoNode will help resolve some of these issues

### Profile improvements
- Improve profile to help users think of it as a portfolio for showcasing their work, separately from a dashboard for staying current with new things on MapStory
 - Improve notifications and activity feed
 - User can control what’s public vs. private
 - Let users control the order and display of their StoryLayers and MapStories on their profile
 - General user experience improvements improve/eliminate tabs and make the Profile pages easier to navigate and understand
- Improve results returned in searches on Explore to feature portfolio pieces that are especially relevant
- We should think about organization pages as part of this too?

### Organization Profiles
### Organization pages
- Organization Pages will be like the MapStory equivalent of a Facebook Business page
- Do we provide org page owners a digest of info that would be interesting to them to motivate them to create an org page? Like an org-specific set of notifications
- There are some example orgs that could be considered during personas work, like CIESIN or the Fund for Peace or the Hagley Museum
- Org Pages would display all of an organization's layers, all their researchers’ stories, and would serve as a good outreach mechanism to disseminate their research and show their progress and effort
- Provide organization page owners with an "analytics digest" that can be shared with Org Page administrators. The analytics would provide intel on use of layers by users across the site, edit history, stories published, data downloads, and other items of interest to Org Page administrators as we learn needs over time.
- The organization page should be at a simple URL, like www.mapstory.org/OrgName
- A user should be able to be given "admin rights" over an Organization Page. This empowers them to edit the Organization Page profile and add storytellers to the profile. Similar function to a Facebook organization page.
- The Org page design should feel like a "home page for an organization". We should consider a nice carousel for layers and stories the Org wants to feature.
- Admins can add storytellers to the profile (like github orgs)
- Needs exploration/user research to determine what’s most useful to users