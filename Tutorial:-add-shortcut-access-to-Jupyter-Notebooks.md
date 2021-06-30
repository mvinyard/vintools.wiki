# Tutorial: add shortcut access to Jupyter Notebooks
---
1. Install the necessary dependencies.
* Install [**port-for**](https://pypi.org/project/port-for/) using pip and install [**jupyter notebook**](https://jupyter.org/install) and [**nb_conda_kernels**](https://anaconda.org/conda-forge/nb_conda_kernels) using Anaconda.
```bash
pip install port_for
conda install -c conda-forge notebook -y
conda install -c conda-forge nb_conda_kernels -y
```
**Use caution during the following step** - editing your `.bashrc` can have irreparable consequences! 

2. To edit your `.bashrc`, in the command-line type: 
```bash
nano ~/.basrhc
```
3. Scroll to the bottom of the bashrc (you can use your mouse scroller) and copy-paste the following code snippet into your `.bashrc`:

```bash
jp ()
{
    export JUPYTER_PORT=$(python3 -c "import port_for;print(port_for.select_random())");
    echo "Enter the following command in the ~C ssh menu:";
    echo "-L $JUPYTER_PORT:localhost:$JUPYTER_PORT";
    jupyter notebook --no-browser --ip=127.0.0.1 --port=$JUPYTER_PORT
}
```
4. Type `CTRL` `x` to exit and indicate that you would like to save changes. 
5. To enact changes to your .bashrc such that they are reflected in your working environment, type:
```bash
source ~/.bashrc
```

**To launch jupyter notebook**, simply execute:
```bash
jp
```

***pro-tip***: use a `tmux` session (simply type: **`tmux`**, see [this resource](https://tmuxcheatsheet.com/) for more details) to launch your jupyter session such that you can use jupyter and the command line simultaneously. This comes in handy when you are multi-tasking or need to use the command line at random. 

---
*note*: at the time of writing, the **port-for**, **jupyter notebook**, and **nb_conda_kernels** dependencies must be installed in the environment where you wish to launch jupyter.