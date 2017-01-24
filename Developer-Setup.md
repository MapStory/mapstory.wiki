### Requirements

This guide assumes you are running a Linux/MaxOsx terminal and have the following commands available:

- `git`
- `python` 
- `pip`
- `virtualenv`
- `vagrant`


### *Step 1:* Create a local working directory

`cd ~`
`mkdir mapstory`
`cd mapstory`

### *Step 2:* Clone repositories to working directory

Inside our root `mapstory/` directory run:

`git clone https://github.com/MapStory/geonode.git`
`git clone https://github.com/MapStory/mapstory.git`

This will result in the following directory structure:

```
~/mapstory/
     geonode/
     mapstory/
``` 

### *Step 3:* Install and provision a vagrant virtual machine

`cd ~/mapstory/mapstory/scripts/provision/`
`vagrant up --provision`

This will download and install and might take a while.


### *Step 4:* Setup Elasticsearch autofix 

There is a known problem with elasticsearch, where it needs to be restarted often. This trick will automatically fix and restart elastic search everytime the virtual vagrant shell is started.

[WIP]