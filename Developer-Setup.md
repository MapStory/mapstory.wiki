### Requirements

This guide assumes you are running a Linux/MaxOsx terminal and have the following commands available:

- `git`
- `python` 
- `pip`
- `virtualenv`
- `vagrant`


### *Step 1:* Create a local working directory

**Note:** We are installing everything inside the user's home directory (`~`); if you want to install somewhere else just replace `~` with any custom path.

Run the following commands in your terminal. 

- `cd ~`
- `mkdir mapstory`
- `cd mapstory`

### *Step 2:* Clone repositories to working directory

Inside our root `mapstory/` directory run:

- `git clone https://github.com/MapStory/geonode.git`
- `git clone https://github.com/MapStory/mapstory.git`

This will result in the following directory structure:

```
~/mapstory/
     geonode/
     mapstory/
``` 

### *Step 3:* Install and provision a vagrant virtual machine


**Important Note:** You only need to provision the machine once. In the future you can start the machine with `vagrant reload`. 

- `cd ~/mapstory/mapstory/scripts/provision/`
- `vagrant up --provision`

This will download and install and might take a while.

If you encounter any issues during this process, please create an issue following [the issue guide](#)

### *Step 4:* Setup Elasticsearch autofix 

There is a known problem with elasticsearch and it often needs to be restarted. This trick will automatically fix and restart elastic search anytime the virtual vagrant shell is started.

This step is optional but recommended so you don't have to manually restart elastic search.

How to
======

Start the mapstory virtual server
---------------------------------

Your vagrant machine should now be installed and can be started like this:

- `cd ~/mapstory/mapstory/scripts/provision`
- `vagrant reload`

Start a virtual server shell
----------------------------

**Step 1: (Optional) Start mapstory server:**

If your mapstory virtual server is not up yet:

- `cd ~/mapstory/mapstory/scripts/provision`
- `vagrant reload`

**Step 2: Start a vagrant shell:**

- `vagrant shell`

## Run django management commands

**Step 1: Start a vagrant shell**

- `cd ~/mapstory/mapstory/scripts/provision/`
- Optional: (If your vagrant machine isn't up run: `vagrant reload`)
- `vagrant ssh`

**Step 2: Work on mapstory as mapstory**

_This step is crucial do not forget to workon mapstory as mapstory user only!_

- `cd /srv/git/mapstory/mapstory/`
- `sudo su mapstory`
- `workon mapstory`

**Step 3: Run a management command**

Now you should be able to run Django's management commands with `./manage.py`

Start an ipython session with Django modules preloaded like this:

- `./manage.py shell_plus`

Run the automated tests:

- `./manage.py test mapstory`

