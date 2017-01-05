### Warper & Wiki Login Integration
- Establish seamless sync between warper.mapstory.org and MapStory Importer to allow users to upload unscanned maps and warp them to be georeferenced.
- Integrate logins across mapstory.org, wiki, warper, and other tools

### Robust Support for Geologic Time
- Support data imports with time information extending to 4.5 billion years BCE 
 - 4.5 billion years exceeds carbon dating technology, but as an iterative step we could create themes for dealing with time, for example: volcanic events, elevation change models, paleomagnetic change, carbon dating data
 - This might help us know better what kind of data we want to support
 - For example: US geological society data structure for fossil data that might give us a way to show those date formats on a timeline without having to create a computer science model from scratch (we’d have to invent our own time structure because these aren’t epochs)
 - The Holocene Era is attainable, the most recent era prior to human history. It's not 4.5 billion years of support, but with an iterative approach we could add new eras one at a time, starting with most recent first. Starting with the Holocene Era would handles all of carbon dating time.
- What are users cases for how they want to use this? Research needed.
- Would these timelines be incorporated into the current timelines, or would we use a completely different timeline model that can’t be mixed with modern day time supported by the standard date time model?
- Maybe doesn’t have to be precise, it just needs to go on a timeline
- StoryScapes focuses on the human and the built environment and likely wouldn't need Geologic time support in the near term, but we could do user research to find out.
- First effort: use ASU students to develop test data with plate tectonics as a sample we can work from
- Gazetteer questions around eras for research

### 3D MapStories
- Enable 3D Mapstories 
- There are several cool WebGL toolkits that may let us view MapStories not just in 2D but in 3D, over time. We should incorporate these so that users can render data that shows height.
- Cesium is the top of the list, they've done some cool timeline stuff, and are fully webgl 3d enabled.
- OpenLayers 3 will hopefully provide some stuff, and make it easy to incorporate Cesium.
- To do this truly right there's some backend infrastructure in GeoServer/GeoTools to enable, but that's for true 3D, and we can probably do quite a lot without that. But would be good to track, as others may fund. And there's some cool w3ds stuff being done in GeoServer. Be able to bring in collada models and the like potentially.

### Crowdsourced Translation
- Translate MapStory into many languages
- Implement i18n tags
- Start a crowd-sourced localization effort
- Contribute translation effort to GeoNode and OSS community where possible
- Transifex is the library GeoNode uses for translation and would be a good place to start.

### Developers Tab on Details Pages
- Add a developers’ tab to StoryLayer and MapStory detail pages (like 'share', ‘contributions’ etc.) 
- Filtered capabilities endpoint for each layer, or we'd figure out on the server side how to group the layers in a map in one capabilities document
- Display the capabilities endpoints
- Display self-documenting snippets for that layer, showing how to use it on Open Layers, Google Maps, and with demo requests. Could have it be a bit self introspecting so each demo request is a valid command they could use right then. So the tab would be a bunch of generated resources that subtly teach the user about OGC requests and the like. And for a developer who doesn't know anything about geo it is just some nice API's that they can figure out, with a working example right there, and hopefully links to more resources
- Static image at a time slice (use a WMS reflector request, then they can play and learn about WMS)
- Dynamic map in Open Layers and/or GeoExplorer, ideally working with time animation properly.
- Google Map at a time slice, show the exact javascript to use with Google Maps API, at a valid time slice.
- Possibly KML - though it'd be good to get time working automatically in GeoServer. Should be able to, all the plumbing is there, just not connected.
- WFS Query, likely best to do a couple to get across the power. With both GeoJSON and with XML. And CQL for filtering, make it simpler
- Desktop GIS, like described above with capabilities end point. It is less 'developer' so maybe call the tab something else or put this in another tab.
- Tile access, just some sample tile requests, to TMS or XYZ tiles
- May need to do some GeoServer WPS calls and possibly make some processes to get sample values.


### Collaborative Editing
- Indicate verified or unverified features of a layer
- Users can add notes about their edits. For example, an editor may want to note that evidence they have to support an edit, or uncertainty that they have despite making an edit.
- As a user, I need an editing interface for StoryLayers that makes it easy to see all features in the layer, to see edits that have already been made to the StoryLayer and by whom, and to make new edits to the StoryLayer myself.
- Features that have been edited many times should be clearly indicated as such.
- Enable multiple users to work on the same MapStory at the same time. This might require GeoGig support, even for MapStories (not just Layers)
- Can we represent the same MapStory associated with multiple users’ accounts and display multiple authors of a single MapStory?