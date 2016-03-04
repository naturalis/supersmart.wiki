This step-by-step tutorial shows how to use the commands of the SUPERSMART pipeline to obtain a species tree for the subfamily of the large cats, *Pantherinae*. Due to the modest amount of species belonging to the *Pantherinae*, this example workflow can be executed in reasonable on desktop and laptop computers. The example aims to provide an easy walk-through showing the in- and output of each pipeline step. This is done mostly with the pipeline's default parameters. A more detailed description of the available commands can be found [here](https://github.com/naturalis/supersmart/wiki/Analysis-run-through).

A script containing all commands for the example shown here can be found [here](https://github.com/naturalis/supersmart/blob/master/examples/pantherinae/workflow.sh).

Before we start the first step of the pipeline, it is best to create a directory where all intermediate files are stored:

`mkdir pantherinae` 

and change into it

`cd pantherinae`

## Step 1: Obtaining a taxa table with `smrt taxize`
To get a taxa table for the *Pantherinae* subfamily without knowing its species, it is possible to search the database for all members of the *Pantherinae*. Further, it is advisable to use an outgroup in order to get the right basal topology in the tree. The  genus *Lynx* is a good candidate as an outgroup, since it only contains a few species. Also, there exist a large amount of sequencing data for the Lynx.

The taxa table is obtained by using the `-r` argument to specify the two families:

`smrt taxize --root_taxa Pantherinae,Lynx  --binomials_only`

The `--binomials_only` flag lets SUPERSMART ignore non-binomial taxon names such as `Felis sp. NG192`. Note that you can also use the short forms `-r` and `-b` for the arguments `root_taxa` and `binomials_only`, respectively. All possible options for the subcommand can be viewed by issuing `smrt taxize --help`.
By default, the output taxa table is written to the file `species.tsv`. The taxa table is simply a tab-separated file [(see here)](https://github.com/naturalis/supersmart/blob/master/examples/pantherinae/species.tsv) and can be opened with e.g. Microsoft excel. It lists all taxon names and the taxon identifier for all taxonomic ranks in the NCBI taxonomy (`NA` if a rank is not specified for a taxon).

## Step 2: Retrieving and aligning the sequences: `smrt align`
The list of taxon names retrieved with [smrt taxize](#Step 1) is the only input necessary to get alignments for all species:

`smrt align --infile species.tsv`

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

## Step 5: Inferring a genus-level backbone phylogeny: `smrt bbinfer`

Here we build the genus-level tree with Bayesian inference provided by [ExaBayes](http://sco.h-its.org/exelixis/web/software/exabayes/). Input is the supermatrix from [the previous step](#Step 4); we also specify ExaBayes as inference tool:

`smrt bbinfer --supermatrix supermatrix.phy --inferencetool exabayes --cleanup`

The `--cleanup` option removes all intermediate files produced by ExaBayes. 
By default, this subcommand produces a tree file in newick format (by default named `backbone.dnd`) containing the posterior distribution of topologies sampled with `ExaBayes`. The trees can be viewed with e.g. [figtree](http://tree.bio.ed.ac.uk/software/figtree/). Please note that this tree consists of 400 distinct topologies and a `burn-in` fraction is not omitted yet. It is therefore better to investigate the consensus tree [that will be produced in step 8](#Step 8).

## Step 6: Getting the basal topology right: `smrt bbreroot`
Since the trees from the ExaBayes inference are unrooted, this step applies the correct rooting to all backbone topologies in file `backbone.dnd`. In this case, rerooting is straightforward since the Lynx were specified as an outgroup [in the first step](#Step 1). `smrt bbreroot` takes the backbone tree, the taxafile and the name of the outgroup:

`smrt bbreroot --backbone backbone.dnd --taxafile species.tsv --smooth`

The `smooth argument` adjusts the root position such that the taxa on both side of the root are approximately equidistant from the root. By default, a file `backbone-rerooted.dnd` which contains all rerooted trees is produced.

## Step 7: Calibrating the backbone tree: `smrt bbcalibrate`
If there is fossil data available, SUPERSMART offers the possibility to calibrate the backbone tree using a penalized likelihood approach implemented in [treePL](https://github.com/blackrim/treePL). For calibration, a file with fossil calibration points is required that is in a format modeled after the [Proteus database](http://eflower.myspecies.info/proteus). This example uses the fossil file [here](https://github.com/naturalis/supersmart/blob/master/examples/pantherinae/fossils.tsv) which only has a single calibration point constraining the root node.
The subcommand is issued as follows:

`smrt bbcalibrate --tree backbone-rerooted.dnd --supermatrix supermatrix.phy -f fossils.tsv` 

Output is the file `chronogram.dnd` containing all 400 calibrated trees.

## Step 7: Getting the consense backbone tree: `smrt consense`
This command finally summarizes the posterior distribution of tree topologies (or the bootrap trees when using RaXML or ExaML for inference) into one tree. Input is the calibrated tree from the last step:

`smrt consense --infile chronogram.dnd --prob`

The flag `--prob` ensures that posterior support values are written as probabilities and not as fractions. The resulting tree, named `consensus.nex` by default is a single tree in Nexus format with figtree annotations (e.g. nodes are annotated with the posterior values). Shown below is the rerooted, time calibrated backbone genus-level backbone tree with posterior support values: 

![backbone](http://biovel.naturalis.nl/backbone.png "backbone")

## Step 7: Decompose the backbone tree into clades: `smrt bbdecompose`
After building the genus-level backbone, the multi-step inference procedure in SUPERSMART divides the backbone into individual clades that are then inferred independently. 
Inputs are taxa file from step 1, the list of alignments from step 2 and the consensus tree:

`smrt bbdecompose --backbone consensus.nex --alnfile aligned.txt --taxafile species.tsv`

For each clade that the backbone is decomposed into, a new directory is created. In this small example, two clades, representing in- and outgroup, respectively, are extracted into the directories `clade0/` and `clade1/`. The clade directories contain the alignemnts that will be used for inference of the individual clade trees. Also, a `taxa file` named `species.tsv` is created within each clade directory, reporting the species names and identifiers for each clade.

## Step 8: Compile a molecular data set for each clade: `smrt clademerge`
Since each clade is inferred independently, a separate data set of orthologous sequences for each clade is required. Similar to `smrt orthologize`, `smrt clademerge` creates these clusters of orthologous sequences, in each clade directory. For each clade, the sequence clusters are written to a file in `xml` format that will be the input for `*BEAST` in the next step. Further, with `smrt clademerge` it is possible to include additional haplotypes from the original alignments using the `--enrich` flag. By _haplotypes_, we mean different sequences of the same marker for the same species (i.e. different _individuals_). Haplotypes provide valuable information for the divergence time estimation using the coalescence method of `*BEAST`. The following command produces `*BEAST` input files for each clade: 

`smrt clademerge --enrich`

All output files are written into the respective clade directories. Additionaly, tables with marker accessions for the species each clade are produced (e.g. `markers-clade1.tsv` in directory `clade1`).

## Step 9: Inferring trees for all clades: `smrt cladeinfer`
All clade trees are inferred using [*BEAST](http://beast.bio.ed.ac.uk/). Most important parameter is the number of generations that `*BEAST` will sample (parameter `ngens`), such that the algorithm will converge to a valid posterior distribution of output trees. This very much depends on the size of clades and the amount of available data. In the past, we had good results with `--ngens 30000000`. Note that SUPERSMART does not check for convergence of the individual `*BEAST` runs,  please refer to the [*BEAST website](http://beast.bio.ed.ac.uk/) on information on how to do this manually. For demonstrating purposes, we will now inly use 100000 generations, which won't take too long:

`smrt cladeinfer --ngens 100000`

## Step 10: Combining backbone- and clade trees: `smrt cladegraft`
This step finally produces the final dated, species level phylogeny. Input is the backbone consnsus tree:

`smrt cladegraft --backbone consensus.nex`

By issuing this command, a consensus tree for each clade is produced and _grafted_ onto the backbone phylogenies. All clade depth are scaled according to the ages of the exemplar species in the backbone tree, so the result will be also an ultrametric tree.
Output of this subcommand is the file `final.nex` in Figtree/NEXUS format. 

## Further analysis / helper tools
Phylogenetic studies usually require some additional analysis of the phylogeny produced. To this end, SUPERSMART ships with several _helper_ tools for e.g. identifier mapping, format conversion, tree plotting, adding custom sequences to the database, tip pruning, ...
All available `smrt-utils` commands are shown by issuing `smrt-utils --help`.







