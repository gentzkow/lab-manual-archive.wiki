## Datastore

We use a GoogleDrive folder (typically) or Dropbox folder (sometimes) to serve as a datastore, where we store larger files that do not belong in the repository.

To use the datastore, make a juncture link from the local copy of datastore a 'datastore' folder under the git repository, e.g. in Windows:

`mklink /J <repository location>\datastore\ <datastore location>`

We typically work with an unsynced local copy of the datastore and then sync back up when we are ready to merge the issue.

## Template

See `JMSLab/Template` for a repository template.

## PhD Applications

Modifications to the procedures under [PhD Applications](https://github.com/gslab-econ/ra-manual/wiki/PhD-Applications):
* Instead of an Evernote notebook, please share a GoogleDrive folder with me that has the information requested
* Instead of quarterly, we'll meet each semester, treating the summer as a semester

## Weekly check-in e-mail

Each week you'll get an automated reminder to send the following, referring to the previous week:
* RA work
  * Hours worked, broken out by github project / issue
  * Main things you learned
  * Anything you're finding frustrating or would like me to know or change
* Other
  * How are classes going?
  * How is your independent research going?