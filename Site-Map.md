The following site map represents visually the organization of MapStory.org. It may be useful in discussing user paths or where certain templates and assets are located. Note that this site map is in progress and doesn't yet represent all the pages on MapStory.org (see legend for more detail). 

Contact [@glynnis](http://github.com/glynnis) if you see specific areas that need revision or you have questions.

[<img src="https://cloud.githubusercontent.com/assets/1529366/21276373/ba0812d4-c396-11e6-9b29-1f00d47b1ef6.png">](https://cloud.githubusercontent.com/assets/1529366/21276373/ba0812d4-c396-11e6-9b29-1f00d47b1ef6.png)

# Template Locations
In addition to MapStory's scaffolding being in state of flux as refactoring and a move from MapLoom to Story Tools takes place, MapStory relies on several other projects for key interfaces and feature sets. For this reason, those new to the project may struggle to understand where to find specific templates and files to make changes to the UI.

Though the team is working to improve name spacing and project structure so that finding files and templates is more intuitive, in the mean time our hope is that this documentation will help provide some orientation. 

Where possible, numbers that correspond to the site map above have been used.

## Common templates
Most pages on MapStory draw from these common templates.

* **Site Base - [mapstory/mapstory/templates/site_base.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/site_base.html)**
    Contains:
    * the site's `<head>` tag, which includes minified stylesheets and vendor scripts
    * the `<body>` tag
    * plenty of `%include` statements to pull in the header, body, sidebar, `%middle`, footer, `_site_scripts.html`, etc.
* **Header - [mapstory/mapstory/templates/_header.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/_header.html)** - Contains code for the site navigation for authenticated users and users who have not logged in. Includes `_login_register.html` (see below).
* **Site Scripts - [mapstory/mapstory/templates/_site_scripts.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/_site_scripts.html)** - Contains `<script>` tags that bring in vendor JS, including autocomplete and [OS Geo Importer](https://github.com/GeoNode/django-osgeo-importer).
* **Login/Register Modal - [mapstory/mapstory/templates/_login_register.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/_login_register.html)** - Contains code for the login modal—both the login form and the sign up form.
* **Footer - [mapstory/mapstory/templates/_footer.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/_footer.html)** - Contains code for the footer.

## Home
* **[mapstory/mapstory/templates/index.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/index.html)** - Contains code for the home page. Note that `THEME == orange` is the proper [MapStory.org](http://mapstory.org) site. Other themes in the code apply variations in the UI for customers who run a white labeled version of MapStory.
* **[mapstory/mapstory/templates/mapstory/_extended_index.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/mapstory/_extended_index.html)** - Contains the Community Initiatives and Sponsors areas of the homepage (which don't appear on white labeled versions of MapStory).

## Explore
* **[mapstory/mapstory/templates/search/searchn.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/search/searchn.html)** - Extends `site_base.html` and contains code for both the "Search for StoryTellers" and the "Search for Content" tabs of the Explore page.
* **Sidebars**
  * **[mapstory/mapstory/templates/search/_sidebar_bestof.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/search/_sidebar_bestof.html)** - The Category list and Trending Tags on the Content page.
  * **[mapstory/mapstory/templates/search/_refine_profiles.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/search/_refine_profiles.html)** - The "Refine Search" sidebar on the StoryTellers page.
* **Sorting**
  * **[mapstory/mapstory/templates/search/_sort_filters_content.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/search/_sort_filters_content.html)** - The sorting filters below the search bar on the Content page. 
  * **[mapstory/mapstory/templates/search/_sort_filters_users.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/search/_sort_filters_users.html)** - The sorting filters below the search bar on the StoryTellers page. 
* **Results**
  * **[mapstory/mapstory/templates/search/_result_content.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/search/_result_content.html)** - The results list of cards for Content.
  * **[mapstory/mapstory/templates/search/_result_users.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/search/_result_users.html)** - The results list of cards for StoryTellers.

## Get Started
* **[mapstory/mapstory/templates/mapstory/getpage.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/mapstory/getpage.html)** - Extends `site_base.html`.

## Journal
* **Home** - **[mapstory/mapstory/journal/templates/journal/journal.html](https://github.com/MapStory/mapstory/blob/master/mapstory/journal/templates/journal/journal.html)** - Extends `site_base.html`.
* **Write/Edit/Draft Journal Entry** - **[mapstory/mapstory/journal/templates/journal/journal_edit.html](https://github.com/MapStory/mapstory/blob/master/mapstory/journal/templates/journal/journal_edit.html)**
* **Journal Detail Page (+ replies)** - **[mapstory/mapstory/journal/templates/journal/journal_detail.html](https://github.com/MapStory/mapstory/blob/master/mapstory/journal/templates/journal/journal_detail.html)**

## Comments
* Both the Journal and Layer Detail pages use these templates. Templates are rendered along with logic that comes from an external library, [Django Threaded Comments](https://github.com/HonzaKral/django-threadedcomments)
* **[mapstory/mapstory/templates/comments/base.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/comments/base.html)**
* **[mapstory/mapstory/templates/comments/comment.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/comments/comment.html)**
* **[mapstory/mapstory/templates/comments/form.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/comments/form.html)**

## Create
* **Import StoryLayer Modal** - **[mapstory/mapstory/static/mapstory/partials/uploadWizard.html](https://github.com/MapStory/mapstory/blob/master/mapstory/static/mapstory/partials/uploadWizard.html)** - Comes from [OS Geo Importer](https://github.com/GeoNode/django-osgeo-importer)
* **Create StoryLayer** - **[mapstory/mapstory/static/mapstory/partials/createLayerModal.html](https://github.com/MapStory/mapstory/blob/master/mapstory/static/mapstory/partials/createLayerModal.html)** - Comes from [OS Geo Importer](https://github.com/GeoNode/django-osgeo-importer)
* **Upload Icons** - **[mapstory/mapstory/templates/icons/icon_upload.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/icons/icon_upload.html)** - Extends `site_base.html`.
* **Composer**
  * **[mapstory/mapstory/templates/composer/maploom.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/composer/maploom.html)** - New Story.
  * **[mapstory/mapstory/templates/composer/maploom.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/composer/maploom.html)** - Return to draft (same template as new story).
  * **Compose Story**
    * **[maploom/src/common/map/partial/mapproperties.tpl.html](https://github.com/MapStory/MapLoom/blob/feature/composer-wip/src/common/map/partial/mapproperties.tpl.html)** - Story properties modal. This is also where modals about publishing and saving a story live.
    * **[maploom/src/common/sidebar/partials](https://github.com/MapStory/MapLoom/tree/feature/composer-wip/src/common/sidebar/partials)** - Composer sidebars.
    * **[maploom/src/common/tour/partial/tour.tpl.html](https://github.com/MapStory/MapLoom/blob/feature/composer-wip/src/common/tour/partial/tour.tpl.html)** - Take a Tour, same as a new story + `maploom/src/common/tour/partial`

## Edit Profile
* **[mapstory/mapstory/templates/people/profile_edit.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/people/profile_edit.html)** - Comes from HTML generated by django in [mapstory/mapstory/forms.py](https://github.com/MapStory/mapstory/blob/master/mapstory/forms.py) under `EditProfileForm`.

## Change Password
* **[mapstory/mapstory/templates/people/profile_edit.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/people/profile_edit.html)** - Comes from [Django User Account]()'s `changePasswordView`. There are no templates or overrides for this in MapStory currently.

## Notification Settings
* **[mapstory/mapstory/templates/people/profile_detail.html](https://github.com/MapStory/mapstory/blob/master/mapstory/templates/people/profile_detail.html)** - HTML generated by django in [mapstory/mapstory/notifications.py](https://github.com/MapStory/mapstory/blob/master/mapstory/notifications.py) under `PROFILE_NOTICE_SETTINGS`.
* Redirects to profile page before loading the modal.

## Profile
* *TODO*: Fill out this section.

## Admin
* *TODO*: Fill out this section.

## Log In
* *TODO*: Fill out this section.

## Viewer
* *TODO*: Fill out this section.

## Detail Pages
* *TODO*: Fill out this section.

# Permissions Table

As a social platform, MapStory gives different powers to different visitors to the site. The table below helps us track some of what 3 types of visitors to the site should see and be able to do: 1) Any visitor 2) A logged in User and 3) An Admin.  As new features become available we can continually refine this table.

Action | Any Visitor | Logged in User | Admin
------------ | ------------- | ------------ | ------------
Search for published layers and stories | X 
Play published layers and stories | X
Embed a published story on another website | X
Search for and view profiles of registered users | X
See _all_ layers and stories (published and unpublished) | | | X
Import Data | | X
Create StoryLayers | | X
Compose and publish MapStory | | X
Download Data | | X
Edit their own StoryLayer | | X
Edit another StoryLayer (collaborative editing) | | X
Revert an edit made on a StoryLayer | | X
Turn off collaborative editing on a StoryLayer | | | X
Favorite, Flag and Rate StoryLayers | | X
Receive Flags | | | X
Comment on StoryLayers and MapStories | | X
Send messages to users | | X
Feature stories on Home | | | X
Upload a custom thumbnail to Layers or Stories I own | | X
Upload a custom thumbnail to any Layer or Story | | | X
Change published settings on a layer or story I own | | X
Change published settings on _any_ layer or story | | | X
Author Journal articles | | X
Delete Journal articles I wrote | | X
Delete Journal articles anyone wrote | | | X
Update custom site content (i.e. footer, parallax, headline, Get Started items) | | | X