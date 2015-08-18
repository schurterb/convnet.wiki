Predictions can be made on the test data referenced in [Testing Data] in the [network config file](Network-Configuration) with the following command.
```
python predict.py
```
By default, predict.py will look in the directory it is called from for a `network.cfg` file. The `-c` flag can be used to specify the path to the config file, if it is in another directory or under another name. If it is in `convolutional_network/networks/`, then the `-n` flag can be used to specify the folder that contains the config file. Other options can be found with `--help`.

The name of the file containing the prediction, as well as the folder it is stored in, are defined in the [Predicting] section of the config file. The prediction is automatically stored as a hdf5 file.

If a CNN object is being used within a python script, predictions may be made by calling the predict function.
```python
network.predict(testing_data, 'path/to/results/folder/')
```
CNN.predict does not return anything, since it writes the prediction directly to an hdf5 file in the specified folder. `testing_data` can either be a single 3-dimensional array containing the testing data or a tuple of several 3D arrays. 

The name of the prediction file may also be specified using `name`. By default it is `'prediction'`. The prediction files are also numbered according to which provided dataset they came from.

Due to limited GPU memory, the predictions are made in cubic chunks, which are stitched together as they are stored in the prediction file. The size of one side of a chunk may be specified with `chunk_size`, but by default, it is 10.