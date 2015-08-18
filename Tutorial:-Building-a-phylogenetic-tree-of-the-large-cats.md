This step-by-step tutorial shows how to use the commands of the SUPERSMART pipeline to obtain a species tree for the subfamily of the large cats, *Pantherinae*. The example aims to provide an easy walk-through showing the in- and output of each pipeline step. This is done mostly with the pipeline's default parameters. A more detailed description of the available commands can be found [here](https://github.com/naturalis/supersmart/wiki/Analysis-run-through).

A script containing all commands for the example shown here can be found [here](https://github.com/naturalis/supersmart/blob/master/examples/pantherinae/workflow.sh).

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
The list of taxon names retrieved with [smrt taxize](#Step 1) is the only input necessary to get alignments for all species:

`smrt align` --infile species.tsv

After the command finished, dozens of alignment files in FASTA format are written into the working directory. Another output of the command is a file simply listing all alignment files that were written, by default called `aligned.txt`.

## Step 3: Making orthologous sequence clusters: `smrt orthologize`
The alignments obtained with [smrt align](#Step 2) can contain orthologous sequences that are distributed over multiple alignments [see here for more information](https://github.com/naturalis/supersmart/wiki/Analysis-run-through#smrt-orthologize). The following command now merges orthologous sequences into clusters using profile alignment. Input is the output from the previous step:

`smrt orthologize --infile aligned.txt`

Aligned clusters are now written into the working directory (you can see them with e.g. `ls *.fa`). Also a list with all cluster file names is produced, by default named `merged.txt`.

## Step 4: Compiling a supermatrix with representative species: `smrt bbmerge`
For each genus in our species list (`species.tsv`), two representatives are chosen to be included in a genus-level 'backbone' phylogeny. This step compiles the supermatrix in PHYLIP format which will be used for phylogenetic inference. Input is the list of merged alignments from the [previous step](#Step 3) and the taxa file from the [first step](#Step 1).

`smrt bbmerge --alnfile merged.txt --taxafile species.tsv`

The output phylip file can be viewed with e.g. [seaview](http://doua.prabi.fr/software/seaview):

![supermatrix](http://biovel.naturalis.nl/seaview.png "supermatrix")

The supermatrix in this example is rather small, since at most two representatives for each genus are included. Please note that the rows are labeled by the NCBI identifiers of the respective backbone species. 

A second output of `smrt bbmerge` is a tab-separated table of Genbank accessions for all markers used in the supermatrix. An example is shown [here](https://github.com/naturalis/supersmart/blob/master/examples/pantherinae/markers-backbone.tsv).








