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
4. **Keras**

Let’s make a local install of Keras in your tutorial directory (do this only once):

`source /setups/setup_virtualenv.sh`

`mkvirtualenv keras`

`pip install keras`

**Note** if Keras throws an error about not finding tensor flow, the ‘backend’ key in `~/.keras/keras.json` must be set to ‘theano’

Every time you want to work with Keras, you need to setup your virtual environment with setups for Cuda 8.0 CUDA (NVidia’s GPU programming language) and Root (HEP analysis suite).

Keras is actually very simple to use and there are plenty of nice tutorials and examples out there for you to learn from and build on.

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









