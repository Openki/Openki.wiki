You need the [Meteor](https://meteor.com) development environment to run Openki.  
To install it, simply see our [readme](https://github.com/schuel/hmmm#installation-linux-osx-and-windows) (or follow [these instructions](https://www.meteor.com/install).

The Openki repo lives in https://github.com/schuel/hmmm, get it setup:

```
git clone https://github.com/schuel/hmmm.git
cd hmmm
bin/install-hooks                            # this adds a few git hooks which are useful for our development workflow
meteor --settings settings.dev.json          # this starts meteor on the default port 3000
```

Browse to http://localhost:3000