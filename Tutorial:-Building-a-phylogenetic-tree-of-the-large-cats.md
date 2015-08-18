This step-by-step tutorial shows how to use the commands of the SUPERSMART pipeline to obtain a species tree for the subfamily of the large cats, *Pantherinae*. The example aims to provide an easy walk-through showing the in- and output of each pipeline step. This is done mostly with the pipeline's default parameters. A more detailed description of the available commands can be found [here](https://github.com/naturalis/supersmart/wiki/Analysis-run-through).

A script containing all commands for the example shown here can be found [here](https://github.com/naturalis/supersmart/blob/master/examples/cats/workflow.sh).

Before we start the first step of the pipeline, it is best to create a directory where all intermediate files are stored:

`mkdir pantherinae` 

and change into it

`cd pantherinae`

## Step 1: Obtaining a taxa table with `smrt taxize`
To get a taxa table for the *Pantherinae* subfamily without knowing its species, it is possible to search the database for all members of the *Pantherinae*. Further, it is advisable to use an outgroup in order to get the right basal topology in the tree. The  genus *Lynx* is a good candidate as an outgroup, since it only contains a few species. Also, there exist a large amount of sequencing data for the Lynx.

The taxa table is obtained by using the `-r` argument to specify the two families:

`smrt taxize --root_taxa Pantherinae,Lynx  --binomials_only`

The `--binomials_only` argument lets SUPERSMART ignore non-binomial taxon names such as `Felis sp. NG192`. Note that you can also use the short forms `-r` and `-b` for the arguments `root_taxa` and `binomials_only`, respectively. All possible options for the subcommand can be viewed by issuing `smrt taxize --help`.
By default, the output taxa table is written to the file `species.tsv`. The taxa table is simply a tab-separated file [(see here)](https://github.com/naturalis/supersmart/blob/master/examples/pantherinae/species.tsv) and can be opened with e.g. Microsoft excel. It lists all taxon names and the taxon identifier for all taxonomic ranks in the NCBI taxonomy (`NA` if a rank is not specified for a taxon).

## Step 2: Retrieving and aligning the sequences: `smrt align`
Given the list of taxon names retrieved with [smrt taxize](#Step 1)



  