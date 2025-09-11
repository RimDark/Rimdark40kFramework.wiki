The RankCategoryDef is the def used to "define" each rank tree.
By default a rank tree can be used by everyone.

RankCategoryDef has the following fields:

* GeneDef unlockedByGene
* HediffDef unlockedByHediff
* TraitDef unlockedByTrait
* int unlockTraitDegree = 0

These fields can be used if the rank category should only be unlocked if the pawn has the following gene, hediff and/or trait.

* GeneDef lockedByGene
* HediffDef lockedByHediff
* TraitDef lockedByTrait
* int lockTraitDegree = 0

These fields can be used if the rank category should only be locked if the pawn has the following gene, hediff and/or trait.

* **List\<RankCategorySpecificData> rankRequirementsOneAmong** \
_List of rank requirements and display position for this catergory_

* **RankCategorySpecificData** \
_Has the following things:_

* **RankDef rankDef** \
_rankDef in question_

* **List\<RankData> rankRequirementsOneAmong** \
_Other required ranks, before this rank can be chosen_

* **List\<RankData> rankRequirements** \
_Other required ranks, only one of these are needed before this rank can be chosen_

* **Vector2 displayPosition** \
_position in the tree (0,0) is set as in the middle all the way to the left_

