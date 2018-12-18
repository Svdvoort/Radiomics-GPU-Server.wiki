To limit the overusage of storage space quotas are set on the cluster.
There is a seperate quota for the / folder, which is the SSD and the /media/data folder which is on the HDD.
On the SSD you only have 5GB of storage, after this you can't add files anymore.
On the HDD you have 100GB of storage.
You can see your usage and how much more storage you can use by running `quota`

The HDD is shared between the nodes, so on any node /media/data can be accessed.
The SSD is not shared between nodes.