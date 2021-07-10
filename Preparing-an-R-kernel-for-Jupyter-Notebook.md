The goal of this tutorial is to guide one through setting up a working R environment, functional with jupyter notebooks in linux. I and seemingly many others (based on many Google results) have found setting up an R kernel in jupyter notebooks to be quite challenging. These difficulties motivated writing this tutorial. I hope it's helpful and any feedback would be greatly appreciated, especially if someone has developed a simpler alternative. 


### Create a conda environment only for use with R
For context, this tutorial was developed and written using the Ubuntu 20.04 LTS distribution of linux. 

Create a new environment within which we'll do all of our work in R:
```BASH
conda create -n r_env -y
```

Activate the environment:
```BASH
conda activate r_env
```

### Install the associated dependencies
The two main [requirements](https://irkernel.github.io/requirements/) for working with R in a jupyter notebook are to have (1) [Jupyter notebooks](https://https://jupyter.org/install) installed and (2) [R-base](https://conda install -c conda-forge r-base). The following installation of R will (should) provide you with R version 4.1. 
```BASH
# execute in your command line: 
conda install -c conda-forge notebook -y
conda install nb_conda_kernels -y
conda install -c conda-forge r-base -y
```

We should check to make sure R is installed in the correct location, using the following command:
```BASH
which R
```
This should produce something akin to the following:
```
(r_env) mvinyard@scdiffeq:~$ which R
/home/mvinyard/.anaconda3/envs/r_env/bin/R
```
The important part is that the `R` folder is located within the correct environment bin: `[/home/user/anaconda3]/r_env/bin/R`

The other requirements for this setup is a means of accessing Jupyter Notebooks, which is covered extensively here: [**Tutorial: add shortcut access to Jupyter Notebooks**](https://github.com/mvinyard/vintools/wiki/Tutorial:-add-shortcut-access-to-Jupyter-Notebooks). If this is already complete, just make sure that `port_for` is installed **within the environment from which you plan to launch** jupyter notebooks using the `jp` shortcut. To install `port_for` from pip:
```BASH
pip install port_for
```

### Installing IRkernel from source 

Through trial and error (not necessarily exhuastive), I've come to realize that installing IRkernel [from source](https://irkernel.github.io/installation/#source-panel). Make sure you're following along the [linux panel](https://irkernel.github.io/installation/#linux-panel). This installation of dependencies is the first command in that guide (for Ubuntu and Debian distributions):

```BASH 
# step 1
# execute in your command line: 
sudo apt-get install libzmq3-dev libcurl4-openssl-dev libssl-dev jupyter-core jupyter-client
```

The next and final two steps in this IRkernel installation guide use R commands to install IRkernel and related R packages. Thus, we must launch an R session from our command line. To do this, simply execute:
```BASH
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
# step 2
install.packages(c('repr', 'IRdisplay', 'IRkernel'), type = 'source')
```

A quick, final, and important step to make IRkernel available to Jupyter Notebooks. 
```R
# step 3
IRkernel::installspec()
```

Finally, for reasons I do not understand, the R kernels specific to conda environments did not show up until I ran the following:
```
conda install -n r_env r-irkernel -y
```
***Note:*** *r_env should be the name of your R environment*

### Done!
Now launch your jupyter notebooks and in the dropdown menu to open a new notebook, select: **R [conda env:r_env]** and you should be all set to use the R kernel in Jupyter notebooks! 

**For any questions or suggestions**, please email Michael E. Vinyard (mvinyard@broadinstitute.org). 