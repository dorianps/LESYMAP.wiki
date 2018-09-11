# [work in progress]

In earlier LESYMAP versions, SCCAN used to identify unidirectional relationships of voxels with behavior. This means that the resulting map could not have both positive and negative voxel weights. In principle, this approach works fine for most analyses, and was highly effective in our simulations. Normally, behavioral deficits are caused by a single direction of voxel change (the lesion) and not by the opposite of it (the healthy tissue). However, this assumption may not always hold.  On one side, there is literature showing that partial lesion or preservation of some regions may exacerbate cognitive deficits. On the other side, researchers observed dual sided effects in mass-univariate analyses.

To address this issue, we updated LESYMAP to allow both positive and negative voxel weights.

## The sparseness problem
When running SCCAN, a positive sparseness (i.e., 0.02) forces all the voxels to have weights with positive or negative sign, but not to cross the 0 value. In SCCAN language this means that the weights were unsigned, the sign of the weight didn't really matter because a solution could be found on the positive or negative side as long as the behavioral weight could be flipped accordingly, which we allowed. To allow signed voxel weights, sparseness must be negative. Thus, in LESYMAP `v0.0.0.9201` we expanded the sparseness search to allow for negative sparseness.

## How to use
To allow the assignment of both positive and negative voxel weights, a new argument is added: `directionalSCCAN`. When set to `TRUE`, this argument: 
1. will force the search of the positive and negative sparseness: from `-09` to `0.9` , and
2. will return a map with correctly oriented voxel weights with respect to behavior.  

For example, setting `directionalSCCAN=TRUE` will produce a map in which negative weights are inversely related to behavioral scores (lesion = lower behavioral score), and positive weights are directly related to behavioral scores (non-lesion = lower behavioral score).

## Examples

## Why we need to search both positive and negative sparseness
Because, in our experience, negative sparseness sometimes causes instability. This is particularly true when the number of subjects is small and the signal is poor. For example, in a real dataset with 27 subjects, the search for negative sparseness yielded CVcorr=XXX (p=XXX, null-result), while the search for positive sparseness yielded CVcorr=0.437 (p=0.02, significant). Thus, we think it is important to allow the optimization algorithm search bth for positive and for negative sparseness.

## The bimodal optimization problem
LESYMAP uses the `optimize()` function in R to search for optimal sparseness. This function guarantees the identification of the best solution if the distribution of solutions is unimodal, i.e., there is a single peak that yields maximum CV correlation. The new approach of searching positive and negative sparseness likely forms a bimodal distribution, i.e., there are two peaks, one on the positive side and one on the negative side. Our simulations so far converge always on the good side, whichever side it is, positive or negative sparseness. However, there is a chance that the optimization may now have worked well. If you are in doubt when analyzing your data, try run two separate analyses, one with `lowersparseness=-9; upperSparseness=-0.005` and one with `lowerSparseness=0.005; upperSparseness=0.9`. Check if if the side with the maximum CV correlation corresponds to what LESYMAP found automatically by itself. If you see discrepancies, let me know. I can integrate the dual side search in LESYMAP, but it will take twice the time to run and it doesn't currently seem beneficial.



## Breaking compatibility with previous versions.
The default behavior in LESYMAP `v0.0.0.9201` is to set `directionalSCCAN=TRUE`. To obtain results with the old method, use `directionalSCCAN=FALSE`. We also changed the default `cvRepetitions` value so that smaller samples require more repetitions for stable results. We also took the opportunity to change some argument names (old -> new):
1. upper -> upperSparseness (optimize_SCCANsparseness)
2. lower -> lowerSparseness (optimize_SCCANsparseness)
3. nfolds -> nFolds (optimize_SCCANsparseness)

## Introducing the `maxBased` argument
The standard behavior in LESYMAP is to run SCCAN and threshold voxel weights to >10% of the peak weight in post-processing. This means that SCCAN tries to converge through a solution through internal iterations, then we clip the low weights in LESYMAP. Another approach is to force SCCAN itself to clip the values in its internal iterations. This is done with the `maxBased` argument. Our examples indicate that `maxBased=TRUE` produces very similar maps to the standard LESYMAP output, but is several times faster. We don't use `maxBased=TRUE` as default in LESYMAP yet, but you can try this experimental approach.  
*Note, the optimal sparseness identified with `maxBased=TRUE` cannot be applied to an analysis with `maxBased=FALSE`; sparseness tends to be larger when `maxBased=TRUE` and will not be the most optimal.*

[TO BE CONTINUED]

