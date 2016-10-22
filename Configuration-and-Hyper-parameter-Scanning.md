
Our DNN architecture is defined by the types, number, and dimension of layers. Hyper-parameter
scanning refers to the process of searching for an optimal architecture that performs well for a
task and can be trained and applied within reasonable time. Beyond the parameters that define the
DNN architecture, other configuration parameters allow setting and testing activation and cost
functions, optimization (e.g. minimization) techniques, and rate other training parameters.

In DLKit, these parameters are set in a configuration file, which defines a single python key/value
dictionary called **Config**. DLKit puts the contents of this dictionary in the global scope with the
keys as the variable names. As an example, see the beginning of **ScanConfig.py**:

``` Config={

    "MaxEvents":50000, "Epochs":1000, "BatchSize":2048*8,

    "LearningRate":0.005,

    "Decay":0., "Momentum":0., "Nesterov":0.,

    "WeightInitialization":"'normal'"
}
```

Note that the max events is per data sample (e.g. AA events at a specific mass point) and not over
the whole training set.

For hyper-parameter scanning, it would be cumbersome to generate a new configuration file for every
network we would like to try. Instead, **ScanConfig.py** uses a second dictionary  to specify
parameters that you would like to scan, and the **DLTools.Permutator** class to generate all possible
resulting configurations. For example the following lines:

```   Params={ "Width":[128,256,512], "Depth":[2,3,4,5], "loss":["'mean_squared_error'",
   '"categorical_crossentropy"'],
         }
```

will generate 3 * 4 * 2 = 24 different configurations, which we can enumerate through. To check, we can
simply run the =ScanConfig.py= file. Edit the corresponding part of your **ScanConfig.py** to look
like above, and do:

`python -im EventClassificationDNN.ScanConfig `

It should tell you the number possible configurations and select one at random. We will select
specific ones using the **-s** flag when running the experiment.

The **-i** option puts you on the python prompt. You can see the different combinations of variables in
by inspecting the Combos and Config objects:

```
	>>> Combos
	[{'Width': 128, 'Depth': 2, 'loss': '"categorical_crossentropy"'}, {'Width': 256, 'Depth': 2,
	'loss': '"categorical_crossentropy"'}, {'Width': 512, 'Depth': 2, 'loss':
	'"categorical_crossentropy"'}, {'Width': 128, 'Depth': 3, 'loss': '"categorical_crossentropy"'},
	{'Width': 256, 'Depth': 3, 'loss': '"categorical_crossentropy"'}, {'Width': 512, 'Depth': 3, 'loss':
	'"categorical_crossentropy"'}, {'Width': 128, 'Depth': 4, 'loss': '"categorical_crossentropy"'},
	{'Width': 256, 'Depth': 4, 'loss': '"categorical_crossentropy"'}, {'Width': 512, 'Depth': 4, 'loss':
	'"categorical_crossentropy"'}, {'Width': 128, 'Depth': 5, 'loss': '"categorical_crossentropy"'},
	{'Width': 256, 'Depth': 5, 'loss': '"categorical_crossentropy"'}, {'Width': 512, 'Depth': 5, 'loss':
	'"categorical_crossentropy"'}]

	>> Config
	{'Decay': 0.0, 'Nesterov': 0.0, 'BatchSize': 16384, 'MaxEvents': 50000, 'Width': 512, 'Depth': 5,
	'LearningRate': 0.005, 'Momentum': 0.0, 'loss': '"categorical_crossentropy"', 'Epochs': 1000,
	'WeightInitialization': "'normal'"} ```



