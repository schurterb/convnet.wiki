By default, all training is done stochastically. Parameters defining the training regiment for the network are listed under the [Training] section. If trainer class is being used within Python, then these parameters can be fed to trainer as key-word arguments (see [Module Usage](Module-Usage)).

```
#Default trainer parameters
[Training]
cost_func = MSE
learning_method = standardSGD
learning_rate = 0.0001
beta1 = 0.9
beta2 = 0.9
damping = 1.0e-8
chunk_size = 1
batch_size = 100
num_epochs = 10
early_stop = False
trainer_folder = trainer/
log_folder =  
log_interval = 100
print_updates = True
```
The trainer can assume default values for the learning rate, beta 1, beta 2, and damping factors. These default values have been selected to provide reasonable learning for any training method on average networks. Extremely deep or extremely wide networks may not perform well with the defaults. 
If the trainer is being called directly, the defaults will be assumed for any key-word argument not provided. However, an error will result if an argument is not provided in the config file. 

Current options for learning methods include:
* `standardSGD` - Gradient Descent with a constant learning rate (default)
* `RMSprop` - beta2 is the decay factor
* `ADAM` - beta2 is the decay for the variance term,beta1 is the decay for the momentum term

Since cost is more a property of training and testing than of the network itself, the cost is defined within the trainer using the `cost_func` flag.
Current options for cost functions include:
* `MSE` - for Mean-Square-Error
* `class` - for Binary-Crossentropy, often used for training classifiers
* `rand` - for MALIS, since it is a training method based on the rand index

The `chunk_size` option is primarily for training with MALIS, since that requires predictions on contiguous chunks of data. If `chunk_size` is set to 1, the trainer will try to balance across each batch any skew in the training data, which can be very useful for non-MALIS training.

The length of an epoch is defined to be approximately the entire training set and is, thus, not directly configurable. 

Setting the early_stop flag allows the trainer to automatically stop when the cost is no longer significantly decreasing. However, the check is currently done between epochs, which is not particularly useful with very large training sets.

If a trainer folder (created by a previous training period) is available, 
the training can be restarted without any discontinuity. Simply set the `trainer_folder` key-word argument to the `trainer/` folder created during the last training session.

A network from the networks folder, such as testnet can be trained directly by calling:
```
python train -n testnet
```
By default, train.py will look in the directory it is called from for a `network.cfg` file. The `-c` flag can be used to specify the path to the config file, if it is in another directory or under another name. If it is in `convolutional_network/networks/`, then the `-n` flag can be used to specify the folder that contains the config file. Other options can be found with `--help`. 
