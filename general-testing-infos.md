## Fixtures
When running the app with `meteor npm run dev` the system will start to load test-data into the collection (when starting with an empty db).

### Users
All Users enrolled in any loaded test-data get created.

#### Passwords 
You can log in with every test-user. The password is `greg` for all of them.
For example: 
- username: `Lucy`
- password: `greg`

##### Admins
`greg`, `FeeLing` and `IvanZ` are superusers. This can be set in the according settings._setup_.json file, e.g. [settings.dev.json](https://github.com/Openki/Openki/blob/dev/settings.dev.json).

