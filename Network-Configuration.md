convolutional_network allows the creation of any purely convolutional network of any depth, width and filter size (within the limits provided by memory). The networks are purely convolutional in that they do not have any pooling, drop-out, or fully connected layers - only convolutions followed by the prescribed activation function.

Perhaps the easiest way to define a network is with a config file. Networks defined thus can be trained and used directly from the terminal. A template config file is included in the repository and has the following structure:

```
[General]
#General parameters not specific to any stage
directory = networks/
device = gpu

[Network]
#Networks can be created from an existing weights folder or initialized anew
activation = relu
cost_func = MSE
load_weights = True
#If load_weights is set to false, a fresh set of weights will be initialized
# and stored in log_folder/weights/ during training. The path to the weights
# folder must still be provided during testing.
weights_folder = weights/
#If load_weights is set to true, it does not matter what the following 
# network parameters are. They will be derived from the weight files.
num_layers = 3
num_filters = 4
filter_size = 3

[Training Data]
folders = /path/to/training/data/folder/
data_file = img_normalized.h5
label_file = groundtruth_aff.h5
seg_file = groundtruth_seg.h5

[Testing Data]
folders = /path/to/testing/data/folder/
data_file = img_normalized.h5
label_file = groundtruth_aff.h5
seg_file = groundtruth_seg.h5

[Training]
#Parameters defining how the network is to be trained.
use_malis = False
learning_method = ADAM
learning_rate = 0.0001
beta1 = 0.9
beta2 = 0.9
damping = 1.0e-8
batch_size = 10
num_epochs = 1
early_stop = False
trainer_folder = trainer/
log_folder =  
log_interval = 100
print_updates = True

[Predicting]
prediction_folder = results/
prediction_file_name = test_prediction
#By default, the prediction will be an hdf5 file.

[Testing]
test_folder = results/
```

The parameters necessary for creating, training, and testing a network can also be fed directly to the appropriate objects within Python See ([Module Usage](Module-Usage)).