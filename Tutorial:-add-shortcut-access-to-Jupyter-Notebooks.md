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
nano ~/.bashrc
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
(You'll have to reactivate your conda environment first)

This will prompt you with the following message:

```
Enter the following command in the ~C ssh menu:
-L 80008:localhost:80008
[I 16:22:04.674 NotebookApp] [nb_conda_kernels] enabled, 2 kernels found
[I 16:22:04.915 NotebookApp] Serving notebooks from local directory: /home/mvinyard/
[I 16:22:04.916 NotebookApp] Jupyter Notebook 6.4.0 is running at:
[I 16:22:04.916 NotebookApp] http://127.0.0.1:80008/?token=[secure_URL]
[I 16:22:04.916 NotebookApp]  or http://127.0.0.1:80008/?token=[secure_URL]
[I 16:22:04.916 NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[C 16:22:04.919 NotebookApp] 
    
    To access the notebook, open this file in a browser:
        file:///home/mvinyard/.local/share/jupyter/runtime/nbserver-7032-open.html
    Or copy and paste one of these URLs:
        http://127.0.0.1:80008/?token=[secure_URL]
     or http://127.0.0.1:80008/?token=[secure_URL]
```
Where `80008` is a spontaneously-generated, unique hosting channel. I.e., the equivalent channel for any specific deployment of this tutorial will be unique. 

### To access:
Once prompted, there are two simple steps you must follow:
1. Copy -L 80008:localhost:80008
2. Type: `~` and then `C` (as in capital-C or `shift-C`)
3. Copy-paste the URL at the very bottom of the prompt into a web browser.

***pro-tip***: use a `tmux` session (simply type: **`tmux`**, see [this resource](https://tmuxcheatsheet.com/) for more details) to launch your jupyter session such that you can use jupyter and the command line simultaneously. This comes in handy when you are multi-tasking or need to use the command line at random. 

Once this page loads, click on the drop-down menu at the top-right. You should see python (and any other available language kernels) associated with the environment (ex:`your_env`) for which jupyter kernels are enabled. The star indicates the environment from which jupyter notebooks were launched:

<img src="https://i.imgur.com/5n5D7oO.png" alt="jupyter_env" width="400"/>

---
*note*: at the time of writing, the **port-for**, **jupyter notebook**, and **nb_conda_kernels** dependencies must be installed in the environment where you wish to launch jupyter.