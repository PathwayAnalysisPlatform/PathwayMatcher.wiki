PathwayMatcher is a java standalone application that interacts with the Reactome pathway database<sup>[\[1\]](#references)</sup>. PathwayMatcher can be used as an [executable jar application](#executable-jar-application) or as a [Docker container](#docker-container)<sup>[\[2\]](#references)</sup>. The reactions and pathways of Reactome are embedded into PathwayMatcher and matching is performed internally. Therefore, there is no need for an external database or web service, keeping the execution local in case of handling sensitive information.

# Bioconda

PathwayMatcher is available in [Bioconda](https://bioconda.github.io/recipes/pathwaymatcher/README.html). Install with:

```bash
conda install -c bioconda pathwaymatcher
```

and update with:

```bash
conda update -c bioconda pathwaymatcher
```

# Galaxy

PathwayMatcher is available as the [*reactome_pathwaymatcher*](https://toolshed.g2.bx.psu.edu/repository?repository_id=6d75f02b86acc421) Galaxy Tool in the [Galaxy Tool Shed](https://toolshed.g2.bx.psu.edu/).

# Executable Jar application
Pathwaymatcher can be executed as a standalone Java application as a command line program. In order to set up follow these steps:
* Make sure java is installed as stated [here](https://www.java.com/en/download/help/version_manual.xml). Java 1.8 is required, 64 bits is recommended.
* Download the latest [release](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/releases) of PathwayMatcher. Once downloaded, simply unzip the folder.
~~~~
java -jar PathwayMatcher-X.Y.Z.jar
~~~~

# Docker Container
* [Install Docker](https://docs.docker.com/engine/installation/).
* Download the PathwayMatcher docker image:
~~~~
docker pull lfhs/pathwaymatcher
~~~~
Continue to [execute PathwayMatcher](https://github.com/PathwayAnalysisPlatform/PathwayMatcher/wiki/Usage). 

# References
\[1\] [Fabregat et al., _BMC Bioinformatics_, 2017](https://www.ncbi.nlm.nih.gov/pubmed/28249561)<br>
\[2\] [Docker](https://www.docker.com/what-docker)<br>