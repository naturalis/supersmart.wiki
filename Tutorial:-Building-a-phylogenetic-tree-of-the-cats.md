This step-by-step tutorial shows how to use the commands of the SUPERSMART pipeline to obtain a species tree for the family of the cats, *Felidae*. A script containing all commands for the entire analysis can be found [here](https://github.com/naturalis/supersmart/blob/master/examples/cats/workflow.sh).

Before we start the first step of the pipeline, it is best to create a directory where all intermediate files are stored:

`mkdir felidae` 

and change into it

`cd felidae`

## Step 1: obtain a taxa table with `smrt taxize`
To get a taxa table for the *Felidae* family, one can either supply a list of taxon names or alternatively search the database for all species in the family. We will do the latter. Also, it is advisable to use an outgroup in order to get the right basal topology in the tree. 