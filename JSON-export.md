
## Groups
query:
https://sandbox.openki.net/api/0/json/groups?tags=TransitionZH,education

tags: `all` tags have to fit (if `any` is needed additionally : please crate an issue)

<details>
  <summary> -> click here to see data-structure <- </summary>
  <p>

```javascript
{
	'_id':              'GroupName',
	'sourceLink':       'https://openki.net/group/ID/GroupName',   // where we get the data from
	'name':             'GroupName',
	'claim':            'We are the champions',
	'description':      'We bla bla bla bla bla bla bla bla bla bla bla bla bla bla',
	'webLink':          'http://example.com',
	'logo':             '/zurich/groups/ReTake.png',        // or 'https://GroupName.com/data/imgs/logo.png'
	'venue':            {                              // what if someone would like multiple locations?
		'loc':              {
			'type':'Point',
			'coordinates':      [8.55952, 47.41030]   // attention: long, lat
		}
	}
	'tags':              ['TransitionZH', 'food', 'rawfood']
}
```
there are more fields sent but they can still change.
</p>
</details>

## Events

upcomming