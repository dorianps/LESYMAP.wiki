Up to v0.0.0.9009 the SCCAN approach used within LESYMAP allowed the identification of unidirectional relationships of voxels with behavior. This means that the resulting map could not have both positive and negative voxel weights. In principle, this works fine for most analyses, and was highly effective within simulations. This is because typically behavioral deficits are caused by a single direction of voxel change (the lesion) and not by the opposite of it (the healthy tissue). Therefore, there was no need to detect both sides voxel-behavior relationships in the same map. However, this assumption may not always hold.  On one side, there is evidence in the literature that the preservation of some regions may contribute to cognitive deficits. On the other side, researchers have frequently noticed voxels that are related to higher deficit scores when are healthy in mass univariate analyses.

In short, LESYMAP needs both to show the direction of relationship with behavior and leave the multivariate solution free to assign positive and negative weights. To achieve this we performed several updates, and ultimately changed the default behavior of LESYMAP when using `method='sccan'`. The version jump is:
`0.0.0.9009 -> 0.0.0.9201`

## Problem
LESYMAP used only positive sparseness. This forced all the voxels to have weights with positive or negative sign, but not to cross the 0 value. In SCCAN langauge this means that the weights were unsigned, the sign of the weight doesn't really matter because a solution can be found on both sides provided that the behavioral component is also allowed to flip signs to accomodate the best solution.

## Solution
To allow weight assignment on both sides we have enabled `directionalSCCAN`, a new argument which tells LESYMAP to (1) allow signed voxel weights and (2) to identify the correct voxel-behavior relationship direction. Thus, when `directionalSCCAN=TRUE`, LESYMAP will produce a map of weights that accurately related to behavior. Negative weights mean that the relationship with behavior is inverse (behavioral scores go down when that area is lesioned), and the opposite is true for positive voxel weights.

## Practical solution

## Examples


## Different default behavior
In the new version `0.0.0.9201` LESYMAP does not act anymore in the traditional way, because by we have set `directionalSCCAN=TRUE` by default. If you want to obtain results the same way as in previous version, set `directionalSCCAN=FALSE`.

## Other changes break in
Initially we thought to integrate these changes without changing the default behavior. However

[TO BE CONTINUED]

