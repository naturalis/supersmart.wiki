This step-by-step tutorial shows how to use the commands of the SUPERSMART pipeline to obtain a species tree for the family of the cats, *Felidae*. The cat example aims to provide an easy working example mostly with the pipeline's default parameters. More detail about the options of the available commands can be found [here](https://github.com/naturalis/supersmart/wiki/Analysis-run-through).
A script containing all commands for the entire analysis can be found [here](https://github.com/naturalis/supersmart/blob/master/examples/cats/workflow.sh).

Before we start the first step of the pipeline, it is best to create a directory where all intermediate files are stored:

`mkdir felidae` 

and change into it

`cd felidae`

## Step 1: obtain a taxa table with `smrt taxize`
To get a taxa table for the *Felidae* family without knowing its species, it is possible to search the database for all members of the *Felidae*. Further, it is advisable to use an outgroup in order to get the right basal topology in the tree. The Hyena family *Hyaenidae* is a good candidate as an outgroup, since it only contains a few species. Also, there exist a large amount of sequencing data for the Hyenas.

The taxa table is obtained by using the `-r` argument to specify the two families:

`smrt taxize -r Felidae,Hyaenidae -b`

The `-b` argument lets SUPERSMART ignore non-binomial taxon names such as `Felis sp. NG192`. 
By default, the output taxa table is written to the file `species.tsv`. The taxa table is simply a tab-separated file [see here](https://github.com/naturalis/supersmart/blob/master/examples/cats/species.tsv) and can be opened with e.g. Microsoft excel. It lists all taxon names and the taxon identifier for all taxonomic ranks in the NCBI taxonomy (`NA` if a rank is not specified for a taxon).



  