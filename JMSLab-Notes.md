## Datastore

We use a GoogleDrive folder (typically) or Dropbox folder (sometimes) to serve as a datastore, where we store larger files that do not belong in the repository.

To use the datastore, make a juncture link from the local copy of datastore a 'datastore' folder under the git repository, e.g. in Windows:

`mklink /J <repository location>\datastore\ <datastore location>`

We typically work with an unsynced local copy of the datastore and then sync back up when we are ready to merge the issue.

## Template

See `JMSLab/Template` for a repository template.