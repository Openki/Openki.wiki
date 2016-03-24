#### Styles:
- Upcomming events `.../frame/events`
- Calendar `.../frame/calendar`

#### Options, Filters
- you can filter by location, room and groups:

   `http://localhost:3000/frame/events/?group=l1i83h&location=249znl1`

- you can additionally set number of results and a language:

   `.../frame/events/?count=3&lg=zh_TW`

  - default is 5 (loading double events and showing half of them)
  - Language default is set by browser.

#### embed example:
```
<!DOCTYPE html>
<html>
<body>
    <iframe src="https://openki.net/frame/events/?lg=de&count=6" width="1100" height="260" seamless frameborder="0" scrolling="no" name="Openki-Kalender">
        <p>Ihr Browser kann leider keine eingebetteten Frames anzeigen: Sie können die eingebettete Seite über den folgenden Link aufrufen: <a href="http://openki.net/calendar">Kalender</a></p>
</iframe>
</body>
</html>
```
