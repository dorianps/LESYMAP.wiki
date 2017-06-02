Lesymap is a small package that needs only 1-2 minutes to install. However, it relies on the ANTsR neuroimaging suite, which takes longer to install.

## Standard installation approach (within R):
```
# Step 1: get the devtools package
install.packages('devtools')
# Step 2: ask devtools to install everything else
devtools::install_github('dorianps/LESYMAP', dependencies = c("Depends", "Imports", "LinkingTo", "Suggests"))
```
*****  
## Command line approach (in bash):
```
sudo apt-get -y install git
sudo apt-get -y install cmake
git clone https://github.com/stnava/ITKR.git
git clone https://github.com/stnava/ANTsRCore.git
git clone https://github.com/stnava/ANTsR.git
git clone https://github.com/dorianps/LESYMAP.git
sudo R CMD INSTALL ITKR
sudo R CMD INSTALL ANTsRCore
sudo R CMD INSTALL ANTsR
sudo R CMD INSTALL LESYMAP
```
Chances are that you are missing one or more of the packages required by ANTsR. If that's the case you can install them manually with `install.package('packagename')`. This is the list of packages currently required by ANTsR:
>  methods, ANTsRCore (>= 0.2), graphics, grDevices, magic, magrittr, psych, rsvd, stats, utils, xgboost
*****  


