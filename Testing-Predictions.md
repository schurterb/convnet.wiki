Prediction analysis is performed via a set of Matlab functions called from Python. Matlab performs its evaluations in parallel across the thresholds applied to the prediction, so it is not recommended to use the analysis in parallel across multiple networks. The analysis results are stored in the same folder as the prediction and can be accessed by the Analyzer to view multiple results simultaneously. 

Predictions may be tested with the following command:
```
python test.py
```
By default, test.py will look in the directory it is called from for a `network.cfg` file. The `-c` flag can be used to specify the path to the config file, if it is in another directory or under another name. If it is in the local folder `networks/`, then the `-n` flag can be used to specify the folder that contains the config file. Furthermore, if there are multiple networks in a directory, their predictions can all be analyzed (in sequence) with the `-all` flag with the directory. Other options can be found with `--help`.]

Currently, the only way to test a prediction from a python script is by calling `testprediction()` and giving it a config file. However, the ability to analyze a prediction will soon be added to the [Analyzer](Viewing-Analysis-Results).