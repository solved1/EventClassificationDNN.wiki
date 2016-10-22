

##DLKit and EventClassificationDNN##

DLKit is a lightweight set of classes and scripts that helps in doing large scale Keras studies, for example for a hyper-parameter scan, which is a very common task. The EventClassificationDNN package implements the tutorial DNN in DLKit.

	afarbin@supercomputer:~/Tutorial$ git clone https://bitbucket.org/anomalousai/DLKit
	
	Cloning into 'DLKit'...
	remote: Counting objects: 32, done.
	remote: Compressing objects: 100% (29/29), done.
	remote: Total 32 (delta 5), reused 0 (delta 0)
	Unpacking objects: 100% (32/32), done.
	Checking connectivity... done.
	afarbin@supercomputer:~/Tutorial$ cd DLKit/
	afarbin@supercomputer:~/Tutorial/DLKit$ ls
	DLAnalysis  DLModels  DLTools  __init__.py  setup.sh


	afarbin@supercomputer:~/Tutorial/DLKit$ git clone https://github.com/UTA-HEP-Computing/EventClassificationDNN
	
	
	Cloning into 'EventClassificationDNN'...
	remote: Counting objects: 32, done.
	remote: Total 32 (delta 0), reused 0 (delta 0), pack-reused 32
	Unpacking objects: 100% (32/32), done.
	Checking connectivity... done.


##Running an example##

	(keras) afarbin@supercomputer:~/Tutorial/DLKit$ python -m EventClassificationDNN.Experiment
	
	Using VarSet:  0
	Using GPU 
	HyperParameter Scan:  1 possible combinations.
	Picked combination:  0
	Model Filename:  EventClassificationDNN_128_2_categorical_crossentropy
	Using Theano backend.
	Using gpu device 0: GeForce GTX TITAN X (CNMeM is disabled, cuDNN 5105)


##Walkthrough##

Let's walk through the !EventClassificationDNN package to get a sense of what it does. We start by looking at the command line options to get an idea of how to run the package:

**EventClassificationDNN/Experiment.py**: This is the “experiment” that drives everything. 

	(keras) afarbin@supercomputer:~/Tutorial/DLKit$ python -m EventClassificationDNN.Experiment --help
	
	usage: Experiment.py [-h] [-C CONFIG] [-I INPUTDATA] [-L LOADMODEL]
                     [--gpu GPUID] [--cpu] [--NoTrain] [-s HYPERPARAMSET]
                     [-v VARSET] [--NoResults]


	optional arguments:
		 -h, --help            show this help message and exit
 		 -C CONFIG, --config CONFIG
 		 -I INPUTDATA, --inputdata INPUTDATA
 		 -L LOADMODEL, --LoadModel LOADMODEL
 		 --gpu GPUID
 		 --cpu
 		 --NoTrain
  		-s HYPERPARAMSET, --hyperparamset HYPERPARAMSET
 		 -v VARSET, --varset VARSET
		--NoResults

The training will take a while, but you can reduce the time (but get worse results) by reducing the number of epochs and/or events used in training by editing  **EventClassificationDNN/ScanConfig.py**.

Once the training is done, you'll find a new directory in **TrainedModels** which will contain the various files need to reconstitute the model. It also contains **ROC.pdf** which shows the ROC curve for the classification task on the test sample. Finally, this package outputs csv file containing the training events and the results of the trained classifier on each event. This csv file is formatted to be read directly into a Root TTree.


##Stages of the experiment##

1. Parse the arguments.

2. Parse the Configuration.

	3. Load the data.

	4. Select data samples/classes.

	5. Select input variables.

6. Normalize the data.

7. Load or build the model.

8. Train.

9. Assess the performance.

Using the various command line switches, you can turn on and off different steps, allowing you to perform different types of tasks. For example, if you have already trained a model but wish to remake the plots, you can use the -L switch to load the model, and --NoTrain skip the training. And if you want to train longer, you just have to load a already train modeled.

##Description of the files##

**EventClassificationDNN/Arguments.py** This is the file where all of the above arguments are defined and parsed. You can add your own options here if need be.

**EventClassificationDNN/ScanConfig.py**: This is the configuration file. The model and experiment parameters are set here. It contains the list of input files and it controls what variables are used in the Neural Network. This example is setup to allow scanning.

**EventClassificationDNN/Classification.py**: This contains the keras model, wrapped in a DLKit ModelWrapper class.

**EventClassificationDNN/Analysis.py**: This contains the analysis that is performed at the end to see how well we did.

**EventClassificationDNN/CSVWriter.py**: This dumps the results in a format readable to ROOT.

**EventClassificationDNN/MultiClassTools.py**: This is the tool that reads the h5 files and creates the training and testing datasets.

