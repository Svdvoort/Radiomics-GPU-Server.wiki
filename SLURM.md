The system does not work with partitions (like most SLURM systems).
Instead, you can specify what kind of GPUs you want in your script and you will be assigned those.
An example script can be found [here](https://github.com/Svdvoort/Radiomics-GPU-Server/blob/master/Examples/SLURM_script.sh).
The SLURM script should be placed in your /media/data folder, as only this folder is visible to all nodes.

An explanation of the parameters:

`--ntasks=`: This defines the number of CPUs you get. Please leave this at 6 or below, otherwise others cannot use the second GPU on the same node. By default just leave it at 6

`--mem=`: Defines the amount of RAM memory you get. Best to leave it default at 14G, so others can share the same node. Raise if you really need more.

`--gres=`: This is the most important parameter which determines what node/GPU you get (if you left `ntask` and `mem` on default). It works as follows:

gpu:1 gives you 1 GPU, you don't care about the type
gpu:2 gives you 2 GPUs, don't care about the type
gpu:GTX:1 gives you one GTX GeForce 1080Ti GPU
gpu:GTX:2 gives you 2 GTX GeForce 1080Ti GPUs

For all the available types see the table below

`-t=`: This determine the maximum time your job is allowed to run. Please set it to some reasonable number so your job doesn't keep running when there is a bug.

`-o` and `-e` flag define a file in which stdout and stderr will be written.
It is important that the folder in which the file is specified already exists. 
Furthermore, this folder must be writable by all to ensure that SLURM can write the files.
This can be done by running `chmod -R 777 /path/to/folder` 

`MY_TMP_DIR` is defined in the script, this is the temporary directory for your job, where you get some space on the SSD. You can copy files here before you start your actual computation, for example using `cp /media/data/svdvoort/Data/* ${MY_TMP_DIR}`. The directory will be deleted after the job finishes, so please make sure you copy all your results from the folder back to the data drive.

## gres options
The options for the gres options are displayed in the table below.
If you want 2 GPUs, it is always a good plan to define them explicitly, e.g.: `--gres=gpu:GTX:2`. Otherwise your computation could be spread over multiple nodes, which would cause errors.
If you don't care which GPU you actually get you can always do `--gres=gpu:1`, and you will just get a GPU as soon as one is available.

| Name    | GPU                | Amount |
|---------|--------------------|--------|
| GTX     | GTX GeForce 1080Ti | 2      |
| Quadro  | Quadro P6000       | 1      |
| TitanXP | GeForce TitanXP    | 1      |
| TitanV  | GeForce TitanV     | 2      |
