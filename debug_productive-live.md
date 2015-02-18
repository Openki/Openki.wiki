#### Reset

    meteor deploy openki-test.nachhaltigkeitswoche.ch --delete
    meteor deploy openki-test.nachhaltigkeitswoche.ch
after this you want to set permissions again:

    meteor authorized http://openki-test.nachhaltigkeitswoche.ch/ --add USERs

#### Dump db
    bin/dump-remote openki.nachhaltigkeitswoche.ch
    bin/restore-remote openki-test.nachhaltigkeitswoche.ch openki_nachhaltigkeitswoche_ch
    bin/restore-local openki_nachhaltigkeitswoche_ch

(don't mess with system.user collection)  
manual editing example:

    meteor mongo openki-test.nachhaltigkeitswoche.ch
    db.Regions.remove({name: { $ne: "Zürich"}})
    db.users.remove({$and:[{username:{$ne:'greg'}}, {createdAt:{$lt:ISODate("2015-02-17T19:30:51.465Z")}}]})
    db.Events.remove()
    db.Courses.remove({time_created:{$lt:ISODate("2015-02-16T19:30:51.465Z")}})

