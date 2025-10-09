A frequent question when using Zombi is: what rates should I use? Zombi is a parameter-rich model capable of simulating processes very diverse.

We found in [this](https://www.biorxiv.org/content/10.1101/2020.07.15.205187v1#:~:text=A%20rooted%20bacterial%20phylogeny%20provides,the%20nature%20of%20early%20life.&text=To%20circumvent%20these%20limitations%2C%20we,inference%20of%20the%20root1.) study that the best approach to obtain realistic families is a rejection-sampling approach. The steps are:

1. Simulate gene families in Zombi. In the previously cited paper we used the Gm model for being more closely comparable to what we can infer using ALEml undated, but in principle, this strategy could work fine using also genome rates of evolution. We use the parameters found in [here](https://github.com/AADavin/ZOMBI/blob/master/Tutorials/Tutorial2/GenomeParameters.tsv). In order to have many families (a requirement for using this pipeline), we recommend using a very strong rate of origination or running Zombi multiple times.

2. Use ALEml undated (or a similar reconciliation algorithm) to infer the number of events of the dataset that you want to replicate in the simulation, or use the file that we provide in this [folder](https://github.com/AADavin/ZOMBI/blob/master/Tutorials/Tutorial2/Events.tsv). There you can find the events found in ~11000 gene families belonging to Bacteria. We will call this the empirical families.

3. In the simulated dataset, compute the reconciliations between your pruned trees and the extant species tree.

4. Then, for every empirical family, compute the distance to every simulated family, and pick the one with the smallest distance. Set the this selected family apart and repeat until there is one pick for every empirical family.
To compute the distance you can use the euclidean distance between the vectors with the number of events + the size of the families.


In our analysis, we can recover families that seem to match rather well the number of events found in the real datasets:

![](https://github.com/AADavin/Zombi/blob/master/Images/1.Matching.png)



