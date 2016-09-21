Here is the behaviour some Plugins explained. If they are 3rd party packages

### Introduction
"Show introduction" is shown allways until closing, which gets stored in local storage (cookie)  
It reopens when clicking on Openki-icon

### Language selection
The default language is selected by user-agent  
When user is logged in, and switches language, it is stored in user-seetings.
- then language switches automatically if user loges in
- emails can be sent in users lang.

### Translations
For i18n we use the Pakage [meteor-messageformat](https://github.com/gadicc/meteor-messageformat) from Gadi Cohen.  
Every logged-in user can contribute in any language

### Editor
We use [medium editor](https://github.com/yabwe/medium-editor), escaped html

### Comments
Can be done by everyone without logging-in. One can answer a comment. One can not Reply an Answer

### GeoIp
Region is selected by origin of IP.  
We use the [ServiceLocale:GeoIP](https://github.com/ServiceLocale/GeoIP)-package
which is a wrapper for geolite (It uses [node-geoip](https://github.com/bluesmoon/node-geoip))

### File-Upload
files are stored in a mongo-collection (cfs:gridfs)

### Updates
checks in db if applied allready. if not collections get updated.