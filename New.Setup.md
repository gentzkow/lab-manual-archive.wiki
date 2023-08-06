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

* Dropbox
* 
We use Dropbox to store files that are too big for Github (even with LFS), files that need to be shared across multiple projects, archives from pre-Github projects, and other kinds of files that don't have a natural home in repositories.

**Setup Steps:** [Install Dropbox](https://www.dropbox.com/install). Ask a lab member to give you access to the any Dropbox directories you will need for your project(s).

### Python

We use Python to control the running of code and for many other data building and analysis tasks. There are many excellent online introductions to Python including [this one](http://swcarpentry.github.io/python-novice-inflammation/) from Software Carpentry. The book [Learning Python](https://www.amazon.com/Learning-Python-5th-Mark-Lutz/dp/1449355730/ref=sr_1_3?ie=UTF8&qid=1531952469&sr=8-3&keywords=learning+python) by Mark Lutz is a definitive manual. [Datacamp](https://www.datacamp.com/) is a very useful set of interactive courses focusing specifically on data analysis; several introductory courses are free, while more advanced courses require a subscription. 

Python currently exists in two different development streams, Python 2 (versions numbered 2.X) and Python 3 (versions numbered 3.X). We use Python 3 for our projects and you should make sure you have this version installed.

We have developed some simple Python tools for managing the execution of code in our repositories which are collected in the [`gslab_make`](https://github.com/gentzkow/gslab_make) repository. You can learn more about these tools as you begin working with our repositories.

**Setup Steps:** All Mac / Linux machines and many Windows machines come with Python installed. You can confirm whether it is by going to a terminal / bash window and typing `python`. If it is installed, you should see a welcome message indicating the version of Python (you can type `quit()` to exit). If it is not installed, or if you only have the 2.X version, you can install the most recent version [here](https://www.python.org/getit/).

### LyX

We use LyX as our front end LaTeX editor for most projects. Documentation is on the main page [here](https://www.lyx.org/). Note that you will need to install a TeX system such as MiKTeX on Windows or MacTex on Mac OS before installing the LyX software itself. Instructions for this are on the LyX download page.

**Setup Steps:** [Install LyX](https://www.lyx.org/Download)

### R

[R](https://www.r-project.org/) is one of the main statistical packages we use. Good resources for learning R are the [Analysis](http://swcarpentry.github.io/r-novice-gapminder/) and [Programming](http://swcarpentry.github.io/r-novice-inflammation/) tutorials from Software Carpentry. [R4DS](https://r4ds.had.co.nz/) is a great introduction to all stages of the data analysis pipeline. [Datacamp](https://www.datacamp.com/) is a very useful set of interactive courses covering a wide range of topics; several introductory courses are free, while more advanced courses require a subscription. 

**Setup Steps:** [Install R](https://cran.cnr.berkeley.edu/). [Install R Studio](https://www.rstudio.com/), a useful integrated development environment.

### Stata

[Stata](https://www.stata.com/) is the other main statistical package we use. Some resources for learning Stata are the [UNC Population Center Tutorial](http://www.cpc.unc.edu/research/tools/data_analysis/statatutorial) and Christopher Baum's lecture [A Little Bit of Stata Programming Goes a Long Way](http://www.stata.com/meeting/11uk/baum.pdf).

**Setup Steps:** Install Stata. Stata is commercial software and will be typically purchased / installed through your university.