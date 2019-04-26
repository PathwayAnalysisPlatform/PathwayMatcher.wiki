__PathwayMatcher__ allows the user to generate a connection graph as an additional output when executing the pathway search and analysis. The graph can use genes, proteins or proteoforms as vertices, with the command line arguments __-gg__, __-gu__ and __-gp__ respectively.

## Graph Definition

The connection graph is defined by a set of vertices and edges, where vertices represent genes, proteins or proteoforms.
The edges represent connections/relations between proteins according to the data model in the Reactome database. <br>

Proteins are referenced only by their UniProt<sup>[\[1\]](#references)</sup> accession. Genes follow the [HUGO gene nomenclature](https://www.genenames.org/)<sup>[\[2\]](#references)</sup>. The proteoforms follow the Simple format explained [here](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/wiki/Input#proteoforms).<br>

There is an connection between two proteins when:

* (Protein1)--(Complex)--(Protein2): Both are components of the same complex.
* (Protein1)--(Reaction)--(Protein2): Both participate in the same reaction.
* (Protein1)--(Set)--(Protein2): Both are members of the same entity set.

This connections are undirected, they have no direction; the two proteins are just related to each other. <br>
<p>
Proteins can participate with multiple roles in a chemical reaction: 

* input (reactant)
* output (product)
* catalyst
* regulator

Proteins participate independently or as components of a complex or entity set:

* (Reaction)--(Protein)
* (Reaction)--(Complex)--(Protein)
* (Reaction)--(Complex)--(Complex)--(Protein)
* (Reaction)--(Set)--(Protein)
* (Reaction)--(Set)--(Set)--(Protein)
* (Reaction)--(Complex)--(Set)--(Protein)
* (Reaction)--(Complex)--(Set)--(Set)--(Complex)--(Protein)
* ...
</p>

For the genes and proteoforms, the connections function in a similar way, replacing the protein by the respective gene or proteoform.

<p>
Finally, there are two types of edges: internal and external.

* Internal edges are connections between proteins of the input list. 
* External edges are connections between a protein in the input list and a protein not in the input list.
</p>

## Graph representation

The graph is defined in three files _vertices.tsv_, _internalEdges.tsv_ and _externalEdges.tsv_. The format chosen to represent these graphs is compatible with the [iGraph System](https://link.springer.com/chapter/10.1007/11795018_25) notation <sup>[\[3\]](#references)</sup> for graphs.
By default, they are saved in the same directory where __PathwayMatcher__ is located. To save them in a different directory use the command line argument __-o__.

### Vertices file

A tab separated file (.tsv) with two columns, one vertex (protein) each row:

* __id__: Uniprot accession of the protein
* __name__: Colloquial name of the protein

Example:
~~~~
id	 name
P35070	 Probetacellulin
P21359	 Neurofibromin
Q8IV61	 Ras guanyl-releasing protein 3
~~~~

### Edges files

Tab separated files (.tsv) with 6 columns, one edge (connection) each row:

* __id1__: UniProt accession of one protein in the connection
* __id2__: UniProt accession of the second protein in the connection
* __type__: Where the two proteins meet (Complex or Reaction)
* __container_id__: Id of the complex or reaction
* __role1__: Role of the first protein in the connection
* __role2__: Role of the second protein in the connection

Example:
~~~~
id1	 id2	 type	  container_id   role1	 role2
P27361	 P28482  Reaction R-HSA-5675373  input	 output
P27361	 P28562	 Reaction R-HSA-5675373  input	 catalyst
P27361	 P28562  Reaction R-HSA-5675373  output	 catalyst
O43524	 P84022	 Complex  R-HSA-1535906	component component
~~~~

# Visualization and follow-up analysis

The interaction networks produced by PathwayMatcher can be easily processed using Cytoscape<sup>[\[4\]](#references)</sup> to perform further analysis. Here we provide suggestions of useful tutorials for this purpose:
* [Load the network](https://cytoscape.github.io/cytoscape-tutorials/protocols/importing-data-from-tables/#/)
* [Selecting hub nodes](https://cytoscape.github.io/cytoscape-tutorials/protocols/filtering-by-selection/#/)
* [Selecting subnetworks](http://manual.cytoscape.org/en/stable/Finding_and_Filtering_Nodes_and_Edges.html#finding-and-filtering-nodes-and-edges)
* [Creating subnetworks](https://cytoscape.org/cytoscape-tutorials/protocols/filtering-by-selection/#/4)
* [Applying layouts](https://cytoscape.github.io/cytoscape-tutorials/protocols/network-layout/#/)
* [Setting styles](https://cytoscape.github.io/cytoscape-tutorials/protocols/mapping-data/#/)
* [Saving results](https://cytoscape.org/cytoscape-tutorials/protocols/tour-of-cytoscape/#/7)

The networks can be also processed programmatically, _e.g._ using [igraph](https://igraph.org/). Examples of handling and plotting in the [R programming language](https://www.r-project.org/) are available in the scripts we used to generate the figures of the publication [here](https://github.com/PathwayAnalysisPlatform/PathwayMatcher_Publication/tree/master/R).

# References

\[1\] [UniProt: the universal protein knowledgebase. Nucleic Acids Res. 45: D158-D169 (2017)](http://dx.doi.org/doi:10.1093/nar/gkw1099) <br>
\[2\] [HUGO gene nomenclature](https://www.genenames.org/) <br>
\[3\] [Ferres L., Parush A., Li Z., Oppacher Y., Lindgaard G. (2006) Representing and Querying Line Graphs in Natural Language: The iGraph System. In: Butz A., Fisher B., Krüger A., Olivier P. (eds) Smart Graphics. SG 2006. Lecture Notes in Computer Science, vol 4073. Springer, Berlin, Heidelberg](https://doi.org/10.1007/11795018_25) <br>
\[4\] [Shannon P, Markiel A, Ozier O, Baliga NS, Wang JT, Ramage D, Amin N, Schwikowski B, Ideker T. Cytoscape: a software environment for integrated models of biomolecular interaction networks. Genome Research 2003 Nov; 13(11):2498-504](https://www.ncbi.nlm.nih.gov/pubmed/14597658)
