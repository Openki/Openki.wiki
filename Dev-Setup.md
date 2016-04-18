You need the [Meteor](https://meteor.com) development environment to run Openki.  

### Installation (Linux, OSX and Windows)
- To install Meteor locally, run: `curl https://install.meteor.com | sh`  (or download [Installer](https://install.meteor.com/windows) for Win)
- [Download](https://github.com/schuel/hmmm/archive/master.zip) and unzip or `git clone https://github.com/schuel/hmmm.git` Openki into /some/path.
- `cd /some/path/hmmm`
- `bin/install-hooks`                     # this adds a few git hooks which are useful for our development workflow
- Run `meteor --settings settings.dev.json`   # this starts meteor on the default port 3000
- Browse to [localhost:3000](http://localhost:3000/)  -> done.