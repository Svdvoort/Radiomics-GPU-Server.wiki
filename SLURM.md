To manage multiple users trying to use the resources on the cluster, and to make a fair system the cluster makes use of a queuing system. This manages the resources so that only one person uses them as a time, and assigns resources on a first-come-first-serve basis. 

The queuing system that is being used on the system is 'SLURM'.

A good overview of SLURM can be [found here](https://curc.readthedocs.io/en/latest/running-jobs/running-apps-with-jobs.html). Also check out the sub categories for additional SLURM commands.

**Please note that it is very important to always submit your jobs through SLURM, and never run them from the command line! Also do not run interactive jobs!**

This prevents resources from being allocated twice, which will cause problems if someone is already using a GPU to perform calculations.

You can submit a script to SLURM using the `sbatch` command. This requires you to first make a script.
An example script can be found [here](https://github.com/Svdvoort/Radiomics-GPU-Server/blob/master/Examples/SLURM_script.sh).

An explanation of the parameters:

`--ntasks=`: This defines the number of CPUs you get. Please leave this at 6 or below, otherwise others cannot use the second GPU on the same node. By default just leave it at 6

`--mem=`: Defines the amount of RAM memory you get. Best to leave it default at 14G, so others can share the same node. Raise if you really need more.

`-p=`: This defines the queue to which to submit your job: GPU, GPU_short or GPU_test. See below for more information. By default (if this is unspecified) it will be submitted to GPU.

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

| Name    | GPU                | Amount | Notes |
|---------|--------------------|--------|-------|
| GTX     | GTX GeForce 1080Ti | 2      | Only GPU_short queue|
| Quadro  | Quadro P6000       | 1      ||
| TitanXP | GeForce TitanXP    | 1      ||
| TitanV  | GeForce TitanV     | 2      ||

## Partitions

There are 3 partitions (queues) available on the system: GPU, GPU_short, GPU_test. The difference is in the maximum time that is allowed for a job in each queue and which GPUs are available, see the table below

| Partition Name  | Max Time   | GPUs available        | Notes |
|---------        |------------|--------               |-------|
| GPU             | Unlimited  |Quadro, TitanXP, TitanV| |
| GPU_short       | 8 hours    |All                    ||
| GPU_test        | 20 minutes |All                    |Jobs in this queue will take priority over any other jobs that are currently queued|

### Mounting the BIGR cluster to use in your script

At the start of your script, add (after the SLURM specifications):

`sshfs -o IdentityFile=/media/data/<GPU_username>/.ssh/id_rsa -oStrictHostKeyChecking=no <BIGR_username>@bigr-app001:/home/<BIGR_username> /media/data/<GPU_username>/bigr_mount`

at the end of your script:

`fusermount -u /media/data/<GPU_username>/bigr_mount`

Replacing <GPU_username> with your username on the GPU cluster and <BIGR_username> with your username on the bigr cluster.

### Submitting your script

Now that you have your script you can run it using `sbatch <script_name>`. It will then show up once you use squeue. 

This completes the tutorial.

If you still have questions, please [check out the FAQ](https://github.com/Svdvoort/Radiomics-GPU-Server/wiki/Frequently-Asked-Questions) or (if you're an administrator) list of [known issues](https://github.com/Svdvoort/Radiomics-GPU-Server/wiki/Known-issues). 

If you can still not resolve your issue, ask your question in the slack! Suggestions for the improvement of this wiki are also always welcome.
