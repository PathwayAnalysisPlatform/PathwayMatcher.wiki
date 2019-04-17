We provide a set of examples for each type of omics data that can be processed by __PathwayMatcher__:

* [Genetic Variants](#genetic-variants)
* [Genes](#genes)
* [Peptides](#peptides)
* [Proteins](#proteins)
* [Proteoforms](#proteoforms)

# Genetic Variants

Single-nucleotide polymorphisms (SNP) represented with the RsId identifiers defined in [dbSNP](https://www.ncbi.nlm.nih.gov/projects/SNP/)<sup>[\[1\]](#references)</sup> were obtained from the [GIANT (Genetic Investigation of ANthropometric Traits)](http://portals.broadinstitute.org/collaboration/giant/index.php/Main_Page) consortium. BMI Data association results for Models Adjusting for Smoking Status as obtained [here](http://portals.broadinstitute.org/collaboration/giant/index.php/GIANT_consortium_data_files) were downloaded and matched to pathways using __PathwayMatcher__. The results allows categorizing variants at the exome wide scale according to possible effects in pathways. 

![](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/blob/master/figures/wiki/mhs.gif)
*Manhattan plot of the association results with the markers matched to a specific top level pathway in blue.*

It is therefore possible to inspect association results focusing on specific top-level pathways, related to major biological functions.
![](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/blob/master/figures/wiki/qqs.gif)
*QQ plot of the association results with markers segregated according to possible effect on top level pathways in blue.*

The multiple levels of the pathway database allow zooming in on specific functions and reactions.

![](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/blob/master/figures/wiki/mh.png)
*Manhattan plot of the association results with markers possibly affecting the __Signal Transduction__ pathway in blue and within this top level pathway, markers possibly affecting __cAMP signalling__ in red.*

* The illustrations can be reproduced using the *BMI* dataset below. Other examples are available as obtained from [DisGeNET](http://www.disgenet.org/web/DisGeNET/menu/home)<sup>[\[1\]](#references)</sup>, using the [curated variant-disease association list](http://www.disgenet.org/web/DisGeNET/menu/downloads#vdascurated):
  * [BMI](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/GeneticVariants/RsId/CysticFibrosis.txt)
  * [Cystic fibrosis](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/GeneticVariants/RsId/CysticFibrosis.txt)
   * [Diabetes](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/GeneticVariants/RsId/Diabetes.txt)
  * [Diabetes in the Youth](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/GeneticVariants/RsId/DiabetesInYouth.txt)
  * [Huntington disease](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/GeneticVariants/RsId/HuntingtonsDisease.txt)
  * [Hypoglycemia](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/GeneticVariants/RsId/Hypoglycemia.txt)
  * [Ulcerative colitis](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/GeneticVariants/RsId/UlcerativeColitis.txt)

# Genes
* [Cystic fibrosis](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Genes/CysticFibrosis.txt)
* [Diabetes](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Genes/Diabetes.txt)
* [Diabetes in the Youth](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Genes/DiabetesInYouth.txt)
* [Huntington disease](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Genes/HuntingtonsDisease.txt)
* [Hypoglycemia](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Genes/Hypoglycemia.txt)
* [Ulcerative colitis](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Genes/UlcerativeColitis.txt)

# Peptides

* [Insulin related signaling peptides](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Peptides/insulinRelatedSignalPeptides.txt)

# Proteins

* [Cystic fibrosis](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Proteins/UniProt/CysticFibrosis.txt)
* [Diabetes](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Proteins/UniProt/Diabetes.txt)
* [Diabetes in the Youth](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Proteins/UniProt/DiabetesInYouth.txt)
* [Huntington disease](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Proteins/UniProt/HuntingtonsDisease.txt)
* [Hypoglycemia](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Proteins/UniProt/Hypoglycemia.txt)
* [Ulcerative colitis](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Proteins/UniProt/UlcerativeColitis.txt)

# Proteoforms
* [Cystic fibrosis](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Proteoforms/Simple/CysticFibrosis.txt)
* [Insulin](https://media.githubusercontent.com/media/PathwayAnalysisPlatform/PathwayMatcher/master/src/test/resources/Proteoforms/Simple/Insulin.txt)

# References
\[1\] [dbSNP](https://www.ncbi.nlm.nih.gov/projects/SNP/) <br>
\[2\] [Janet Piñero, Àlex Bravo, Núria Queralt-Rosinach, Alba Gutiérrez-Sacristán, Jordi Deu-Pons, Emilio Centeno, Javier García-García, Ferran Sanz, Laura I. Furlong; DisGeNET: a comprehensive platform integrating information on human disease-associated genes and variants, Nucleic Acids Research, Volume 45, Issue D1, 4 January 2017, Pages D833–D839](https://doi.org/10.1093/nar/gkw943) <br>
\[3\] [VCF v4.3](http://samtools.github.io/hts-specs/VCFv4.3.pdf)
