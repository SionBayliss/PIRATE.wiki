PIRATE was developed and tested on Ubuntu 14.04 and 16.04. It has a number or required and optional dependencies that are simple to install. More options for installation on other systems and package managers is planned 

### Conda
Installing PIRATE using conda is currently only available for Linux 16.04.
```
conda install -c sionbayliss pirate 

# optional dependencies for plotting
conda install r==3.4.1 r-ggplot2==2.2.1 r-dplyr==0.7.0 bioconductor-ggtree==1.8.2 r-phangorn==2.2.0
```
### Ubuntu 14.04/16.04

PIRATE dependencies:
```
sudo apt-get install cpanminus cd-hit ncbi-blast+ mcl parallel mafft fasttree
sudo cpanm Bio::Perl
# [optional] diamond will need to be installed manually and added to path.
```
Installing PIRATE:
```
# clone repository
git clone "https://github.com/SionBayliss/PIRATE.git"

#  edit the line below and add it to the .bashrc file or run from the installation folder.
export PATH=$PATH:/path/to/PIRATE/bin/ 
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