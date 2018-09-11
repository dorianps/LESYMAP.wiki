Up to v0.0.0.9009 the SCCAN approach used within LESYMAP allowed the identification of unidirectional relationships of voxels with behavior. This means that the resulting map could not have both positive and negative voxel weights. In principle, this works fine for most analyses, and was highly effective within simulations. This is because typically behavioral deficits are caused by a single direction of voxel change (the lesion) and not by the opposite of it (the healthy tissue). Therefore, there was no need to detect both sides voxel-behavior relationships in the same map. However, this assumption may not always hold.  On one side, there is evidence in the literature that the preservation of some regions may contribute to cognitive deficits. On the other side, researchers have frequently noticed voxels that are related to higher deficit scores when are healthy in mass univariate analyses.

In short, LESYMAP needs both to show the direction of relationship with behavior and leave the multivariate solution free to assign positive and negative weights. To achieve this we performed several updates, and ultimately changed the default behavior of LESYMAP when using `method='sccan'`. The version jump is:
`0.0.0.9009 -> 0.0.0.9201`

## Problem
LESYMAP used only positive sparseness. This forced all the voxels to have weights with positive or negative sign, but not to cross the 0 value. In SCCAN language this means that the weights were unsigned, the sign of the weight didn't really matter because a solution could be found on the positive or negative side as long as the weight could be flipped accordingly (we allowed SCCAN to flip the behavioral weights).

## Solution
To allow the assignment of both positive and negative voxel weights, a new argument is added: `directionalSCCAN`. When set to `TRUE`, this argument: 
1. will force the search of the full sparseness range (-09 to 0.9), and 
2. will return a map with correctly oriented voxel weights.  

For example, setting `directionalSCCAN=TRUE` will produce a map in which negative weights are inversely related to behavioral scores (lesion = lower behavioral score), and positive weights are directly related to behavioral scores (non-lesion = lower behavioral score).

## Examples


## Different default behavior
The default behavior in LESYMAP has changed in `v0.0.0.9201` because by default `directionalSCCAN=TRUE`. To obtain result with the old method, use `directionalSCCAN=FALSE`.

## Other argument changes
Once we decided the break in Initially we thought to integrate these changes without changing the default behavior. However

[TO BE CONTINUED]

