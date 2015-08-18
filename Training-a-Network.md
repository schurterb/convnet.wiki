By default, all training is done stochastically. Parameters defining the training regiment for the network are listed under the [Training] section. If trainer class is being used within Python, then these parameters can be fed to trainer as key-word arguments (see [Module Usage](Module-Usage)).

```
#Default trainer parameters
[Training]
use_malis = False
chunk_size = 42
learning_method = standardSGD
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
```
The trainer assumes default values that allow reasonable performance with each learning method. If the trainer is being called directly, these values will be assumed for any key-word argument not provided. However, an error will result if an argument is not provided in the config file. 

Current options for learning methods include:
* standardSGD - Gradient Descent with a constant learning rate (default)
* RMSprop - beta2 is the decay factor
* ADAM - beta2 is the decay for the variance term,beta1 is the decay for the momentum term
Each learning method can also be used with MALIS.

The length of an epoch is defined to be approximately the entire training set and is, thus, not directly configurable. 

Setting the early_stop flag allows the trainer to automatically stop when the cost is no longer significantly decreasing.

If a trainer folder (created by a previous training period) is available, 
the training can be restarted without any discontinuity. Simply set the `trainer_folder` key-word argument to the `trainer/` folder created during the last training session.

A network from the networks folder, such as conv-8.25.5 can be trained directly by calling:
```
python train.py -n conv-8.25.5
```
By default, train.py will look in the directory it is called from for a `network.cfg` file. The `-c` flag can be used to specify the path to the config file, if it is in another directory or under another name. If it is in `convolutional_network/networks/`, then the `-n` flag can be used to specify the folder that contains the config file. Other options can be found with `--help`. 
