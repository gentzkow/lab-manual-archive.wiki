For any major milestone in the life of a paper, such as a talk or a submission, we make a release in order to ensure that we have a record of the state of the project at that time. 

## Creating a release
### GitHub Release
GitHub allows us to tag the most current commit as a release, and attach relevant the relevant paper and/or slides. To do this, navigate to the releases section on GitHub and choose "Draft a new release". Choose an informative title and tag. For example, a second submission to Econometrica could be titled "Econometrica second Submission October 2020" and tagged "ECMA2." Additionally, attach the relevant paper/slides as a binary file.

### Data 
Large data files that are versioned by lfs are not stored as releases. In order to easily access these, we make copies of releases that have substantial changes to these files to Dropbox using `rclone`. We save these within the `releases/` directory of the GS Lab Dropbox in a subdirectory per project, with each release being stored using the short version of its hash code--which can be cross referenced from the release on GitHub. The following code can be helpful in how to execute this in practice. Please edit it to ensure that `RCLONE_DROPBOX` is accurate to your `rclone` setup and `PROJECT_NAME` is your project's GitHub name. 
```
	HASH_CODE=$(git rev-parse --short HEAD)
	PROJECT_NAME=<Your project name>
	RCLONE_DROPBOX=dropbox

	rclone mkdir $RCLONE_DROPBOX\:release/$PROJECT_NAME/$HASH_CODE
	rclone copy --skip-links ./ $RCLONE_DROPBOX\:release/$PROJECT_NAME/$HASH_CODE
``` 
If you do not have `rclone` set up, check the section below for instructions.

## Using releases

### Dropbox rewind
If the repository incorporates data stored on Dropbox, ensure that for any re-run the outside data is in the proper state. Dropbox has a "rewind" feature, so you can go to the relevant repositories and choose to restore the state of the repository as it was on the date that the release was made. These changes affect all users of the Dropbox folder so be sure to revert to the most up to date status after use.

### Outside repositories
In the case where a project needs the output from another repository, we recommend using stable output stored in the `releases` folder. In the case that the two projects must be worked on side by side `rsync` is useful and can be added to `make` files to ensure data is up to date before each release.


## FAQ
### How do I set up `rclone`?
On your personal machine, run the command `brew install rclone` if you do not already have it downloaded. On Sherlock, make sure that `module load rclone` is in your `./bash_profile`. In either case, configure Dropbox using [these instructions](https://rclone.org/dropbox/). Recommended names are `dropbox` and `gsbox`. 

### How do I use Dropbox rewind?
The documentation from Dropbox [here](https://help.dropbox.com/files-folders/restore-delete/rewind) is quite helpful.
