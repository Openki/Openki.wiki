For i18n we use the Pakage [meteor-messageformat](https://github.com/gadicc/meteor-messageformat) from Gadi Cohen.

#### How to Translate
- navigate browser to `http://[hmmm-dir]/translation`  (logged in!)
- type/select langage you want to translate into
- translate some lines
- klick: back to Translation Summary (done)
- download server/mfAll.js and replace original one in your repo
- commit it to github and pullrequest

#### How to remove mf-collections in mongodb (rarly used)
- `db.mfMeta.drop(); db.mfRevisions.drop(); db.mfStrings.drop()`
