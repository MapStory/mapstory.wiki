Testing happens on MapStory.org production site.

Please report bugs to MapStory Github page (https://github.com/MapStory/mapstory). Prior to reporting a bug, talk to someone else in the #RapidFeedbackTeam channel or on the team to confirm that they are also able to see the bug using your reproduction steps. This is especially helpful, since it eliminates the possibility that the bug you saw is related to clearing your cache, etc., and something that definitely needs developer attention.

When reporting a bug, please provide:
* steps to reproduce the bug (if a developer cannot reproduce it, it becomes much more difficult to fix)
* URL where the bug occurred
* what user you're logged in as (what username, is it an admin?)
* screenshots of the bug
* operating environment (browser with version, OS, etc)
* Time stamp (when this occurred)

An example of a helpful bug report:
```
When I visit https://demo.mapstory.org/maps/edit?layer=geonode:roadtrip&mode=edit and I'm logged in as the user "admin" (an admin user), I get an error message. To reproduce the bug, follow these steps:
1. While in the composer table of contents screen, click chapter 1.
2. Click on the first layer and wait for it to load onto the map.
3. Click on the a feature on the map.
4. Click again on the feature very quickly, before the info box appears.
5. The error message displays that requires a refresh (see screenshot).

When I saw this bug, I was using Chrome Version 54.0.2840.98 (64-bit), and Mac OS X 10.11.6.
```

Be sure to apply the label "bug" to your issue when you submit it:

![screen shot 2016-12-20 at 11 11 27 am](https://cloud.githubusercontent.com/assets/1529366/21360352/2a0da696-c6a5-11e6-9126-f0cce28660da.png)