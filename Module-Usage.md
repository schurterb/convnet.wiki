When using convolutional_network as a python module, the config file name can be given to the functions `trainnetwork( )`, `makeprediction( )` and `testprediction( )` with the same results as calling train, test and predict, respectively. 
```python
import convolutional_network as convnet
configFile = 'path/to/network.cfg'
learningCurve = convnet.trainnetwork(configFile)
convnet.makeprediction(configFile)
...
```

Alternatively, networks can be created using the CNN and Trainer classes. Predictions made by a CNN network can be [tested](Testing-Predictions) and [viewed](Viewing-Test-Results) with an Analyzer. However, in this case, the parameters normally defined in the config file must be defined and given to their respective objects. 

####Creating a Network
If CNN is given the path to a `weights/` folder, then it is not necessary to provide the shape of the network. This will be inferred from the weights themselves. However, it is still necessary to provide the activation and cost functions.
```python
#Initializing new network
network = convnet.CNN(num_layers=3, num_filters=6, filter_size=3, activation='relu', cost_func='MSE')

#Loading pre-trained network
network = convnet.CNN(weights_folder='weights/', activation='relu', cost_func='MSE')
```

####Training a Network
A trainer object must be initialized with a network and training data. For normal gradient descent, only raw data and affinity labels are necessary; but for MALIS, the correct segmentation must also be provided. These must be the first three (or four) arguments, everything after them are key-word arguments. 
```python
net_trainer = convnet.Trainer(network, training_data, training_labels, training_segmentation,
                              batch_size = 100,
                              learning_method = 'RMSprop',
                              log_interval = 100,
                              log_folder = 'trainer_log/')
```
Look here for more about [training a network](Training-a-Network).
