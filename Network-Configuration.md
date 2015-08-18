convolutional_network allows the creation of any purely convolutional network of any depth, width and filter size (within the limits provided by memory). The networks are purely convolutional in that they do not have any pooling, drop-out, or fully connected layers - only convolutions followed by the prescribed activation function.

A template config file is included in the repository. Fields in the config file are as follows:

General – General information for running the network, such as the directory for storing it in 	and the device to run it on.
Network – Properties of the network, such as shape, size, activation function, whether the 	weights have been predefined, etc.
Training Data and Testing Data – Two fields specifying the path to and file names of the 	training and testing data.
Training – Properties of the trainer, including learning method, batch size, intervals at which to 	store trainer and network status, etc.
Predicting – Name of prediction of test data and directory to store it in.
Testing – Path to prediction results.{redundant}