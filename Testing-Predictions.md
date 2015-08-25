Prediction analysis is performed via a set of Matlab functions called from Python. Matlab performs its evaluations in parallel across the thresholds applied to the prediction, so it is not recommended to use the analysis in parallel across multiple networks. The analysis results are stored in the same folder as the prediction and can be accessed by the Analyzer to view multiple results simultaneously. 

Predictions may be tested with the following command:
```
python test.py
```
By default, test.py will look in the directory it is called from for a `network.cfg` file. The `-c` flag can be used to specify the path to the config file, if it is in another directory or under another name. If it is in the local folder `networks/`, then the `-n` flag can be used to specify the folder that contains the config file. Furthermore, if there are multiple networks in a directory, their predictions can all be analyzed (in sequence) with the `-all` flag with the directory. Other options can be found with `--help`.

Within python, predictions can be tested and/or viewed using the `Analyzer` from the `analysis` folder.
Use
```python
from analysis import Analyzer
results = Analyzer()
results.add_results('networks/conv-8.25.5')
results.analyze('conv-8.25.5')
```
to simply test the predictions made by a network. To also view those predictions, the Analyzer must be initialized with the raw image data and target affinities.
```python
results = Analyzer(raw = testing_data, target = testing_labels)
results.add_results('networks/conv-8.25.5')
results.learning('MSE') #Plots the learning curve based on training with the mean-square-error
results.performance()   #Plots the test results
results.display('conv-8.25.5') #Displays the raw image, target affinities, and predicted affinities.
```

The results of the test script are stored in `errors_new.mat` in the same folder as the network config file.