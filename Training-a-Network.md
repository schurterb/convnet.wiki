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

Current options for learning methods include
* standardSGD with a constant learning rate (default)
* RMSprop - beta2 is the decay factor
* ADAM - beta2 is the decay for the variance term (as with RMSprop)
beta1 is the decay for the momentum term
* malis - see this [paper](http://papers.nips.cc/paper/3887-maximin-affinity-learning-of-image-segmentation)

Epoch size is defined to be approximately the entire training set and is, thus, not directly configurable.

Setting the early_stop flag allows the trainer to automatically stop when the cost stops decreasing.
(Note, this does not work for malis.)

If a trainer folder (created by a previous training period) is available, 
the training can be restarted without any discontinuity.

A network from the networks folder, such as conv-8.25.5 can be trained directly by calling:
```
python train_network.py -n conv-8.25.5
```