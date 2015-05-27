semi-deprecated

Note: The `server/config.js`-file is used to select which of the test-data you want to load. Comment out this part for productive mode.


Don't forget to deploy the following config-files which are not part of the public repository

# Mail config (optional)
 `server/mail-config.js` [[mail-config]] 

# Social Config
`server/social-config.js` [[social-config]]

you only have to deploy them the first time, 'cause they are loaded into the db.