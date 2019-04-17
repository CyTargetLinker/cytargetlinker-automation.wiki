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

Open the CyTargetLinker in Cytoscape via **Apps -> CyTargetLinker -> Extend network**. Thereafter the CyTargetLinker selection panel is displayed.

![](https://github.com/CyTargetLinker/cytargetlinker-tutorials/blob/master/data/tutorial1_4.png)

Seetings:
* Select the user network. This is the biological network you want to extend with regulatory information. Here we select the human microRNAs (‘Sheet 1’ if you haven’t renamed the network yet).
* Select the network attribute. This is the column containing the identifier which is supported by CyTargetLinker. The supported identifiers are listed in overview of the link sets. For the microRNAs we recommend to use the miRBase accession numbers.
* Select the directory containing the species specific link sets which you downloaded in step 2.
* Select the direction of the interaction. The user can decide how he wants to extend the network, i.e., 1) add regulators (interactions from target to source),  2) add targets ( interactions from source to target)  or  3) both (default). Here we add only the targets of the microRNAs.

Click "OK" en thereafter select the link sets containing microRNA-target information from miRTarBase and TargetScan.

![](https://github.com/CyTargetLinker/cytargetlinker-tutorials/blob/master/data/tutorial1_5.png)

The extended network is now visualized in a new Cytoscape network (see below). Go to **Apps -> CyTargetLinker -> Show result panel**. You can now select the extended network and see how many interactions were added from each link set (942 from miRTarBase and 2,997 from TargetScan). The edge color indicates from which link set the interaction was added (red for miRTarBase and blue for TargetScan).

![](https://github.com/CyTargetLinker/cytargetlinker-tutorials/blob/master/data/tutorial1_6.png)

Since the default layout (forced-directed) is not ideal for this specific extended network, you can try other layouts (e.g. the yFiles organic layout as shown below). This gives you a better idea about how many shared targets the two microRNAs have.

![](https://github.com/CyTargetLinker/cytargetlinker-tutorials/blob/master/data/tutorial1_7.png)

***

### Step 4 - Adapt visualization options

At any point can you hide certain link sets by using the "Show/Hide" dropdown box in the results panel. You can also change the edge color used for a specific link set in this panel.

A very useful feature for large networks with multiple link sets containing the same interaction type, you can use the ‘Overlap threshold’ functionality. If you select "2", then you will only see those interactions that are present in at least 2 link sets.
If you try this in the tutorial network, you will only see 454 microRNA-gene relationships (2 edges between each of them – from each database one, see belo). Those interactions are the ones that are present in both databases.

![](https://github.com/CyTargetLinker/cytargetlinker-tutorials/blob/master/data/tutorial1_8.png)
