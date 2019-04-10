# PathwayMatcher

**PathwayMatcher** is a standalone command line tool to match human biomedical data to pathways. Its advanced mapping functions allow matching multiple types of omics data to the [Reactome](http://www.reactome.org/) database: lists of proteoforms, genetic variants, gene or protein identifiers, and lists of peptides including posttranslational modifications. 

Please note that PathwayMatcher maps the experimental data to pathways in a systematic and unbiased fashion, without filtering, statistics, or biological inference. We recommend that users interpret the results of the matching using the systems biology method that best suits their experiment and biomedical context.



## Publication

PathwayMatcher is described [here](https://doi.org/10.1101/375097), please use this reference to refer to the tool. The scripts used to generate the figures of the manuscript are available [here](https://github.com/PathwayAnalysisPlatform/PathwayMatcher_Publication/tree/master/paper_figures). We welcome comments and questions on our manuscript, please do not hesitate to contact us via the [issue tracker](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/issues).

PathwayMatcher was presented at the ASHG 2017, the corresponding poster can be found [here](https://figshare.com/articles/PathwayMatcher_direct_mapping_of_omics_data_to_the_Reactome_pathway_knowledgebase_ASHG_2017/5491342/1).

## Application structure

PathwayMatcher is composed by four java project modules called: Extractor, Model, Methods and PathwayMatcher. 

![Image with the overall structure of PathwayMatcher.](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/blob/master/figures/wiki/architecture.png)

* [Extractor](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/tree/master/src/main/java/extractor/) is the module to gather the reference data to perform the mapping of omics data to pathways from Varian Effect Predictor<sup>[\[1\]](#references)</sup> and Reactome<sup>[\[2\]](#references)</sup>.
* [Model](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/tree/master/src/main/java/model/) defines the classes to represent the biological entities handled in the analysis process.
* [Methods](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/tree/master/src/main/java/methods/) defines the procedures to search and do pathway analysis.
* [PathwayMatcher](https://github.com/PathwayAnalysisPlatform/PathwayMatcher) is the main module with the executable java class to perform the whole process. It employs the other three modules to search and analyise the data.

# References
\[1\] [McLaren, W. et al. The Ensembl Variant Effect Predictor. Genome Biology 17, 122, doi:10.1186/s13059-016-0974-4 (2016).
](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0974-4)<br>
\[2\] [Fabregat, A. et al. The Reactome Pathway Knowledgebase. Nucleic acids research 46, D649-d655, doi:10.1093/nar/gkx1132 (2018).](https://academic-oup-com.pva.uib.no/nar/article/46/D1/D649/4626770)<br>



