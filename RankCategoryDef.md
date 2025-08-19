The RankCategoryDef is the def used to "define" each rank tree.
By default a rank tree can be used by everyone.

RankCategoryDef has the following fields:

> GeneDef unlockedByGene;
> HediffDef unlockedByHediff;
> TraitDef unlockedByTrait;
> int unlockTraitDegree = 0;

These fields can be used if the rank category should only be unlocked if the pawn has the following gene, hediff and/or trait.


> GeneDef lockedByGene;
> HediffDef lockedByHediff;
> TraitDef lockedByTrait;
> int lockTraitDegree = 0;

These fields can be used if the rank category should only be locked if the pawn has the following gene, hediff and/or trait.
