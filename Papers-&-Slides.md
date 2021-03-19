Style conventions we use in papers are on the style guide page [here](https://github.com/gentzkow/ra-manual/wiki/Papers).

## BibTeX

BibTex should be used according to the discretion of the PIs on the project. Regardless, the process for inline citations is as follows:

1. When drafting a paper, PIs will write inline citations as normal, e.g. "Gentzkow and Shapiro (2011)."
2. If the project is using BibTex, once a draft of the paper is complete, RAs will convert all inline citations to LyX citation fields and add a comprehensive `.bib` file.
3. If the project is not using BibTex, RAs will instead manually add references to the back of the paper.

## Comments

Within the LyX documents, two types of comments may be used. Yellow LyX comments should be used for comments between coauthors to be resolved and deleted. Red LaTeX comments should be used for comments for fact-checking, which never get deleted. During paper production, RAs should confirm that all yellow LyX comments have been resolved.

## Replication Archive

To produce a replication archive (e.g., for a journal submission), follow the according steps:

1. Create a replication branch named `issue#_replication` or `replication` off `master`.

2. Delete any internal or confidential files.

3. Delete any files that can be recreated from running the code.

4. Update READMEs and build scripts to reflect the above changes.

5. Release the commit version on the replication branch, which will automatically generate a ZIP file that can be distributed.

Note: If the repository uses `git-lfs`, the automatically generated ZIP will not include any files tracked via `git-lfs`, only pointers to those files. Instead, manually zip the repository and upload it to the release.