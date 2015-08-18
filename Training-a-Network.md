Parameters defining the training regiment for the network are listed under the
[Training] section. By default, all training is done stochastically.

```
[Training]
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
```
The various parameters for learning, including learning rate, decay factor(s), and the damping term, may be set with key-word arguments; however, they also have default settings that allow reasonable performance with each learning method. Current options for learning methods include:
* standardSGD - Gradient Descent with a constant learning rate (default)
* RMSprop - beta2 is the decay factor
* ADAM - beta2 is the decay for the variance term,beta1 is the decay for the momentum term
Each learning method can also be used with MALIS.

Epoch size is defined to be approximately the entire training set and is, thus, not directly configurable. 

Setting the early_stop flag allows the trainer to automatically stop when the cost is no longer significantly decreasing.

If a trainer folder (created by a previous training period) is available, 
the training can be restarted without any discontinuity. Simply set the `trainer_folder` key-word argument to the `trainer/` folder created during the last training session.

A network from the networks folder, such as conv-8.25.5 can be trained directly by calling:
```
python train_network.py -n conv-8.25.5
```