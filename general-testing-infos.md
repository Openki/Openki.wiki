when loading meteor with `meteor --settings settings.dev.json`: the system will, when stating with an empty db, start to load test-data into the collection. 

_deprecated: you can alter this behaviour in the `server/config.js`_

##users
all Users enrolled in any loaded test-data get created.

#### Passwords 
You can log in with every test-user. the password is "greg" for all of them.
ex: 
- username: `Lucy`, 
- password: `greg`

#### Admins
'greg', 'FeeLing' and 'IvanZ' are superusers.  (deprecated?)

