Lesymap needs only 1-2 minutes to install. However, it relies on the ANTsR neuroimaging suite, which takes longer.

## METHOD 1: Use devtools to install everything without leaving R:
```
# Step 1: get the devtools package
install.packages('devtools', repos='http://cloud.r-project.org/')
# Step 2: ask devtools to install everything else
devtools::install_github('dorianps/LESYMAP', dependencies = c("Depends", "Imports", "LinkingTo", "Suggests"))
```
*****  
## METHOD 2: Install required packages and LESYMAP from command line:
First install the dependencies in R:
```
mylist = c("graphics", "grDevices", "magic", "magrittr", "misc3d", "pixmap", "psych", "rsvd", "stats", "utils", "xgboost")
install.packages(mylist)
```
Then install ANTsR and LESYMAP in command line:
```
sudo apt-get -y install git # Ubuntu command
sudo apt-get -y install cmake # Ubuntu command
git clone https://github.com/stnava/ITKR.git
git clone https://github.com/stnava/ANTsRCore.git
git clone https://github.com/stnava/ANTsR.git
git clone https://github.com/dorianps/LESYMAP.git
sudo R CMD INSTALL ITKR
sudo R CMD INSTALL ANTsRCore
sudo R CMD INSTALL ANTsR
sudo R CMD INSTALL LESYMAP
```
*****  

## METHOD 3: Independent installations:
First install ANTsR following the instructions on [the official page](https://github.com/stnava/ANTsR).  
Then install LESYMAP within R:
```
devtools::install_github('dorianps/LESYMAP')
```
or in command line:
```
git clone https://github.com/dorianps/LESYMAP.git
sudo R CMD INSTALL LESYMAP
```
*****   
*****   
*****   
## Installation frustrations
I am aware that you probably just want to try the package, and those failures during installation are discouraging. Unfortunately, there is no way around. R is a powerful language with thousands of packages available. With power comes responsibility. Packages form a dependency structure, and if one is missing the entire structure may required may fall short. Here are e few errors I have noticed from installations in Linux:

#### Installation on a "virgin" Ubuntu machine (WSL).
In this case the the libcurl library was missing, and R better be the most recent one. Here is the code:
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

#### Devtools 'trimws' error
If your R version is below 3.2, devtools might produce an error about missing function `trimws`. This is because the developers have updated the devtools package for R 3.2 and above, and the for some reason is still being installed on earlier versions. The only workaround I know is to use R 3.2 and above


#### Simply sourcing the files.
The LESYMAP package is nothing but a bunch of files that are included in R when you load the package. This means you can conceptually source the files yourself. You can do this with the code below to get some basic functionality, but LESYMAP will still require the ANTsR package, and may not work:
```
# Step 1: download the package from github and unzip it.
# Step 2: source all R files
for (myf in Sys.glob('/path/to/LESYMAP/R/*.R')) source(myf) # sourcing R file
for (myf in Sys.glob('/path/to/LESYMAP/src/LESYMAP/*.cpp')) Rcpp::sourceCpp(myf) # compiling C++ files
```

*****  

If nothing of these work, you should look online for the specific error produced and try to fix it. You can also post an issue [here](https://github.com/dorianps/LESYMAP/issues), or on the [ANTsR issues page](https://github.com/stnava/ANTsR/issues).