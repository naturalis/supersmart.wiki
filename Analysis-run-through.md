A typical SUPERSMART run consists at least of the steps described on this page, in the order in which they are given here. The examples, such as for the [primate](https://github.com/naturalis/supersmart/blob/master/examples/primates/workflow.sh) and the [piperaceae](https://github.com/naturalis/supersmart/blob/master/examples/piperaceae/workflow.sh) follow these same steps.

## `smrt taxize -i <filename>` _or_ `smrt taxize -r <taxon>`

This step takes either a text file with a list of species names, or a higher taxon name provided as a command line argument, and performs taxonomic name resolution. The result is a tab separated spreadsheet where each row represents a species that has been resolved, and the columns give the higher taxa (genus, family, etc.) for this species. To run taxize on a file, do as follows:

    smrt taxize -i <filename>

where `<filename>` is the name of a text file that has on each line a species name to resolve. To run taxize on a higher taxon, do as follows:

    smrt taxize -r <taxon>

where `<taxon>` is a higher taxon name, such as _Primates_. Optionally, the following other arguments can be provided:

- `-o <outfile>`, to specify a different name for the output spreadsheet. The default is `species.tsv`.
- `-e <rank>`, to specify to which taxonomic rank to expand the higher taxon. Typically the default, i.e. `species`, works best. In any case it has to be a taxonomic rank that is actually used by NCBI to annotate individual sequences with, so this could be below species level (e.g. a subspecies) but not above it.

## `smrt classify`

This step creates a Newick tree file that represents the taxonomy for the species spreadsheet. As such, this tree file will have many polytomies (e.g. if more than two genera are in the same family), no branch lengths, and many unbranched internal nodes (e.g. for a monotypic genus there would be a nesting where the genus node has only a single child). This tree is used to generate starting trees. Optionally, the following arguments are available:

- `-i <infile>`, to specify a different name for the species spreadsheet. Default is `species.tsv`.
- `-o <outfile>`, to specify a different name for the output tree file. Default is `classification-tree.dnd`.

## `smrt align`

This step selects and aligns all [phylota](http://phylota.net) clusters that are relevant for the input species. During this step, many FASTA files are produced, as well as an index file called `aligned.txt`. The FASTA files are named after the phylota cluster they are based on, so the name consists of `<seed gi>-<MRCA taxon ID>-<cluster ID>-<cluster type>.fa`. Optionally, the following arguments are available:

- `-i <infile>`, to specify a different name for the species spreadsheet. Default is `species.tsv`.
- `-o <outfile>`, to specify a different name for the output index file. Default is `aligned.txt`.

## `smrt orthologize`

The alignments from the previous step consists of sets of sequences that have been clustered up to a certain higher taxonomic level (e.g. a genus or a family). It is of course possible that the same marker has been sequenced more broadly (e.g. among multiple genera or families). This step therefore assess which alignments from the previous step are orthologous with one another, and merges them. The result consists of many FASTA files, each named `clusterXXX.fa` (where XXX is a unique integer), and an index file that lists all the created FASTA files called `merged.txt`. Optionally, the following arguments are available:

- `-i <infile>`, to specify the location of the index file from the previous step. Default is `aligned.txt`.
- `-o <outfile>`, to specify the location of the output index file. Default is `merged.txt`.

