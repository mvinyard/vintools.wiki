## Installing Anaconda
Start by downloading the latest version of [Anaconda](https://www.anaconda.com/products/individual). 
- Scroll down to the "anaconda installers" section and right-click and copy the link to the web address for: 64-Bit (x86) Installer (529 MB). Then use `wget [copied link address]`:

```
wget https://repo.anaconda.com/archive/Anaconda3-2021.05-Linux-x86_64.sh # updated June 30, 2021
```
Next, launch the installer shell script by using `bash [ script.sh]`:
```
bash Anaconda3-2021.05-Linux-x86_64.sh
```

hit enter a bunch of times to scroll through the terms and information associated with the download until you get to the following prompt:
```
Do you accept the license terms? [yes|no]
```
Don't worry if you are hitting enter on fast-mode, it will repeat the prompt until you answer 'yes' or 'no'.

Once you say yes, you are given the following prompt:
```
Anaconda3 will now be installed into this location:
/home/mvinyard/anaconda3

  - Press ENTER to confirm the location
  - Press CTRL-C to abort the installation
  - Or specify a different location below

[/home/mvinyard/anaconda3] >>> 
```
It is asking where you want to store your anaconda3 files. If your home directory is fine, just hit enter without changing anything. Anaconda3 will then start unpacking and installing itself. 

```
PREFIX=/home/mvinyard/anaconda3
Unpacking payload ...
Collecting package metadata (current_repodata.json): done                                                                                                                                                                                   
Solving environment: done

## Package Plan ##

  environment location: /home/mvinyard/anaconda3

  added / updated specs:
    - _ipyw_jlab_nb_ext_conf==0.1.0=py38_0
    - _libgcc_mutex==0.1=main
    - alabaster==0.7.12=py_0
    - anaconda-client==1.7.2=py38_0
    - anaconda-navigator==1.10.0=py38_0
    .
    .
    .
    .
    .
    .
    xlsxwriter         pkgs/main/noarch::xlsxwriter-1.3.7-py_0
    xlwt               pkgs/main/linux-64::xlwt-1.3.0-py38_0
    xmltodict          pkgs/main/noarch::xmltodict-0.12.0-py_0
    xz                 pkgs/main/linux-64::xz-5.2.5-h7b6447c_0
    yaml               pkgs/main/linux-64::yaml-0.2.5-h7b6447c_0
    yapf               pkgs/main/noarch::yapf-0.30.0-py_0
    zeromq             pkgs/main/linux-64::zeromq-4.3.3-he6710b0_3
    zict               pkgs/main/noarch::zict-2.0.0-py_0
    zipp               pkgs/main/noarch::zipp-3.4.0-pyhd3eb1b0_0
    zlib               pkgs/main/linux-64::zlib-1.2.11-h7b6447c_3
    zope               pkgs/main/linux-64::zope-1.0-py38_1
    zope.event         pkgs/main/linux-64::zope.event-4.5.0-py38_0
    zope.interface     pkgs/main/linux-64::zope.interface-5.1.2-py38h7b6447c_0
    zstd               pkgs/main/linux-64::zstd-1.4.5-h9ceee32_0


    The following NEW packages will be INSTALLED:

    _ipyw_jlab_nb_ext~ pkgs/main/linux-64::_ipyw_jlab_nb_ext_conf-0.1.0-py38_0
    _libgcc_mutex      pkgs/main/linux-64::_libgcc_mutex-0.1-main
    alabaster          pkgs/main/noarch::alabaster-0.7.12-py_0
    anaconda           pkgs/main/linux-64::anaconda-2020.11-py38_0
    .
    .
    .
    .
    .
    .
    zeromq             pkgs/main/linux-64::zeromq-4.3.3-he6710b0_3
    zict               pkgs/main/noarch::zict-2.0.0-py_0
    zipp               pkgs/main/noarch::zipp-3.4.0-pyhd3eb1b0_0
    zlib               pkgs/main/linux-64::zlib-1.2.11-h7b6447c_3
    zope               pkgs/main/linux-64::zope-1.0-py38_1
    zope.event         pkgs/main/linux-64::zope.event-4.5.0-py38_0
    zope.interface     pkgs/main/linux-64::zope.interface-5.1.2-py38h7b6447c_0
    zstd               pkgs/main/linux-64::zstd-1.4.5-h9ceee32_0


  Preparing transaction: done
  Executing transaction: done
  installation finished.
  Do you wish the installer to initialize Anaconda3
  by running conda init? [yes|no]
```
Type `yes` and hit enter. Congrats, you've now installed Anaconda3 and we're ready to create our first environment. 

First we need to update our `.bashrc` by running
```
source ~/.bashrc`. 
```

## Creating a virtual environment

Now create a virtual environment to keep your work contained and reproducible: 
```
conda create -n mev_dev python=3.8 jupyter -y`

conda activate mev_dev
```

Then download the [`vm_setup.sh`](https://github.com/mvinyard/vintools/blob/main/scripts/vm_setup.sh) script to get started. This script will be version-controlled and will contain a useful set of packages, most from Conda.

Finally, enable jupyter to find your specific environment to run an environment-contained kernel in a jupyter notebook. 
```
conda install -c conda-forge nb_conda_kernels -y
```

<br><br>
