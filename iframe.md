#### Options
- you can filter by Location and Room (Groups is upcomming). use `ALL` or none as a whitespace.
`http://localhost:3000/banner/events/ETH/ALL/?count=3&lg=zh_TW`
- you can set max number of results and a language. 
    - Count is set to 5 if not defined (loading 10 events and showing half of them)
    - Language default is set by browser.



embed example:
```
    <!DOCTYPE html>
    <html>
    <body>
    <iframe src="http://openki.nachhaltigkeitswoche.ch/banner/events/All/All/3" width="1100" height="260" seamless frameborder="0" scrolling="no" name="Openki-Kalender">
        <p>Ihr Browser kann leider keine eingebetteten Frames anzeigen: Sie können die eingebettete Seite über den folgenden Link aufrufen: <a href="http://openki.nachhaltigkeitswoche.ch/calendar">Kalender</a></p>
    </iframe>
    </body>
    </html>
```