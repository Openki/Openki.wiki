With iframes you can embed Openki into your own web-page. There are 4 different views at the moment: Schedule, Upcoming Events, Calendar and Course-list.

#### general filters and options
- You can filter by location, room and groups and set the language
   `http://localhost:3000/frame/events/?group=l1i83h&location=249znl1`
`lg=zh_TW` `group=fooId` `location=barId` `region=Bern` (for more details see [[Page explaining links|Queries]])
- Most of the generated links for groups you can get by clicking on the gear-wheel top-right of an own group
- Language-default is set by browser.

# Schedule
Weekly timetable view

##### Options, Filters
- startday: `openki.net/frame/schedule/?start=2038-02-3`  preset: first day of current week (depending on locale)
- default time-interval: `openki.net/frame/schedule/?interval=120`  preset: `60`
- manual time-separators: `openki.net/frame/schedule/?sep=8,1230,14,1715`  preset: `none`  
events that start later than a (automatic or manual) separator are shown with `<starttime>`


Events are shown without dates if they take place in start-week and in any of the 3 following ones. if they start in one of the next 3 weeks they are shown with `start:<date>` if they appear only once they appear with `<date>` only.

##### Embed code-example:
<details>
  <summary> -> click here </summary>
  <p> 123 </p>

```html
<iframe src="https://openki.net/frame/schedule/?start=2016-05-09" width="1100" height="260" seamless frameborder="0" scrolling="no" name="Openki-Schedule">
        <p>Ihr Browser kann leider keine eingebetteten Frames anzeigen: Sie können die eingebettete Seite über den folgenden Link aufrufen: <a href="openki.net/frame/schedule/?start=2016-05-09">Stundenplan</a></p>
</iframe>
```

```html
<iframe 
    name="Openki-Schedule" 
    scrolling="yes" 
    seamless="" 
    src="https://openki.net/frame/schedule/?sep=1030,14,17,18,19&amp;group=90aa41f3&amp;lg=de" 
    width="1000" 
    height="860" 
    frameborder="0">
  <p>Ihr Browser kann leider keine eingebetteten Frames anzeigen: Sie können die eingebettete Seite über den folgenden Link aufrufen: 
    <a href="https://openki.net/frame/schedule/?sep=1030,14,17,18,19&amp;group=90aa41f3&amp;lg=de">Stundenplan</a>
  </p>
</iframe>
```

</p>
</details>

#### preview:
![schedule2016-09-05](https://cloud.githubusercontent.com/assets/4281072/18257467/33e7fb28-73c4-11e6-8e45-c87c9f593964.png)



# Calendar
upcoming events mostly for sidebars

##### Options, Filters
See general filters and options [above](#general-filters-and-options)

**Style**: you can change the style with `bgcolor`, `color`, `eventbg`, `eventcolor`, `linkcolor` (color as hex-value, e.g. `color=3faefd`) and `fontsize` (in px, e.g. `fontsize=24`).

##### Embed code-example:
<details>
  <summary> -> click here </summary>
  <p>

```html
<iframe 
    src="https://openki.net/frame/calendar/" 
    width="300" 
    height="900" 
    seamless="" 
    frameborder="0" 
    scrolling="no" 
    name="Openki-Calendar">
</iframe>
```

</p>
</details>

#### preview:
![bildschirmfoto vom 2017-02-02 03 33 41](https://cloud.githubusercontent.com/assets/4281072/22535029/7e20cd1a-e8f8-11e6-964a-836ea34628e6.png)





# Upcoming Events

`.../frame/events`

#### Options, Filters
- you can additionally set number of results

   `openki.net/frame/events/?count=3`   default is 5 (loading double events and showing half of them)


#### embed code-example:
<details>
  <summary> -> click here </summary>
  <p>

```html
<iframe src="https://openki.net/frame/events/?lg=de&count=6" width="1100" height="260" seamless frameborder="0" scrolling="no" name="Openki-Kalender">
        <p>Ihr Browser kann leider keine eingebetteten Frames anzeigen: Sie können die eingebettete Seite über den folgenden Link aufrufen: <a href="http://openki.net/calendar">Kalender</a></p>
</iframe>
```

</p>
</details>

example:
![iframe_bfa_2016-06-04](https://cloud.githubusercontent.com/assets/4281072/16436149/b78c86ba-3d9b-11e6-8721-141a3ab52e4f.png)


# Calendar view:

show the events like in the events view, sorted by weekdays

`openki.net/frame/calendar`

#### embed code-example:
<details>
  <summary> -> click here </summary>
  <p>

```html
<iframe src="https://openki.net/frame/calendar/?lg=de" width="1100" height="260" seamless frameborder="0" scrolling="no" name="Openki-Kalender">
        <p>Ihr Browser kann leider keine eingebetteten Frames anzeigen: Sie können die eingebettete Seite über den folgenden Link aufrufen: <a href="http://openki.net/frame/calendar">Kalender</a></p>
</iframe>

```
</p>
</details>

# list view for courses:

`openki.net/frame/list` shows all courses seperated in courses with upcoming events and courses without upcoming events.

#### Options, Filters
Chose your group by it's ID for example like this: `.../frame/list/?lg=de&group=4fb013ed`


#### embed code-example:
<details>
  <summary> -> click here </summary>
  <p>

```html
<iframe src="https://openki.net/frame/list/?lg=de" width="1100" height="260" seamless frameborder="0" scrolling="no" name="Openki-Kursliste">
        <p>Ihr Browser kann leider keine eingebetteten Frames anzeigen: Sie können die eingebettete Seite über den folgenden Link aufrufen: <a href="http://openki.net/frame/list">Kursliste</a></p>
</iframe>
```

</p>
</details>

![capture d ecran 2016-09-06 a 00 36 20](https://cloud.githubusercontent.com/assets/4143984/18257962/e4f7d9ee-73cc-11e6-9550-b60fa4a453ee.png)

# other Examples

![bildungsnetz_iframe_2016-06-04](https://cloud.githubusercontent.com/assets/4281072/16436150/b923993c-3d9b-11e6-885b-3a93762d2376.png)
