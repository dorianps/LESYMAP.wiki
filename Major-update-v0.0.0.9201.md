This update focuses mostly on improving the SCCAN method.

******  

In earlier LESYMAP versions, SCCAN used to identify unidirectional relationships of voxels with behavior. This means that the resulting map could not have both positive and negative voxel weights. In principle, this approach works fine for most analyses, and was highly effective in our simulations. Normally, behavioral deficits are caused by a single direction of voxel change (the presence of lesion) and not by the opposite of it (the presence of healthy tissue). However, this assumption may not always hold.  On one side, there is literature showing that partial lesion or preservation of some regions may exacerbate cognitive deficits. On the other side, researchers have observed dual sided effects in mass-univariate analyses.

To address this issue, we updated LESYMAP to allow both positive and negative voxel weights.


### `directionalSCCAN`
To allow the assignment of both positive and negative voxel weights, a new argument is added: `directionalSCCAN`. Tet `directionalSCCAN=TRUE` to: 
1. force the search of both positive and negative weights
2. return a map with correctly oriented voxel weights with respect to behavior.  
  
For example, setting `directionalSCCAN=TRUE` will produce a map in which negative weights are inversely related to behavioral scores (0-lesion = lower behavioral score), and positive weights are directly related to behavioral scores (1-healthy = lower behavioral score).

### How does it work
When running SCCAN, a positive sparseness (i.e., 0.02) forces all the voxels to have weights on one side of the spectrum, i.e., all positive or all negative. This means that the weights are **unsigned**. To allow **signed** voxel weights, sparseness must be negative. Thus, in LESYMAP `v0.0.0.9201` we expanded the sparseness search to go from `-0.9` to `0.9`.

### Why we need to search both positive and negative sparseness
You may think that a negative sparseness doesn't **force** voxels to have mixed signs, it just **allows** them. Therefore the solution might still be good since all voxels can sit on one side of the spectrum if they want to. This is true in theory, but in practice we have noticed that negative sparseness may cause instability. For example, in a small dataset (N=27) we noticed that negative sparseness yields CVcorr=0.33 (p=0.09) while positive sparsness yields CVcorr=0.437 (p=0.02). The low predictive accuracy with negative sparseness might have derived from the SCCAN iterations being unnecessarily confused from voxels with opposite relationship with behavior. Indeed this dataset contained both positive and negative relationships with behavior, but only the negative ones were truly predictive of behavior, while the positive ones not useful to the multivariate prediction.  Thus,it is important to allow the optimization algorithm to search on both signs of sparseness.

### Issues with signed sparseness optimization: the bimodal problem
LESYMAP uses the `optimize()` function in R to search for optimal sparseness. This function identifies the best solution if the distribution is unimodal, i.e., there is a single peak of sparseness that yields maximum CV correlation. The new approach of searching positive and negative sparseness likely forms a bimodal distribution, i.e., there are two peaks, one on the positive side and one on the negative side. Our initial checks show that, despite this issue, the optimization converges on the correct side. However, there is a risk that your analysis does not converge on the correct side.
  
If you are in doubt, try running LESYMAP twice, one time with `lowersparseness=-9; upperSparseness=-0.005` and one time with `lowerSparseness=0.005; upperSparseness=0.9`. Check if the side with the maximum CV correlation corresponds to what LESYMAP found automatically by itself. If you see discrepancies, let us know so we can consider integrating dual side search in LESYMAP. Currently it would take too long to search positive and negative sparseness separately.



### Breaking compatibility with previous versions.
The default behavior in LESYMAP `v0.0.0.9201` is to set `directionalSCCAN=TRUE`. To obtain results with the old method, use `directionalSCCAN=FALSE`. We also changed the default `cvRepetitions` value so that smaller samples require more repetitions for stable results. We also took the opportunity to change some argument names (old -> new):
1. upper -> upperSparseness (optimize_SCCANsparseness)
2. lower -> lowerSparseness (optimize_SCCANsparseness)
3. nfolds -> nFolds (optimize_SCCANsparseness)

### Introducing the `maxBased` argument
The standard behavior in LESYMAP is to run SCCAN and threshold voxel weights to >10% of the peak weight in post-processing. This means that SCCAN tries to converge through a solution through internal iterations, then we clip the low weights in LESYMAP. Another approach is to force SCCAN itself to clip the values in its internal iterations. This is done with the `maxBased` argument. Our examples indicate that `maxBased=TRUE` produces very similar maps to the standard LESYMAP output, but is several times faster. We don't use `maxBased=TRUE` as default in LESYMAP yet, but you can try this experimental approach.  
*Note, the optimal sparseness identified with `maxBased=TRUE` cannot be applied to an analysis with `maxBased=FALSE`; sparseness tends to be larger when `maxBased=TRUE` and will not be the most optimal.*

[TO BE CONTINUED]

