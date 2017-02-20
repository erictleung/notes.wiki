```bash
conda create -n yourenvname python=x.x anaconda # Create new environment
source activate yourenvname # Activate environment
conda install -n yourenvname [package] # Install packages
source deactivate # Deactivate active environment
conda remove -n yourenvname -all # Delete and remove environment
```

Source: http://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/

# Have multiple versions of Python in IPython notebook 

Configure the python2.7 environment:

```shell
conda create -n py27 python=2.7
source activate py27
conda install notebook ipykernel
ipython kernel install --user
```

Configure the python3.6 environment:

```shell
conda create -n py36 python=3.6
source activate py36
conda install notebook ipykernel
ipython kernel install --user
```

Source: http://stackoverflow.com/a/30492913