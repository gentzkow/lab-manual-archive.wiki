The main principles we follow in writing code are summarized in [Code and Data for the Social Sciences](http://web.stanford.edu/~gentzkow/research/CodeAndData.pdf). See especially the Code Style appendix and chapters 1, 2, 6, and 7.

Language-specific style guides are in the appendix to this RA manual:
* [Python](https://github.com/gentzkow/ra-manual/wiki/Python)
* [R](https://github.com/gentzkow/ra-manual/wiki/Python)
* [Stata](https://github.com/gentzkow/ra-manual/wiki/Python)

We store code in git repositories. The current template we use for our repositories is [here](https://github.com/gentzkow/template). The [wiki](https://github.com/gentzkow/template/wiki) for the template summarizes the detailed procedures we follow for organizing and running repositories. 

A few key principles from the template are worth repeating here for emphasis:
1. Repositories are organized into self-contained [modules]() that can be run independently
2. Each module declares its [inputs]() and [external dependencies]() and clearly separates inputs from outputs
3. Each module has a [build script]() that runs its steps from beginning to end
4. The build script must be run to completion before any commit or merge to master