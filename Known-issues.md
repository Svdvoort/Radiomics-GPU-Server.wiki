## The system went down/rebooted and now nothing works anymore!

Step 0: calm down, it's all going to be alright.

Below is some more information about how to fix certain issues, but the steps described in this section should get you through most of it.

Step 1: run `nvidia-smi`

Do you see a nice output detailing the GPUs? Good
If not, reinstall cuda using the Install_cuda.sh script in Install_modules. 
After running the install cuda script, run `nvidia-smi` again to make sure that everything is working now.
(Do this on each node)

Step 2: run `sudo slurmd` on each node
You can verify whether this worked by looking at `/var/log/slurmd.log`
If it gives some errors about the nvidia gres type not being able to be found: you didnt follow step 1 correctly. Run `nvidia-smi` on all nodes again

Step 3: Reset the nodes. 

Run: 

`sudo scontrol update nodename=$NODENAME state=down reason="undraining"`

`sudo scontrol update nodename=$NODENAME state=resume`

For all the nodes (replacing $NODENAME)

Step 4:

In case the above steps did not solve the issue, have a look at `/var/log/slurmd.log` (on all the different nodes) and `/var/log/slurm-llnl/slurmctld.log` on the main node.

Also make sure the /media/data disk is mounted, see the last point. 

Otherwise it's likely that the IP addresses of the machines have changed.


## Slurm does not seem to work, when I run `squeue` or any other slurm command it does not respond and says it can not connect

Sometimes Slurm decides that it is a bit tired, which is logical being a job manager is a hard job. 
Please ask an administrator to issue the following command:

`sudo slurmctld` 

this gives a nice coffee to slurm and slurm will be happy to start again.

In order to diagnose the problem it is also request that the administrator runs the following command:

`sudo cat /var/log/slurm-llnl/slurmctld.log`

and posts the output as an issue.

## One of the nodes says it's down?

The controller node for some reason sometimes says it's down when running `scontrol show nodes` with: 

`Reason=NO NETWORK ADDRESS FOUND`

It's unclear why exactly this happens. 

This is the way to solve it (from https://wiki.fysik.dtu.dk/niflheim/SLURM), run as sudo: 

`scontrol update nodename=$NODENAME state=down reason="undraining"`

`scontrol update nodename=$NODENAME state=resume`

## Even after doing the above it still stays down?

Sometimes on a reboot the nvidia driver is not recognized anymore, because the nvidia driver is linked to the current kernel version.

This is resolved by reinstalling cuda (which reinstalls the drivers). After this on all node `sudo slurmd` needs to be ran to reinitialize the slurm deamon. Then the steps under the previous section can be followed.

## When a job is run on a node other than the main node no output files are produced?

The `/media/data` folder is not mounted to the other nodes. Edit fstab: `sudo /etc/fstab` and update the IP address there, then reboot the machine and make sure the folder is now mounted. Then perform the above steps to drain the node (scontrol).
