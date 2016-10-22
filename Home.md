Welcome to the EventClassificationDNN wiki!

The EventClassificationDNN package consists of the following files:

  **EventClassificationDNN/Experiment.py**: This is the “experiment” that drives everything.

   **EventClassificationDNN/Arguments.py**: This is the file where all of the above arguments are defined and parsed. You can add your own options here if need be. Some defaults are defined here.

   **EventClassificationDNN/InputFiles.py**: This contains the list of input files and maps the files and datasets to classes.

   **EventClassificationDNN/ScanConfig.py**: This is the configuration file. The model and experiment parameters are set here. This example is setup to allow hyper-parameter scanning.

   **EventClassificationDNN/Classification.py**: This contains the keras model, wrapped in a DLKit ModelWrapper class.

   **EventClassificationDNN/Analysis.py**: This contains the analysis that is performed at the end to see how well we did.

   **EventClassificationDNN/InputVars.py**: This controls what variables are used in the Neural Network.

   **EventClassificationDNN/CSVWriter.py**: This dumps the results in a format readable to ROOT.

   **EventClassificationDNN/MultiClassTools.py**: This is the tool that reads the h5 files and creates the training and testing datasets.
