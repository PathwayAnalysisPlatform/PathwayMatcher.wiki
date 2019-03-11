The output of PathwayMatcher is composed of two files, the Reaction and Pathway search result and the over representation analysis of the pathways matched.

Additionally, PathwayMatcher allows the user to generate a [protein connection graph](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/wiki/Protein-connection-graph).

# Search

Tab separated file with the list of reactions and pathways related to the input data. The columns are:

* __UNIPROT__: The uniprot accession number of the protein associated to the input. Note that the proteins reported in this column are not explicitly given in the input, and can also be implied by the peptides the genetic variants affecting the protein after transcription and translation.
* __REACTION_STID__: Reaction stable identifier
* __REACTION_DISPLAY_NAME__: Reaction name
* __PATHWAY_STID__: Pathway stable identifier
* __PATHWAY_DISPLAY_NAME__: Pathway name
* __TOP_LEVEL_PATHWAY_STID__: Top level pathway stable identifier
* __TOP_LEVEL_PATHWAY_DISPLAY_NAME__: Top level pathway name

For the Genes, Genetic variants, Ensembl and proteoforms an extra column is added with the respective name:
* __GENE__
* __ENSEMBL__
* __RSID__
* __Proteoform__: The set of post-translational modifications with their PSI-MOD type and coordinate.

In case the command line argument "-tlp" is not used, then the last two columns about top level pathways are not shown.

# Analysis

A csv file with the statistical analysis results of each of the hit pathways. Each row entry of the file corresponds to a pathway containing at least one participant entity of the input. It contains the following columns: 

* __Pathway StId__: The Reactome stable unique identifier.
* __Pathway Name__: The name of the pathway in Reactome.
* __# Entities Found__: The number of entities (proteins or proteoforms) found as participants in the pathway.
* __# Entities Total__: The total number of entities participating in the pathway.
* __Entities Ratio__: The quotient of the number entities found divided by the total number of entities in the pathway.
* __Entities P-Value__: The probability of finding that number of entities given that the selection of entities in the input would be completely random and each protein was selected independently.
* __Significant__: If the p-Value is less than or equal to 0.05
* __Entities FDR__: The false discovery rate
* __# Reactions Found__: The number of reactions in the pathway with a participating entity of the input.
* __# Reactions Total__: The total number of reactions in the pathway.
* __Reactions Ratio__: The quotient of the number of reactions found divided by the total number of reactions in the pathway.
* __Entities Found__: The UniProt accession numbers of the entities found in the pathway.
* __Reactions Found__: The Reactome stable identifiers of the reactions with participating entities found in the pathway.

# Console output

While PathwayMatcher is running it displays messages at the main steps of the process. As for the entities,
it calls them differently depending the stage where they are and the type of input.

### Proteins: UniProt

* Input: accessions in the input that follow the UniProt accession format description
* Matched: accessions in the input that appear in the database
* Hit: accessions matched that participate in at least one reaction
* Vertices: 

### Proteoforms

* Input: proteoforms in the input file that follow the [SIMPLE format for proteoforms](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/tree/master/figures/wiki/proteoform_simple_format.png)
* Matched: proteoforms in the input which had an equivalent proteoform in the database 
* Hit: proteoforms matched that participate in at least a reaction
* Vertices:

# Proteins Connection Graph

[Protein connection graph](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/wiki/Protein-connection-graph) represents the relations of proteins in the Reactome database according to the data model. 

*See [this page](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/wiki/Protein-connection-graph) for more information.*

