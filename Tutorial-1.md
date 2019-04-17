## Extend a set of microRNAs with regulatory information
_Created with Cytoscape 3.6.1 and CyTargetlinker 4.1.0_

In this tutorial a step-by-step explanation is given on how to extend a list of microRNAs with predicted and validated microRNA-target interactions (MTIs) from different databases.

***

### Step 1 - Import a set of microRNAs in Cytoscape
First you will need to create a biological network in Cytoscape containing your microRNAs of interest. The datafile should contain at least two columns, (i) the microRNA name and (ii) the corresponding miRBase accession number. 

An example datafile, in which two microRNAs known to be involved in obesity are listed, can be found [here](https://github.com/CyTargetLinker/cytargetlinker-tutorials/raw/master/data/microRNAs.xlsx). 

Open the datafile containing the microRNAs in Cytoscape via **File -> Import -> Network -> File**. The default settings, should already recognize the source node and a node attribute column (see below). After clicking "OK", you will receive the following warning: "No edges will be created in the network; the source column is not selected. Do you want to continue?". Click "Yes".

![](https://github.com/CyTargetLinker/cytargetlinker-tutorials/blob/master/data/tutorial1_1.png)

The resulting biological network contains two microRNA nodes and no edges.

![](https://github.com/CyTargetLinker/cytargetlinker-tutorials/blob/master/data/tutorial1_2.png)

***

### Step 2 - Download microRNA-target interaction link sets
A link set is a network containing additional information and links about nodes in the network. This could be regulatory interactions like microRNA-gene interactions. The networks are stored in XGMML (the eXtensible Graph Markup and Modeling Language) format, which is supported by Cytoscape. Each link set contains interactions consisting of two nodes, source and target, connected through one directed edge. Several link set for different use cases, species and interaction types are [provided](https://github.com/CyTargetLinker/cytargetlinker-tutorials/wiki/link-sets). CyTargetLinker is not limited to the provided link sets. A user can also easily create their own link sets.

Before starting CyTargetLinker you need to download the link sets of interest and store them in a directory. In this example, we will use microRNA-gene interaction link sets from miRTarBase (validated interactions) and TargetScan (predicted interactions). Download the latest human link sets for both databases from [here]((https://github.com/CyTargetLinker/cytargetlinker-tutorials/wiki/link-sets)). In this tutorial, I used miRTarBase version 7.0 and TargetScan version 7.2. After downloading the two link set, unzip the files in a new directory.

***

### Step 3 - Extend network in Cytoscape
Install the CyTargetLinker app via the app manager (**Apps -> App manager**).


