The JSON-API is available under `https://openki.net/api/0/json/`. There are three endpoints: `groups`, `venues`, and `events`. The API is read-only.

## Examples

The last finished event in region Zürich:
https://openki.net/api/0/json/events?before=now&limit=1&region=wvoJEz0eSerrAJ

Get the 10 next-up event organised by ASZ:
https://openki.net/api/0/json/events?after=now&limit=10&group=90aa41f3





## Groups
Query URL: https://openki.net/api/0/json/groups

<details>
  <summary> Data-structure of return: (click here) </summary>
  <p>

```javascript
{
	'_id':              'GroupName',
	'sourceLink':       'https://openki.net/group/ID/GroupName',   // link to the page on Openki
	'name':             'GroupName',
	'claim':            'We are the champions',
	'description':      'We bla bla bla bla bla bla bla bla bla bla bla bla bla bla',
	'webLink':          'http://example.com',
	'logo':             '/zurich/groups/ReTake.png',        // or 'https://GroupName.com/data/imgs/logo.png'
	'venue':            {
		'loc':              {
			'type':'Point',
			'coordinates':      [8.55952, 47.41030]   // attention: long, lat
		}
	}
}
```
</p>

</details>

## Events

Query: `https://openki.net/api/0/json/events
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
</details>


## Sorting

Results can be sorted by including a `sort` parameter. The sort parameter is a string of comma-separated field-names. If the first field compares equal for two entries, they are sorted by the second field, then the third, and so on. A hyphen in front of a field name causes descending sort on that field. Examples:

- `sort=startLocal`: Order events by local start time.
- `sort=start,duration`: Order events by start time, put longer events after shorter ones if they start at the same time.
- `sort=-start`: sort by start time, last first.

## Limiting and Pagination

The parameter `limit` allows you to limit the amount of results returned. The preset and maximum value is `limit=100`. To return a different part of the list than the start, add a `skip` parameter. Naturally, preset is `skip=0`. To get the second page you would pass `limit=20&skip=20`, and `limit=20&skip=40` for the third page.



