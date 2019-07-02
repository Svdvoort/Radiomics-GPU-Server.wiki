Once you log in to the cluster, by default you will placed in your 'home' directory. You can check this by running the `pwd` command, this will output your current directory. It will probably say /home/<username>.

This home folder is not intended to be used, or for any data to be put there. Your home-folder is located on the SSD of the cluster, which is reserved for data needed during computation time only, as the size is very limited (we will learn later how to move the data when required). **Therefore, please do not use this folder and do not put any data there!**
Apart from it causing problems because of the size, your scripts will also fail, as this path is not recognized by the other nodes.

There is a specific location available for everybody to put their data and code: `/media/data/<username>`. Please put all your data there. This location is also readable and writable by all nodes on the cluster, and so can be easily used in all scripts. 

Every user is limited to 100GB of storage. By running `quota`, you can see what your limit is, and how much you have used. 'blocks' is what you're currently using, 'quota limit', is what you're allowed to use, and 'grace', specifies a slightly higher grace limit within which you can stay for 30 days. If you have problems copying or creating files, please check whether you are not exceeding your quota! 

All folders in /media/data are readable by everyone, so that other users can also access your data/code for later use. 
However only you have write access to your folder. 

[The next part of the tutorial](https://github.com/Svdvoort/Radiomics-GPU-Server/wiki/Modules) will learn you about modules, which will allow you to use different programs on the cluster.