## Datastore

We use a GoogleDrive folder (typically) or Dropbox folder (sometimes) to serve as a datastore, where we store larger files that do not belong in the repository.

To use the datastore, make a juncture link from the local copy of datastore a 'datastore' folder under the git repository, e.g. in Windows:

`mklink /J <repository location>\datastore\ <datastore location>`

We typically work with an unsynced local copy of the datastore and then sync back up when we are ready to merge the issue.

## Template

See [`JMSLab/Template`](https://github.com/JMSLab/Template) for a repository template.

By default we disable github actions workflows for private repositories, but in some cases (e.g., package repositories) we may want to discuss enabling them.

## Graphics

Graphics files should each be exported in two formats:
* EPS (or PDF if EPS not available)
* PNG (or SVG if PNG not available)

## Typesetting

When preparing a paper for typesetting we will follow roughly this approach, with suitable modifications depending on template:
* `/source/typesetting` contains `typesetting.py` which outputs to `/output/typesetting/typesetting.zip`
* `typesetting.zip` contains
  * `/source/` with LyX or TeX files
  * `/refs/` with BIB files or other bibliography files
  * `/graphics/` with graphics files (EPS or PDF)
  * `/output/` with compiled paper and appendix (PDF)
* It's ideal (but not essential) if files in `/source` can be directly compiled to files in `/output`. For this it may be necessary to add `../graphics` to the [`graphicspath`](http://latexref.xyz/_005cgraphicspath.html) of files in `/source`.

## PhD Applications

Modifications to the procedures under [PhD Applications](https://github.com/gslab-econ/ra-manual/wiki/PhD-Applications):
* Instead of an Evernote notebook, please share a GoogleDrive folder with me that has the information requested
* Instead of quarterly, we'll meet each semester, treating the summer as a semester
