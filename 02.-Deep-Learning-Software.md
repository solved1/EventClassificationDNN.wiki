
We will be relying on several python packages to perform training in this tutorial. This section gives a very brief introduction to the basic tools, and points out a few good tutorials and quick starts that you can try later to get familiar with the tools. For now, it's sufficient to just read through this section and become familiar with the role of each package.

You will need to install:

1. **Python**
	Python is an interpreted programming language is widely used because almost every software package has a python API, so you can take various packages and integrate them easily to do something new. And that’s exactly what we are doing here.

	`python -i MyFile.py`

2. **Numpy**
	We will be manipulating data, which are primarily numbers that we store in tensors (n-dimensional arrays). Numpy provides a tensor interface/representation that is commonly used. If you are unfamiliar with Numpy, this quick start will get you going: [Quickstart](http://docs.scipy.org/doc/numpy/user/quickstart.html)
	
3. **HDF5**
	We will store our numpy tensors in HDF5 format. HDF5’s python API is very powerful and simple to use. [Here is a quick start](http://docs.h5py.org/en/latest/quick.html)
	Note that HDF5 is a storage format, but data can be represented in different ways. Two common ways that data we will use may be stored is using [Pytables](http://www.pytables.org/usersguide/tutorials.html) or [Pandas](http://pandas.pydata.org/pandas-docs/stable/10min.html)

4. **Theano** 

`pip install theano`

NN training is a data and computationally intensive task that is greatly accelerated by using highly tuned libraries running on specialized co-processors such as GPUs. There are lots of Deep Learning software frameworks, but they typically fall into two categories. The first type, for example Torch or Caffe, allow you to build a network layer by layer through a simple descriptive language and then performs the computation using hard coded implementation of the layers.

The second type, for example Theano and TensorFlow, are general computation frameworks and not Deep Learning specific, though they were developed by and are primarily used by the Deep Learning community. In these frameworks, users write down the symbolic mathematical expression of the cost function allowing the gradient to be symbolically computed before training. The ability to modify the expression of the cost function enables users to easily implement any new type of layer or cost function, an ability that is very valuable to researches.

Both Theano and TensorFlow create Directed Acyclic Graphs for the computation of the cost function and its gradient. They then optimize the graph. For execution of the computation, Theano generates code for the CPU and/or GPU, compiles it, and gives back a function you can call on the data. TensorFlow instead calls prewritten primitive functions on the data.

4. **Keras**

Since writing the cost function can be tedious, error prone, and time-consuming, high level packages like Keras generate these expressions using a high level layer-by-layer description of the network, similar to the first type of frameworks like Torch. Keras supports both Theano and TensorFlow as backends and allows you to switch easily as needed.

Let’s make a local install of Keras in your tutorial directory (do this only once):

`source /setups/setup_virtualenv.sh`

`mkvirtualenv keras`

`pip install keras`

**Note** if Keras throws an error about not finding tensor flow, the ‘backend’ key in `~/.keras/keras.json` must be set to ‘theano’

Every time you want to work with Keras, you need to setup your virtual environment with setups for Cuda 8.0 CUDA (NVidia’s GPU programming language) and Root (HEP analysis suite).

[Keras](https://keras.io) is actually very simple to use and there are plenty of nice tutorials and examples out there for you to learn from and build on.

4. **Rootpy**

	`pip install rootpy`

4. **H5py**

	`pip install h5py`

4. **Matplotlib**

	`pip install matplotlib`

4. **Scikit-learn**

	`pip install scikit-learn`

7. **TensorFlow**

	`pip install tensorflow`









