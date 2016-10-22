
After training, the **MultiClassificationAnalysis** function in **Analysis.py** is called to make the
ROC curves from the test data using scikit and matplotlib. You can look through this function to get
an idea of how it works.

**Experiment.py** also uses **CSVWriter.py** to write out the test data, along with the model
predictions, for further analysis. You'll find the file in the directory associated with your model
in **TrainedModels**. You can load it directly in ROOT:

``` root [0] TTree t("results","results") (TTree &) Name: results Title: results root [1]
	t.ReadFile("Result.csv") (Long64_t) 20000 root [2] t.Scan("true_0:predict_0") ```

The TTree will contain all of the input variables, along with a set of **true_Y** and **predict_Y**
variables which tell you the true category and the model prediction. You can use **TTree:Draw** to
make plots. For example, you can see if a network has learned a feature that it was not provided
from the 4-vectors, by looking for correlations between the DNN output and the feature variable.