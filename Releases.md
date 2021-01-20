A release is an export of all or part of a repository that we want to be able to access for some downstream use. Examples include:
* Draft of a paper for posting or submission
* Slide deck for a presentation
* Cleaned data files to be used in other repositories or projects
* Intermediate data files to be used in the current repository that we want to maintain in a stable and replicable state

Releases should include the files we intend to use downstream as well as sufficient information to reproduce those files. That typically means recording the commit at which the released files were produced and/or the state of the full repository at that time.

When the released files are PDFs of papers, talks, etc. we create releases on Github. When the released files are data or other large files we create releases on Dropbox.

## Creating a release

### GitHub Release
A release on Github consists of a tag to a specific commit, a zip archive of the repository (excluding any large files handled by LFS), and additional binary files that may be attached by hand. To create a Github release:
* Navigate to the Github releases section in a web browser
* Choose "Draft a new release"
* Choose a descriptive title (e.g., "Econometrica Second Submission 10_2020") and a descriptive short tag (e.g., "Ecma2ndSubmission")
* Attach the released files (e.g., PDF of a paper or talk) as binaries

### Dropbox Release
A release on Dropbox consists of an export of a file, directory, or entire repository. We save these within the `releases/` directory of the GS Lab Dropbox in a subdirectory per project, with each release being stored using the day the release was made's date--which can be cross-referenced from GitHub. In case there are multiple releases made in one day, this will automatically append a letter to the name to indicate this. Our preferred tool for creating these releases is `rclone`. The following code can be helpful in how to execute this in practice. Please edit it to ensure that `RCLONE_DROPBOX` is accurate to your `rclone` setup and `PROJECT_NAME` is your project's GitHub name. 
```
	DATE=$(date +%Y_%m_%d)
	PROJECT_NAME=<YOUR PROJECT NAME>
	RCLONE_DROPBOX=dropbox

	if rclone lsf dropbox:release/$PROJECT_NAME/$DATE 
	then
		for letter in {b..z}; do
	 		if rclone lsf dropbox:release/$PROJECT_NAME/$DATE"_"$letter 
			then
				continue
			else
				echo "Copying to: release/$PROJECT_NAME/$DATE"_"$letter"
				rclone mkdir $RCLONE_DROPBOX\:release/$PROJECT_NAME/$DATE"_"$letter
				rclone copy --skip-links ./ $RCLONE_DROPBOX\:release/$PROJECT_NAME/$DATE"_"$letter
				echo "Done copying"
				break
			fi
		done
	else 
		echo "Copying to: release/$PROJECT_NAME/$DATE"
		rclone mkdir $RCLONE_DROPBOX\:release/$PROJECT_NAME/$DATE
		rclone copy --skip-links ./ $RCLONE_DROPBOX\:release/$PROJECT_NAME/$DATE
		echo "Done copying"
	fi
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
