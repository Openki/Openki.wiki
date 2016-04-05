You need the [Meteor](https://meteor.com) development environment to run Openki. Follow [the instructions](https://www.meteor.com/install) to install it.

The openki repo lives in https://github.com/schuel/hmmm, get it setup:

```
git clone https://github.com/schuel/hmmm.git
cd hmmm
bin/install-hooks                            # this adds a few git hooks which are useful for our development workflow
meteor --settings settings.dev.json          # this starts meteor on the default port 3000
```

Try connecting to http://localhost:3000