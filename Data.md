The package includes the following data:  
  
* **Lesions:** 131 real lesion maps in Nifti format (courtesy of the Moss Rehabilitation Institute, thanks to Myrna Schwartz, Laurel Buxbaum, Erica Middleton). Lesions are derived either from MRI or from CT through manual segmentation under the supervision of a neurologist with 30 years of experience (H. Branch Coslett)
* **Behavior:** a vector of 131 simulated behavioral scores. These scores are not real, they are simulated from area 101 of the parcellation template. 
* **Template:** the ch2 template which can be used to overlay the results.
* **Parcellation:** 403 functional areas and white matter tracts, created by combining three different atlases.
  
  
  
### Data location
Paste the following lines to find the data folder on your computer:
```
dirname( system.file(file.path('extdata','lesions'), 
'Subject_001.nii.gz', package='LESYMAP') )
```