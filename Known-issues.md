## I try to use python3.7.0 with tensorflow, but when I import tensorflow it gives a SyntaxError?

This is a known bug with tensorflow and python 3.7.0, at the moment tensorflow does not work with Python 3.7.0. Please try Python 3.6.6

## When I import tensorflow in python it gives me an error: `Failed to load the native TensorFlow runtime.`?

Before running python with tensorflow you need to load all the required NVidia libraries:

`module load cuda`

`module load cudnn`

`module load nccl`

`module load tensorrt`

Of course if you want to use specific versions of the different libraries you have to specify this.

