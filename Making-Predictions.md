Predictions can be made on the test data referenced in [Testing Data] in the network config file with the following command.
```
python predict.py
```
By default, predict.py will look in the directory it is called from for a `network.cfg` file. The `-c` flag can be used to specify the path to the config file, if it is in another directory or under another name. If it is in `convolutional_network/networks/`, then the `-n` flag can be used to specify the folder that contains the config file. Other options can be found with --help.

The name of the file containing the prediction, as well as the folder it is stored in, are defined in the [Predicting] section of the config file. The prediction is automatically stored as a hdf5 file.