## Extend a set of microRNAs with regulatory information
_Created with Cytoscape 3.6.1 and CyTargetlinker 4.1.0_

In this tutorial a step-by-step explanation is given on how to extend a list of microRNAs with predicted and validated microRNA-target interactions (MTIs) from different databases.

***

### Step 1 - Import a set of microRNAs in Cytoscape
First you will need to create a biological network in Cytoscape containing your microRNAs of interest. The datafile should contain at least two columns, (i) the microRNA name and (ii) the corresponding miRBase accession number. 

An example datafile, in which two microRNAs known to be involved in obesity are listed, can be found [here](https://github.com/CyTargetLinker/cytargetlinker-tutorials/raw/master/data/microRNAs.xlsx). 

Open the datafile containing the microRNAs in Cytoscape via **File -> Import -> Network -> File**. The default settings, should already recognize the source node and a node attribute column (see Figure 1). After clicking "OK", you will receive the following warning: "No edges will be created in the network; the source column is not selected. Do you want to continue?". Click "Yes".

![](https://github.com/CyTargetLinker/cytargetlinker-tutorials/blob/master/data/tutorial1_1.png)

