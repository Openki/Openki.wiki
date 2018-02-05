You need the [Meteor](https://meteor.com) development environment to run Openki.  

## Installation (Linux, OSX and Windows)
- To install Meteor locally, run: `curl https://install.meteor.com | sh` (or download the [installer for windows](https://install.meteor.com/windows))
- [Download](https://github.com/Openki/Openki/archive/master.zip) and unzip or `git clone https://github.com/Openki/Openki.git` into `/some/path`.
- `cd /some/path/Openki`
- `bin/install-hooks` _this adds a few git hooks which are useful for our development workflow_
- Run `meteor npm install`
- Run `meteor npm run dev` _this starts meteor on the default port 3000_ 
- Browse to [localhost:3000](http://localhost:3000/) (admin: `greg`/`greg`, any other visible user has pwd `greg` as well)

## Useful stuff
### Inspecting a mobile device
In order to read the console logs/errors produced by a browser on a mobile device the setup describe [here](https://stackoverflow.com/questions/13330221/how-can-i-inspect-element-in-a-android-browser#answer-24920560) can be of great use. It uses the node.js package [weinre](https://www.npmjs.com/package/weinre) and is setup very easily.

The mentioned script can be added for debugging purposes to [`head.html`](https://github.com/Openki/Openki/blob/dev/client/head.html) so it looks like this:
```html
<head>
  <!-- <meta>, <noscript> etc... -->
  <script src="http://YOUR.IP.ADDRESS.HERE:8080/target/target-script-min.js#anonymous"></script>
</head>
```