### Checklist 

* Read through [RA manual](https://github.com/gslab-econ/ra-manual) carefully.
* Make sure your computer is properly set up. First, check that you have installed the softwares listed on the [RA manual setup page](https://github.com/gslab-econ/ra-manual/wiki/Setup). Then, verify that your computer satisfies the requirements of the template per its [ReadMe](https://github.com/gentzkow/template).

### Task Description

Make sure you follow all procedures in the RA manual (e.g., issue threads and branching).

#### 1) Basic functionality
1. Create your own public repository from the [gentzkow template](https://github.com/gentzkow/template) and invite the practice task assigner as a collaborator on your GitHub repo.
2. Run the repository from beginning to end to replicate the output. 
3. Open a new issue following the guidelines described in the RA manual and modify the code in the `data` folder so that the histogram in `output/chips_sold.pdf` displays percentages instead of counts. To update the `data` folder with your new histogram as an output, you should run `data/make.py`. Then, to make sure your changes are reflected in the paper, you should run `paper_slides/make.py`. Commit. Once you are done, [close the issue](https://github.com/gslab-econ/lab-manual/wiki/Issues#closing-an-issue) with a summary and deliverables. Open a Pull Request to merge your work into the master repository following the [PR guidelines](https://github.com/gslab-econ/lab-manual/wiki/Workflow#pull-request). On the PR, ask the practice task assigner for a peer review (see [peer review guidelines](https://github.com/gslab-econ/lab-manual/wiki/Workflow#peer-review)).
4. Repeat the same steps as above but this time to modfiy the code in `analysis/code/analyze_data.py` to run an additional regression only on the subset of years greater or equal to 1960.  Export the model coefficient, standard errors and p-value into a new table output (similarly to what is currently done in the code for the full set of years) and add your new table to the [paper](paper_slides/code/paper.lyx).
5. Complete the task. 

#### 2) Sherlock Extension
* Log on to Sherlock following the instructions [here](https://www.sherlock.stanford.edu/docs/getting-started/). 
* Set up your personal directory under `$OAK`. You can review the Research Cluster [section](https://github.com/gslab-econ/ra-manual/wiki/Research-Clusters) of the ra-manual if needed. 
* Set up Dropbox, GitHub and Rclone on Sherlock. You can follow the instructions [here](https://www.sherlock.stanford.edu/docs/storage/data-transfer/) and [here](https://www.sherlock.stanford.edu/docs/software/using/rclone/).  
* Clone the `template` repository under your perosnal directory. 
* Set up the repository following the instructions in the [ReadMe](https://github.com/gentzkow/template/blob/master/README.md).
* Run the `data` module within your terminal. 
* Submit a job to run the full repository, following the instructions [here](https://www.sherlock.stanford.edu/docs/getting-started/submitting/).  


