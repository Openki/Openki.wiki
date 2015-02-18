For i18n we use the Pakage [https://github.com/gadicc/meteor-messageformat](meteor-messageformat) from Gadi Cohen.

#### How to extract original strings out of the source
this step is only nessecary if you made changes or new terms in the english source
- install mf_extract
- ...not working at the moment

#### How to Translate
- navigate browser to `http://[hmmm-dir]/translation`  (logged in!)
- type/select langage you want to translate into
- translate some lines
- klick: back to Translation Summary (done)
- download server/mfAll.js and replace originalone in repo
- commit it to github

#### How to remove mf-collections in mongodb (rarly used)
- `db.mfMeta.drop(); db.mfRevisions.drop(); db.mfStrings.drop()`
