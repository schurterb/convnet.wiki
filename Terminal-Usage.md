To use a convolutional network from the terminal, it must be defined with a configuration file. The specifications for network configuration file are give [here](wiki/network.cfg).
Once a network has been defined it can be trained and tested from the terminal using the following commands:

```
python train    #Train the network defined in network.cfg
python predict  #Make a prediction with the network
python test     #Test the prediction made by the network
```

By default, each of these will look in the directory they are called from for a `network.cfg` file. The `-c` flag can be used to specify the path to the config file, if it is in another directory. If it is in a folder within `convnet/networks/`, then the `-n` flag can be used to specify the folder that contains the config file. Other options can be found with `--help`. 