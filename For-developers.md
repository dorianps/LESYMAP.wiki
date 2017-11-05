The LESYMAP package can benefit from the contribution of other developers. You can write your own functions, integrate them in LESYMAP, and push your changes in Github. If you have never written an R function before, you may need to form an idea of what is a function first. Maybe [this page](https://www.statmethods.net/management/userfunctions.html) can help you learn about R functions.  
  
The following paragraphs explain how the LESYMAP package is organized, so you can integrate your code easily.  
  
#### The LESYMAP structure
All LESYMAP functions can be classified in three main components.
1. **The `lesymap.R` file.**  
This is the generic input-output function that takes your data, runs appropriate checks, transforms the images into a matrix of voxels, submits the matrix and behavioral scores to one of the `lsm_*` functions, and puts back the results in images. `lesymap.R` is the central interface of the user with the software, and is the central point that uses most tools in in LESYMAP. The output of `lesymap.R` is a list with an added attribute `lesymap`, which marks it a special type of object that some functions can recognize. In practice, though, is just a simple list object that contains all the outputs and the details of your analysis.  
Typically you will not need to edit or change `lesymap.R` itself, unless you notice a bug that you know how to fix.
  
2. **The `lsm_*.R` files**  
These are the statistical engines of LESYMAP. Typically, each `lsm_*` function takes a matrix of voxels (often called `lesmat` in the code) and a vector of behavioral scores, and performs a specific analysis. The output of `lsm_*` is a list that contains at least two vectors: `statistic` (the score) and `pvalue` (the probability). Normally, these vectors are passed back to `lesymap.R`, which simply puts them projects them back into images. The output of `lsm_*` functions may contain other objects, like `zscore`, `FWEthreshold`, etc. It can also contain a single character note, like `output$MyNote = 'The function did not converge'`. Most of these additional objects will be saved in the text file when you have the LESYMAP output.  
If you want to add a new type of analysis in LESYMAP, you can create a new `lsm_*` function (e.g., `lsm_SVR`), which takes the voxel matrix and behavioral score(s) and returns back a list with `statistic` and `pvalue`. Your method may not produce p-values, but you still have to return a `pvalue` vector (with whatever values). This is perfectly fine as some of the existing `lsm_*` functions actually return dummy p-values (see `lsm_sccan`).
The vectors returned by `lsm_*` functions (i.e., `statistic`, `pvalue`, etc.) must be of the same length as the number of columns in the voxel matrix, because each voxel must have an entry to put back in the image.  
The existing `lsm_*` functions are not necessarily self-standing, they often rely on other functions that actually perform the analysis. For example `lsm_regresfast` calls internally `regresfast`, which is the fast C++ compiled analysis engine. Wrapping C++ functions with a `lsm_*` function is necessary because there are several checks and post-processing steps which are better off performed in R than in C++.  
Important, the `lsm_*` functions contain several arguments that you will not see listed as options in the main `lesymap` function. However, you can pass those arguments directly to lesymap, and lesymap will pass it to the `lsm_*` function. For example: `lesymap(lesions, behavior, method='regresfast', covariates=cbind(age,gender))`. In this above example `covariates` is not a lesymap argument, but you can still use it, and lesymap will pass it on to `lsm_regresfast`.  
  
3. **The helper functions.**  
LESYMAP contains other functions that are not essential but helpful to support the processing pipeline. For example `getUniqueLesionPatches` computes unique voxels and prepares the data that can be used by `lesymap.R` and `lsm_*`. Similarly `print.lesymap` prints the results of a `lesymap` object in the console. The `registerLesionToTemplate` is currently a helper function which can be used as a standalone tool to register lesion maps in template space.

#### A practical example
Let's suppose you want to add a new function to perform lesion-to-symptom mapping with random forests. First, you can create a file (and function called `lsm_RFs`). In it, you can define the function that will take the behavior vector and the voxel matrix, and will output `statistic` and `pvalue`. I.e., something like:
```
lsm_RFs <- function(lesmat, behavior) {

  # your analysis here


  output = list()
  output$statistic = yourstats
  output$pvalue = yourpvalues

  return(output)
}
```

#### The importance of documentation
The first rule to consider is that someone else will need to read your code when there is doubt that there is a bug. For this reason, your variables should have meaningful names when possible. For example, a variable name `statistic` is meaningful, while a variable name `krstat2` is not.  
  
The second rule to consider is the addition of comments in the code. It is always helpful to read in plain English what you are trying to do in a section, than figuring that out from your code. Something like this would be helpful:
```
# checking for potential infinite values,
# may happen in BM tests
if (any(is.inf(statistic))) 
  stop('Infite values found in statistics, something might be wrong`)
```
The third and last rule is that you have to add a big documentation header to your `lsm_*` file. All functions in LESYMAP has a help page which comes up in R when called with `?`, i.e., `?lsm_sccan`. We use roxygen to build that documentation. Roxygen does nothing else but reading the commented header in your file and building the respective help page. Your final function with included documentation may look something like this:
```
#' lsm_RFs
#'
#' Lesion to symptom mapping performed on a prepared matrix.
#' Random forests are used to analyze the data.
#'
#' @param lesmat binary matrix (0/1) of voxels (columns)
#' and subjects (rows).
#' @param behavior vector of behavioral scores.
#' @param ... other arguments received from \code{\link{lesymap}}.
#'
#' @return
#' List of objects returned:
#' \itemize{
#'  \item\code{statistic} - vector of statistical values
#'  \item\code{pvalue} - vector of pvalues
#' }
#'
#' @examples{
#' set.seed(123)
#' lesmat = matrix(rbinom(200,1,0.5), ncol=2)
#' set.seed(123)
#' behavior = rnorm(100)
#' result = lsm_RFs(lesmat, behavior)
#' }
#'
#' @author FirstName LastName
#'
#' @export
lsm_RFs <- function(lesmat, behavior) {

  # your analysis here


  output = list()
  output$statistic = yourstats
  output$pvalue = yourpvalues

  return(output)
}
```

##### Before you start
LESYMAP is hosted in github, a platform that makes it easy for developers to keep track of any changes of the code. To provide your solutions, bug fixes, or new functions in LESYMAP, you need to create Github pull requests. If you have never used Github before, you may need to familiarize yourself a bit, but is typically a quick learning curve.  

That's it, feel free to open a github issue if you embark in the endeavor of helping out with LESYMAP development.