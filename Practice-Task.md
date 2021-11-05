### Checklist 

* Read through [RA manual](https://github.com/gslab-econ/ra-manual) carefully.
* Set up your computer properly using the [computer build sheet](https://github.com/gslab-econ/admin/blob/9e5bafed3119856ed2cbf872f58edc4184f12c60/computer-build-sheet/package_build.sh) and Homebrew per RA manual. 

### Task Description

Make sure you follow all procedures in the RA manual (e.g., issue threads, branching, and [time tracking](https://github.com/gslab-econ/admin/wiki/Time-Tracking)).

#### Basic functionality
* Create your own public repository from the [lab template](https://github.com/gslab-econ/template).
* Modify the code to execute `analysis/source/prepare_data/create_data.r`. Run and commit.
* Modify the code to execute `analysis/source/prepare_data/create_data.do`. Run and commit.
* Load external raw data from this [Dropbox directory](https://www.dropbox.com/home/GSLab%20Team%20Folder/Practice%20Task) into `analysis` following the guidelines in the template.
* Modify the code so that targets in `analysis/build/descriptive` use the data from Dropbox.
* Modify the code in `paper_slides` to use the new output of `analysis`.
* Run all the code in `analysis` and `paper_slides` and commit. 

#### Extension
* Write a script in your preferred language in `analysis/source/draw_data` that takes 10,000 simulation draws from a multivariate normal distribution and saves this data as a csv in `analysis/build/draw_data`. 
* Integrate this script into the scons infrastructure by writing a sconscript. (Note that the `prepare_data` directory has a very similar functionality if at any point you are unsure how to proceed.)
* Write another script in `analysis/source/plot` that produces some plots with the data that you simulated. Output these plots to `analysis/build/plot`. 
* Then, write an appropriate sconscript, and then send the plots to `analysis/release/plot` at the end of the SConscript. (Again, note that the `descriptive` directory has a similar functionality.)
* Complete the task. Invite the practice task assigner as a collaborator on your GitHub repo and ask them for peer review.


Note that all paths are hardcoded into `analysis/config_global.yaml` and read into scripts with a yaml library. See [here](https://github.com/gslab-econ/template/blob/master/analysis/source/descriptive/descriptive.py) for an example. 