
## Groups
Query: https://sandbox.openki.net/api/0/json/groups?tags=TransitionZH,education

tags: `all` tags have to fit (if `any` is needed additionally : please crate an issue)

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

there are more fields sent but they can still change.
</p>

</details>

## Events

Query: `https://openki.net/api/0/json/events?group=group_Id?start=

<details>
  <summary> filter options: (click here)  </summary>
  <p>

filters similar to frames:
- [ ] `?group=l1i83h`     multiple groups?
- [ ] `?start=2018-02-3`    dates starting from that day   is `now` an option?   we need time aswell I guess?
- [ ] `?end=2018-02-10`
- [ ] `?region=Bern`     or Id
- [ ] `?location=barId`

</details>

<details>
  <summary> Reply (click here) </summary>
  <p>

  (please note this is a first draft: if someone finds some standards let us know)

```javascript

{
	'id':               'Openki_EventId',
	'title':             'EventTitle',
	'description':      'EventDescription',
	'venue':            {
		'name':             'VenueName'
		'loc':              {
			'type':'Point',
			'coordinates':      [8.55952, 47.41030]   // attention to order: long, lat
		}
	} 
	course: {
		name
		id
		url
	} 
	'startLocal':    in local time (offset in standard included)
	'endLocal':
	'start':    
	'end':
	'duration':
	'url':             'https://openki.net/event/id/EventName',
	'internal'
	'room'
	'groups': [{
		id
		name
		short
	}]
}
```

Later maybe:
```
	'created':        'creation date'
	'regon':            'regionName'       //needed?
	'timezone':
	'language':        'en',
	'categories':              ['TransitionZH', 'competition']
```

</details>