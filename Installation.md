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

## Installation frustrations
I am aware that you probably just want to try the package, and those failures during installation is why you never wanted to become a programmer. Unfortunately, there is no way around. R is a powerful language, with power comes great responsibility. Here are some of the errors I have noticed during installation and how to resolve them:

#### Installation of a "virgin" machine.
When basic libraries are missing in linux things start to fail early. This are the lines that I have used for a complete installation on a fresh Windows Linux Subsystem (Ubuntu) environment:
```
apt-get install libcurl4-openssl-dev

sudo sh -c 'echo "deb http://cran.rstudio.com/bin/linux/ubuntu trusty/" >> /etc/apt/sources.list'
gpg --keyserver keyserver.ubuntu.com --recv-key E084DAB9
gpg -a --export E084DAB9 | sudo apt-key add -
sudo apt-get update
sudo apt-get -y install r-base
sudo apt-get -y install git
sudo apt-get -y install cmake
install.packages('devtools', repos='http://cloud.r-project.org/')
devtools::install_github('dorianps/LESYMAP', dependencies = c("Depends", "Imports", "LinkingTo", "Suggests"))
```

#### Brute force installation.
The LESYMAP package is nothing but a bunch of files that are included in R when you load the package. This means you can conceptually source the files yourself. You can do this for the R files, which will give you basic functionality. But as you know, LESYMAP requires the ANTsR package. Sourcing the files in R has no value, but you can try it anyway:
```
# Step 1: download the package from github and unzip it.
# Step 2: source all R files
for (myf in Sys.glob('/path/to/LESYMAP/R/*.R')) source(myf) # sourcing R file
for (myf in Sys.glob('/path/to/LESYMAP/src/LESYMAP/*.cpp')) Rcpp::sourceCpp(myf) # compiling C++ files
```

*****  

If nothing of these work, you should look online for the specific error produced and try to fix it. Or resign from your job (kidding, of course!). I have limited time to resolve issues that do not pertain to the LESYMAP package itself, but you can still post an issue here on Github, or on the [ANTsR issues page](https://github.com/stnava/ANTsR/issues).