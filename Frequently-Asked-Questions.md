## When I create a virtual environment and load python, it gives an error that it can not import tensorflow?

When a virtual environment is created it ignores all the packages that are already installed. There are two ways to solve this:

1. When creating the virtual environment force it to take into account packages already present:

`virtualenv --system-site-packages <env-name>`

2. Install the tensorflow package after creating the virtual environment. 
The compiled tensorflow packages are present in `/packages/tensoflow/python<python_version>/<tensorflow_version>`. Here there is a .whl file that you can install in your virtual environment using pip. 

## When I import tensorflow in python it gives me an error: `Failed to load the native TensorFlow runtime.`?

Before running python with tensorflow you need to load all the required NVidia libraries:

```
module load cuda
module load cudnn
module load nccl
module load tensorrt
```

Of course if you want to use specific versions of the different libraries you have to specify this.

## I do not manage to create a virtual environment?

Make sure you loaded a python module (`module load python/<version>`) before attempting to create a virtual environment.