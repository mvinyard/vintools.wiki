## Introduction

The goal of this tutorial is to guide one through setting up a working R environment, functional with jupyter notebooks in linux. I and seemingly many others (based on many Google results) have found setting up an R kernel in jupyter notebooks to be quite challenging. These difficulties motivated writing this tutorial. I hope it's helpful and any feedback would be greatly appreciated, especially if someone has developed a simpler alternative. 


### *NOTE: order is critical!*


I have tested this workflow in multiple environments, most importantly a completely fresh Ubuntu (20.04 LTS) Google VM with **no prior dependencies** installed. For context and clarity, this tutorial was entirely developed using the **Ubuntu 20.04 LTS distribution of linux**. 

## Quick-setup
I've assembled a shell script to install the following packages in with one step ([downloadable here](https://raw.githubusercontent.com/mvinyard/vintools/main/scripts/R_Jupyter_nb_quick_setup.sh)). However, these steps are likely susceptible to version-related inconsistencies and it will be easier to understand what went wrong, if run step-by-step.

To download the quick-setup script:
```bash
wget https://raw.githubusercontent.com/mvinyard/vintools/main/scripts/R_Jupyter_nb_quick_setup.sh .
```

Depending on the version of Conda you're working with, the execution of the `conda activate <env>` may differ by context - everything you need should be explained by this [Stack Overflow post](https://stackoverflow.com/questions/55507519/python-activate-conda-env-through-shell-script). I used the following command succesfully:
```
source R_Jupyter_nb_quick_setup.sh <R-env-name>
```

## Step-by-step setup

### (Step 1) Create a conda environment only for use with R

Create a new environment within which we'll do all of our work in R:
```bash 
conda create -n r_env -y
```

Activate the environment:
```bash
conda activate r_env
```

### (Step 2) Install the IRkernel dependencies
The two main [requirements]("https://irkernel.github.io/requirements/") for working with R in a jupyter notebook are to have (1) [Jupyter notebooks]("https://https://jupyter.org/install") installed and (2) [R-base]("https://conda install -c conda-forge r-base"). The following installation of R will (should) provide you with R version 4.1. 
```bash 
# execute in your command line: 
conda install -c conda-forge notebook -y
conda install -c conda-forge r-base=4.1.0 -y
```

We should check to make sure R is installed in the correct location, using the following command:
```bash
which R
```
This should produce something akin to the following:
```bash 
(r_env) mvinyard@scdiffeq:~$ which R
/home/mvinyard/.anaconda3/envs/r_env/bin/R
```
The important part is that the `R` folder is located within the correct environment bin: `[/home/user/anaconda3]/r_env/bin/R`

### (Step 3) Install port access to Jupyter notebooks

The other requirements for this setup is a means of accessing Jupyter Notebooks, which is covered extensively here: [**Tutorial: add shortcut access to Jupyter Notebooks**](https://github.com/mvinyard/vintools/wiki/Tutorial:-add-shortcut-access-to-Jupyter-Notebooks). If this is already complete, just make sure that `port_for` is installed **within the environment from which you plan to launch** jupyter notebooks using the `jp` shortcut. To install `port_for` from pip:
```bash 
pip install port_for
```


### (Step 4) Install IRkernel from source 

Through trial and error (not necessarily exhuastive), I've come to realize that installing IRkernel [from source](https://irkernel.github.io/installation/#source-panel). Make sure you're following along the [linux panel](https://irkernel.github.io/installation/#linux-panel). This installation of dependencies is the first command in that guide (for Ubuntu and Debian distributions):

```bash 
# step 4.1
# execute in your command line: 
sudo apt-get update
sudo apt-get install libzmq3-dev libcurl4-openssl-dev libssl-dev jupyter-core jupyter-client
```

The next two steps in this IRkernel installation guide use R commands to install IRkernel and related R packages. Thus, we must launch an R session from our command line. To do this, simply execute:
```bash 
R
```

Launching an R session will be accompanied with the following text information:

>R version 4.1.0 (2021-05-18) -- "Camp Pontanezen"
Copyright (C) 2021 The R Foundation for Statistical Computing
Platform: x86_64-conda-linux-gnu (64-bit)
>
>R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under certain conditions.
Type 'license()' or 'licence()' for distribution details.
>
>R is a collaborative project with many contributors.
Type 'contributors()' for more information and
'citation()' on how to cite R or R packages in publications.
>
>Type 'demo()' for some demos, 'help()' for on-line help, or
'help.start()' for an HTML browser interface to help.
Type 'q()' to quit R.

Make note of the R version that is printed above. It is important that it is R version 4.1.0 (though this will change in the future). 


Now let's get on with the last two steps from the IRkernel installation instructions: 
```R
# step 4.2
install.packages(c('repr', 'IRdisplay', 'IRkernel'), type = 'source')
```

A quick, final, and important step to make IRkernel available to Jupyter Notebooks:
```R
# step 4.3
IRkernel::installspec()
```
That's it for commands in R. Close the R session using `q()`.

### (Step 5) Install remaining required conda packages
These packages will ensure crosstalk between the IRkernel, the specific conda environment, and Jupyter notebooks. Though the installation of `r-irkernel` through two avenues seems confusing, I've found that these are required (in this order). 

```bash
conda install -n r_env r-irkernel -y
```
The above step will search for conflicts (and may find some). This could take a few minutes and that's fine. **Output**:

>Your installed version is: 2.31

Finally, make all conda environment kernels available to Jupyter notebooks: 
```bash 
conda install nb_conda_kernels -y
```
>Executing transaction: | Enabling nb_conda_kernels...
>CONDA_PREFIX: /home/mvinyard/.anaconda3/envs/r_env
>Status: enabled
>
>done

**Common error**:
*If you run into a compiler / python version compatibility issue with this step, try running:*
```bash=
conda install python=3.8 -y
```
and then re-run:
```bash=
conda install nb_conda_kernels -y
```
*additional note*: this may mean you have to re-install port-for via pip as above. 

### Done!
Now launch jupyter and in the dropdown menu to open a new notebook, select: **R [conda env:<r_env>]**. Once the notebook kernel loads, try executing a simple cell with predictable output to ensure all is working properly. Now you should be all set to use the R kernel in Jupyter notebooks!

![](https://i.imgur.com/LRBebeo.png)

### Contact
***For questions, suggestions**, or if any aspect of this tutorial does not work as described, please send an email to **mvinyard@broadinstitute.org***