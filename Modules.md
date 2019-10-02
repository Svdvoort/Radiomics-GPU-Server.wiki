On the cluster different software is available as 'modules'. 
In this way it is easy to have different versions of the same software living side by side, without them interfering with each other. 
This also allows for different people on the cluster to use different versions of software for their purpose. 
Before you can use software on the cluster, you will always need to load something. 

A good tutorial on modules [can be found here](http://www.admin-magazine.com/HPC/Articles/Environment-Modules), up to 'Building Environment Modules for Clusters'. 

A few basic commands are: 

`module avail`, this shows all the modules which are available on the cluster.

`module load <package name>`, to load the package <package name>

`module list`, this shows which shows which modules are currently loaded for you

`module purge`, which removes all currently loaded modules from your session, and will allow you to start with a clean slate. 


## Python

Installing python packages always requires a virtual environment (as this is best practice anyway, it is enforced on the cluster). A good tutorial on virtual environments [can be found here](https://realpython.com/python-virtual-environments-a-primer/), if you are not familiar with them. You do not need to follow the steps to install the virtualenv using pip, only to create a virtual environment.  Make sure that you have loaded a python version before you try to create a virtual environment.

In essence it comes down to this (in python 3):

`module load python/3.7.4`
`python3 -m venv env` 

This will create a virtual environment 'env' in your current directory.

## Python and tensorflow

To make the use of tensorflow as easy as possible, without having to mess with different libraries, when loading python and tensorflow automatically all the required libraries are loaded as well. However, this also means that only certain combinations of python versions and tensorflow versions work. Please [see here](https://github.com/Svdvoort/Radiomics-GPU-Server/wiki/Tensorflow). 

For example one could do:

`module load python/3.6.7`

`module load tensorflow/1.12.0`

After this one can start python and run `import tensorflow` and it will be instantly available. 

[The last part of the tutorial](https://github.com/Svdvoort/Radiomics-GPU-Server/wiki/SLURM), will teach about how to actually run jobs on the cluster

