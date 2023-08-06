This manual collects a set of procedures we have found productive in organizing research projects. They are designed to be general enough to be used by the core team in our lab, by teams in other labs we collaborate with, and by outside researchers.

The document [*Code and Data for the Social Sciences: A Practitioner's Guide*](https://web.stanford.edu/~gentzkow/research/CodeAndData.pdf) provides an overview of the underlying ideas and principles on which our approach is based. We recommend that everyone read it before reading the rest of this manual. We expect RAs to read it carefully and apply it faithfully.

We store our project repositories in Github. Individual repositories declare specific software requirements. Below are software that we use across many projects and expect research assistants to be familiar with.

* **Git, github, and git-lfs**
  * Overview.
    * We use the Git version control system, augmented with git-lfs, to organize our [code](https://github.com/gslab-econ/lab-manual/wiki/Code) and [data](https://github.com/gslab-econ/lab-manual/wiki/Data).
    * We use issues on Github to [manage tasks and structure communication around projects](https://github.com/gslab-econ/lab-manual/wiki/Workflow).
    * We use Github wikis (like this one!) to store supplemental information related to our projects.
  * Resources
     * Basic (take about 20 minutes total and well worth it): [Git Handbook](https://guides.github.com/introduction/git-handbook/), [Understanding the GitHub Flow](https://guides.github.com/introduction/flow/), [Mastering Issues](https://guides.github.com/features/issues/), [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)
     * Detailed: [Pro Git](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control), [Version Control with Git](https://www.amazon.com/Version-Control-Git-collaborative-development-ebook/dp/B008Y4OR3A/ref=mt_kindle?_encoding=UTF8&me=&qid=1531951134), Chapters 4-9
  * Setup.
    * [Create a Github account and install the Git desktop / command line clients](https://help.github.com/articles/set-up-git/).
    * [Install Git LFS](https://git-lfs.github.com/). Note that you only need to do step 1 under "Getting Started" at this point.
    * Give your Github ID to a lab member who can give you permissions to the appropriate repositories.

* **Dropbox** and **GoogleDrive**
  * We use Dropbox or GoogleDrive to store files that are too big for Github (even with LFS) or are not project-specific.
  * Setup:
   * Install [Dropbox](https://www.dropbox.com/install) and [Drive](https://www.google.com/drive/download/).
   * Ask a lab member to give you access to the any Dropbox directories or Shared Drives you will need for your project(s).

* **Python**
  * Resources: [Software Carpentry](http://swcarpentry.github.io/python-novice-inflammation/), [Learning Python](https://www.amazon.com/Learning-Python-5th-Mark-Lutz/dp/1449355730/ref=sr_1_3?ie=UTF8&qid=1531952469&sr=8-3&keywords=learning+python), [Datacamp](https://www.datacamp.com/).
  * Setup: Check for install by typing `python` at terminal. If not installed, install [here](https://www.python.org/getit/).

* **Mathematical writing**
  * [LyX](https://www.lyx.org/Download)
  * [TeX Live](https://tug.org/texlive/)

* **Statistical software**
  * **R** 
    * Resources: [Analysis](http://swcarpentry.github.io/r-novice-gapminder/) and [Programming](http://swcarpentry.github.io/r-novice-inflammation/) tutorials from Software Carpentry, [R4DS](https://r4ds.had.co.nz/), [Datacamp](https://www.datacamp.com/).
    * Setup: [Install R](https://cran.cnr.berkeley.edu/). [Install R Studio](https://www.rstudio.com/).
  * **Stata**
    * Resources: [UNC Population Center Tutorial](http://www.cpc.unc.edu/research/tools/data_analysis/statatutorial), [A Little Bit of Stata Programming Goes a Long Way](http://www.stata.com/meeting/11uk/baum.pdf).
    * Setup: Install Stata, typically licensed via your university.