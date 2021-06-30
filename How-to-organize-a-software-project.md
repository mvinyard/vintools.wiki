In general, once I've set up a VM or project space of some sort, I tend to find an organization such as the following very helpful for keeping track of project and making data / results portable and eventually publishable:

```
/home/mvinyard/

    data/
        raw/
        preprocessed/
        ...
        
    github/
        README.md
        development_package/
        shared_data/
        ...
        
    notebooks/
        exploration/
        publication/
        ...
        
    ref/
        hg19
        hg38
        mm9
        mm10
        
    results/
        exploration/
        publication/
        
    scripts/
        download_data.sh
        preprocess.sh
        deprecated.scripts/
        ...
        
    software/
        cellranger
        STAR
        ...
        
    .ARCHIVE/
```

The goal of this organization is reproducibility and minimizing the toll taken on one's mind to remember how and where they did specific analyses. This is particularly useful when managing more than one project simultaneously. 

**Download**: I've written an **[automated script](https://github.com/mvinyard/vintools/blob/main/scripts/vm_setup.sh)** within the **`vm_setup.sh`** script to create this structure. Simply download to your home directory and run using:

```bash
bash vm_setup.sh # moved to ~/scripts at the end of deployment
```
See more about setting a [Google VM](https://github.com/mvinyard/vintools/wiki/Getting-started-with-a-new-Google-VM). 

### data
- All raw data should go here (even if temporarily) and separated into it's own directory. Keep in mind that it's important to preserve the original state of the data - you do not want to make changes to the original data (or more likely, associated author-generated scripts, etc.). It's always better to make a copy. 
- If this data is original, ensure that it is **backed up** by at least one copy in a bucket.
- If possible, when working with large amounts of data, it's better to stream the data (tutorial eventually), perform the operation(s) that will process or pre-process the data and then remove the data from the VM such that the size of your VM need not be capable of containing all of the data at one time. 

### github
- Think of this as a portal to where you will share analyses and code. This GitHub repo should most likely be private to start. Depending on the interconnectedness of the collaboration, this will most likely contain polished/working scripts and analysis notebooks. 
- **development package** this is an important step of python project development, in my opinion and helps one stay organized as they write code to perform their analyses - exploratory or not. It's ok if most of this code doesn't make it into the publication-ready deployment of your software package. 

### notebooks
- Most exploratory analyses will be done in notebooks (at least when using python). It's important to label and keep track of what is contained in notebooks such that you can find examples and analyses later. Not doing so results in re-inventing the wheel many times over. 
- Polished notebooks of important / exemplary analyses should be kept in a separate folder. These should, in some cases be copied to the corresponding GitHub respository. 

### ref
- All genomic reference data should go here. You can also include resources such as `chrom.sizes` files and other metadata for a given genome.


### results
- The format of results will vary though this folder should serve as a resource for storing important results. Exploratory results may also be kept here, but should be kept separate.

### scripts
- This is where I store any scripts that I use to reproduce the analysis. If the analysis being performed is of large enough scale (i.e., larger than one would perform in an notebook) or is done primarily through the command line, I will keep version-controlled versions of these scripts and commit them to the GitHub repository associated with the project. 

### software
- This is where any source installation of packages (e.g., CellRanger) might go. I also place my personal utility package here. 

### Footnote
At the end of the day, someone's personal organization is their own perogative and I am not interested in telling others what to do. However, this is a system that I have found useful in the past and I want to share what I've found to be useful. If you like this, let me know! If you do not like this format of organizing a project, also let me know - I'd love to learn new strategies to organize data and projects.