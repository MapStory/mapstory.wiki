### Overview

### Reusable Modules
Mapstory consists of a suite of components, including Django modules. Geonode provides the baseline for these components, and increasingly Mapstory will provide extended functionality. Much of this functionality may however be backported to Geonode (or developed first as Geonode or plain django modules then integrated into MapStory) 

Modules themselves may have resources and plug-ins provided by the mapstory application - or by sub-modules - for example osgeo-importer may have MapStory specific configurations, or the django-skosxl module provides RDF output mappings that can be used by the django-rdfio module. 

Examples are:

Geonode specific:
* osgeo-importer (customised by mapstory with plugins)
* django-gazetteer (could also supports GeoDjango)

Mapstory functions relevant to Geonode
* elasticsearch
* timeline viewer
* composer

General scope:
* icon-commons
* django-skosxl (definitions dictionary using SKOS semantic model)
* django-rdfio (RDF export for django ORM and Linked Data support)
* uriredirect
* historical-eras (SKOSXL extension to support spatio-temporal era definitions)

#### Requirements for reusable modules
1. Mechanism to include additional modules in deployment build without breaking mapstory code base update cycles (i.e. avoid hacking local settings files manually)
1. Ability to have a module-specific provisioning script included in provisioning process. *e.g. ansible role) - this will need to be compatible with both Geonode and Mapstory provisioning processes for both development and production deployments.
1. Migrations to be specified to be run when module is updated (ansible controlled?)
1. Unit tests to be run on installation
1. Documentation to be included in site online documentation (ideally including module-specific API specs for automated API documentation systems)

Each module needs to be able to be included in the lowest level application scope (e.g. basic django, geonode or mapstory) using appropriate deployment mechanisms.  (basic django can be manual configuration and running ansible scripts - but geonode and mapstory should be idempotent processes that preserve content.)

### Geonode upgrade path

Mapstory is both an application and a site - in both cases there is scope for an upgrade path for GeoNode deployments to include elements of Mapstory functionality, or to become a node in a distributed network contributing to MapStory's global offering.

#### Requirements:
1. re-usable module methodology (see above)
1. Common, or additional, provisioning scripts compatible with both enviroments
1. Catalog of available modules (preferably machine readable - and GeoNode could offer a plug-in manager module?)
1. Mapstory functions factored as modules
1. Federation model for mapstory (possibly simply harvesting and integrating Gazetteer/Linked Data metadata, and offering choice of search targets?)

### Extension Module Template

Once a module plug-in capability is available, then a tutorial template module should be provided to assist developers putting all the right things in the right places.

### Deployment Guide

Provide guidelines on how to deploy new functions and improvements into a reviewable beta stage so that community contributions can be assessed. (the alternative is you need a developer to run an install, find content, understand the functions and then explain to the wider community what is good/bad about it without something to point at)
