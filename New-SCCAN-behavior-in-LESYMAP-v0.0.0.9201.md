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


## Breaking compatibility with previous versions.
The default behavior in LESYMAP `v0.0.0.9201` is to set `directionalSCCAN=TRUE`. To obtain results with the old method, use `directionalSCCAN=FALSE`. We also changed the default `cvRepetitions` value so that smaller samples require more repetitions for stable results. We also took the opportunity to change some argument names (old -> new):
1. upper -> upperSparseness (optimize_SCCANsparseness)
2. lower -> lowerSparseness (optimize_SCCANsparseness)
3. nfolds -> nFolds (optimize_SCCANsparseness)

## Introducing the `maxBased` argument
The standard behavior in LESYMAP is to run SCCAN and threshold voxel weights to >10% of the peak weight in post-processing. This means that SCCAN tries to converge through a solution through internal iterations, then we clip the low weights in LESYMAP. Another approach is to force SCCAN itself to clip the values in its internal iterations. This is done with the `maxBased` argument. Our examples indicate that `maxBased=TRUE` produces very similar maps to the standard LESYMAP output, but is several times faster. We don't use `maxBased=TRUE` as default in LESYMAP, but you can try this experimental approach.  
*Note, the sparseness convergence is very different when `maxBased=TRUE`; you should not use the optimal sparseness obtained with `maxBased=TRUE` to run analyses with `maxBased=FALSE`.*

[TO BE CONTINUED]

