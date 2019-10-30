Once you log in to the cluster, by default you will placed in your 'home' directory. You can check this by running the `pwd` command, this will output your current directory. It will probably say /media/data/<GPU_username>.

This is just a small personal folder for you, however for your data storage we recommend that you mount your folder from the bigr cluster and save your data there. You can then copy the data from there as needed.

Before mounting the BIGR cluster, we need to generate ssh keys and push these to the BIGR cluster to allow for log-in without password.

Run the following command:

`ssh-keygen -t rsa`

In the first questions, when it asks where to store the key, enter the following:

/media/data/<GPU_username>/.ssh/id_rsa

Where <GPU_username> is replaced with your username on the GPU cluster.
Press enter to click through the different questions, a key has now been generated.

We now want to push this ssh id to the bigr cluster, we can do this using:

`ssh-copy-id -i /media/data/<GPU_username>/.ssh/id_rsa <BIGR_username>@bigr-app001`

Where <BIGR_user_name> should be replaced by your username on the bigr cluster (so not your username on the GPU cluster!)
Enter your password for the bigr cluster and the ssh keys will be copied.

You can now try whether everything worked by doing:

`ssh -i /media/data/<GPU_username>/.ssh/id_rsa <BIGR_username>@bigr-app001`

This should log you in to the bigr cluster without prompting you for your password.
If this worked your ssh keys are set up and it is time to mount the bigr cluster storage

The first thing we need to do is to create a folder which will be used as the mount point on the BIGR cluster.
This should be done on your /media/data folder, for example:

`mkdir /media/data/<GPU_username>/bigr_mount`

We can now mount the bigr cluster under this newly created folder:

`sshfs -o IdentityFile=~/.ssh/id_rsa <BIGR_username>@bigr-app001:/home/<BIGR_username> /media/data/<GPU_username>/bigr_mount`

where <BIGR_username> is your username on the bigr cluster and <GPU_username> is your username on the GPU cluster.
You can check out whether everything worked by cd'ing to /media/data/<username_GPU>/bigr_mount, which should display the files in your bigr cluster home folder.

Once all of this work, unmount the folder using:

`fusermount -u /media/data/<GPU_username>/bigr_mount`, to free it up for use in your jobs.

Please see the [SLURM section](https://github.com/Svdvoort/Radiomics-GPU-Server/wiki/SLURM) on how to use the mount for your jobs

[The next part of the tutorial](https://github.com/Svdvoort/Radiomics-GPU-Server/wiki/Modules) will learn you about modules, which will allow you to use different programs on the cluster.