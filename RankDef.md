The RankDef have the following fields:

* **string rankIconPath** \
_Path to icon of the rank as shown in the tree_

* **RankCategoryDef rankCategory** \
_The rank catergory it belongs to_

* **List\<RankData> rankRequirementsOneAmong** \
_Other required ranks, before this rank can be chosen_

* **List\<RankData> rankRequirements** \
_Other required ranks, only one of these are needed before this rank can be chosen_

* **List\<RankDef> incompatibleRanks** \
_Other ranks which if chosen, prevents this rank from being chosen_

* **List\<Aptitude>**  \
_Required skill level before it can be chosen_

* **List\<GeneDef> requiredGenesAll** \
_Requires all of the genes before the rank can be taken_

* **List\<GeneDef> requiredGenesOneAmong** \
_Requires at least one of the genes before the rank can be taken_

* **List\<TraitData> requiredTraitsAll** \
_Requires all of the traits before the rank can be taken_

* **List\<TraitData> requiredTraitsOneAmong** \
_Requires at least one of the genes before the rank can be taken_

* **List\<StatModifier> statOffsets** \
_Stat offsets given when rank is chosen_

* **List\<StatModifier> statFactors** \
_Stat factorsgiven when rank is chosen_

* **List\<ConditionalStatAffecter> conditionalStatAffecters** \
_Conditial stat affecters given when rank is chosen_

* **List\<AbilityDef> givesAbilities** \
_Ability given when rank is chosen_

* **List\<VEF.Abilities.AbilityDef> givesVFEAbilities** \
_Ability given when rank is chosen - this is for abilities using VEFs abilityDef_

* **List\<string> customEffectDescriptions** \
_Text added to the effect text on the rank info page, this is mostly for when you do custom code that does stuff_

* **Vector2 colonyLimitOfRank** \
_This limits the amount of pawns in the colony that can have this rank, it uses a vector where x defines the starting amount allowed and y how many pawns is needed before another "slot" is available_

* **Vector2 displayPosition** \
_position in the tree (0,0) is set as in the middle all the way to the left_

* **bool defaultFirstRank** \
_Whether this is the default rank to have selected when changing trees - usually the "starting rank"_

* **int rankTier** \
_Mostly used in custom code where it could be relevant, currently used to determine if a new unlocked rank should overwrite the pawns title - higher rank than current means it will_

* **bool specialistRank** \
_Also only used in custom code other places (Mankinds Finest)_

When a rank is unlocked and it is higher rank tier than the pawn current highest rank tier, it will replace the pawns title with the rank label.