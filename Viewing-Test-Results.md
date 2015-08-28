The best way to view the results of one or more network predictions and tests is to call ViewResults from the Ipython console.
```python
In [1]: from viewresults import ViewResults

In [2]: res = ViewResults(directory = 'networks/')
```
`directory` can be the absolute or relative path to the directory containing multiple network folders. The results of a single network within the `networks/` folder can be loaded by calling `ViewResults` with the `network = '<network_name>'` inside the parentheses instead.

The function `ViewResults` returns an instance of the Analyzer class, which allows visualization of learning curves, affinity graphs, and performance metrics.
```python
In [3]: res.learning('MSE') #Plots learning curves associated with given cost function
 ...
In [4]: res.performance() #Plots test performance for all loaded networks
 ...
In [5]: res.display('conv-8.25.5') #Displays predictions made by specified network
```
Different learning curves associated with different cost functions can be displayed by entering the name of the cost function into `Analyzer.learning()` - `rand` for rand index, `MSE` for mean-square-error, `class` for binary-classification.

By default, `Analyzer.performance()` shows all available test results. To view the results from a particular set of networks, give the function a list of network-colour pairs. The results of each specified network will be plotted in its colour. This also works for plotting learning curves.

`Analyzer.display` shows the predictions made by a network, along with the target affinities and the raw image corresponding to that prediction. The predictions for different networks can be brought up by entering the name of the network into the function.
