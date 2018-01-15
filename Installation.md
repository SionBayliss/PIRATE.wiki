### Installation

PIRATE was developed and tested on Ubuntu 14.04 and 16.04. It has a number or required and optional dependencies that are simple to install. More options for installation on other systems and package managers is planned 

## Ubuntu 14.04/16.04

PIRATE dependencies:
```
sudo apt-get install cd-hit ncbi-blast+ mcl parallel mafft fasttree
```
or install dependencies via conda:
```
conda install -c bioconda cd-hit blast mcl parallel mafft fasttree perl-bioperl 
```  
Installing PIRATE:
```
# clone repository
git clone "https://github.com/SionBayliss/PIRATE.git"

# add bin to .bashrc
echo "./PIRATE/bin/ >> ~/.bashrc" 

```
R is used to prepare optional output figures. Update R before installing:
```Rscript
# In R:

# ggtree
source("https://bioconductor.org/biocLite.R")
biocLite("ggtree")

## ggplot2
install.packages("ggplot2")

# dplyr 
install.packages("dplyr")
```