
## Groups
not deployed yet...
Query: https://sandbox.openki.net/api/0/json/groups?tags=TransitionZH,education

<details>
  <summary> Data-structure of return: (click here) </summary>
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
filter by tags: `all` tags have to fit (if `any` is needed additionally : please crate an issue)
there are more fields sent but they can still change.
</p>

</details>

## Events

Query: `https://staging.openki.net/api/0/json/events?group=group_Id&start=

<details>
  <summary> filter options: (click here)  </summary>
  <p>

These are the most used filters:
- `?group=l1i83h`     or groups=(comma separated list of groups where one must match)
- `?after=2018-02-03T12:30`   `?after=now`
- `?before=2018-02-10`
- `?region=id`
- `?venue=barId`


<details>
  <summary> all options: (click here)  </summary>
  <p>

	course: id,
	region: id,
	search: string,
	categories: ids,
	group: id,
	groups: ids,
	venue: string,
	room: string,
	start: date,
	before: date,
	after: date,
	end: date,
	internal: flag,

</details>

</details>

<details>
  <summary> Reply (click here) </summary>
  <p>

  (please note this is a first draft: If you find some standards let us know)

```javascript

{
	'id':            'Openki_EventId',
	'title':         'EventTitle',
	'description':   'EventDescription',  // with html tags
	'venue':            {
		'name':             'VenueName'
		'loc':              {
			'type':'Point',
			'coordinates':      [8.55952, 47.41030]   // attention to order: long, lat
		}
	} 
	'course': {
		'name':
		'id':
		'url':
	} 
	'startLocal':    in local time (offset in standard included)
	'endLocal':	 "2017-12-07T16:00"
	'endLocal'	 "2017-12-07T18:00"
	'start':         "2017-12-07T15:00:00.000Z"
	'end':           "2017-12-07T17:00:00.000Z"
	'duration':      //in minutes
	'url':           'https://openki.net/event/id/EventName',
	'sourceLink':    "https://staging.openki.net/event/22EsvFeqZgoszg8Ex/arabisch"
	'internal':      boolean
	'room':          RoomName
	'groups': [{
		'id':
		'name':
		'short':
	}]
}
```

### Later maybe:
Add `now` as valid value to date filters.

Possible further fields to export:
```
	'created':          'creation date',
	'regon':            'regionName',
	'timezone':         '',
	'language':         'en',
	'categories':       ['Sports', 'MartialArts']
```

</details>