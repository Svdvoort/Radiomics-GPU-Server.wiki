## I try to use python3.7.0 with tensorflow, but when I import tensorflow it gives a SyntaxError?

This is a known bug with tensorflow and python 3.7.0, at the moment tensorflow does not work with Python 3.7.0. Please try Python 3.6.6

## When I import tensorflow in python it gives me an error: `Failed to load the native TensorFlow runtime.`?

Before running python with tensorflow you need to load all the required NVidia libraries:

```
module load cuda
module load cudnn
module load nccl
module load tensorrt
```

Of course if you want to use specific versions of the different libraries you have to specify this.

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
