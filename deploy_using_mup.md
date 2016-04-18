make sure you did run the script `bin/install-hooks` so the version is shown on the deployed page

deploy using [Mup](https://github.com/arunoda/meteor-up)

### Setup and initialize
* `npm install -g mup`
* create ssh key in order to login as root without password
* edit config (change local path to your _privat key_ and _project folder_)

### Deploy
* `mup deploy`


### Changing settings
* edit your private `settings.json` file (examples provided in source)
* `mup reconfig` reconfigures the server and restarts it


### show Versions on deployed Page
* type `sh bin/install-hooks` in project directory
